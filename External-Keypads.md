# External Keypads and Code Readers

Lock Code Manager can check a code entered somewhere it doesn't control — an
ESPHome keypad, a Z-Wave alarm keypad, a Wiegand reader, an intercom — against the users, PINs and
conditions you already configured, and record that the credential was used.

Because the check runs against the same users driving your real locks, one PIN
and one schedule cover both. Disable a user and their code stops working at the
keypad too.

Lock Code Manager never opens anything. It answers, records, and fires an event;
what happens next is yours.

## A keypad-only setup needs no lock

Since **5.3.0**, a configuration can manage no locks at all. Create one, leave the
lock picker empty, and add your users and PINs as usual — credentials live in the
configuration, and `use_credential` checks against them. Nothing needs to stand in
for a lock you don't have.

Earlier versions required at least one lock, and the advice was to add a
[Virtual](https://github.com/twrecked/hass-virtual) lock as a placeholder. That is
no longer necessary. An existing entry set up that way keeps working; you can
remove the Virtual lock from it if it was only ever a placeholder.

## The action

```yaml
- action: lock_code_manager.use_credential
  data:
    config_entry_title: House Locks   # or config_entry_id
    code: "{{ entered_code }}"
    source: sensor.keypad_code        # where the code was entered
    target: lock.garage               # what it was used against
  response_variable: check
```

| Response | Value |
|---|---|
| `valid` | `true` / `false` |
| `user` | the user's name when valid, else `null` |
| `reason` | `unknown_code`, `user_disabled`, or `condition_not_met` when invalid |

`source` and `target` are both required and may be any entity — a cover, an
alarm panel, a switch, anything you associate the use with. If you have no natural
entity for one, a template entity works.

Naming the same entity as both is fine, and is what a lock reporting a code used
at its own keypad looks like.

`reason` distinguishes a real-but-inactive credential from an unknown one, and
the action does no rate limiting or logging — so don't wire it to untrusted
input.

## What a valid code produces

**The `lock_code_manager_credential_used` event**, always:

| Field | |
|---|---|
| `name` | the user |
| `config_entry_id`, `config_entry_title` | which configuration |
| `source` | where entered |
| `target` | what it was used against |
| `credential_type` | the kind of credential — `pin` today |
| `operation` | what the device did: `lock`, `unlock`, or `unknown` |

`use_credential` always reports `operation: unknown`: it was told a credential was
used, not what happened next, and Lock Code Manager never actuates anything.

The same event fires when one of your locks reports a code used at its own
keypad, so a single trigger covers both.

**The user's `credential_used` event entity**, always. It records every use of
that user's credential whatever the `target` was — a lock, a cover, an alarm
panel, or something Lock Code Manager knows nothing about. The entity stays
available even when every lock in the entry is unreachable, so a use reported
while the locks are down is not lost.

An invalid code produces nothing.

## Act on it

Import the **Credential Used** blueprint (see [[Blueprints]]): trigger on a
credential use, optionally filter by configuration, users, sources or targets,
and supply whatever actions you like — unlock a door, open a cover, start a
vacuum. Lock Code Manager needs to know nothing about what you're driving.

By hand:

```yaml
automation:
  - alias: "Garage: open on a valid keypad code"
    triggers:
      - trigger: event
        event_type: lock_code_manager_credential_used
        event_data:
          source: sensor.keypad_code
    actions:
      - action: cover.open_cover
        target: {entity_id: cover.garage_door}
```

## Security: keep the code out of your history

A keypad that publishes entered codes to an entity puts a cleartext PIN in that
entity's state, and the recorder keeps state history. Exclude it:

```yaml
recorder:
  exclude:
    entities:
      - sensor.keypad_code
```

Lock Code Manager never publishes that entity's state — only its entity ID. The
recorder is the one place it can't help, because the entity belongs to the
integration that publishes it.

Recipe 2 below avoids the entity entirely, which is the most private option.

A keypad that sends codes as events instead, such as a Z-Wave keypad (recipe 5),
puts the code in the event, and the recorder keeps events too. See that recipe for
how to exclude it.

---

# Recipes

### 1. Keypad entity → validate → open

On the device, publish the code and clear it (clearing is what lets the same
code be entered twice in a row):

```yaml
key_collector:
  - id: pin_collector
    source_id: keypad
    min_length: 4
    max_length: 8
    end_keys: "#"
    end_key_required: true
    on_result:
      - text_sensor.template.publish:
          id: keypad_code
          state: !lambda 'return x;'
      - delay: 1s
      - text_sensor.template.publish: {id: keypad_code, state: ""}
```

In Home Assistant:

```yaml
automation:
  - alias: "Garage: check keypad codes"
    triggers:
      - trigger: state
        entity_id: sensor.keypad_code
        not_to: [unknown, unavailable, ""]
    actions:
      - action: lock_code_manager.use_credential
        data:
          config_entry_title: House Locks
          code: "{{ trigger.to_state.state }}"
          source: sensor.keypad_code
          target: lock.garage
        response_variable: check
      - if: "{{ check.valid }}"
        then:
          - action: cover.open_cover
            target: {entity_id: cover.garage_door}
```

> `not_to: [unknown, unavailable, ""]` is **not optional** — without it, a Wi-Fi
> reconnect that republishes the device's last value runs this with nobody at the
> keypad.

### 2. Let the keypad ask for itself

ESPHome 2025.10+ can capture an action's response, so the device decides locally
and the code never becomes an entity state at all.

```yaml
    on_result:
      - homeassistant.action:
          action: lock_code_manager.use_credential
          data_template:
            config_entry_title: House Locks
            code: "{{ entered }}"
            source: binary_sensor.garage_keypad_status
            target: lock.garage
          variables:
            entered: !lambda 'return x;'
          capture_response: true
          on_success:
            - if:
                condition:
                  lambda: 'return response["valid"].as<bool>();'
                then:
                  - switch.turn_on: garage_relay
                  - rtttl.play: "ok:d=4,o=5,b=100:c6"
                else:
                  - rtttl.play: "no:d=4,o=5,b=100:c4,c4"
```

`source` still has to name an entity — any entity belonging to the keypad will
do.

### 3. Different feedback per rejection reason

```yaml
      - choose:
          - conditions: "{{ check.valid }}"
            sequence:
              - action: tts.speak
                data: {message: "Welcome, {{ check.user }}."}
          - conditions: "{{ check.reason == 'condition_not_met' }}"
            sequence:
              - action: tts.speak
                data: {message: "That code isn't valid right now."}
          - conditions: "{{ check.reason == 'user_disabled' }}"
            sequence:
              - action: tts.speak
                data: {message: "That code has been turned off."}
        default:
          - action: tts.speak
            data: {message: "Code not recognized."}
```

### 4. A device that fires an event instead of publishing state

```yaml
    on_result:
      - homeassistant.event:
          event: esphome.keypad_code_entered   # must start with "esphome."
          data_template:
            code: "{{ entered }}"
          variables:
            entered: !lambda 'return x;'
```

Trigger on `esphome.keypad_code_entered` and pass
`trigger.event.data.code` to the action.

### 5. A Z-Wave alarm keypad (Ring Alarm Keypad v2) arming Alarmo

Z-Wave keypads like the Ring Alarm Keypad v2 store no codes. Each time someone
enters a code and presses a button, the keypad sends it to Home Assistant as a
`zwave_js_notification` event from the Entry Control command class (111). The
code is in `event_data` and the button is in `event_type`. That makes the keypad a
code source like any other: Lock Code Manager checks the code, and your automation
arms or disarms the alarm.

The event types for the Ring Alarm Keypad v2's buttons, from
[a Ring keypad user's testing](https://community.home-assistant.io/t/ring-alarm-keypad-v2-home-assistant-z-wave-control-feedback-leds-and-display-wake/1025481)
and node-zwave-js's Entry Control event types:

| `event_type` | Button |
|---|---|
| `2` | Enter (a code submitted on its own) |
| `3` | Disarm |
| `5` | Away |
| `6` | Home |

Other Entry Control keypads may send different event types. To check yours, open
**Developer tools → Events**, listen to `zwave_js_notification`, and press the
buttons.

The automation below uses [Alarmo](https://github.com/nielsfaber/alarmo), but any
alarm panel's arm and disarm actions work the same way. Replace the device ID with
your keypad's (it's in the URL of the keypad's device page), and use any entity
that belongs to the keypad as `source`:

```yaml
automation:
  - alias: "Ring keypad: arm and disarm Alarmo"
    mode: queued
    triggers:
      - trigger: event
        event_type: zwave_js_notification
        event_data:
          command_class: 111
          device_id: your_keypad_device_id
    conditions:
      - "{{ trigger.event.data.event_type in [3, 5, 6] }}"
      - "{{ trigger.event.data.event_data is string
            and trigger.event.data.event_data | length > 0 }}"
    actions:
      - action: lock_code_manager.use_credential
        data:
          config_entry_title: House Locks
          code: "{{ trigger.event.data.event_data }}"
          source: sensor.ring_keypad_battery_level
          target: alarm_control_panel.alarmo
        response_variable: check
      - if: "{{ check.valid }}"
        then:
          - choose:
              - conditions: "{{ trigger.event.data.event_type == 3 }}"
                sequence:
                  - action: alarmo.disarm
                    data: {entity_id: alarm_control_panel.alarmo}
              - conditions: "{{ trigger.event.data.event_type == 5 }}"
                sequence:
                  - action: alarmo.arm
                    data: {entity_id: alarm_control_panel.alarmo, mode: away}
              - conditions: "{{ trigger.event.data.event_type == 6 }}"
                sequence:
                  - action: alarmo.arm
                    data: {entity_id: alarm_control_panel.alarmo, mode: home}
```

With two keypads, add the second keypad's device ID as another trigger. Both then
check against the same users, so there is nothing to keep in sync between them.

**Let Lock Code Manager decide who gets in.** Alarmo checks codes against its own
users, so for it to accept an arm or disarm that Lock Code Manager already
approved, turn off **Require code for disarming** (and **Require code for arming**,
if it's on) in Alarmo's **Codes** settings. Two things to know about that:

- Alarmo then disarms without a code from anywhere, including its own dashboard
  card, so anyone who can use your dashboards can disarm it.
- Alarmo's per-user rules (who may arm or disarm, which areas) and its record of
  who changed the state no longer apply. Use Lock Code Manager's users and
  conditions to control who may use the keypad, `check.user` in the automation if
  some users should only arm, and the `lock_code_manager_credential_used` event for
  who did it.

**Keypad feedback.** The keypad's spoken confirmations and lights are set
separately through the Indicator command class; Lock Code Manager doesn't send
them. The community thread above shows how, and adding that step after the
`choose` gives the keypad its confirmation.

**Keep the code out of your history.** The code travels in the
`zwave_js_notification` event, and the recorder keeps events. To stop that:

```yaml
recorder:
  exclude:
    event_types:
      - zwave_js_notification
```

This drops every Z-Wave notification event from history, not just the keypad's.

---

## Things to know

**PIN length is set by your strictest lock.** Every user's PIN must satisfy every
lock in the entry, so make `key_collector`'s bounds agree. A configuration with no
locks has nothing imposing a length, so any code your keypad can send will do.

**Whitespace is ignored** on both stored PINs and submitted codes.

**Codes are matched as text** — nothing requires digits, though PINs are what
this is designed for.

**No rate limiting.** Brute-force defence belongs on the device; a keypad that
ignores input after several failures never troubles Home Assistant.

## See also

- [[Services and Actions]] · [[Blueprints]] · [[Virtual integration|Virtual-integration]]
