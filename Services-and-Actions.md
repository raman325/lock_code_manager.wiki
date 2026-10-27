# Services and Actions

Lock Code Manager registers twelve services (now called **actions** in modern Home Assistant). Nine act on a lock or a config entry directly; three return data (a validity answer, a generated PIN, a deobfuscated log).

The actions that concern one person address them **by name**. That is deliberate: entity IDs are derived from the name, so an automation holding one breaks when somebody is renamed — and a slot number is worse, because it stays valid and comes to address whoever occupies that slot next.

| Action | What it does |
|---|---|
| [`lock_code_manager.add_user`](#add_user) | Add one or more people to a config entry, on slot numbers chosen by reading the locks. |
| [`lock_code_manager.delete_user`](#delete_user) | Remove one or more people, clearing their credentials from the locks by default. |
| [`lock_code_manager.set_credential`](#set_credential) | Set one of a person's credentials, stored in the configuration and synced to every lock. |
| [`lock_code_manager.clear_credential`](#clear_credential) | Remove one of a person's credentials, and disable them. |
| [`lock_code_manager.enable_user`](#enable_user) | Turn a person on, so their credential is written to the locks. |
| [`lock_code_manager.disable_user`](#disable_user) | Turn a person off, keeping their credential in the configuration. |
| [`lock_code_manager.set_condition`](#set_condition) | Attach a condition entity (calendar, schedule, etc.) to a person. |
| [`lock_code_manager.clear_condition`](#clear_condition) | Remove a person's condition entity. |
| [`lock_code_manager.use_credential`](#use_credential) | Check a code entered outside Home Assistant's reach against a config entry's users, and record the use. |
| [`lock_code_manager.hard_refresh_usercodes`](#hard_refresh_usercodes) | Re-read every slot on a lock, bypassing any cache. |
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
| `name` | yes | string | The person's name. Must be unique within the entry — and within the call. |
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

Set one of a person's credentials in a config entry. It addresses the **user**, and the credential lands in the configuration — so it is synced to every lock in the entry and managed like any other, rather than looking like a code somebody programmed by hand.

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

## hard_refresh_usercodes

Re-read every slot on the lock, past any cache the lock's integration keeps — including slots LCM does not manage. Useful when a code was set or cleared outside of LCM (at the keypad, in the lock maker's app, or by another automation) and you want LCM and the [lock codes card](Custom-Cards#lock-codes-card-customlcm-lock-codes) to see it now. It also wakes up a lock LCM has been backing off from.

The refresh runs in the lock's turn, after anything LCM is already doing on that lock.

| Field | Required | Type | Description |
|---|---|---|---|
| `entity_id` (target) | yes | lock entity | One or more lock entities to refresh. |
| `forget_reporting` | no | bool | Defaults to `false`. Forget that this lock has reported a code, then read it again. See below. |

**Errors:** `ServiceValidationError` if none of the targeted locks is managed by LCM. `HomeAssistantError` listing each lock that failed to refresh.

```yaml
action: lock_code_manager.hard_refresh_usercodes
target:
  entity_id: lock.front_door
```

### forget_reporting

Some locks can't report which codes they hold (see [[Adding and Removing Locks|Adding-and-Removing-Locks#locks-that-cant-report-their-codes]]). LCM remembers, across restarts, whether a lock has ever reported a code; a lock that has is treated as able to report, so a slot it then can't describe counts as taken. If a lock that can't report was mistaken for one that can, new users can't be placed on it. `forget_reporting: true` resets that.

> **⚠️ Only use it on a lock that really can't report its codes.** On a lock that does report its free slots, LCM may place a new user over a code set at the keypad until the lock reports a code again.

```yaml
action: lock_code_manager.hard_refresh_usercodes
target:
  entity_id: lock.garage_side_door
data:
  forget_reporting: true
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

Return a cryptographically random PIN (sourced from `secrets.randbelow`) that passes a safety filter. **This action does not write to any lock** — it just returns a PIN string in the response. Pair it with [`set_credential`](#set_credential) or with a user's PIN text entity to actually use the value.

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
- action: lock_code_manager.generate_pin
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

LCM never logs raw PINs — instead it logs `pin#xxxxxxxx` tokens via `mask_pin()`, a deterministic CRC32 over the HA instance ID, slot number, and PIN. The same PIN in the same slot gives the same token on every lock; a different slot or a different HA instance gives a different one. That's enough to share logs without leaking PINs, but it also means *you* can't quickly tell which slot a given log line refers to. This action takes pasted log text and substitutes any token that resolves to a currently-configured PIN.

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
    2026-06-04 11:32:36.123 DEBUG (MainThread) [custom_components.lock_code_manager.ha.adapter] Setting usercode on lock.front_door slot 1 (pin=pin#5183eb6b, source=sync)
response_variable: result
```

```yaml
# In result.deobfuscated_text:
=== BEGIN DEOBFUSCATED — DO NOT SHARE ===
2026-06-04 11:32:36.123 DEBUG (MainThread) [custom_components.lock_code_manager.ha.adapter] Setting usercode on lock.front_door slot 1 (pin=1234, source=sync)
=== END DEOBFUSCATED ===
```

**Security note:** `mask_pin()` uses CRC32, not a cryptographic hash. Someone with the salt format (which is in this codebase) can already brute-force a 4–8 digit PIN against a single token in milliseconds. This service does not weaken the masking — it only provides a convenient inverse for the legitimate user. Treat masked logs as *redaction for casual sharing*, not as security.

---

## Removed in 6.0

These actions addressed a lock slot instead of a person, and are gone. An automation or script that still calls one fails with an unknown-action error.

| Removed | Use instead |
|---|---|
| `lock_code_manager.set_usercode` | [`set_credential`](#set_credential) |
| `lock_code_manager.clear_usercode` | [`clear_credential`](#clear_credential) |
| `lock_code_manager.set_slot_condition` | [`set_condition`](#set_condition) |
| `lock_code_manager.clear_slot_condition` | [`clear_condition`](#clear_condition) |

The replacements take the config entry and the person's `name` where the old ones took a lock and a slot number. `set_credential` stores the credential in the configuration and syncs it to every lock in the entry, where `set_usercode` wrote one lock and was undone by the next sync.

---

## Actions vs. provider methods

If you're reading source code or contributing a new provider, note that the actions documented here are user-facing and registered on the `lock_code_manager` domain. They are distinct from the **provider methods** (`async_set_credential`, `async_delete_credential`, and the rest) that subclasses of `BaseLock` implement to talk to specific lock integrations. See [[Adding a Provider|Adding-a-Provider]] and [[Provider State Management|Provider-State-Management]] for the provider-side API.
