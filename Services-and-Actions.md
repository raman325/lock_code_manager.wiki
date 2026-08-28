# Services and Actions

Lock Code Manager registers sixteen services (now called **actions** in modern Home Assistant). Thirteen act on a lock or a config entry directly; three return data (a validity answer, a generated PIN, a deobfuscated log).

The actions that concern one person address them **by name**. That is deliberate: entity IDs are derived from the name, so an automation holding one breaks when somebody is renamed — and a slot number is worse, because it stays valid and comes to address whoever occupies that slot next.

| Action | What it does |
|---|---|
| [`lock_code_manager.add_user`](#add_user) | Add one or more people to a config entry, on slot numbers chosen by reading the locks. |
| [`lock_code_manager.delete_user`](#delete_user) | Remove one or more people, clearing their credentials from the locks by default. |
| [`lock_code_manager.set_credential`](#set_credential) | Set one of a person's credentials, stored in the configuration and synced to every lock. |
| [`lock_code_manager.clear_credential`](#clear_credential) | Remove one of a person's credentials, and disable them. |
| [`lock_code_manager.set_usercode`](#set_usercode) | *Deprecated.* Write a PIN to a single slot on a managed lock, bypassing slot configuration. |
| [`lock_code_manager.clear_usercode`](#clear_usercode) | *Deprecated.* Clear a single slot on a managed lock, bypassing slot configuration. |
| [`lock_code_manager.enable_user`](#enable_user) | Turn a person on, so their credential is written to the locks. |
| [`lock_code_manager.disable_user`](#disable_user) | Turn a person off, keeping their credential in the configuration. |
| [`lock_code_manager.set_condition`](#set_condition) | Attach a condition entity (calendar, schedule, etc.) to a person. |
| [`lock_code_manager.clear_condition`](#clear_condition) | Remove a person's condition entity. |
| [`lock_code_manager.set_slot_condition`](#set_slot_condition) | *Deprecated.* Attach a condition entity to a slot number. |
| [`lock_code_manager.clear_slot_condition`](#clear_slot_condition) | *Deprecated.* Remove the condition entity from a slot number. |
| [`lock_code_manager.use_credential`](#use_credential) | Check a code entered outside Home Assistant's reach against a config entry's users, and record the use. |
| [`lock_code_manager.hard_refresh_usercodes`](#hard_refresh_usercodes) | Re-query the lock for all stored PINs (provider-dependent). |
| [`lock_code_manager.generate_pin`](#generate_pin) | Return a cryptographically random PIN that passes safety filtering. |
| [`lock_code_manager.deobfuscate_log`](#deobfuscate_log) | Reverse `pin#xxxxxxxx` tokens in pasted log text back to plaintext PINs for local debugging. |

> **Tip:** All actions are also exposed in the UI's *Developer Tools → Actions* tab with full schema validation and help text.

---

## add_user

Add one or more people to a config entry. You name them; Lock Code Manager picks the slot numbers, by reading what each lock actually holds and asking each provider where its slot numbers stop. Everybody already configured keeps the number they have.

This is the action behind the **Add user** card on the generated dashboard.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | either | config-entry id | The LCM config entry to add the users to. Give this **or** `config_entry_title`, not both. |
| `config_entry_title` | either | string | The config entry's title, matched ignoring case and punctuation. Convenient when writing YAML by hand. |
| `users` | yes | list | The people to add. Each entry takes the fields below. |

Each item in `users`:

| Field | Required | Type | Description |
|---|---|---|---|
| `name` | yes | string | The person's name. Must be unique within the entry — and within the call — and cannot contain `\|`. |
| `pin` | no | string | Their PIN. Required if `enabled` is true, since a slot cannot be programmed without something to program. |
| `enabled` | no | bool | Whether the person is active. Defaults to `true`. |
| `condition` | no | entity | A condition entity gating the PIN, same domains as [`set_condition`](#set_condition). |

```yaml
action: lock_code_manager.add_user
data:
  config_entry_title: All Locks
  users:
    - name: Dog Walker
      pin: "4821"
      condition: calendar.dog_walking
    - name: Courier
      pin: "9876"
      enabled: false
```

### Shorthand for one person

A single person can be given without the list. Both of these are accepted and do
exactly the same thing:

```yaml
# users as a single mapping
data:
  config_entry_title: All Locks
  users:
    name: Dog Walker
    pin: "4821"

# or the fields on their own, with no users key at all
data:
  config_entry_title: All Locks
  name: Dog Walker
  pin: "4821"
```

The second form is what every pre-6.0 automation sends, so **existing scripts keep working unchanged**. Both are folded into a one-item list before anything else happens, so there is only ever one shape downstream.

Giving `users` *and* the loose fields in the same call is refused rather than guessed at.

> **The UI only shows `users`.** The shorthand is for YAML and for scripts written before the list existed; the Actions tab renders the repeatable form.

### All or nothing

A batch is validated in full before anything is written — every name checked against the entry *and* against the rest of the batch — then one allocation covers the whole batch and one write lands it.

If any person cannot be added, **none are**. Every way this can fail is knowable before the first write, so there is no half-applied state to reason about.

It also matters for your locks: allocation reads every lock to find free numbers, so adding five people in one call is one read rather than five. On a battery lock that is the difference between usable and not.

**Errors:** `ServiceValidationError` if a name is invalid, already used, or repeated within the call; if `enabled` is true without a PIN; or if the batch will not fit on the locks.

The action does not return until the entry has finished reacting, so the new users' entities exist by the time it does — you can address them in the next step of the same script.

---

## delete_user

Remove one or more people from a config entry, and by default clear their credentials from every lock in it.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | either | config-entry id | The LCM config entry the user belongs to. Give this **or** `config_entry_title`. |
| `config_entry_title` | either | string | The config entry's title, matched ignoring case and punctuation. |
| `name` | yes | string or list | The people to remove, matched the same way. A single name may be given on its own rather than as a list. |
| `clear_credentials` | no | bool | Whether to clear their PIN from the locks. Defaults to `true`. |

**Errors:** `ServiceValidationError` if any named person is not in the entry.

**All or nothing:** if one name is not found, **nobody** is removed. Reporting an unknown name after removing the others would leave you working out what actually happened.

`clear_credentials: false` hands the credentials over rather than revoking it: the code goes on working and Lock Code Manager stops managing it. The slot stays occupied, so it will not be handed to a new user. Use it when somebody is taking over a code you no longer want tracked here — not to remove access.

> **Before 5.0, removal never cleared the PIN.** The code kept working and the slot was consumed permanently. See [[Upgrading to 5.0|Upgrading-to-5.0]].

```yaml
# one person
action: lock_code_manager.delete_user
data:
  config_entry_title: All Locks
  name: Dog Walker

# or several
action: lock_code_manager.delete_user
data:
  config_entry_title: All Locks
  name:
    - Dog Walker
    - Courier
```

The field kept its name, so automations written before the list existed keep working unchanged — a single string simply arrives as a one-item list.

---

## set_credential

Set one of a person's credentials in a config entry. Unlike [`set_usercode`](#set_usercode), this addresses the **user**, and the credential lands in the configuration — so it is synced to every lock in the entry and managed like any other, rather than looking like a code somebody programmed by hand.

The name is matched the way a user is recognised everywhere else: ignoring case and surrounding whitespace. `"  sarah chen "` finds `Sarah Chen`.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | one of | string | The config entry the person belongs to. |
| `config_entry_title` | one of | string | The same entry, named by its title. |
| `name` | yes | string | The person. Matched ignoring case and surrounding whitespace. |
| `credential_type` | yes | select | Which kind. Only `pin` can be stored today; the others are refused with a message saying so. |
| `value` | yes | string | The credential itself. Surrounding whitespace is stripped. |
| `enable_if_disabled` | no | boolean | Turn the person on once the credential is set. Defaults to `false`. Never disables anybody. |

**Errors:** `ServiceValidationError` if no user of that name is in the entry, if they hold no slot, or if the credential type is one Lock Code Manager cannot store.

```yaml
action: lock_code_manager.set_credential
data:
  config_entry_title: All Locks
  name: Sarah Chen
  credential_type: pin
  value: "9482"
  enable_if_disabled: true
```

> **Why `enable_if_disabled` is off by default.** Clearing a credential disables the person, so setting one on somebody cleared earlier would otherwise leave a code that is present but inert. Giving a user a credential and letting them in are different decisions, so you have to ask for the second one.

---

## clear_credential

Remove one of a person's credentials from the configuration and from every lock in the entry.

**This also disables the person** — the same thing emptying their PIN on the dashboard does. A user with no credential who still read as enabled would be advertised as able to get in while holding nothing anybody could present.

The credential type is named rather than assumed because one person may eventually hold more than one kind, and clearing a PIN must not take a tag with it.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | one of | string | The config entry the person belongs to. |
| `config_entry_title` | one of | string | The same entry, named by its title. |
| `name` | yes | string | The person. Matched ignoring case and surrounding whitespace. |
| `credential_type` | yes | select | Which kind to clear. |

```yaml
action: lock_code_manager.clear_credential
data:
  config_entry_title: All Locks
  name: Sarah Chen
  credential_type: pin
```

To remove the person entirely rather than just their credential, use [`delete_user`](#delete_user).

---

## set_usercode

> **Deprecated — use [`set_credential`](#set_credential) instead.** This writes straight to a device, so the code it sets is one Lock Code Manager does not know about: the sync may clear it back out, and it cannot reach a member whose credentials live here rather than on a lock. It still works and now logs a warning naming its replacement. It will be removed in a future major version.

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

> **Deprecated — use [`clear_credential`](#clear_credential) instead.** This writes straight to a device, so it clears a slot without telling the configuration, so the sync may write the code straight back. It cannot reach a member whose credentials live here rather than on a lock. It still works and now logs a warning naming its replacement. It will be removed in a future major version.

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

## enable_user

Turn a person on, so their credential is written to the entry's locks.

**Refused if they hold no credential** — enabling somebody with nothing to present would advertise them as able to get in while holding nothing. Give them a credential first with [`set_credential`](#set_credential), or set it and enable in one call with its `enable_if_disabled` field.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | one of | string | The config entry the person belongs to. |
| `config_entry_title` | one of | string | The same entry, named by its title. |
| `name` | yes | string | The person. Matched ignoring case and surrounding whitespace. |

```yaml
action: lock_code_manager.enable_user
data:
  config_entry_title: All Locks
  name: Sarah Chen
```

---

## disable_user

Turn a person off and clear their credential from the entry's locks.

**Their credential stays in the configuration**, so enabling them again restores it — nobody has to remember what the code was. To remove the person altogether, use [`delete_user`](#delete_user); to remove just the credential, [`clear_credential`](#clear_credential).

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | one of | string | The config entry the person belongs to. |
| `config_entry_title` | one of | string | The same entry, named by its title. |
| `name` | yes | string | The person. Matched ignoring case and surrounding whitespace. |

---

## set_condition

Attach a condition entity to a person: their credential works while the condition is on. See [[Using Condition Entities|Using-Condition-Entities]].

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | one of | string | The config entry the person belongs to. |
| `config_entry_title` | one of | string | The same entry, named by its title. |
| `name` | yes | string | The person. Matched ignoring case and surrounding whitespace. |
| `entity_id` | yes | entity | The calendar, schedule, switch, input boolean or binary sensor that gates this person. |

**Errors:** `ServiceValidationError` if the condition entity does not exist, or comes from an integration that cannot be used as a condition.

```yaml
action: lock_code_manager.set_condition
data:
  config_entry_title: All Locks
  name: Sarah Chen
  entity_id: calendar.bookings
```

---

## clear_condition

Detach a person's condition entity, so their credential always applies.

**This does not disable them** — a person with no condition is simply one whose credential is always in force.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | one of | string | The config entry the person belongs to. |
| `config_entry_title` | one of | string | The same entry, named by its title. |
| `name` | yes | string | The person. Matched ignoring case and surrounding whitespace. |

---

## set_slot_condition

> **Deprecated — use [`set_condition`](#set_condition) instead.** This names a slot number, which is internal bookkeeping: an automation holding one goes on addressing that number after somebody else comes to occupy it. It still works and now logs a warning. It will be removed in a future major version.

Attach a condition entity to a slot. The slot becomes active only while the condition entity is in the `on` state (for calendars, this means an event is in progress). This is the action invoked by the *Wire condition entity* dialog on the slot card.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | either | config-entry id | The LCM config entry that owns the slot. Give this **or** `config_entry_title`. |
| `config_entry_title` | either | string | The config entry's title, matched ignoring case and punctuation. |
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

> **Deprecated — use [`clear_condition`](#clear_condition) instead.** This names a slot number, which is internal bookkeeping: an automation holding one goes on addressing that number after somebody else comes to occupy it. It still works and now logs a warning. It will be removed in a future major version.

Remove the condition entity from a slot. After this runs, the slot's active state is governed solely by its own enabled/disabled toggle.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | either | config-entry id | The LCM config entry that owns the slot. Give this **or** `config_entry_title`. |
| `config_entry_title` | either | string | The config entry's title, matched ignoring case and punctuation. |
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

## use_credential

Check a code against a config entry's users and record that the credential was used. **This action opens nothing** — it answers, fires the credential-used event, and returns the verdict. What happens next is the caller's.

It exists for codes entered somewhere Lock Code Manager cannot see: an ESPHome keypad, a Wiegand reader, an intercom. Because the check runs against the same users driving your real locks, one PIN and one schedule cover both — disable a user and their code stops working at the keypad too. See [[External Keypads|External-Keypads]] for device-side recipes.

The entry is named, not a lock: an entry's users are what a code is checked against, and a config entry does not need to manage any locks at all.

| Field | Required | Type | Description |
|---|---|---|---|
| `config_entry_id` | one of | string | The config entry to check against. |
| `config_entry_title` | one of | string | The config entry's title, if you'd rather name it. |
| `code` | yes | string | The code that was entered. Whitespace is ignored. |
| `source` | yes | entity | Where the code was entered. |
| `target` | yes | entity | What it was used against. Any domain — a lock, a cover, an alarm panel. |

**Returns** (via `response_variable`):

```yaml
valid: true
user: "Alice"      # null when invalid
reason: null       # unknown_code | user_disabled | condition_not_met
```

A valid code fires `lock_code_manager_credential_used` and records on that user's `credential_used` event entity. An invalid code produces nothing — the response is the whole answer, so react to a rejection from the response rather than from an event.

> **No rate limiting, and no logging of attempts.** Brute-force defence belongs on the device. Don't wire this to untrusted input.

> **Keep the code out of your history.** A keypad that publishes entered codes to an entity puts a cleartext PIN in that entity's state, and the recorder keeps state history — exclude that entity in your `recorder:` config. Lock Code Manager only ever handles the entity *ID*, never publishes its state.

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
