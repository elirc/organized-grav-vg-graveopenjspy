# System Map & Reading Order

This module maps out the service-oriented topography of OpenSlides, outlines ownership scopes, establishes reading trajectories, and explains domain-specific concepts to prevent common misunderstandings for JS/TS developers.

---

## 🗺️ 1. OpenSlides Architecture Map

OpenSlides operates as a highly decoupled microservices architecture. It segregates operations according to **CQRS (Command Query Responsibility Segregation)** principles:
* **Writes (Commands)**: Handled by a single-threaded Python service (`openslides-backend`) executing validation, transactions, and state machine changes.
* **Reads (Queries)**: Handled by Go microservices (`openslides-autoupdate-service`, etc.) managing persistent SSE client streams and instant messaging.

```mermaid
graph TD
    Client[Angular Client<br>openslides-client] <-->|HTTP & SSE| Proxy[Go Envoy Proxy<br>openslides-proxy]
    
    Proxy -->|REST Writes| Backend[Python Backend<br>openslides-backend]
    Proxy -->|SSE Streams| Autoupdate[Go Autoupdate<br>openslides-autoupdate-service]
    Proxy -->|REST Auth| Auth[Go Auth Service<br>openslides-auth-service]
    Proxy -->|WebSockets/ICC| ICC[Go ICC Service<br>openslides-icc-service]
    Proxy -->|REST Voting| Vote[Go Vote Service<br>openslides-vote-service]

    Backend -->|Commit Action| DatastoreW[Datastore Writer]
    DatastoreW -->|Write SQL| Postgres[(PostgreSQL)]
    DatastoreW -->|Publish Event| Redis((Redis Event Bus))
    
    Redis -->|Notify Change| Autoupdate
    Autoupdate -->|Read SQL| DatastoreR[Datastore Reader]
    DatastoreR --> Postgres
```

---

## 📦 2. Ownership Scope Table

| Component | Repository Scope / Folder | Language / Tech Stack | High-Level Responsibility |
| :--- | :--- | :--- | :--- |
| **UI Layer** | `openslides-client/client` | TypeScript / Angular / RxJS | User interface, state management, slides, voting UI |
| **API / Command** | `openslides-backend` | Python / WSGI / Gunicorn | Action validation, permissions, model validation, and migrations |
| **Datastore Broker**| Inside Backend / lib | Go / PostgreSQL / Redis | Mediates SQL transactions, indexes, and notifies Redis channels |
| **Auth Gateway** | `openslides-auth-service` | Go / REST / JWT | Token authentication, password hashing, active sessions |
| **Real-time Sync** | `openslides-autoupdate-service` | Go / SSE | Holds SSE connections, restricts fields on permissions, streams updates |
| **Collaborative** | `openslides-icc-service` | Go / WebSockets | Instant Communication Channel: active projector slides, chats |
| **Asset Manager** | `openslides-media-service` | Go / REST / MinIO | Media file storage, uploads, downloads |
| **Elections Engine** | `openslides-vote-service` | Go / SQLite / Cryptography | Anonymous ballot voting, ballot storage, vote tallying |

---

## 🔒 3. Public vs. Private Boundaries

To safeguard database integrity and system performance under high concurrency, OpenSlides strictly separates public API access from private service communication:

### Public Boundaries (Client-to-Proxy)
* The client only talks directly to the `openslides-proxy` (port `8000` in dev).
* **HTTP POST `/system/action/handle_request`**: Dispatches command write actions (e.g. `motion.create`, `user.update`).
* **HTTP GET `/system/autoupdate`**: Opens a long-lived Server-Sent Events (SSE) connection to sync read models in real-time.
* **HTTP POST `/system/auth/login`**: Authenticates credentials and returns cookies/JWT headers.

### Private Boundaries (Service-to-Service)
* **Datastore Reader (`/internal/datastore/reader/get_many`)**: Private service endpoint used by Python actions or Go autoupdate to fetch raw entity properties. Clients *never* contact the datastore directly.
* **Redis Channel (`datastore_topic`)**: Private messaging queue. The database writer publishes updated model keys here. Go autoupdate listens to this to know *what* needs to be pushed to client SSE channels.

---

## 📚 4. 25-File Reading Trajectory

Use these directories to guide your study, tailored to your technical progression level.

### 🟢 Junior Trajectory: Understanding Data Flow & CRUD
1. [client/src/app/gateways/repositories/motions/motion-repository.service/motion-repository.service.ts](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-client/client/src/app/gateways/repositories/motions/motion-repository.service/motion-repository.service.ts) — Frontend repository trigger.
2. [openslides_backend/http/views/action_view.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/http/views/action_view.py) — HTTP WSGI action gateway.
3. [openslides_backend/action/action.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/action.py) — Action base engine.
4. [openslides_backend/action/actions/motion/create.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/actions/motion/create.py) — Motion creation properties.
5. [openslides_backend/models/models.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/models/models.py) — Core Python data model schemas.
6. [tests/system/action/motion/test_create.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/tests/system/action/motion/test_create.py) — Simple create model tests.
7. [openslides_backend/action/actions/topic/create.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/actions/topic/create.py) — Simplest create action in the repo.
8. [client/src/app/domain/models/motions/motion.ts](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-client/client/src/app/domain/models/motions/motion.ts) — Client-side model properties.

### 🟡 Mid-Level Trajectory: Core Business Logic & State Machines
9. [openslides_backend/action/actions/motion/update.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/actions/motion/update.py) — Update conditions and metadata edits.
10. [openslides_backend/action/actions/motion/set_state.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/actions/motion/set_state.py) — Custom state machines.
11. [openslides_backend/action/action_handler.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/action_handler.py) — Atomic bundle execution loop.
12. [openslides_backend/permissions/permission_helper.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/permissions/permission_helper.py) — Datastore-backed permission lookups.
13. [openslides_backend/action/relations/relation_manager.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/relations/relation_manager.py) — Automatic cascading relational updates.
14. [openslides-autoupdate-service/cmd/autoupdate/main.go](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-autoupdate-service/cmd/autoupdate/main.go) — Go autoupdate entrypoint.
15. [openslides-autoupdate-service/internal/restrict/restrict.go](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-autoupdate-service/internal/restrict/restrict.go) — Go permission-based field restriction filter.
16. [tests/system/action/motion/test_set_state.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/tests/system/action/motion/test_set_state.py) — Complex workflow checks.
17. [openslides_backend/action/mixins/sequential_numbers_mixin.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/mixins/sequential_numbers_mixin.py) — Concurrency-safe number sequencer.

### 🔴 Senior Trajectory: Architecture, Performance, Security & CQRS
18. [openslides-backend/Dockerfile](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/Dockerfile) — Production multi-stage docker setups.
19. [openslides_backend/services/database/postgresql_backend.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/services/database/postgresql_backend.py) — Low-level SQL connection and query pipelines.
20. [openslides-autoupdate-service/internal/autoupdate/sse.go](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-autoupdate-service/internal/autoupdate/sse.go) — High-concurrency Server-Sent Events connection pipeline.
21. [openslides-vote-service/cmd/vote/main.go](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-vote-service/cmd/vote/main.go) — Vote service entrypoint.
22. [openslides_backend/migrations/migration_manager.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/migrations/migration_manager.py) — Multi-step schema migrations.
23. [openslides_backend/shared/otel.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/shared/otel.py) — OpenTelemetry tracing integration.
24. [openslides-proxy/cmd/proxy/main.go](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-proxy/cmd/proxy/main.go) — Proxy gateway router.
25. [go.work](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/go.work) — Cross-repo Go workspace bindings.

---

## 📖 5. Domain Glossary & Pitfalls

### Repository Terminology
* **Action (Write Cmd)**
  * *Definition*: Encapsulated class representing a database write action. Validates schemas, checks user permissions, runs domain edits, and returns datastore events.
  * *Anchor*: `openslides-backend/openslides_backend/action/action.py:87`
* **Presenter (Read Service)**
  * *Definition*: Specialized read-only API endpoint used to query calculated context-sensitive data not easily modeled in basic entities (e.g. active users count, voting statistics).
  * *Anchor*: `openslides-backend/openslides_backend/presenter/base.py:10`
* **Datastore (Shared Broker)**
  * *Definition*: Shared data repository storage service that processes backend commands and acts as the single source of truth.
  * *Anchor*: `openslides-backend/openslides_backend/services/database/interface.py:11`
* **Autoupdate (SSE Streamer)**
  * *Definition*: Service that manages persistent client SSE streams, restricting data on user access rights, and pushing changes instantly.
  * *Anchor*: `openslides-autoupdate-service/cmd/autoupdate/main.go:12`
* **Fqid (Full Qualified Id)**
  * *Definition*: String pattern matching `collection/id` (e.g. `motion/2`, `meeting/1`) used to uniquely reference models in the Datastore.
  * *Anchor*: `openslides-backend/openslides_backend/shared/patterns.py:40`
* **Fqfield (Full Qualified Field)**
  * *Definition*: String pattern matching `collection/id/field` (e.g. `motion/2/title`) to target specific properties of an entity.
  * *Anchor*: `openslides-backend/openslides_backend/shared/patterns.py:42`

---

### ⚠️ Pitfalls: Terms a JS Developer Will Misread

1. **Python "Module"**
   * *JS assumption*: A module is a single file imported with `import x from "./x"`.
   * *Python reality*: A module is any single Python file, but a folder containing `__init__.py` is a **Package**. If you import `openslides_backend.action`, you are loading a package container, not just a file.
2. **"Meeting" vs. "Organization"**
   * *JS assumption*: A tenant or client workspace.
   * *OpenSlides reality*: **Organization** is the root multi-tenant manager. A **Meeting** is a nested, highly isolated event container. Motions, users, and projector states are bound to a specific `meeting_id`. Permissions do not leak across meetings.
3. **"State"**
   * *JS assumption*: React or Angular components' in-memory reactivity.
   * *OpenSlides reality*: A **Workflow State** (`motion_state`). It defines what workflow step a motion is in (e.g. "submitted", "accepted"), who can support it, and whether its text is locked from further edits.
