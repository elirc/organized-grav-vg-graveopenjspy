# Fullstack Contract: Frontend-Backend Sync

This guide details how the client browser and backend services maintain strict runtime synchronicity, validate payloads, translate dynamic UI keys, and share entity schemas.

---

## 🤝 1. Frontend-Backend Synchronization Protocol

OpenSlides guarantees synchronization between the client and servers using a multi-layered sync mechanism:

```
┌──────────────────┐               1. REST HTTP POST Action             ┌──────────────────┐
│  Angular Client  ├───────────────────────────────────────────────────>│  Python Backend  │
│  (openslides-c)  │<───────────────────────────────────────────────────┤  (openslides-b)  │
└────────┬─────────┘                  2. Action Success Response        └──────────────────┘
         │
         │ 3. Persistent EventSource Stream Loop
         │    (Server-Sent Events)
         ▼
┌──────────────────┐
│  Go Autoupdate   │
│  (autoupdate-s)  │
└──────────────────┘
```

1. **Transactional Write API**: The client sends state mutations via HTTP POST requests to `/system/action/handle_request`. The backend processes this transaction completely synchronously.
2. **Success Confirmation**: The backend returns a simple success response containing updated FQID identifiers: `{"success": true, "results": [[{"id": 4}]]}`. The response does *not* contain the modified model properties!
3. **SSE Read Pipeline**: The client relies solely on the Server-Sent Events (SSE) `/system/autoupdate` connection to receive the actual model changes. The Go autoupdate service broadcasts these updates in real-time, which automatically re-renders the Angular component state.

---

## 🛡️ 2. Payload Validation & Schemas

To prevent corrupted records or invalid properties from entering Postgres, OpenSlides enforces validation schemas at the entry boundary.

### Python Backend Schema Compilers
OpenSlides uses **`fastjsonschema`** to compile raw JSON schemas into high-performance Python validator functions at class load time:
* **Reference**: [openslides-backend/openslides_backend/action/actions/motion/create.py:36](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/actions/motion/create.py#L36) (the `schema` dictionary property).

Example schema definition:
```python
# fastjsonschema dictionary compilation in Python Action class
schema = {
    "$schema": "http://json-schema.org/draft-07/schema#",
    "title": "Motion create schema",
    "description": "Schema for motion.create action.",
    "type": "object",
    "properties": {
        "meeting_id": {"type": "integer"},
        "title": {"type": "string", "minLength": 1},
        "text": {"type": "string"},
        "reason": {"type": "string"},
        "category_id": {"type": "integer"},
        "supporter_ids": {"type": "array", "items": {"type": "integer"}},
    },
    "required": ["meeting_id", "title"],
    "additionalProperties": False,
}
```

* **Why this is a senior lesson:** Using `additionalProperties: False` acts as a security sandbox. It blocks unexpected fields, shielding the database connection layer from raw parameter injection.

---

## 🚫 3. Error-Handling Conventions

When validation fails, OpenSlides responds with a uniform error payload, ensuring the frontend can show readable diagnostic alerts.

### Success Response Contract
```json
{
  "success": true,
  "message": "Actions handled successfully",
  "results": [[{"id": 4}]]
}
```

### Action/Client Error Response Contract (400 Bad Request)
```json
{
  "error": {
    "type": "ActionException",
    "msg": "Model 'meeting/1' does not exist."
  }
}
```

### Server Error Response Contract (500 Internal Error)
```json
{
  "error": {
    "type": "InternalError",
    "msg": "Something went wrong on the server. The admin is already informed."
  }
}
```

---

## 🗺️ 4. Shared Entity Shapes

The Python backend models are declared programmatically in `openslides_backend/models/models.py`. The TypeScript frontend replicates these structures as core interfaces. Let's analyze two core models in detail:

### 1. The `Motion` Model
* **Collection Name**: `motion`
* **Purpose**: Represents a proposal or resolution debated during a assembly.

| Field Name | Type (Python) | Type (TypeScript) | Constraints / Purpose |
| :--- | :--- | :--- | :--- |
| `id` | `fields.IntegerField` | `number` | Unique identifier, constant. |
| `sequential_number` | `fields.IntegerField`| `number` | Incremental serial number scoped per meeting. |
| `title` | `fields.CharField` | `string` | Title, required. |
| `text` | `fields.HTMLStrictField`| `string` | Sanitized rich text proposal body. |
| `state_id` | `fields.RelationField`| `number` | Foreign relationship FQID linked to `motion_state`. |
| `submitter_ids` | `fields.RelationListField` | `number[]` | List of foreign relationship IDs linked to `motion_submitter`. |

---

### 2. The `Meeting` Model
* **Collection Name**: `meeting`
* **Purpose**: Isolates all sub-entities (motions, speakers, chat) into a single session sandbox.

| Field Name | Type (Python) | Type (TypeScript) | Constraints / Purpose |
| :--- | :--- | :--- | :--- |
| `id` | `fields.IntegerField` | `number` | Unique identifier. |
| `name` | `fields.CharField` | `string` | Dynamic welcome title, max length 200. |
| `language` | `fields.CharField` | `string` | Default language. Enum: `["en", "de", "it", "es", "ru", "cs", "fr"]`. |
| `enable_anonymous` | `fields.BooleanField` | `boolean` | Flag authorizing guest browsing connections. |
| `group_ids` | `fields.RelationListField` | `number[]` | List of foreign relationship IDs linked to `group`. |

---

## 🏋️ Drill: Analyzing Payload Interception

Open [openslides-backend/openslides_backend/http/views/action_view.py:31-56](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/http/views/action_view.py#L31-L56) (the `action_route` function):

1. Explain how raw JSON bodies are extracted from the WSGI HTTP request object.
2. In case of validation or database connection errors, what function formats the response HTTP status and JSON payload?
3. **Self-Grade Drill**: Create a TypeScript payload object that matches the `motion.create` validation schema. Intentionally inject a property called `unknown_field: "malicious_string"`, and explain why the Python `fastjsonschema` validator rejects this payload.
