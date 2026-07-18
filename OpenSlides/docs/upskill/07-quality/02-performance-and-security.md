# Performance, Scale & Security Hardening

This guide details how OpenSlides achieves enterprise-grade security and maintains low-latency streaming performance under high concurrent loads.

---

## 🚀 1. Architectural Scaling Patterns

To support thousands of simultaneous delegates during key voting events, OpenSlides avoids standard SQL write patterns in favor of two high-concurrency paradigms:

### Decoupled Redis Pub/Sub
Rather than forcing read clients to actively poll PostgreSQL for state changes (which would quickly overwhelm Postgres' connection pool), OpenSlides offloads change notifications to an in-memory Redis message bus.
* **Go Autoupdate** subscribes to Redis. The moment a transaction commits, the modified keys are broadcast via Redis. Go intercepts this, reads the updated model *once* from the Datastore Reader cache, and streams the change to thousands of waiting SSE connections in a single concurrent step.

### Goroutine Multiplexing
Because Go autoupdate uses goroutines (~2KB overhead each) instead of thread pools, a single Go container can manage 10,000+ open browser connections using less than 100MB of RAM.

---

## 💾 2. In-Memory Datastore Caching

To eliminate N+1 SQL query overhead on the relational database, OpenSlides relies on the **Go Datastore Reader**'s caching layer:

```
 Python GET request ──> Go Datastore Reader ──> [ Checks Local Cache ] ──( Hit )──> Return Data
                                                       │
                                                     ( Miss )
                                                       ▼
                                              Query PostgreSQL DB
```

* **Local Memory Cache**: The Datastore Reader holds committed database models in high-performance local RAM caches.
* **Cache Hits**: When Python issues a `get_many` HTTP request, Go resolves the values from cache, bypassing PostgreSQL entirely.
* **Cache Invalidation**: When a write command completes, the Datastore Writer writes to Postgres, invalidates the old memory cache keys inside the Datastore Reader, and broadcasts key names over Redis to keep all services in absolute synchronization.

---

## 🔑 3. Authentication & Ingress Security

Session integrity and rate validation are enforced at the public entry boundary.

### Token Authentication
1. When a user logs in, they receive an encrypted session token issued by **`openslides-auth-service`**.
2. **Reverse Proxy Verification**: Every incoming client request to port `8000` is captured by `openslides-proxy`. The proxy dispatches the cookie/header to the Auth service for verification.
3. **Context Injection**: The Auth service decrypts the token, extracts the `user_id`, and returns the authenticated context. The Proxy Gateway then injects the `user_id` as an authenticated header and routes the request internally to Python or Go Autoupdate:
   * **Reference**: [openslides-autoupdate-service/internal/http/http.go:477-487](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-autoupdate-service/internal/http/http.go#L477-L487) (the `authMiddleware`).

### Ingress Rate Limiting
To prevent automated denial-of-service (DoS) attacks on expensive write endpoints (like creating motions or casting ballots), the reverse proxy and auth services implement token-bucket rate limiters, blocking client IPs that exceed defined transaction-per-second thresholds.

---

## 🧹 4. Data Sanitization (XSS Mitigation)

Because delegates submit custom proposal texts containing rich formatting, the system must sanitize input to prevent **Cross-Site Scripting (XSS)** injections.

### HTML Field Segregation
The Python backend classifies text attributes using distinct programmatic fields inside `models.py`:
* **`fields.CharField`** / **`fields.TextField`**: Plain text fields. HTML tags are rejected or escaped entirely.
* **`fields.HTMLStrictField`**: Enforces strict sanitization using the Python `bleach` library, stripping out `<script>`, `<iframe>`, `onload`, and custom inline JavaScript events while preserving basic formatting (`<b>`, `<i>`, `<p>`).
  * **Reference**: [openslides-backend/openslides_backend/models/models.py:1600](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/models/models.py#L1600) (the `text` field in `Motion` model).
* **`fields.HTMLPermissiveField`**: Used for admin-level configurations, allowing embedding of video displays or layout components under administrator supervision.

---

## 🏋️ Drill: Analyzing HTML Sanitization Rules

Open [openslides-backend/openslides_backend/models/fields.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/models/fields.py) (or search for `HTMLStrictField` inside the models folder):

1. Find the class definition of `HTMLStrictField`. What validator wraps its input?
2. How does the sanitize method remove malicious JavaScript event hooks (e.g. `onerror`, `onload`) from HTML elements?
3. **Self-Grade Drill**: Write down a security audit scenario showing the impact of a user embedding an `<iframe src="malicious_site.com">` inside a motion proposal text field. Detail how `HTMLStrictField` resolves this risk before writing the record to PostgreSQL.
