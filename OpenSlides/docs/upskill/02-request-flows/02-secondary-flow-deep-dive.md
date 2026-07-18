# Secondary Flow Deep Dive: Real-time SSE Sync Flow

This deep dive traces the **real-time Server-Sent Events (SSE) subscription synchronization flow** managed by the Go-based `openslides-autoupdate-service`. 

---

## 🆚 Contrast: Command (Write) vs. SSE Stream (Read)

To understand OpenSlides' architecture, you must grasp the fundamental divergence between these two request lifecycles:

| Dimension | Command Flow (`motion.create`) | SSE Sync Flow (`/system/autoupdate`) |
| :--- | :--- | :--- |
| **Primary Goal** | DB write mutation | Real-time state read sync |
| **Language Stack**| Python (Sync WSGI backend) | Go (High-concurrency compiled microservice) |
| **Connection Time**| Short-lived (HTTP REST transaction) | Long-lived (Persistent SSE channel) |
| **Protocol** | Standard HTTP POST (req/resp) | Server-Sent Events (HTTP Streaming / SSE) |
| **Threading Model**| Threads allocated via Gunicorn workers | Goroutine per active client connection |
| **Auth Check** | Inline permissions (`motion.can_create`) | Contextual filters run on every DB delta (`restrict.go`) |
| **DB Access** | POST request writes transaction via HTTP | GET query fetches batch data & listens on Redis |

---

## The Flow: Real-time Autoupdate Stream

We now trace the lifecycle of a client SSE streaming session.

---

### Step 1: Frontend Stream Request
- **Triggered by:** The client Angular application boots or registers active page modules. The service worker aggregates query parameters to set up subscriptions.
- **Owner:** `openslides-client/client/src/app/worker/sw-autoupdate.ts:74-147`
- **Annotated code:**
  ```typescript
  // # FROM REPO: client/src/app/worker/sw-autoupdate.ts
  function openConnection(
      ctx: MessagePort,
      { streamId, queryParams = ``, request, requestHash, description }: AutoupdateOpenStreamParams
  ): void {
      // Step A: Assert if this is a "required" or "other" subscription category
      const category = getRequestCategory(description, request);
      const subscription = new AutoupdateSubscription(streamId, queryParams, requestHash, request, description, [ctx]);
      
      if (category) {
          subscriptionQueues[category].push(subscription);
          
          // Step B: Debounce stream openings by 5ms to bundle multiple keys together
          clearTimeout(openTimeouts[category]);
          openTimeouts[category] = setTimeout(() => {
              const queue = subscriptionQueues[category];
              subscriptionQueues[category] = [];
              autoupdatePool.openNewStream(queue, queryParams);
          }, 5);
      } else {
          autoupdatePool.openNewStream([subscription], queryParams);
      }
  }
  ```
- **Data in → out:**
  * **In**: Subscription metadata (which keys the UI needs to display).
  * **Out**: POST request sent to `/system/autoupdate` containing a JSON body of target FQIDs.
- **Why here, not elsewhere:** Bundling multiple sub-components' subscription keys in the service worker avoids opening dozens of distinct socket connections, keeping the client lightweight and mobile-friendly.
- **Fails if:** The browser Service Worker fails to register or blocking network configurations prevent local port communications.
- **Goes deeper in:** [docs/upskill/04-fullstack-contract.md](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/upskill/04-fullstack-contract.md)
- **💬 Interview angle:** *"We utilize a service worker (`sw-autoupdate.ts`) to manage stream connections. The worker multiplexes requests from multiple browser tabs and debounces subscriptions by 5ms, sending them in a single bulk package to save network resources."*
- **Bridge:** JS Node client initiating `new EventSource("/stream")` equivalent.

---

### Step 2: HTTP Request Acceptance in Go
- **Triggered by:** The Reverse Proxy forwards the SSE connection handshake to `openslides-autoupdate-service` on port `9012`.
- **Owner:** `openslides-autoupdate-service/internal/http/http.go:93-160` (the handler `autoupdateHandler()`)
- **Annotated code:**
  ```go
  // # FROM REPO: openslides-autoupdate-service/internal/http/http.go
  func autoupdateHandler(auth Authenticater, connecter Connecter, heartbeat time.Duration) http.Handler {
  	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
          // Set streaming and cache headers
  		w.Header().Set("Content-Type", "application/octet-stream")
  		w.Header().Set("Cache-Control", "no-store, max-age=0")
  		ctx := r.Context()
  		defer r.Body.Close()
          
          // Verify user id from session token decrypted by auth service middleware
  		uid := auth.FromContext(r.Context())
  
          // Parse query string keys
  		queryBuilder, err := keysbuilder.FromKeys(strings.Split(r.URL.Query().Get("k"), ",")...)
  		if err != nil {
  			handleErrorWithStatus(w, fmt.Errorf("building keysbuilder from query: %w", err))
  			return
  		}
          
          // Parse POST request body holding target JSON key selectors
  		body, hashes, isLongPolling, err := parseBody(r)
  		if err != nil {
  			return
  		}
  		bodyBuilder, err := keysbuilder.ManyFromJSON(bytes.NewReader(body))
  		if err != nil {
  			handleErrorWithStatus(w, fmt.Errorf("building keysbuilder from body: %w", err))
  			return
  		}
  		builder := keysbuilder.FromBuilders(queryBuilder, bodyBuilder)
  
          // Standard streaming execution loop
  		if err := sendMessages(ctx, w, uid, builder, connecter, r.URL.Query().Has("compress"), heartbeat); err != nil {
  			handleErrorWithoutStatus(w, err)
  			return
  		}
  	})
  }
  ```
- **Data in → out:**
  * **In**: An active HTTP request channel + JSON payloads defining requested datastore keys.
  * **Out**: SSE chunked octet-stream header.
- **Why here, not elsewhere:** The `http` package handles server routing, parameters parsing, and stream lifecycle connections.
- **Fails if:** Auth context is missing or JSON payload fails syntax validation.
- **Goes deeper in:** [docs/upskill/01-cartography/02-runtime-and-tooling.md](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/upskill/01-cartography/02-runtime-and-tooling.md)
- **💬 Interview angle:** *"We explicitly set `Content-Type` to `application/octet-stream` rather than standard `text/event-stream` for certain setups, allowing optimized compression and custom packet layouts on the stream."*
- **Bridge:** Express router handler setting `res.writeHead(200, { 'Content-Type': 'text/event-stream' })`.

---

### Step 3: SSE Execution Loop and Redis Subscription
- **Triggered by:** The HTTP handler establishes the stream and runs `sendMessages()`.
- **Owner:** `openslides-autoupdate-service/internal/http/http.go:380-408`
- **Annotated code:**
  ```go
  // # FROM REPO: openslides-autoupdate-service/internal/http/http.go
  func sendMessages(
  	ctx context.Context,
  	w io.Writer,
  	uid int,
  	kb autoupdate.KeysBuilder,
  	connecter Connecter,
  	compress bool,
  	heartbeat time.Duration,
  ) error {
      // Connect fetches the initial state from datastore and registers with Redis listeners
  	conn, err := connecter.Connect(ctx, uid, kb)
  	if err != nil {
  		return fmt.Errorf("getting connection: %w", err)
  	}
  
      // Blocks on the iter channel waiting for new data packages to stream
  	for data, err := range insertKeepAlive(conn.Messages(ctx), heartbeat) {
  		if err != nil {
  			return fmt.Errorf("getting next message: %w", err)
  		}
  
          // Write restricted JSON objects down the client socket
  		if err := writeData(w, data, compress); err != nil {
  			return fmt.Errorf("write data: %w", err)
  		}
          // Force immediate flush of HTTP buffer to write bytes down the wire
  		w.(http.Flusher).Flush()
  	}
  	return ctx.Err()
  }
  ```
- **Data in → out:**
  * **In**: An iterator channel yielding filtered data maps (`map[dskey.Key][]byte`).
  * **Out**: Live JSON streamed packets down the socket.
- **Why here, not elsewhere:** Managing blocking event loops, heartbeats, and browser disconnection cleanups is best done in Go's concurrent select block.
- **Fails if:** The browser closes the tab, raising a `syscall.EPIPE` (broken pipe) which cleanups resources immediately.
- **Goes deeper in:** [docs/upskill/07-quality/02-performance-and-security.md](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/upskill/07-quality/02-performance-and-security.md)
- **💬 Interview angle:** *"We use Go's `http.Flusher` inside a channel range loop. By flushing immediately after each database change payload, we ensure clients receive structural UI updates in sub-millisecond ranges without server latency buffering."*
- **Bridge:** Node's stream writable pipe executing `res.write(data)` and `res.flush()`.

---

### Step 4: Live Access Control Filter (Restriction)
- **Triggered by:** The datastore connection fetches updated properties and prepares to push them to the client.
- **Owner:** `openslides-autoupdate-service/internal/restrict/restrict.go` (and related internal methods)
- **Annotated code:**
  ```go
  // # CONCEPTUAL OUTLINE of Go Restrictor Logic (internal/restrict)
  func (r *Restrictor) Restrict(ctx context.Context, userID int, data map[dskey.Key][]byte) (map[dskey.Key][]byte, error) {
      restrictedData := make(map[dskey.Key][]byte)
      
      // Step A: Load the user's active groups in the meeting
      groups := r.getUserGroups(ctx, userID)
      
      for key, val := range data {
          // Step B: Resolve the required permissions for this target field
          requiredPerm := r.getFieldRequiredPermission(key)
          
          // Step C: Strip field value if user lacks the access clearance
          if !hasPermission(groups, requiredPerm) {
              continue 
          }
          
          restrictedData[key] = val
      }
      return restrictedData, nil
  }
  ```
- **Data in → out:**
  * **In**: A raw, unfiltered map of database model keys and values.
  * **Out**: A filtered database map containing *only* fields the active user is authorized to read.
- **Why here, not elsewhere:** Running access control at the autoupdate gateway guarantees that even if a developer introduces a security bug in python that writes sensitive data to Postgres, the streaming server strips it before it hits client devices.
- **Fails if:** The restrictor cannot find the user's role mapping, defaulting to total sanitization.
- **Goes deeper in:** [docs/upskill/05-architecture/02-data-auth-and-side-effects.md](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/upskill/05-architecture/02-data-auth-and-side-effects.md)
- **💬 Interview angle:** *"Access control in OpenSlides is field-level. In most systems, read permissions are block-based (e.g. 'can see motion'). In OpenSlides, Go autoupdate filters individual fields on the fly. If you can see a motion, but cannot manage metadata, fields like `sort_weight` are stripped from the JSON package dynamically."*
- **Bridge:** GraphQL resolver shielding individual nested fields on request contexts.

---

## 🗣️ Interview Prep: Explaining the Multi-stack Separation

**Question:** *"Why did the creators of OpenSlides build the backend in Python but the autoupdate system in Go?"*

**Answer:** 
> *"OpenSlides segregates writes and reads (CQRS). Write actions require complex state validations, dynamic schema parsing, and complex cascades which are perfectly suited for Python's rich framework speed and readability. However, in an assembly with 1,000 active voting delegates, you have 1,000 persistent SSE streams. If all 1,000 connections sat on a single-threaded Python WSGI server, it would quickly run out of threads and crash. Go is highly optimized for lightweight concurrency. A single Go server can manage tens of thousands of idle SSE streams using minimal memory. Offloading SSE connections and access-control restriction to a Go microservice ensures maximum scalability."*

---

## 🏋️ Drill: Analyzing Connection Count Metrics

Review `HandleShowConnectionCount` in `http.go:285-340`:
1. Explain how `connectionCount[0]` (normal streams) and `connectionCount[1]` (longpolling fallbacks) track users.
2. What role does `autoupdate.FilterConnectionCount` play? Why must we filter the connection metrics displayed to the user?
3. **Self-Grade Drill**: Write down a system security narrative explaining the risk of allowing *any* authenticated user to see raw connection counts across all tenants in a multi-tenant hosting setup. Suggest a fix based on meeting scope verification.
