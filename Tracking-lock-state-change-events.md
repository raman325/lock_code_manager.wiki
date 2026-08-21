# Home Assistant Events

The integration will emit a standardized event, regardless of the integration, called `lock_code_manager_lock_state_changed`. The format of the event data is as follows:

``` yaml
notification_source: event  # Can be event, state, or None
entity_id: lock_entity_id  # Entity ID of the lock that changed state
state: locked  # Current state of the lock
action_text: User code 2 unlock  # Optional text that the lock integration can provide that gives more context about what triggered the event
code_slot: 1  # Code slot that was used to affect the state of the lock. Can be 0 if there is no code slot to provide.
code_slot_name: my_name  # If a name was configured for a particular slot, it will be included here
from: unlocked  # previous state
to: locked  # new state
extra_data: ...  # If the event was triggered from a state change, the state object will be included here. If the event was triggered by an event in the lock's integration, the event data will be included here.
```

# Slot Event Entities

Each user has an associated **event entity** that fires when their credential is used.

> **Renamed in 5.0.** The entity is named after the user rather than a slot
> number, and its key changed from `pin_used` to `credential_used` — it
> reports a *credential* being used, ahead of credential types beyond PINs.
> An entity that was `event.all_locks_code_slot_1` is now
> `event.all_locks_raman_credential_used`, named "Credential used".
>
> The upgrade lists every rename in a notification. The examples below use the
> pre-5.0 IDs; substitute your own. See [[Upgrading to 5.0|Upgrading-to-5.0]].

## Event Types (v1.0.0+)

**Breaking change:** The `event_types` attribute now contains **lock entity IDs** instead of the generic `pin_used` type.

When a PIN is used, the `event_type` will be the entity ID of the lock where the PIN was used (e.g., `lock.front_door`).

### Event Entity Attributes

| Attribute | Description |
|-----------|-------------|
| `event_types` | List of lock entity IDs that support code slot events |
| `event_type` | The lock entity ID where the PIN was last used |
| `unsupported_locks` | Locks that don't support code slot events (e.g., Virtual locks) |

### Automation Examples

**Trigger on any lock:**

```yaml
trigger:
  - platform: state
    entity_id: event.lock_code_manager_code_slot_1
action:
  - service: notify.mobile_app
    data:
      message: "Code slot 1 was used on {{ trigger.to_state.attributes.event_type }}"
```

**Trigger on a specific lock:**

```yaml
trigger:
  - platform: state
    entity_id: event.lock_code_manager_code_slot_1
    attribute: event_type
    to: lock.front_door
```

### Migration from v0.9.x

If you had automations triggering on `event_type: pin_used`, update them:

**Before (v0.9.x):**
```yaml
trigger:
  - platform: state
    entity_id: event.lock_code_manager_code_slot_1
    attribute: event_type
    to: pin_used
```

**After (v1.0.0+):**
```yaml
# Trigger on any lock
trigger:
  - platform: state
    entity_id: event.lock_code_manager_code_slot_1

# Or trigger on a specific lock
trigger:
  - platform: state
    entity_id: event.lock_code_manager_code_slot_1
    attribute: event_type
    to: lock.front_door
```