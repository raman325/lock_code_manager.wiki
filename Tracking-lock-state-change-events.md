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

# User Event Entities

Each user has an **event entity** that records every use of their credential —
the same uses that fire `lock_code_manager_credential_used`, including ones
reported through [`use_credential`](Services-and-Actions#use_credential). It is
named after the user, e.g. `event.all_locks_raman_credential_used`
("Raman Credential used").

> **Renamed in 5.0.** The entity was named after a slot number, and its key was
> `pin_used`. An entity that was `event.all_locks_code_slot_1` is now
> `event.all_locks_raman_credential_used`. See
> [[Upgrading to 5.0|Upgrading-to-5.0]].

The entity's state is the time of the last use. It stays available whenever the
config entry is loaded, even if every lock is unreachable, because a use need
not come from a lock.

## Event Entity Attributes

| Attribute | Description |
|-----------|-------------|
| `event_types` | The kinds of credential a use can be: `pin`, plus any other kinds the entry's locks report (e.g. `rfid`, `fingerprint`). |
| `event_type` | The kind of credential presented in the last use, e.g. `pin`. |
| `name` | The user whose credential was used. |
| `config_entry_id`, `config_entry_title` | The entry they belong to. |
| `source` | Where the credential was entered. |
| `target` | What it was used against — usually a lock, but it can be any entity. |
| `credential_type` | Same as `event_type`. |
| `operation` | What the device did with it: `unlock`, `lock`, or `unknown`. |
| `code_slot` | The user's slot number. Bookkeeping only — prefer the user's name. |

Everything from `name` to `operation` is the last `lock_code_manager_credential_used`
payload, unchanged.

## Automation Examples

**Trigger on any use:**

```yaml
triggers:
  - trigger: state
    entity_id: event.all_locks_raman_credential_used
    not_from: unavailable
actions:
  - action: notify.mobile_app
    data:
      message: >-
        Raman used a {{ trigger.to_state.attributes.event_type }} on
        {{ state_attr(trigger.to_state.attributes.target, 'friendly_name') }}
```

**Only for a specific lock:**

```yaml
triggers:
  - trigger: state
    entity_id: event.all_locks_raman_credential_used
    not_from: unavailable
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.attributes.target == 'lock.front_door' }}"
```

`event_type` is the kind of credential, not the lock, so don't trigger on
`attribute: event_type` with a lock entity ID; read `target` instead.

To cover every user at once, trigger on the `lock_code_manager_credential_used`
event, or use the [Credential Used](Blueprints#credential-used) blueprint.
