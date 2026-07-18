# Quality Suite: Testing & Debugging Masterclass

This masterclass details how to run, write, and debug tests in both the Python backend and Go microservices inside the OpenSlides repository.

---

## 🧪 1. Python Backend Testing Architecture

The Python backend is tested using `pytest`. The test files under `openslides-backend/tests` are divided into three clean directories based on testing level:

### A. Unit Tests (`tests/unit/`)
* **Scope**: Pure functional testing of helper classes, domain mathematical models, and converters.
* **Characteristics**: Extremely fast (milliseconds). No database container, Redis, or HTTP handlers are initialized.

### B. System Tests (`tests/system/`)
* **Scope**: End-to-end testing of REST API actions and presenters.
* **Characteristics**: Mocks the private Go Datastore service HTTP APIs using `BaseActionTestCase` or `BasePresenterTestCase`. This enables you to test database schema modifications and action validations *without* running real PostgreSQL or Redis instances.
* **Fixture reference**: `setUp()` creates a clean base sandbox state using `self.create_meeting()`.
* **Assert utilities**:
  * `self.assert_status_code(response, 200)`: Asserts HTTP outcome.
  * `self.assert_model_exists("motion/1", {"title": "X"})`: Queries in-memory mock datastore state.
  * `self.assert_history_information(...)`: Asserts event history commit records.

---

## 🏃 2. How to Run the Tests

To execute tests, navigate to the targeted service directory and invoke the appropriate test suite runner:

### Running Python Tests
```bash
# 1. Activate your virtual environment
.venv\Scripts\Activate.ps1 # On Windows

# 2. Run the entire pytest suite
pytest openslides_backend/

# 3. Run a single specific test file (e.g. motion create)
pytest tests/system/action/motion/test_create.py

# 4. Run a single test method matching a pattern
pytest tests/system/action/motion/test_create.py -k "test_create_good_case"
```

### Running Go Tests
Go tests are run via the compiler toolchain natively, utilizing the Go Workspace mapping:
```bash
# Run all tests in the autoupdate package
go test ./openslides-autoupdate-service/internal/http/...
```

---

## 🩺 3. Breakpoint Debugging

When a test or action fails, placing debugger breakpoints allows you to pause execution and inspect variables dynamically.

### Debugging Python with `pdb` (Python Debugger)
1. Add `breakpoint()` (or `import pdb; pdb.set_trace()`) directly into the target code lines:
   ```python
   def update_instance(self, instance):
       breakpoint()  # <-- Pauses execution here!
       instance["number"] = self.generate_number(instance)
   ```
2. Run pytest with the `-s` flag to prevent capture of standard input/output (enabling the interactive debugger console):
   ```bash
   pytest tests/system/action/motion/test_create.py -k "test_create_good_case" -s
   ```
3. **PDB Controls**:
   * `n` (next): Step to the next line in the current function.
   * `s` (step): Step inside the current method call.
   * `c` (continue): Resume execution until the next breakpoint.
   * `p variable_name` (print): Inspect property values.

### Debugging Go with `dlv` (Delve)
To debug persistent Go services running in containers:
1. Compile the Go service with optimization disabled (`-gcflags="all=-N -l"`).
2. Start the service inside the container using Delve as the entrypoint:
   ```bash
   dlv --listen=:2345 --headless=true --api-version=2 --accept-multiclient exec ./bin/autoupdate
   ```
3. Attach your IDE (VS Code or Golang) to port `2345` to set visual breakpoints and step through persistent goroutines.

---

## ✍️ 4. Writing a Test Case (Hands-On Exercise)

Here is how you write a clean, reliable system test case to assert a new action constraint.

### The Objective
Write a test asserting that if a user tries to create a motion but does not provide a valid `title`, the system returns a `400 Bad Request` and does not write a motion to the datastore.

### The Code (`tests/system/action/motion/test_my_validation.py`)
```python
from tests.system.action.base import BaseActionTestCase

class MotionValidationTestCase(BaseActionTestCase):
    def setUp(self) -> None:
        super().setUp()
        self.create_meeting() # Sets up meeting/1 and base permissions

    def test_create_motion_missing_title_raises_error(self) -> None:
        # Step A: Authenticate user in group
        self.set_user_groups(1, [1])
        
        # Step B: Dispatch REST payload without title field
        response = self.request(
            "motion.create",
            {
                "meeting_id": 1,
                "text": "Valid body text, but title is empty",
            },
        )
        
        # Step C: Assert failure status code
        self.assert_status_code(response, 400)
        
        # Step D: Verify that the error message complains about the missing property
        assert "data must contain ['meeting_id', 'title'] properties" in response.json["message"]
        
        # Step E: Assert datastore state has not changed (no motion/1 exists)
        self.assert_model_not_exists("motion/1")
```

---

## 🏋️ Drill: Analyzing Mock Assertions

Open [openslides-backend/tests/system/action/motion/test_create.py:18-56](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/tests/system/action/motion/test_create.py#L18-L56) (the `test_create_good_case_required_fields` function):

1. How is `self.set_models()` used to bootstrap the starting mock state of `motion_state/1` before the request is issued?
2. What model assertions are run *after* `self.request()` returns a `200` status? Which related models (submitter, meeting_user, agenda_item) are also asserted?
3. **Self-Grade Drill**: Write down a pytest command that runs *only* the tests containing the word `submitter` inside `test_create.py`.
