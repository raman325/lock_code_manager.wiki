# Home Assistant Events

Lock Code Manager fires one bus event, `lock_code_manager_credential_used`, whenever
somebody's credential is used. It fires the same way for every provider, and for
both routes a use becomes known: a lock that observed it, and a caller reporting
one entered somewhere Home Assistant cannot see (see
[`use_credential`](Services-and-Actions#use_credential)).

```yaml
name: Raman                            # the person whose credential was used
config_entry_id: 01ABC...              # the entry they belong to
config_entry_title: All Locks          # that entry's title
source: lock.front_door                # where the credential was entered
target: lock.front_door                # what it was used against
credential_type: pin                   # which kind of credential was presented
operation: unlock                      # what the device did with it
```

All seven fields are always present and never empty, so an automation can read
any of them without a key test or a null check.

The subject is the **person**, not the slot number they occupy. That number is
internal bookkeeping; an automation keyed on it would come to address whoever
occupies that slot next.

`source` and `target` are the same entity when a lock observed the use itself.
Neither is restricted to a domain — a use can target a lock, a cover, an alarm
panel, or anything else the caller associates it with.

> **Removed in 6.0.** The older `lock_code_manager_lock_state_changed` event is
> gone. It was shaped around the lock rather than the person, and carried a
> `code_slot` that tied every consumer to a number the integration reassigns.
> Automations that triggered on it should trigger on
> `lock_code_manager_credential_used`, or on the user's event entity below.
>
> | Old field | Now |
> |---|---|
> | `code_slot`, `code_slot_name` | `name` — the person, not their position |
> | `entity_id` | `target`, and `source` for where it was entered |
> | `action_text`, `notification_source`, `state`, `from`, `to` | `operation`, plus the target entity's own state |
> | `extra_data` | *(dropped — read the source or target entity directly)* |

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