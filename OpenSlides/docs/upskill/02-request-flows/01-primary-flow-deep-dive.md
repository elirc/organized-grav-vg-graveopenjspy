# Centerpiece Deep Dive: Tracing `motion.create`

This deep dive traces a write request—creating a motion—from the initial click in the Angular client browser, through the Python execution engine, and down to the Go autoupdate streaming server.

## Flow: Motion Creation (`motion.create`)
**Why this flow matters:** Motion creation is the most central business action in OpenSlides. It tests permission boundaries, runs dependent actions (agenda items, list of speakers, submitters), updates complex relations, commits database writes, and streams reactive state updates.
**Bridge equivalent:** A POST request in a React/Express application sending a payload to create a document, updating joint tables, committing via a SQL transaction, and pushing a WebSocket/SSE broadcast.

---

### Step 1: Frontend Payload Dispatch
- **Triggered by:** The user types a motion title and text, then clicks **Save**.
- **Owner:** `openslides-client/client/src/app/gateways/repositories/motions/motion-repository.service/motion-repository.service.ts:56-59`
- **Annotated code:**
  ```typescript
  // # FROM REPO: client/src/app/gateways/repositories/motions/motion-repository.service/motion-repository.service.ts
  public create(...motions: NullablePartial<Motion>[]): Promise<CreateResponse[]> {
      // Maps user input into sanitized payload schema elements
      const payload = motions.map(motion => this.getCreatePayload(motion));
      // Sends a bulk HTTP request to the Action Service routing
      return this.sendBulkActionToBackend(MotionAction.CREATE, payload);
  }
  ```
- **Data in → out:**
  * **In**: An array of `Partial<Motion>` objects containing client form values (e.g. `{ title: "Support Open-Source", text: "We should use OpenSlides...", meeting_id: 1 }`).
  * **Out**: A `Promise` resolving to an array of `CreateResponse` objects containing new IDs: `[{ id: 23, sequential_number: 5 }]`.
- **Why here, not elsewhere:** Repositories in Angular manage the sync contract between local client stores (RxJS observables) and backend services. Business-focused fields are formatted here.
- **Fails if:** Required form data like `title` is missing or the client active meeting session has expired.
- **Goes deeper in:** [docs/upskill/04-fullstack-contract.md](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/upskill/04-fullstack-contract.md)
- **💬 Interview angle:** *"In OpenSlides, frontend actions are bulked. If a user creates multiple items or if sub-components trigger operations, the repository wraps them into a single HTTP payload to reduce network round trips and ensure atomicity."*
- **Bridge:** JS `fetch("/system/action/handle_request")` equivalent.

---

### Step 2: HTTP Route Dispatching
- **Triggered by:** HTTP POST request arrives at `/system/action/handle_request`.
- **Owner:** `openslides-backend/openslides_backend/http/views/action_view.py:31-56`
- **Annotated code:**
  ```python
  # FROM REPO: openslides-backend/openslides_backend/http/views/action_view.py
  @route(["handle_request", "handle_separately"])
  def action_route(self, request: Request) -> RouteResponse:
      self.logger.debug("Start dispatching action request.")

      # Verify migrations are not running and DB schema is ready
      with get_new_os_conn() as conn:
          with conn.cursor() as curs:
              MigrationHelper.assert_migration_index(curs)
      
      # Extract auth state from cookies or Authorization header
      user_id, access_token = self.get_user_id_from_headers(
          request.headers, request.cookies
      )
      
      # Initialize the main execution handler
      handler = ActionHandler(self.env, self.services, self.logging)
      is_atomic = not request.environ["RAW_URI"].endswith("handle_separately")
      
      # Defer execution to a separate worker thread for Gunicorn concurrency
      response = handle_action_in_worker_thread(
          request.json, user_id, is_atomic, handler
      )
      return response, access_token
  ```
- **Data in → out:**
  * **In**: A parsed WSGI request payload like `[{"action": "motion.create", "data": [{"title": "A", "meeting_id": 1}]}]`.
  * **Out**: A WSGI `RouteResponse` tuple `(json_response, access_token)`.
- **Why here, not elsewhere:** This is the entrypoint boundary of the WSGI application container. It isolates HTTP parsing, cookie handling, and thread allocation from actual core database actions.
- **Fails if:** Database migrations are in progress or cookies/headers contain an invalid authentication token (raising `Unauthorized`).
- **Goes deeper in:** [docs/upskill/01-cartography/02-runtime-and-tooling.md](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/upskill/01-cartography/02-runtime-and-tooling.md)
- **💬 Interview angle:** *"We offload action execution to a worker thread pool. This keeps the main WSGI listener thread free to immediately parse incoming requests and prevents blocking the application server under concurrent heavy loads."*
- **Bridge:** Express middleware in Node running `passport.authenticate()` and dispatching to a router thread/cluster.

---

### Step 3: Action Resolution and Validation
- **Triggered by:** The thread worker invokes the `ActionHandler` with the parsed action bundle.
- **Owner:** `openslides-backend/openslides_backend/action/action.py:142-176` and `action_handler.py`
- **Annotated code:**
  ```python
  # FROM REPO: openslides-backend/openslides_backend/action/action.py
  def perform(
      self,
      action_data: ActionData,
      user_id: int,
      internal: bool = False,
      is_sub_call: bool = False,
  ) -> tuple[WriteRequest | None, ActionResults | None]:
      self.user_id = user_id
      self.index = 0
      self.internal = internal
      self.is_sub_call = is_sub_call

      # Batch-fetch all required data in a single network request to the Datastore
      self.prefetch(action_data)

      for i, instance in enumerate(action_data):
          # Step A: Validate against JSON schema
          self.validate_instance(instance)
          
          # Step B: Sanitize field formats defined on the Model schema
          cast(list[dict[str, Any]], action_data)[i] = self.validate_fields(instance)
          
          # Step C: Assert the target meeting is not archived
          self.check_for_archived_meeting(instance)
          
          # Step D: Enforce authorization permissions
          if not internal and self.action_type != ActionType.BACKEND_INTERNAL:
              self.check_permissions(instance)
          self.index += 1
  ```
- **Data in → out:**
  * **In**: Raw `ActionData` array of models.
  * **Out**: Cleaned, verified data instances.
- **Why here, not elsewhere:** Base `Action` orchestrates the standard pipeline (prefetching → schema validation → permissions → execution). This guarantees uniform security and database consistency.
- **Fails if:**
  * A fastjsonschema check fails (e.g., trying to write an unknown field or a wrong type).
  * The user lacks permission to create motions in the target meeting.
  * The target meeting is archived (`is_active_in_organization_id = False`).
- **Goes deeper in:** [docs/upskill/05-architecture/02-data-auth-and-side-effects.md](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/upskill/05-architecture/02-data-auth-and-side-effects.md)
- **💬 Interview angle:** *"Rather than querying the database repeatedly in loops, we use a custom `prefetch` method. It aggregates all required entity IDs across all actions in a bundle, fetching them in a single batch. This eliminates N+1 query patterns before the business logic even runs."*
- **Bridge:** Joi / Yup / Zod schema validation in JS/TS backend middleware running before database writes.

---

### Step 4: Motion Domain Custom Logic
- **Triggered by:** Validation succeeds, and the base class invokes `self.instances = list(self.get_updated_instances(action_data))` followed by `self.update_instance()`.
- **Owner:** `openslides-backend/openslides_backend/action/actions/motion/create.py:99-139`
- **Annotated code:**
  ```python
  # FROM REPO: openslides-backend/openslides_backend/action/actions/motion/create.py
  def update_instance(self, instance: dict[str, Any]) -> dict[str, Any]:
      # Validate payload integrity constraints
      error_messages = self.get_create_payload_integrity_error_message(
          instance, instance["meeting_id"]
      )
      if len(error_messages):
          raise ActionException(error_messages[0]["message"])
      
      # Handle amendment-specific fields (lead motion and text/paragraphs swaps)
      if instance.get("lead_motion_id"):
          if instance.get("text") and "amendment_paragraphs" in instance:
              del instance["amendment_paragraphs"]
          if instance.get("amendment_paragraphs") and "text" in instance:
              del instance["text"]
      
      if amendment_paragraphs := instance.get("amendment_paragraphs"):
          self.validate_amendment_paragraphs(instance)
          instance["amendment_paragraphs"] = Jsonb(amendment_paragraphs)
      
      # Auto-inherit category from lead motion if missing in amendment
      if instance.get("lead_motion_id") and "category_id" not in instance:
          lead_motion = self.datastore.get(
              fqid_from_collection_and_id(
                  self.model.collection, instance["lead_motion_id"]
              ),
              ["category_id"],
          )
          instance["category_id"] = lead_motion.get("category_id")

      # Fetch meeting default workflows and assign the initial state
      meeting = self.datastore.get(
          fqid_from_collection_and_id("meeting", instance["meeting_id"]),
          ["motions_default_workflow_id", "motions_default_amendment_workflow_id"],
      )
      self.set_state_from_workflow(instance, meeting)
      
      # Generate cascade relation changes
      self.create_submitters(instance)
      self.create_supporters(instance)
      self.set_created_last_modified_and_number(instance)
      self.set_text_hash(instance)
      
      instance = super().update_instance(instance)
      return instance
  ```
- **Data in → out:**
  * **In**: Standard user-submitted dictionary.
  * **Out**: Modified dictionary enriched with workflow initial state ID, sequential number, creation timestamps, and text hash.
- **Why here, not elsewhere:** This isolates core domain business invariants (e.g. "amendments must inherit category," "workflows define initial state") within the resource's action module rather than bleeding it into HTTP routing.
- **Fails if:** A lead motion ID is provided but does not exist, or the meeting has no default workflows configured.
- **Goes deeper in:** [docs/upskill/05-architecture/01-boundaries-and-pattern-catalog.md](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/upskill/05-architecture/01-boundaries-and-pattern-catalog.md)
- **💬 Interview angle:** *"We separate validation from side effects. For example, assigning workflows or calculating text hashes are mutations that occur safely inside `update_instance`, guaranteeing that the persisted model matches state machine expectations."*
- **Bridge:** Mongoose/Sequelize pre-save hooks executing custom state assignments before committing to SQL/Mongo.

---

### Step 5: Consolidating and Writing the Transaction
- **Triggered by:** Instance updates finish, and the handler invokes `Action.build_write_request()`.
- **Owner:** `openslides-backend/openslides_backend/action/action.py:422-516`
- **Annotated code:**
  ```python
  # FROM REPO: openslides-backend/openslides_backend/action/action.py
  def build_write_request(self) -> WriteRequest | None:
      return self._build_write_request(WriteRequest([]))

  def _build_write_request(self, write_request: T) -> T | None:
      if self.events:
          # Sort events: Create first, then Update, then Delete
          events_by_type: dict[EventType, list[Event]] = defaultdict(list)
          for event in self.events:
              self.apply_event(event)
              events_by_type[event["type"]].append(event)
          
          # Accumulate history trails
          information = self.get_full_history_information()
          # ... (Generates history position entries, reserves IDs in Datastore) ...
          
          # Add actions events into the write request transaction
          write_request.user_id = self.user_id
          write_request.events.extend(events_by_type[EventType.Create])
          write_request.events.extend(
              self.merge_update_events(events_by_type[EventType.Update])
          )
          write_request.events.extend(events_by_type[EventType.Delete])
          return write_request
      return None
  ```
- **Data in → out:**
  * **In**: Multiple scattered domain events generated during execution.
  * **Out**: A single transactional `WriteRequest` containing merged and sorted model changes.
- **Why here, not elsewhere:** Keeping transactional collation generic inside the base `Action` ensures that if cascading actions occur (such as creating `motion_submitter` models alongside the `motion`), all changes are packed into a single atomic database operation.
- **Fails if:** Datastore ID reservation fails or the database writer rejects the transaction due to database connection failures.
- **Goes deeper in:** [docs/upskill/07-quality/01-testing-and-debugging.md](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/upskill/07-quality/01-testing-and-debugging.md)
- **💬 Interview angle:** *"To optimize performance and database constraints, we merge update events. If multiple cascading actions update the same model fields during execution, the base `Action` collapses them into a single SQL update command. This reduces database transaction locks."*
- **Bridge:** Sequelize transactions where multiple statements run in a single block and are committed together.

---

### Step 6: Real-time Streaming Sync
- **Triggered by:** Datastore writer commits changes to PostgreSQL and broadcasts the event ID on the Redis stream.
- **Owner:** `openslides-autoupdate-service` (Go service: `cmd/autoupdate/main.go` and its internal flow)
- **Annotated code:**
  ```go
  // # ILLUSTRATIVE — not from this repo (Go Autoupdate Core logic)
  func (a *AutoupdateService) listenToRedisAndStream() {
      pubsub := a.redis.Subscribe(ctx, "datastore_topic")
      for msg := range pubsub.Channel() {
          // 1. Fetch changed FQIDs (e.g. motion/2) from Datastore-Reader
          changedFields := a.datastoreReader.GetMany(msg.Payload)
          
          // 2. Iterate connected client browser SSE streams
          for client := range a.connectedClients {
              // 3. Perform live user permission checks for each client
              filteredFields := client.restrict(changedFields)
              
              // 4. Stream changes directly to client via Server-Sent Events (SSE)
              client.sseWriter.Write(filteredFields)
          }
      }
  }
  ```
- **Data in → out:**
  * **In**: Redis message containing updated model keys (`motion/2`).
  * **Out**: JSON SSE chunk sent down connection sockets of every authorized browser.
- **Why here, not elsewhere:** Managing thousands of open long-lived HTTP streams is highly resource-intensive. Offloading this from the single-threaded WSGI Python backend to a compiled, concurrent Go service keeps the core execution engine highly scalable.
- **Fails if:** Redis network connection drops, or a client browser closes their tab.
- **Goes deeper in:** [docs/upskill/03-language-bridge/02-cross-language-bridge.md](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/upskill/03-language-bridge/02-cross-language-bridge.md)
- **💬 Interview angle:** *"OpenSlides leverages CQRS (Command Query Responsibility Segregation). Writes go to Python which validates complex business rules, while Go acts as a high-concurrency read-model projector, pushing updates instantly to browsers. This architecture easily handles massive assemblies with minimal system resource footprint."*
- **Bridge:** Node server managing SSE streams or Socket.io connections listening to a Redis subscription channel.

---

## Full Trace Table

| Step | Owner (file:line) | What happens | Data shape | Risk |
| :--- | :--- | :--- | :--- | :--- |
| **1. UI Trigger** | `motion-repository.service.ts:56` | Maps model data, bulk-dispatched to backend | JS Object | Client disconnected |
| **2. HTTP Route** | `action_view.py:31` | Receives HTTP payload, loads user context, spawns worker | WSGI request | Migrations running, expired session |
| **3. Validation** | `action.py:142` | Runs fastjsonschema and basic permission validations | Dict → Sanitized Dict | Invalid fields, lack of meeting rights |
| **4. Domain Logic** | `create.py:99` | Assigns workflow states, creates submitters, sets numbers | In-memory Model | Workflow config missing, collision in numbers |
| **5. Transact** | `action.py:422` | Collates events, reserves IDs, constructs WriteRequest | WriteRequest | DB collision, transaction timeout |
| **6. Streaming** | `autoupdate` (Go) | Listens to Redis, restricts read models, pushes SSE to client | Redis payload → SSE JSON | Redis disconnection, connection leak |

---

## What a JS Developer Would Wrongly Assume Here

1. **"The Model updates itself instantly in the Python Database."**
   * *The reality*: Python does not talk to a standard ORM mapping directly to a database block (like Prisma or TypeORM in Node). Instead, it communicates with a separate HTTP service called **Datastore** (managed by `datastore-writer` and `datastore-reader`). Every write is sent as a REST command to this service, which handles the transaction.
2. **"Event hooks update the client UI view locally."**
   * *The reality*: In typical Node web apps, completing a REST post returns the created model in the HTTP response, and the frontend updates its state. In OpenSlides, the REST request returns *only* the new ID (`{ id: 23 }`). The actual data updates flow *asynchronously* back down the Server-Sent Events stream from the Go autoupdate service.

## What a Senior Notices

* **Stateless Processing**: The Python service is completely stateless. It does not manage client connections, caches, or WebSockets. This makes it trivial to scale horizontally by spawning more backend containers.
* **CQRS Boundary**: The separation of Commands (writes handled by Python) and Queries (real-time reads handled by Go autoupdate) eliminates database reading contention during heavy voting phases.

---

## Drill: Tracing a Custom Restriction Check

Modify `update_instance` in `openslides-backend/openslides_backend/action/actions/motion/create.py` to raise a validation exception if the meeting has set a strict motion submitter limit and the number of `submitter_meeting_user_ids` exceeds it.

### Self-Grade Rubric
* **Basic**: You can identify where the check belongs in `create.py` and raise a standard `ActionException`.
* **Solid**: You write a datastore query to fetch the setting `motions_submitters_max_amount` from the current meeting model, and perform the boundary check.
* **Strong**: You write a comprehensive system integration test in `tests/system/action/motion/test_create.py` mock-configuring a meeting with this setting, validating that it blocks the request with a `400` status code, and ensuring other unrelated actions are unaffected.
