# Architectural Critique & System Trade-offs

This module presents an objective, senior-level architectural analysis of OpenSlides. It explores the hidden costs of split-stack setups, datastore abstraction boundaries, scaling limits under concurrent voting, dynamic permissions overhead, and multi-tenant hosting risks, offering concrete engineering solutions for each trade-off.

---

## ⚖️ Critique 1: The Split Python-Go Multi-stack Setup

### The Critique
OpenSlides isolates writes (Python) and reads (Go) to optimize scalability. However, this segregation introduces **immense cognitive load and high development friction**:
* **Onboarding Friction**: A new developer must understand Python virtualenvs, Poetry/requirements, Go compilation, workspaces (`go.work`), and Angular clients, in addition to configuring PostgreSQL, Redis, and local reverse proxies.
* **Feature Development Overhead**: Implementing a simple new database attribute (e.g., adding `meeting.allow_delegate_chat`) requires updating **five distinct layers**:
  1. Python model mapping (`models.py`).
  2. Python fastjsonschema actions schemas.
  3. Go autoupdate keys builders.
  4. Go restrictor access rules.
  5. Angular TS interfaces and UI view gates.
* **Network Latency**: Executing an action requires multiple serial HTTP REST round trips:
  `Client ──> Proxy ──> Python Backend ──> Go Datastore Writer ──> PostgreSQL`. This increases baseline transaction response times relative to unified-stack frameworks.

### Senior Engineering Recommendation
* **Pragmatic Recommendation**: Transition from decoupled JSON schemas to a **shared schema contract generator**. Define all model properties, types, and permission metadata in a single central YAML or Protocol Buffer schema file. Write a compilation script that automatically builds Python models, Go structural structs, and TypeScript models at build time. This ensures absolute sync and slashes boilerplate code writing.

---

## 📥 Critique 2: The Datastore Proxy Barrier (No direct SQL ORM)

### The Critique
The Python backend cannot query PostgreSQL directly. It must fetch all state data via JSON REST requests to the Datastore Reader (`/internal/datastore/reader/get_many`).
* **The N+1 Join Problem**: Because Python lacks direct SQL JOIN operations, loading nested relations requires fetching parent keys, parsing FQIDs, and executing secondary HTTP batch queries.
* **Serialization Overhead**: Converting Postgres query results to JSON in Go, dispatching over HTTP to Python, and deserializing into Python dicts introduces significant CPU serialization bottlenecks under high database load.

### Senior Engineering Recommendation
* **Pragmatic Recommendation**: Replace HTTP JSON communication boundaries between internal backend containers with **gRPC over Unix Sockets** or shared memory connections. Using ProtoBuf serialization instead of JSON reduces CPU parsing costs, while pipelined gRPC streams mitigate TCP handshake overhead.

---

## 🗳️ Critique 3: Scaling Limits Under Concurrent Voting

### The Critique
In large assemblies with thousands of active voting delegates, casting ballots simultaneously creates a **massive write bottleneck**:
* **Lock Contention**: If all delegates cast votes simultaneously, the Go Vote Service faces intense lock contention trying to write database ballot records while simultaneously updating the "user has voted" table to prevent duplicate votes.
* **SQLite Constraints**: In standard configurations, the vote service writes to a localized SQLite container for speed, which locks the entire database file during writes, creating response queues.

### Senior Engineering Recommendation
* **Pragmatic Recommendation**: Implement a **two-phase write buffer**:
  1. **Phase 1 (In-Memory)**: When a vote is cast, store the delegate's "voted" token inside an atomic Redis Set (`SADD`) and write the ballot selection anonymously to a high-speed Redis List. This handles 10,000+ operations/sec at sub-millisecond rates.
  2. **Phase 2 (Asynchronous Flush)**: Flush the cached Redis list objects to PostgreSQL/SQLite asynchronously in batches of 500 using background worker threads, completely shielding database file locks from the client connection queue.

---

## 🔒 Critique 4: Dynamic Field-Level Permission Overhead

### The Critique
Go Autoupdate runs access-control checks on *every* changed field before streaming it down active SSE channels.
* **CPU Amplification**: If a meeting changes its state, modifying 50 distinct entity keys, Go must run restriction algorithms on all 50 keys for every connected client. With 2,000 active delegates, this triggers **100,000 individual permission evaluations** within milliseconds, causing massive CPU spikes.

### Senior Engineering Recommendation
* **Pragmatic Recommendation**: Group fields into **"Security Tiers"** (e.g. *Public*, *Delegate-Only*, *Admin-Only*) instead of evaluating fields independently. Go can cache a user's Tier Level on connection boot, letting the autoupdate filter map keys instantly using pre-calculated masks instead of executing nested database lookups.

---

## 🌐 Critique 5: Multi-Tenant Host Cache Leaking Risks

### The Critique
When hosting OpenSlides in multi-tenant SaaS environments (e.g., separate organizations running independent meetings on a single container cluster), a shared Redis or Memcached cache is a severe security vulnerability:
* **Key Collision**: If two tenants use overlapping ID schemas, namespace collisions can leak cached database models from one tenant to another's autoupdate SSE stream.

### Senior Engineering Recommendation
* **Pragmatic Recommendation**: Enforce **strict namespace prefixing** in the Redis connection client. Wrap all cache writes and reads in a driver that appends `tenant_id:` dynamically to every key (e.g., `tenant_1:motion/2/title`). Combine this with separate TLS-encrypted Redis databases (`SELECT db`) to guarantee cryptographic separation of tenant states in memory.
