# Cross-Language Bridge: Go and Python in OpenSlides

This guide analyzes how OpenSlides couples Python and Go within a single system, detailing the messaging pathways, serialization pipelines, and concurrent architectural paradigms.

---

## 🔗 1. The Inter-Service Communication Pipeline

OpenSlides is a **heterogeneous multi-stack application**. Services communicate over three distinct boundaries to ensure separation of concerns:

```
┌──────────────────┐       HTTP JSON       ┌──────────────────┐
│  Python Backend  ├──────────────────────>│ Go Datastore W.  │
│  (openslides-b)  │                       │  (datastore-w)   │
└──────────────────┘                       └────────┬─────────┘
                                                    │
                                                    │ PostgreSQL Commit &
                                                    │ Redis Pub/Sub Broadcast
                                                    ▼
┌──────────────────┐        SSE JSON       ┌──────────────────┐
│  Client Browser  │<──────────────────────┤  Go Autoupdate   │
│ (Angular Client) │                       │  (autoupdate-s)  │
└──────────────────┘                       └──────────────────┘
```

### Boundary A: HTTP JSON API Contract
When the Python backend finishes calculating an action (e.g. `motion.create`), it does not write directly to PostgreSQL. Instead, it serializes its calculated state mutations as a JSON array of events and dispatches an HTTP POST request to the Go-based **Datastore Writer** service.
* **Why this is a senior lesson:** Pushing the database commit pathway to Go keeps Python completely stateless and eliminates the need for Python to manage low-level PostgreSQL locking and transaction pooling.

### Boundary B: Redis Event Bus
Upon committing the PostgreSQL transaction, the Go Datastore Writer broadcasts a message containing the modified entity keys (e.g. `["motion/2/title", "motion/2/state_id"]`) over a Redis event bus.
* The Go-based **Autoupdate Service** is subscribed to this Redis channel. The instant a key changes, it wakes up to process stream synchronization.

### Boundary C: Event-Driven SSE Delivery
The Go Autoupdate service fetches the new values, restricts them according to user permissions, serializes them to JSON, and flushes them down the open HTTP Server-Sent Events (SSE) connections.

---

## 🎴 2. Rosetta Quick Cards: Go vs. Python

Use these quick cards to bridge your concurrent and object-oriented mental models between Go and Python.

### Quick Card 1: Goroutine vs. Gunicorn Threading

```
  ┌───────────────────────────────────┐       ┌───────────────────────────────────┐
  │         GO GOROUTINE              │       │       GUNICORN PYTHON THREAD      │
  ├───────────────────────────────────┤       ├───────────────────────────────────┤
  │ * Lightweight user-space "green"  │       │ * Heavyweight kernel-level thread │
  │   thread (starts at ~2KB memory). │       │   (starts at ~8MB memory stack).  │
  │ * Multiplexed onto OS threads by  │       │ * Scheduled directly by the OS.   │
  │   the Go runtime scheduler.       │       │ * Bound by Python's Global        │
  │ * Extremely low context-switch    │       │   Interpreter Lock (GIL).         │
  │   overhead.                       │       │ * Context-switch is expensive.    │
  └───────────────────────────────────┘       └───────────────────────────────────┘
```

* **System Impact**: Go can easily spawn 50,000 idle goroutines for 50,000 browser SSE streams. Python would crash the server long before reaching 1,000 OS-level threads.

---

### Quick Card 2: Go Channel vs. Python Generator/Queue

```
  ┌───────────────────────────────────┐       ┌───────────────────────────────────┐
  │            GO CHANNEL             │       │      PYTHON GENERATOR/QUEUE       │
  ├───────────────────────────────────┤       ├───────────────────────────────────┤
  │ * Typed, thread-safe pipe.        │       │ * Generator (`yield`):            │
  │ * Blocks sender on write, and     │       │   Synchronous, single-threaded,   │
  │   blocks receiver on empty read.  │       │   lazy list evaluation.           │
  │ * First-class orchestrator of CSP │       │ * Thread Queue (`queue.Queue`):   │
  │   (Communicating Sequential P.)   │       │   Thread-safe data-sharing box.   │
  └───────────────────────────────────┘       └───────────────────────────────────┘
```

* **Code equivalence**: Look at how Go Autoupdate loops over streaming data in `http.go`:
  ```go
  // In Go (blocking message generator):
  for data, err := range conn.Messages(ctx) { ... }
  ```
  This behaves identically to a Python blocking generator loop, but executes across separate goroutine threads in a completely thread-safe manner.

---

### Quick Card 3: Go Struct vs. Python Class

```
  ┌───────────────────────────────────┐       ┌───────────────────────────────────┐
  │             GO STRUCT             │       │           PYTHON CLASS            │
  ├───────────────────────────────────┤       ├───────────────────────────────────┤
  │ * Plain value type (flat memory   │       │ * Rich dynamic heap object.       │
  │   representation of properties).  │       │ * Supports multiple inheritance   │
  │ * No class inheritance.           │       │   and class state mutations.      │
  │ * Implements interfaces implicitly│       │ * Dynamic attribute insertion     │
  │   using receiver functions.       │       │   at runtime (`setattr`).         │
  └───────────────────────────────────┘       └───────────────────────────────────┘
```

* **Contrast Example**:
  * In Python: `BaseAction` is inherited by `MotionCreate` to gain methods and fields dynamically.
  * In Go: Structs are composted via **struct embedding**. To gain base capabilities, you embed the base struct inside your custom struct:
    ```go
    type ConnectionCount struct {
        metric *metric.Metric
        // ... properties ...
    }
    ```

---

## 🗜️ 3. Serialization and Data Integrity Constraints

Because Python and Go communicate over JSON HTTP/Redis boundaries, they must maintain a rigid, shared schema representation:

1. **Strict Key Formatting**: Python must construct FQIDs (e.g. `motion/2`) and FQFields (e.g. `motion/2/title`) exactly as Go's `dskey.Key` structural parser expects. If Python sends a malformed string key (e.g. `motion_2`), Go's JSON parser raises an immediate serialization error and aborts the transaction.
2. **Nullable Field Coercion**: In JavaScript/TypeScript, empty states are represented by `undefined` or `null`. Python maps these to `None`. Go, being statically typed, maps them to `nil` or empty values. To prevent Go from omitting empty fields in SQL writes, Python must explicitly serialize empty fields to JSON `null` (rather than omitting the keys entirely).

---

## 🏋️ Drill: Tracing JSON Serialization Mappings

Open [openslides-autoupdate-service/internal/http/http.go:258-282](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-autoupdate-service/internal/http/http.go#L258-L282) (the `writeData` function):

1. Analyze how Go converts `map[dskey.Key][]byte` into `map[string]json.RawMessage`. Why does it convert keys to `string`?
2. Explain the compression pipeline: if the client passes `?compress` in the URL query, what encoder wraps the stream?
3. **Self-Grade Drill**: Create a markdown table mapping 5 common OpenSlides domain properties (e.g. `title`, `sequential_number`, `submitter_ids`) to their TypeScript, Python, and Go data type equivalents. Detail what serialization anomalies could occur if a floating-point number is passed to an integer field.
