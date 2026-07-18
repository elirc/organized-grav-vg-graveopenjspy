# Data Security, Auth & Side-Effect Propagation

This guide details how OpenSlides implements security verification, schedules side effects, and propagates database commits in real-time across the microservice mesh.

---

## 🔐 1. Split-Security: Write Verification vs. Read Restriction

To prevent unauthorized access without bottlenecking performance, OpenSlides separates security checks into two distinct enforcement zones:

```
                              COMMAND (WRITE) SECURITY
                         [Enforced in Python Action Classes]
                                        │
                                        ▼
                  Does user X have permission "motion.can_create"
                    to commit this specific mutation payload?
                                        │
                                        ▼
                              QUERY (READ) SECURITY
                       [Enforced in Go Autoupdate Restrictor]
                                        │
                                        ▼
                 Are there properties within the changed model Y
                  that user X is unauthorized to view in real-time?
```

### Zone A: Write Permissions (Python Backend Pre-Validation)
Before the backend executes any state mutations, the action class runs a synchronous permission assert check.
* **Enforcement Point**: `Action.check_permissions(self, instance)`
* **Reference**: [openslides-backend/openslides_backend/action/actions/motion/create.py:91-97](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/actions/motion/create.py#L91-L97).
* **Action**: If a delegate lacks the required permission scope (e.g. `Permissions.Motion.CAN_CREATE`), the action raises an `ActionException`, aborting the execution before any data touches the database transaction.

### Zone B: Read Restrictions (Go Autoupdate Dynamic Filtering)
Permissions are fluid; groups change and items are set to private. Instead of relying on static database read views, Go **restricts data on-the-fly** as it travels down active Server-Sent Events (SSE) connections.
* **Enforcement Point**: `openslides-autoupdate-service/internal/restrict/restrict.go`
* **Action**: Go intercepts all active model fields, checks the user ID's group bindings in the meeting, and strips forbidden attributes. For instance, private speaker notes or delegate contact numbers are omitted from the streamed JSON package if the active user lacks administrator status.
* **Why this is a senior lesson:** Split-security guarantees that even if a developer introduces a bug in Python that writes sensitive data to a database model, the Go restrictor strips it before it crosses the network boundary to unauthorized browsers.

---

## 🔄 2. Side-Effect & Event Propagation Pipeline

OpenSlides operates under an event-driven loop. When a write transaction completes, changes propagate to all connected clients via the following sequence:

```
 1. Action Commit          2. Event Write         3. Redis Pub/Sub Broadcast
┌────────────────┐        ┌──────────────┐        ┌─────────────────────────┐
│ Python Backend ├───────>│ Go Datastore ├───────>│ Redis Message Broker    │
└────────────────┘        └──────┬───────┘        └───────────┬─────────────┘
                                 │                            │
                                 │ PostgreSQL                 │ 4. Key Sync
                                 ▼                            ▼
                          ┌──────────────┐        ┌─────────────────────────┐
                          │ PostgreSQL   │        │ Go Autoupdate Service   │
                          │ Database     │        └───────────┬─────────────┘
                          └──────────────┘                    │
                                                              │ 5. SSE Flush
                                                              ▼
                                                  ┌─────────────────────────┐
                                                  │ Client Browsers         │
                                                  └─────────────────────────┘
```

1. **The Commit**: The Python backend finishes validation and issues a `WriteRequest` HTTP call to the Go Datastore Writer service.
2. **Postgres Save**: The Go Datastore Writer opens a transaction, writes the events to PostgreSQL, updates the table keys, and closes the database connection.
3. **Redis Broadcast**: Upon successful commit, the Datastore Writer publishes the modified entity keys (e.g. `["motion/5/title", "motion/5/state_id"]`) over the Redis pub/sub stream.
4. **Go Autoupdate Wakeup**: The Go Autoupdate service is listening to the Redis channel. The instant it intercepts a key notification, it wakes up, fetches the new values, filters them through the dynamic restrictor, and streams the delta updates down the SSE channels of all active connected clients.

---

## 📽️ 3. Projection Real-time Update Loop

The projector service (`openslides-projector-service` or internal container) manages what is currently broadcast on screens inside assembly halls:

1. **Projector Subscriptions**: The projector client (usually a dedicated browser viewport or projection device) maintains a persistent SSE autoupdate stream subscribing to the active `projection` key registries.
2. **Commit Propagation**: When an administrator triggers an action to display a slide (e.g. projecting motion `motion/3`), Python updates the active `projection/1/content` key in the datastore.
3. **SSE Refresh**: The change cascades through Redis to the Go autoupdate service. The autoupdate service streams the new projection FQID targets down the projector's SSE channel. The projector re-renders immediately, pulling and displaying the updated slide assets without needing browser page refreshes.

---

## 🏋️ Drill: Analyzing Access Restriction Layouts

Open [openslides-autoupdate-service/internal/restrict/restrict.go](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-autoupdate-service/internal/restrict/restrict.go) (or related internal restrict methods):

1. How does the restrict package identify which user groups are authorized to view specific fields?
2. If a user is not logged in (anonymous guest connection), what group permissions apply to their autoupdate stream?
3. **Self-Grade Drill**: Write down a security audit scenario detailing what could go wrong if the Go autoupdate service skipped the dynamic restriction step and streamed database changes directly to all users without filtering.
