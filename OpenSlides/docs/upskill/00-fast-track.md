# Fast-Track: Your Weekend Win with OpenSlides

This guide provides a rapid-entry path to get a local development environment running, execute backend tests, trace your first execution flow, and make a safe code change.

---

## 🚀 1. Verified Setup Commands

OpenSlides is containerized using Docker and managed via a root `Makefile`. Follow these steps to set up your environment.

### Step A: Clone and Initialize Submodules (VERIFIED)
If you haven't already, ensure submodules are checked out:
```powershell
git submodule update --init --recursive
```

### Step B: Dev Environment Setup (INFERRED / VERIFIED FROM MAKEFILE)
The project provides a comprehensive local development environment. You need Docker and Docker Compose installed.

To spin up the entire development stack (autoupdate, auth, backend, client, icc, media, proxy, search, vote):
```bash
# From the root directory:
make dev
```
*Note: This downloads Docker images and builds the local service containers. It may take several minutes on the first run.*

To stop the development environment:
```bash
make dev-stop
```

To clean up all Docker resources and dev volumes:
```bash
make dev-clean
```

---

## 🧪 2. Run Your First Test (VERIFIED)

You can run the tests for the Python backend service directly using pytest inside the backend container or using the Makefile targets.

### Option A: Run All Service Tests (VERIFIED)
```bash
make run-tests
```
*Note: This runs `dev/scripts/makefile/test-all-submodules.sh` which iterates through all submodules and executes their respective test runners.*

### Option B: Run Specific Backend System Tests (VERIFIED FROM MAKEFILE)
If you have switched your database to the test database (using `make switch-to-test` while `make dev` is running), you can run specific pytest suites inside the backend service container:
```bash
# Enter the backend container shell
make run-backend

# Once inside the container, run pytest on the motion creation tests:
pytest tests/system/action/motion/test_create.py::MotionCreateActionTest::test_create_good_case_required_fields
```

---

## 🗺️ 3. First 10 Files to Open in Order

To understand how OpenSlides is built, open these files in order:

1. **`openslides-backend/openslides_backend/http/views/action_view.py`**: The HTTP entrypoint where client JSON payloads arrive for write operations.
2. **`openslides-backend/openslides_backend/action/action_handler.py`**: Orchestrates the validation and execution of action bundles.
3. **`openslides-backend/openslides_backend/action/action.py`**: The base `Action` class outlining the primary lifecycle (`prefetch`, `validate`, `check_permissions`, `update_instance`, `create_events`, `build_write_request`).
4. **`openslides-backend/openslides_backend/action/actions/motion/create.py`**: Concrete action defining permissions and fields required to create a motion.
5. **`openslides-backend/openslides_backend/action/actions/motion/create_base.py`**: Foundational motion creation steps, including triggering dependent actions (`AgendaItemCreate`, `ListOfSpeakersCreate`).
6. **`openslides-backend/openslides_backend/services/database/interface.py`**: The interface defining how backend actions read from and write to the Datastore service.
7. **`openslides-autoupdate-service/cmd/autoupdate/main.go`**: The entrypoint for the Go-based autoupdate service that streams live state changes to the client.
8. **`openslides-client/client/src/app/gateways/actions/action-request.ts`**: Frontend TypeScript interface defining how action payloads are structured before dispatching.
9. **`openslides-backend/tests/system/action/motion/test_create.py`**: Core system tests verifying that motions are created correctly and permissions are respected.
10. **`go.work`**: The Go workspace file showing how all Go services coordinate dependencies locally.

---

## 📝 4. One Safe Change to Attempt

Let's make a safe modification to see how the system behaves. We will add a custom check to prevent motions with titles that are too short (e.g., fewer than 3 characters).

### The Target File
[openslides-backend/openslides_backend/action/actions/motion/create.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/actions/motion/create.py)

### The Modification
Find `update_instance(self, instance: dict[str, Any])` in `create.py` (around line 99):
```python
    def update_instance(self, instance: dict[str, Any]) -> dict[str, Any]:
        # ADD THIS CUSTOM CHECK:
        if len(instance.get("title", "")) < 3:
            raise ActionException("Motion title must be at least 3 characters long.")
```

### How to Verify
1. Open the backend test suite: `openslides-backend/tests/system/action/motion/test_create.py`.
2. Add a new test case in `MotionCreateActionTest` to assert that titles shorter than 3 characters are rejected:
```python
    def test_create_title_too_short(self) -> None:
        self.set_user_groups(1, [1])
        response = self.request(
            "motion.create",
            {
                "title": "Ab", # Short title
                "meeting_id": 1,
                "text": "test",
            },
        )
        self.assert_status_code(response, 400)
        self.assertEqual("Motion title must be at least 3 characters long.", response.json["message"])
```
3. Run the test:
```bash
pytest tests/system/action/motion/test_create.py -k test_create_title_too_short
```

---

## 🗣️ 5. Teach-Back Exercise

To solidify your understanding of OpenSlides, try to explain this to a colleague (or write down your thoughts):
> *"Explain how OpenSlides achieves real-time data synchronization. In your explanation, highlight why they split writes to a stateless Python backend and reads to Go-based autoupdate streams connected via Server-Sent Events (SSE). What role does Redis play between them?"*

---

## 🚫 6. What This Fast-Track Skips

To keep this fast-track brief and highly actionable, we have skipped:
* **Go Microservice Internals**: Writing Go code and managing service-to-service communication.
* **Complex Motion Workflows**: Transitioning motions between complex states (e.g., submitted, in debate, accepted).
* **N+1 Query Optimizations**: Analyzing database prefetching or datastore connection pool details.
* **Angular Application State Management**: Handling reactive states using RxJS inside the browser client.

For these deeper topics, proceed to the main modules in this upskill directory!
