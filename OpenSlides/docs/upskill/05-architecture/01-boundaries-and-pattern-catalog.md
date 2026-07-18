# Architectural Boundaries & Pattern Catalog

This guide details OpenSlides' microservice communication boundaries, data persistence ownership rules, the Command Query Responsibility Segregation (CQRS) paradigm, and the core software design patterns that organize the codebase.

---

## 🔏 1. Public vs. Private Boundaries

To prevent unauthorized access and minimize attack vectors, OpenSlides divides its network topology into distinct security layers:

```
                  ┌────────────────────────────────────────┐
                  │            PUBLIC BOUNDARY             │
                  │        (Internet / Reverse Proxy)      │
                  └───────────────────┬────────────────────┘
                                      │ Port 8000
                                      ▼
                  ┌────────────────────────────────────────┐
                  │            PRIVATE BOUNDARY            │
                  │         (Isolated Docker Network)      │
                  └──────┬──────────────────────────┬──────┘
                         │                          │
                         ▼                          ▼
               ┌──────────────────┐        ┌──────────────────┐
               │  Python Backend  │        │ Go Autoupdate S. │
               │   (Action/Pres)  │        │   (SSE Streams)  │
               └─────────┬────────┘        └────────┬─────────┘
                         │                          │
                         └────────────┬─────────────┘
                                      │
                                      ▼
                           ┌────────────────────┐
                           │ Go Datastore Serv. │
                           │  (Reader / Writer) │
                           └──────────┬─────────┘
                                      │
                                      ▼
                           ┌────────────────────┐
                           │ PostgreSQL / Redis │
                           └────────────────────┘
```

### The Public Boundary (Port 8000)
The client browser only interacts with the **Proxy Gateway** container (`openslides-proxy`) mapped to external port `8000`. The gateway authenticates HTTP requests, routes REST writes to Python, routes streams to Go Autoupdate, and serves media files.

### The Private Boundary (Docker Internal Bridge)
All actual data operations and backing stores live behind the private firewall. No database (Postgres, Redis), Datastore Reader/Writer, or core backend worker port is exposed directly to the outside world.
* **Why this is a senior lesson:** If a client attempts to connect directly to the Datastore Reader on port `9010`, the docker network blocks the socket handshakes, protecting the core database layer from raw queries.

---

## 💾 2. Data Persistence Ownership Rules

OpenSlides operates under a strict **Single-Writer Responsibility** system:
* **The DB Owner**: The Go **Datastore Writer** microservice is the **ONLY** service in the entire cluster authorized to execute `INSERT`, `UPDATE`, or `DELETE` SQL commands against the PostgreSQL instance.
* **Python Backend writes via API**: The Python backend never constructs standard SQL statements or holds ORM database connections. Instead, it aggregates writes as a structured JSON payload of events and calls the Datastore Writer's HTTP write endpoint.
* **Go Services are Read-Only**: The Go Autoupdate, ICC, and Auth services are completely read-only relative to the core Postgres database. They query the Datastore Reader or Redis caches and stream deltas to clients.

---

## 🔀 3. CQRS: Segregating Command & Query

OpenSlides implements pure **Command Query Responsibility Segregation (CQRS)**:

* **Commands (Writes)**: Offloaded to Python (`openslides-backend`). Optimized for deep schema validations, conditional checking, relationship cascading, and transactional integrity.
* **Queries (Reads)**: Offloaded to Go (`openslides-autoupdate-service`). Optimized for high concurrency, persistent streaming connections, and low-latency JSON flushing using minimal memory.
* **The Bridge**: The Go Datastore Writer commits Python's command events and immediately publishes the changed entity keys to a Redis Pub/Sub channel. The Go Autoupdate service intercepts this channel event to trigger immediate read streams down client sockets.

---

## 📚 4. Design Pattern Catalog

OpenSlides utilizes several core enterprise design patterns to manage complexity:

### Pattern A: Metaclass Action Registry
Instead of manually mapping HTTP routes to Action files inside a central router script, OpenSlides maps actions programmatically using decorators and Python metaclass registries.
* **Reference**: [openslides-backend/openslides_backend/action/register_action.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/register_action.py)
* **Code Example**:
  ```python
  # Registering an Action class
  @register_action("motion.create")
  class MotionCreate(CreateAction):
      # ... implementation ...
  ```
  The `@register_action` decorator registers the class into a global dictionary. When a POST arrives for `/system/action/handle_request` with action name `"motion.create"`, the dispatcher looks up the class name dynamically, avoiding complex switch-case routers.

### Pattern B: Action Cascading (Sub-action Orchestration)
Creating a model often requires creating auxiliary records. Rather than repeating this logic, OpenSlides actions can dispatch subordinate actions dynamically inside their lifecycle.
* **Reference**: [openslides-backend/openslides_backend/action/actions/motion/create_base.py:48-78](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/actions/motion/create_base.py#L48-L78) (generating submitters/supporters).
* **Code Example**:
  ```python
  def create_submitters(self, instance, submitter_ids):
      self.execute_other_action(
          "motion_submitter.create",
          [{"motion_id": instance["id"], "user_id": uid} for uid in submitter_ids]
      )
  ```
  This guarantees that all changes are packaged inside a single database transaction: if creating the submitter fails, the entire motion creation is rolled back.

### Pattern C: Mixins & Multi-Inheritance
To share cross-cutting capabilities (like permission asserts, sequential numbering, or payload hashing) across disparate Action classes without deep inheritance nesting, Python utilizes **Mixins**.
* **Reference**: [openslides-backend/openslides_backend/action/actions/motion/create.py:32](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/actions/motion/create.py#L32) (`class MotionCreate(CreateAction, TextHashMixin):`).
* **Code Example**:
  ```python
  class TextHashMixin:
      def get_text_hash(self, text: str) -> str:
          return hashlib.sha256(text.encode()).hexdigest()
  ```
  Any action class inheriting from `TextHashMixin` gains access to `self.get_text_hash()` dynamically.

---

## 🏋️ Drill: Analyzing Action Execution Lifecycle

Open [openslides-backend/openslides_backend/action/action.py:142-206](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/action.py#L142-L206) (the `perform` method):

1. List the sequential hooks called inside `perform()` (e.g. `validate`, `check_permissions`, `base_update_instance`, `create_events`).
2. If `check_permissions` raises an error, why are no events committed to the datastore?
3. **Self-Grade Drill**: Describe the benefits of segregating the Action registry into separate decorator namespaces (`@register_action`, `@register_presenter`) instead of managing all application endpoints inside a single central router file.
