# Services and Actions

Lock Code Manager registers seven services (now called **actions** in modern Home Assistant). Five act on a lock or a config entry directly; two are pure helpers that return data (a generated PIN, a deobfuscated log).

| Action | What it does |
|---|---|
| [`lock_code_manager.set_usercode`](#set_usercode) | Write a PIN to a single slot on a managed lock, bypassing slot configuration. |
| [`lock_code_manager.clear_usercode`](#clear_usercode) | Clear a single slot on a managed lock, bypassing slot configuration. |
| [`lock_code_manager.set_slot_condition`](#set_slot_condition) | Attach a condition entity (calendar, schedule, etc.) to a slot. |
| [`lock_code_manager.clear_slot_condition`](#clear_slot_condition) | Remove the condition entity from a slot. |
| [`lock_code_manager.hard_refresh_usercodes`](#hard_refresh_usercodes) | Re-query the lock for all stored PINs (provider-dependent). |
| [`lock_code_manager.generate_pin`](#generate_pin) | Return a cryptographically random PIN that passes safety filtering. |
| [`lock_code_manager.deobfuscate_log`](#deobfuscate_log) | Reverse `pin#xxxxxxxx` tokens in pasted log text back to plaintext PINs for local debugging. |

> **Tip:** All actions are also exposed in the UI's *Developer Tools → Actions* tab with full schema validation and help text.

---

## set_usercode

Write a PIN to a specific slot on a lock that LCM is currently managing. This goes through LCM's internal write path, so it respects the same rate limits, sync bookkeeping, and provider routing as the normal slot-driven flow — but **does not change the slot's configured PIN**. The next time the sync manager reconciles the slot, the configured PIN will be re-applied.

This is primarily useful for one-off automation needs (e.g. temporarily writing a PIN that an external system generated). For persistent codes, edit the slot's PIN entity instead.

| Field | Required | Type | Description |
|---|---|---|---|
| `lock_entity_id` | yes | lock entity | The lock to write the PIN on. Must be managed by an LCM config entry. |
| `code_slot` | yes | int | Target slot number on the lock. |
| `usercode` | yes | string | The PIN to write. Cannot be empty or whitespace. |

**Errors:** `ServiceValidationError` if the lock isn't managed by any LCM config entry.

```yaml
action: lock_code_manager.set_usercode
data:
  lock_entity_id: lock.front_door
  code_slot: 3
  usercode: "9482"
```

---

## clear_usercode

Clear a single slot on a managed lock through LCM's internal clear path. As with `set_usercode`, this is a low-level operation that **does not change the slot's configuration** — if the slot is enabled and has a PIN configured, the sync manager will write it back on the next reconcile.

| Field | Required | Type | Description |
|---|---|---|---|
| `lock_entity_id` | yes | lock entity | The lock to clear the slot on. Must be managed by an LCM config entry. |
| `code_slot` | yes | int | Slot number on the lock to clear. |

**Errors:** `ServiceValidationError` if the lock isn't managed by any LCM config entry.

```yaml
action: lock_code_manager.clear_usercode
data:
  lock_entity_id: lock.front_door
  code_slot: 3
```

---

## set_slot_condition

Attach a condition entity to a slot. The slot becomes active only while the condition entity is in the `on` state (for calendars, this means an event is in progress). This is the action invoked by the *Wire condition entity* dialog on the slot card.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | yes | config-entry id | The LCM config entry that owns the slot. |
| `slot` | yes | int | Slot number (1–9999). |
| `entity_id` | yes | entity | A `binary_sensor`, `calendar`, `input_boolean`, `schedule`, or `switch` entity. |

**Errors:** `ServiceValidationError` if the config entry doesn't belong to LCM, the slot doesn't exist, or the entity doesn't exist.

```yaml
action: lock_code_manager.set_slot_condition
data:
  config_entry_id: 01HZK9X4GR3PQ8YFAB6V0CZ7TM
  slot: 4
  entity_id: calendar.guest_stay
```

> See [[Using Condition Entities|Using-Condition-Entities]] for the full list of supported entity domains and gotchas around each one.

---

## clear_slot_condition

Remove the condition entity from a slot. After this runs, the slot's active state is governed solely by its own enabled/disabled toggle.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | yes | config-entry id | The LCM config entry that owns the slot. |
| `slot` | yes | int | Slot number (1–9999). |

**Errors:** `ServiceValidationError` if the config entry doesn't belong to LCM or the slot doesn't exist.

```yaml
action: lock_code_manager.clear_slot_condition
data:
  config_entry_id: 01HZK9X4GR3PQ8YFAB6V0CZ7TM
  slot: 4
```

---

## hard_refresh_usercodes

Force LCM to re-query the lock for all stored PINs. Useful when a code was set or cleared outside of LCM (manually at the keypad, by the lock's vendor app, or by another automation) and the cached state has drifted from reality.

This is a no-op for providers that don't support read-back, and a per-slot bulk read for providers that do (Z-Wave JS, Matter, etc.). See [[Provider State Management|Provider-State-Management]] for which providers support this.

| Field | Required | Type | Description |
|---|---|---|---|
| `entity_id` (target) | yes | lock entity | One or more lock entities to refresh. |

```yaml
action: lock_code_manager.hard_refresh_usercodes
target:
  entity_id: lock.front_door
```

---

## generate_pin

Return a cryptographically random PIN (sourced from `secrets.randbelow`) that passes a safety filter. **This action does not write to any lock** — it just returns a PIN string in the response. Pair it with `set_usercode` or with a slot's PIN text entity to actually use the value.

The safety filter rejects:
- All-same digits (`0000`, `1111`, …)
- Fully ascending or descending sequences with wrap-around at 9↔0 (`1234`, `7890`, `9876`, `1098`, …)
- Repeating sub-sequences that tile the PIN (`1212`, `123123`, …)
- A curated list of common weak 4-digit PINs (`1004`, `2580`, `6969`, …)

| Field | Required | Type | Description |
|---|---|---|---|
| `length` | no | int (4–12) | Number of digits to generate. Defaults to `4`. |

**Returns** (via `response_variable`):

```yaml
pin: "8472"
```

**Example — generate and write to a slot's PIN text entity:**

```yaml
action: lock_code_manager.generate_pin
data:
  length: 6
response_variable: result
- action: text.set_value
  target:
    entity_id: text.house_locks_pin_4
  data:
    value: "{{ result.pin }}"
```

**Example — rotate the PIN whenever a guest calendar event ends:**

```yaml
trigger:
  - platform: state
    entity_id: calendar.guest_stay
    to: "off"
action:
  - action: lock_code_manager.generate_pin
    response_variable: new_pin
  - action: text.set_value
    target:
      entity_id: text.guest_house_pin_3
    data:
      value: "{{ new_pin.pin }}"
```

---

## deobfuscate_log

Reverse the masked PIN tokens that LCM writes to logs.

LCM never logs raw PINs — instead it logs `pin#xxxxxxxx` tokens via `mask_pin()`, a deterministic CRC32 over the HA instance ID, slot number, and PIN. That's enough to share logs without leaking PINs, but it also means *you* can't quickly tell which slot a given log line refers to. This action takes pasted log text and substitutes any token that resolves to a currently-configured PIN.

> **⚠️ The response contains plaintext PINs.** Don't paste it into public issues, forums, GitHub gists, or shared channels. The wrapped output starts with a `=== BEGIN DEOBFUSCATED — DO NOT SHARE ===` sentinel as a reminder.

| Field | Required | Type | Description |
|---|---|---|---|
| `text` | yes | string (multiline) | The log text to deobfuscate. Paste raw log lines or a full log file. |

**Returns** (via `response_variable`):

```yaml
deobfuscated_text: |-
  === BEGIN DEOBFUSCATED — DO NOT SHARE ===
  ...the input text with pin#xxxxxxxx tokens replaced by their plaintext PINs...
  === END DEOBFUSCATED ===
summary:
  total: 4            # total pin#xxxxxxxx occurrences in the input
  matched: 3          # how many were replaced
  unmatched_tokens:   # distinct tokens that didn't resolve
    - pin#deadbeef
```

**What gets replaced:**
- Tokens for PINs currently configured in any **loaded** LCM config entry.
- The lookup uses the same `(instance_id, slot_num, pin)` salt as the masker, so logs from a different HA instance or a PIN that has since been rotated will not resolve.

**What doesn't:**
- Unmatched tokens are left **verbatim** in the output so the rest of the log stays comparable to the input — useful when only some PINs have been rotated since the log was written. They are listed in `summary.unmatched_tokens` so you can see what didn't resolve without re-scanning the text.

**Example — deobfuscate a snippet pasted into a script:**

```yaml
action: lock_code_manager.deobfuscate_log
data:
  text: |
    2026-06-04 11:32:36 WARNING (MainThread) [custom_components.lock_code_manager.providers] Setting usercode on lock.front_door slot 1 (pin=pin#5183eb6b, source=sync)
response_variable: result
```

```yaml
# In result.deobfuscated_text:
=== BEGIN DEOBFUSCATED — DO NOT SHARE ===
2026-06-04 11:32:36 WARNING (MainThread) [custom_components.lock_code_manager.providers] Setting usercode on lock.front_door slot 1 (pin=1234, source=sync)
=== END DEOBFUSCATED ===
```

**Security note:** `mask_pin()` uses CRC32, not a cryptographic hash. Someone with the salt format (which is in this codebase) can already brute-force a 4–8 digit PIN against a single token in milliseconds. This service does not weaken the masking — it only provides a convenient inverse for the legitimate user. Treat masked logs as *redaction for casual sharing*, not as security.

---

## Service vs. provider methods

If you're reading source code or contributing a new provider, note that the **services** documented here are user-facing actions registered on the `lock_code_manager` domain. They are distinct from the **provider methods** of the same names (`async_set_usercode`, `async_clear_usercode`) that subclasses of `BaseLock` implement to talk to specific lock integrations. See [[Adding a Provider|Adding-a-Provider]] and [[Provider State Management|Provider-State-Management]] for the provider-side API.
