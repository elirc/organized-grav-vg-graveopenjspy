# Primary Language Mastery: Bridging JS/TS into Python

This guide bridges your JavaScript/TypeScript mental models directly into Python, highlighting language design divergences, syntax equivalents, and runtime realities.

---

## 🏎️ 1. The Dynamic Loop vs. Threaded Sync

### JavaScript: Non-blocking Single-threaded Event Loop
In Node.js, asynchronous processing is built directly into the runtime. Everything runs on a single thread. When a thread performs an I/O operation (like calling a database), it registers a callback and moves on. Promises, `async/await`, and Microtask queues keep the application responsive.

### Python: Process/Thread-based Synchronization
While Python has `asyncio` for cooperative multitasking, **`openslides-backend` is entirely synchronous Python**. It is hosted in a standard WSGI framework (`gunicorn`) using multiple processes and concurrent execution threads.
* **Why this is a senior lesson:** Under Gunicorn, each incoming request is pinned to a dedicated thread from a worker pool. If that thread blocks waiting for the database, it cannot process other requests. This is why minimizing transaction duration and optimizing SQL round trips is critical in Python backend development.

---

## 🎨 2. Rosetta Stone: Key Concept Equivalents

| Concept | JavaScript / TypeScript | Python | Key Difference |
| :--- | :--- | :--- | :--- |
| **Object / Map** | `const obj = { a: 1 };` | `obj = {"a": 1}` (`dict`) | Python dictionary keys must be **hashable** (no lists or other dicts). |
| **Array** | `const list = [1, 2];` | `list_obj = [1, 2]` (`list`) | `list.append(3)` in Python instead of `list.push(3)`. |
| **Classes** | `class User { ... }` | `class User: ...` | Explicit `self` required on every instance method in Python. |
| **Decorators** | `@Component(...)` | `@register_action(...)` | Python decorators are pure functions evaluated at module compile time. |
| **Type Erasure** | Transpiled out (TypeScript) | Type Hints (MyPy verified) | Python type hints are ignored at runtime but validated by static tools. |
| **String Coercion** | `"1" + 2 === "12"` | `"1" + 2` raises `TypeError` | Python is **strongly typed** at runtime. No implicit type coercion. |

---

## 🛠️ 3. Deep-Dive: Decorators Under the Hood

### TypeScript Decorators
TypeScript decorators (like Angular's `@Injectable()`) modify classes during build compilation. They rely on the `reflect-metadata` API to store annotations.

### Python Decorators
Python decorators are syntactic sugar for wrapping a function or class.
```python
# The Decorator
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("Before the function runs.")
        result = func(*args, **kwargs)
        print("After the function runs.")
        return result
    return wrapper

# The Sugar
@my_decorator
def say_hello(name):
    print(f"Hello, {name}!")

# IS EQUIVALENT TO:
# say_hello = my_decorator(say_hello)
```

In OpenSlides, we register actions via `@register_action("motion.create")`:
* **Anchor**: [openslides-backend/openslides_backend/action/actions/motion/create.py:34](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/actions/motion/create.py#L34)
* When Python loads the module, the decorator registers the `MotionCreate` class into a global action registry dictionary. No runtime reflection is required to resolve routes!

---

## 🧠 4. Crucial Pitfalls for JS Developers in Python

### Pitfall A: Dynamic Context `this` vs. Explicit `self`
* **JS Problem:** In JavaScript, the value of `this` is bound dynamically when a function is called, leading to bugs that require `.bind(this)` or arrow functions `() => {}`.
* **Python Solution:** Python uses explicit `self` as the first argument of class methods. It is bound statically at execution:
```python
class MotionAction:
    def update_instance(self, instance):
        # self is explicitly passed in as an argument, representing the class instance
        self.check_permissions(instance)
```

### Pitfall B: Mutable Default Arguments
* **JS Equivalent:**
  ```javascript
  function appendItem(item, arr = []) {
      arr.push(item);
      return arr;
  }
  ```
  Calling `appendItem(1)` returns `[1]`, then calling `appendItem(2)` returns `[2]`. Each call creates a new array instance.
* **Python Bug:**
  ```python
  def append_item(item, arr=[]):
      arr.append(item)
      return arr
  ```
  In Python, default arguments are evaluated **once** when the function is defined, not when it is called!
  Calling `append_item(1)` returns `[1]`.
  Calling `append_item(2)` returns `[1, 2]`! The same array is reused.
* **Senior Pattern:** Always default to `None` and construct inside the body:
  ```python
  def append_item(item, arr=None):
      if arr is None:
          arr = []
      arr.append(item)
      return arr
  ```

---

## 🪄 5. Python "Magic" (Dunder) Methods

In JavaScript, objects have generic behaviors (e.g. `obj.toString()`). In Python, special behaviors are implemented via Double Underscore ("Dunder") methods:

* **`__init__(self, ...)`**: The class constructor (equivalent to JS `constructor()`).
* **`__str__(self)`**: Evaluated when calling `str(obj)` or printing (equivalent to `toString()`).
* **`__repr__(self)`**: Developer representation of the object, helpful in debug sessions.
* **`__getitem__(self, key)`**: Custom index bracket access (e.g. `obj[key]`).
* **`__or__(self, other)`**: Implements the pipe operator `a | b` (used in OpenSlides payload merges).

---

## 📦 6. Package Management & Tooling

### JavaScript: node_modules and npm
* JavaScript packages are installed locally in `node_modules` according to `package.json`.
* Version lock is handled via `package-lock.json` or `yarn.lock`.

### Python: Virtual Environments and requirements.txt
* Python installs packages globally on the system by default. To isolate dependencies per project, you **MUST** create a virtual environment (`venv`).
* `requirements.txt` acts as the list of required packages (equivalent to dependencies in `package.json`).
* In `openslides-backend`, dependencies are managed in `pyproject.toml` or `requirements.txt`.
* To start working:
```bash
# 1. Create a virtual environment inside the backend directory
python -m venv .venv

# 2. Activate the virtual environment
# On Windows PowerShell:
.venv\Scripts\Activate.ps1
# On Linux/macOS:
source .venv/bin/activate

# 3. Install packages
pip install -r requirements.txt
```

---

## 🏋️ Interactive Checkpoint: Python Mastery Quiz

Read this Python code snippet and answer the questions below:

```python
class ActionRegistry:
    _registry = {}

    @classmethod
    def register(cls, name):
        def decorator(action_class):
            cls._registry[name] = action_class
            return action_class
        return decorator

@ActionRegistry.register("user.create")
class UserCreateAction:
    def execute(self, payload: dict[str, str] = None) -> list[str]:
        if payload is None:
            payload = {}
        username = payload.get("username", "anonymous")
        return [username]
```

### Questions:
1. What does the `@ActionRegistry.register("user.create")` decorator do? When does this execution take place (at module load time or when calling `execute`)?
2. If `payload` was defaulted directly to `{}` instead of `None` inside `execute`, what concurrency risk would that introduce?
3. **Self-Grade Drill**: Rewrite `execute` in TypeScript using equivalent TS decorators and parameter assignments to demonstrate your cross-language mapping.
