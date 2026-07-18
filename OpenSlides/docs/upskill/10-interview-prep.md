# Enterprise Interview Prep: Microservice Architecture

This guide acts as your specialized system design interview coach, preparing you to speak confidently about CQRS, split-stack scaling, real-time sync, and access control boundaries.

---

## 💬 Question 1: Designing Real-Time Event Sync at Scale

### The Question
> *"How would you design a real-time collaborative web application (like a shared assembly system) that can scale to stream instant state changes to 10,000+ active browser connections simultaneously without crashing your primary relational database?"*

### 🏆 Model Answer
```
"To scale to 10,000+ active connections, I would implement Command Query Responsibility Segregation (CQRS) and offload read-streaming completely from the primary database:

1. Command Pathway (Writes): Standard REST HTTP endpoints validate and commit transactions.
2. The Event Bus: Once a transaction commits, it publishes ONLY the modified entity key identifiers (e.g. `motion/3/title`) to an in-memory Redis Pub/Sub channel.
3. Decoupled Read Pathway (Go Streams): A specialized Go-based streaming service (Autoupdate) listens to the Redis channel. Because Go manages persistent streams using lightweight goroutines (~2KB RAM each) rather than heavy OS threads, a single container handles 10,000+ active Server-Sent Events (SSE) connections.
4. In-Memory Cache: When Redis signals a change, Go reads the new value once from an in-memory datastore cache (waking up a single reader) and flushes the restricted JSON deltas directly down the active SSE sockets, shielding the PostgreSQL database from concurrent connection spikes."
```

* **⚠️ Interview Trap**: Recommending opening 10,000 standard WebSockets or long-polling streams directly to a single-threaded Python WSGI container, or letting client streams query Postgres SQL database tables on timers. This leads to immediate connection thread exhaustion and database connection pool starvation.
* **💡 Pro-Tip**: *"Emphasize the memory footprint difference. Mention that while standard OS threads used by Python or Java start at ~8MB of memory, Go Goroutines start at ~2KB, enabling a lightweight $20 VPS to manage thousands of concurrent idle channels."*

---

## 💬 Question 2: Why Use a Datastore Writer Proxy?

### The Question
> *"In your backend architecture, you utilize an HTTP Datastore Writer service in front of your PostgreSQL instance instead of using a standard Python ORM like Django ORM or SQLAlchemy. What are the system design trade-offs of this decision?"*

### 🏆 Model Answer
```
"Decoupling database writes behind an HTTP Datastore Writer proxy provides immense operational resilience:

* Stateless Python Backend: The Python application holds no active PostgreSQL database connections or transaction states. This allows it to boot in milliseconds and scale out horizontally with zero database connection pooling overhead.
* Centralized Write Queue: The Go-based Datastore Writer acts as the absolute gatekeeper of database state. It isolates transactional write lock sequences, database connection pooling, and Postgres writes, keeping write operations linear and highly robust.
* Instant Cache Invalidation: Because all writes flow through the Datastore Writer, it automatically knows exactly which entity keys have changed. It invalidates the Datastore Reader cache and broadcasts changed key lists over Redis immediately, keeping the entire microservice mesh synchronized."
```

* **⚠️ Interview Trap**: Claiming that ORMs are bad or outdated. ORMs are excellent for unified monolithic applications. In highly decoupled, microservice-based CQRS architectures, direct ORM writes circumvent cache invalidation events, leading to stale reads and split-brain states across services.
* **💡 Pro-Tip**: *"Highlight that this is a classic trade-off: we trade the simplicity and feature richness of a direct Python ORM (like Django/SQLAlchemy joins and indexing) for absolute architectural statelessness, predictable transaction locking, and real-time cache sync."*

---

## 💬 Question 3: Dynamic Field-Level Access Control

### The Question
> *"How do you handle real-time read security? If a delegate's permission status is revoked mid-assembly, how do you prevent them from seeing sensitive fields that are actively streamed over open socket connections?"*

### 🏆 Model Answer
```
"We enforce split-security: permissions are validated during write actions in Python, but access restriction is calculated dynamically in the Go autoupdate streaming gateway.

Before any datastore update is written to a client's Server-Sent Events (SSE) socket, it is run through the Go Restrictor package. The restrictor inspects the user ID's active group permissions within the targeted meeting scope. If the user's permission was just revoked, Go filters out the unauthorized keys (e.g. `motion/3/private_notes`) dynamically on-the-fly. The client receives a sanitized JSON delta, protecting sensitive data instantly without requiring browser reconnects."
```

* **⚠️ Interview Trap**: Suggesting pre-filtering records in the write application or relying solely on initial SQL query clauses. If a user's permissions change, active long-lived streams created before the change would continue to deliver sensitive updates, leaking secure metadata.
* **💡 Pro-Tip**: *"Describe this as 'Field-Level Dynamic Restricting' instead of simple row-level filtering. It showcases that you understand advanced, fine-grained access control lists (ACL) in high-security web systems."*

---

## 💬 Question 4: Designing an Anonymous Voting Engine

### The Question
> *"How would you design a high-concurrency electronic voting system that guarantees ballot secrecy (anonymity) while strictly preventing duplicate voting?"*

### 🏆 Model Answer
```
"To combine ballot secrecy with double-voting prevention, I would implement the Split-Record Token Bucket pattern:

1. The Handshake: When a user casts a ballot, the Go Vote Service intercepts the request and verifies credentials.
2. Register the Activity: We write the user's ID to an atomic Redis Set (`SADD user_has_voted:poll_123 user_id`). If the command returns `0` (key already exists), we abort immediately, preventing double voting.
3. Commit the Ballot Anonymously: In the same atomic transaction, we push the ballot selection (e.g., `Yes`, `No`, `Abstain`) into a separate Redis List (`RPUSH ballot_box:poll_123 "Yes"`).
4. Asymmetric Decoupling: Because the set registration (who voted) and the list queue (what they voted) are completely decoupled, it is cryptographically impossible to map individual user identities back to their specific ballot selections in the database."
```

* **⚠️ Interview Trap**: Suggesting writing a user ID and their vote selection in a single table, then using software code to hide the user ID. Any administrator or database compromise immediately exposes individual voter selections, violating absolute ballot secrecy requirements.
* **💡 Pro-Tip**: *"Describe this pattern as 'Asymmetric Transactional Decoupling'. Mention that keeping the voted logs and the ballot counts in completely isolated Redis memories ensures zero data leakage, even if raw database logs are publicly audited."*
