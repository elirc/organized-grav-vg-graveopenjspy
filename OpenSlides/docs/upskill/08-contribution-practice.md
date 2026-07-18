# Contribution Practice: Practical Upskilling Drills

This lab contains three hands-on upskilling drills designed to build practical muscle memory in the OpenSlides Python backend. 

---

## 🛠️ Drill 1: Add an Action Constraint

### Objective
Modify the `motion_block.create` action to prevent creating new motion blocks if the target meeting is locked (`meeting.locked_from_inside == True`).

### Implementation Steps
1. **Locate Target File**: Open the Motion Block creation action class file:
   * **Path**: `openslides-backend/openslides_backend/action/actions/motion_block/create.py`
2. **Inject Check Logic**: Override the action lifecycle method `update_instance()` (or `check_permissions()`) to fetch the target meeting properties from the Datastore Reader and assert status.

### Code Skeleton
```python
# SKELETON: Add to openslides_backend/action/actions/motion_block/create.py
from ....shared.exceptions import ActionException

class MotionBlockCreateAction(CreateAction):
    # ... existing fields and registers ...

    def update_instance(self, instance: dict[str, Any]) -> dict[str, Any]:
        # Step A: Call parent class initializer to set up basic instance fields
        instance = super().update_instance(instance)
        
        # Step B: Load the associated meeting from the datastore reader
        meeting_id = instance["meeting_id"]
        meeting = self.datastore.get(
            f"meeting/{meeting_id}",
            ["locked_from_inside"]
        )
        
        # Step C: Assert lock state constraints
        if meeting.get("locked_from_inside") is True:
            raise ActionException(
                f"Cannot create motion blocks in locked meeting (meeting_id: {meeting_id})"
            )
            
        return instance
```

### Test Case Assertion
Add this test to `tests/system/action/motion_block/test_create.py`:
```python
def test_create_motion_block_in_locked_meeting_raises_error(self) -> None:
    self.set_user_groups(1, [1])
    # Bootstrap a mock meeting that is locked
    self.set_models({
        "meeting/1": {
            "name": "Locked Assembly",
            "locked_from_inside": True
        }
    })
    
    response = self.request(
        "motion_block.create",
        {"title": "Debate Group 1", "meeting_id": 1}
    )
    
    self.assert_status_code(response, 400)
    assert "Cannot create motion blocks in locked meeting" in response.json["message"]
    self.assert_model_not_exists("motion_block/1")
```

---

## 📊 Drill 2: Add a Calculated Parameter to a Presenter

### Objective
Create a custom read-only presenter named `get_meeting_stats` that calculates and returns basic statistics (motions count, users count) for an active meeting.

### Implementation Steps
1. **Create Presenter File**:
   * **Path**: `openslides-backend/openslides_backend/presenter/get_meeting_stats.py`
2. **Register the Presenter**: Add the presenter class mapping to the global presenter register.
   * **Path**: `openslides-backend/openslides_backend/presenter/__init__.py`

### Code Skeleton (`get_meeting_stats.py`)
```python
from typing import Any
from .base import BasePresenter
from .presenter import register_presenter
from ..shared.exceptions import PresenterException

@register_presenter("get_meeting_stats")
class GetMeetingStatsPresenter(BasePresenter):
    def get_result(self) -> Any:
        # Step A: Extract meeting_id parameter from the request payload
        meeting_id = self.data.get("meeting_id")
        if not meeting_id:
            raise PresenterException("Parameter meeting_id is required")

        # Step B: Fetch the meeting from the Datastore Reader
        meeting = self.datastore.get(
            f"meeting/{meeting_id}",
            ["motion_ids", "meeting_user_ids"]
        )

        # Step C: Formulate calculated metadata counts
        motions_count = len(meeting.get("motion_ids", []))
        users_count = len(meeting.get("meeting_user_ids", []))

        return {
            "meeting_id": meeting_id,
            "total_motions": motions_count,
            "active_participants": users_count,
            "server_timestamp": self.datastore.get_database_timestamp()
        }
```

### Test Case Assertion
Add this test to `tests/system/presenter/test_get_meeting_stats.py`:
```python
def test_get_meeting_stats_success(self) -> None:
    # Set up active meeting with linked motion and user mappings
    self.set_models({
        "meeting/1": {
            "name": "General Assembly",
            "motion_ids": [1, 2],
            "meeting_user_ids": [44]
        }
    })
    
    response = self.request(
        "get_meeting_stats",
        {"meeting_id": 1}
    )
    
    self.assert_status_code(response, 200)
    assert response.json["total_motions"] == 2
    assert response.json["active_participants"] == 1
```

---

## 🛡️ Drill 3: Define a Custom Payload Schema

### Objective
Define a new, strictly validated payload schema for an action called `meeting.lock` that accepts `meeting_id` (integer, required) and an optional `reason` (string, max length 100).

### Implementation Steps
1. **Create Action File**:
   * **Path**: `openslides-backend/openslides_backend/action/actions/meeting/lock.py`
2. **Define Schema Dictionary**: Implement the JSON schema compile using fastjsonschema parameters.

### Code Skeleton
```python
from typing import Any
from ...generics.update import UpdateAction
from ...register import register_action

@register_action("meeting.lock")
class MeetingLockAction(UpdateAction):
    model = "meeting"
    schema = {
        "$schema": "http://json-schema.org/draft-07/schema#",
        "title": "Meeting lock schema",
        "description": "Schema for meeting.lock action.",
        "type": "object",
        "properties": {
            "id": {"type": "integer"},  # Targeted meeting id (represented by 'id' in UpdateAction)
            "reason": {
                "type": "string",
                "maxLength": 100,
                "minLength": 1
            }
        },
        "required": ["id"],
        "additionalProperties": False,
    }

    def update_instance(self, instance: dict[str, Any]) -> dict[str, Any]:
        # Step A: Force update key property
        instance["locked_from_inside"] = True
        return instance
```

### Test Case Assertion
Add this test to `tests/system/action/meeting/test_lock.py`:
```python
def test_lock_with_too_long_reason_raises_validation_error(self) -> None:
    self.set_user_groups(1, [1])
    self.set_models({"meeting/1": {"name": "Assembly"}})
    
    # Send a reason parameter that exceeds 100 characters
    long_reason = "A" * 105
    response = self.request(
        "meeting.lock",
        {"id": 1, "reason": long_reason}
    )
    
    self.assert_status_code(response, 400)
    assert "data.reason must be at most 100 characters long" in response.json["message"]
```

---

## 🏋️ Self-Grade Checklist

Verify your drill code against these quality guidelines:
- [ ] Direct import of custom exceptions (like `ActionException` or `PresenterException`) is clean and avoids relative package loops.
- [ ] Fastjsonschema constraints strictly declare `additionalProperties: False`.
- [ ] No direct SQL cursor modifications exist; all reads utilize the connection manager `self.datastore` interfaces.
