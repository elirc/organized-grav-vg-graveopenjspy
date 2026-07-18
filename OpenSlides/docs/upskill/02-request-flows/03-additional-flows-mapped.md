# Additional Request Flows Mapped

This module maps out three additional critical operations inside OpenSlides, summarizing their step-by-step logic and file references:
1. **Presenter Flow** (Synchronous Read-Only Calculation)
2. **Anonymous Ballot Vote Casting Flow** (Secure High-Concurrency Go service)
3. **Database Schema Migration Flow** (System Boot Migration Manager)

---

## 🔍 1. Presenter Flow (Sync Read-Only Calculation)

### System Context
While writes go to `/system/action` and streaming reads go to `/system/autoupdate`, the client occasionally needs custom, calculated read-only datasets that aren't stored as simple flat tables (e.g., resolving active user scopes or assembling voting statistics). This is handled by **Presenters**.

```
Client POST ──> PresenterView ──> PresenterHandler ──> Specific Presenter ──> Datastore Reader
```

### Step-by-Step Logic
1. **Trigger**: Client dispatches a POST request to `/system/presenter/handle_request` with a payload specifying the presenter name and arguments: `[{"presenter": "get_user_scope", "data": {"user_id": 4}}]`.
2. **Route Match**: `PresenterView.presenter_route()` intercepts the payload and asserts database migration index readiness.
   * *File*: `openslides-backend/openslides_backend/http/views/presenter_view.py:17`
3. **Orchestration**: The request is handed to `PresenterHandler.handle_request()`. It verifies cookies/auth tokens and extracts the active user's permissions.
   * *File*: `openslides-backend/openslides_backend/presenter/presenter.py:34`
4. **Resolution**: The handler resolves the presenter name against the registered presenter classes:
   * *File*: `openslides-backend/openslides_backend/presenter/presenter.py:75`
5. **Execution**: The target presenter class runs its query logic against the private **Datastore Reader** service, performs calculation/joins in memory, and formats a JSON payload. No write events or database transactions are created.
6. **HTTP Return**: The calculated result is flushed back to the client as a `200 OK` JSON response.

---

## 🗳️ 2. Anonymous Ballot Vote Casting Flow (Go Vote Service)

### System Context
During assemblies, thousands of participants cast votes simultaneously. To protect voting secret rules and scale under immense concurrent connections, voting logic is offloaded to a specialized Go service (`openslides-vote-service`).

```
Client POST ──> Proxy Gateway ──> Vote Service ──> Authenticate ──> Strip Identity & Write
```

### Step-by-Step Logic
1. **Trigger**: An active delegate clicks **Cast Vote** on their screen.
2. **Proxy Gateway Routing**: The request is captured by `openslides-proxy`. It authenticates the JWT session token using `openslides-auth-service` and routes the vote casting payload to the private **Vote Service** container.
   * *File*: `openslides-proxy/cmd/proxy/main.go`
3. **Ballot Validation**: The Go Vote service verifies that:
   * The targeted poll is currently active (`state = started`).
   * The user is authenticated and is registered to vote in this meeting.
   * The user has not already cast a ballot in this specific poll.
   * *File*: `openslides-vote-service/internal/vote/vote.go`
4. **Anonymization Step**: To guarantee a secret ballot, the service separates the participant's identity from the vote payload. It writes the user's ID into a "voted" register list to block duplicate votes, but stores the actual vote selection (e.g. `Yes`, `No`, `Abstain`) as a completely anonymous entry in a separate database pool.
5. **Fast Cache Commit**: The ballot is written to Redis and a lightweight SQLite database pool to ensure sub-millisecond return response.
6. **Background Collation**: Once the voting window closes, Go vote service tallies the results and pushes the compiled totals back to the datastore database.

---

## 🔄 3. Database Schema Migration Flow (Backend Boot)

### System Context
When OpenSlides is deployed or updated, the system schema may require alterations. Rather than relying on manual shell operations, `openslides-backend` manages migrations automatically at boot.

```
Docker Boot ──> entrypoint.sh ──> MigrationManager ──> Assert Schema Index ──> Run Scripts
```

### Step-by-Step Logic
1. **Trigger**: The Docker container boots or a developer runs a migration CLI command: `python openslides_backend/main.py migrate`.
2. **Boot Interception**: The WSGI application initiates `MigrationManager` to check database integrity.
   * *File*: `openslides-backend/openslides_backend/migrations/migration_manager.py:20`
3. **Index Comparison**: The manager queries the database table `migration_index` to find the current active schema version.
   * *File*: `openslides-backend/openslides_backend/migrations/migration_manager.py:53`
4. **Script Matching**: The manager scans the files in `openslides-backend/openslides_backend/migrations/` and compares the file names (e.g. `0001_initial.py`, `0002_add_motion_fields.py`) against the database index version.
5. **Transactional Execution**: For each unapplied migration script, the manager:
   * Opens an atomic PostgreSQL database transaction.
   * Runs the `migrate()` method inside the script class, altering tables or migrating model properties.
   * Commits the transaction and increments the database `migration_index` record.
   * *File*: `openslides-backend/openslides_backend/migrations/migration_handler.py`
6. **Ready State**: Once all migrations are applied, the manager releases database locks, enabling Gunicorn threads to safely boot and start routing REST requests.

---

## 🏋️ Drill: Analyzing Migration Integrity

Open [openslides-backend/openslides_backend/migrations/migration_helper.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/migrations/migration_helper.py):

1. Find how `assert_migration_index` checks if the application is currently migrating. What exception is raised if indices mismatch?
2. Why must HTTP view classes (like `ActionView` and `PresenterView`) assert the migration index on *every* incoming request before executing core action handler validation?
3. **Self-Grade Drill**: Write down a technical explanation of what would break (concurrency-wise) if database migrations were allowed to run *while* clients were actively writing motions.
