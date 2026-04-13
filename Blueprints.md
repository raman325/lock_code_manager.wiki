# Blueprints

Lock Code Manager provides Home Assistant blueprints for advanced automation use cases. These blueprints let you build custom workflows on top of LCM without modifying the integration itself.

Import them using the buttons below, or copy the YAML files from the [`blueprints/`](https://github.com/raman325/lock_code_manager/tree/main/blueprints) directory in the repository.

## Slot Usage Limiter

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Framan325%2Flock_code_manager%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Flock_code_manager%2Fslot_usage_limiter.yaml)

**Type:** Automation

Decrements an `input_number` helper each time a code slot PIN is used. When the counter reaches 0, the slot is automatically disabled. Optionally resets the counter when the slot is re-enabled.

### Setup

1. Create an `input_number` helper (Settings → Devices & Services → Helpers) with min=0, max=your desired limit, and step=1.
2. Import this blueprint using the button above.
3. Create a new automation from the blueprint and configure it with your LCM config entry, slot number, and the helper you created.

### Inputs

| Input | Description | Default |
|-------|-------------|---------|
| **Lock Code Manager config entry** | The LCM config entry that manages your lock(s). | *(required)* |
| **Code slot number** | The code slot number to monitor (1–999). | *(required)* |
| **Uses counter** | An `input_number` helper that tracks remaining uses. | *(required)* |
| **Initial uses on re-enable** | When > 0, the counter resets to this value each time the slot is re-enabled. Set to 0 to disable auto-reset. | `0` |

> **Note:** This blueprint replaces the built-in [[Number of Uses|Using-"Number-of-Uses"]] feature with an `input_number`-based approach. It provides external visibility into the remaining count and allows programmatic reset via automations or the UI.

---

## Calendar Condition

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Framan325%2Flock_code_manager%2Fblob%2Fmain%2Fblueprints%2Ftemplate%2Flock_code_manager%2Fcalendar_condition.yaml)

**Type:** Template (binary sensor)

Creates a binary sensor that turns ON when a calendar event is active and an optional condition template is truthy. Assign the resulting binary sensor as the [[condition entity|Using-Condition-Entities]] for a Lock Code Manager code slot.

### Setup

1. Import this blueprint using the button above.
2. Configure it with your LCM config entry, slot number, calendar entity, and optionally a condition template.
3. The blueprint creates a binary sensor — assign it as the condition entity for your code slot.

### Inputs

| Input | Description | Default |
|-------|-------------|---------|
| **Lock Code Manager config entry** | The LCM config entry that manages your lock(s). | *(required)* |
| **Slot number** | The code slot number. Can be a static number or a Jinja2 template using calendar event attributes. | *(required)* |
| **Calendar entity** | The calendar entity whose events control this condition. | *(required)* |
| **Condition template** | A Jinja2 template that must evaluate to truthy for the sensor to turn ON (in addition to the calendar being active). | `{{ true }}` |

### Available Template Variables

Your condition template can use these variables:

| Variable | Description |
|----------|-------------|
| `message` | Calendar event summary/title |
| `description` | Calendar event description |
| `location` | Calendar event location |
| `start_time` | Event start time |
| `end_time` | Event end time |
| `all_day` | Whether the event is an all-day event |
| `slot_number` | The resolved slot number |
| `config_entry_title` | The LCM config entry title |
| `name_state` | The current name of the code slot |
| `lock_entity_ids` | List of lock entity IDs managed by this slot |

### Example Condition Templates

- Allow when event title contains "Guest": `{{ 'Guest' in message }}`
- Allow only for a specific lock: `{{ 'lock.front_door' in lock_entity_ids }}`

> **Note:** The condition template and calendar attributes are evaluated when the sensor is first loaded and when Home Assistant reloads template entities. For the default `{{ true }}`, the sensor dynamically tracks the calendar on/off state. For conditions that reference event attributes, reload template entities after calendar event changes to re-evaluate.

---

## Calendar PIN Setter

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Framan325%2Flock_code_manager%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Flock_code_manager%2Fcalendar_pin_setter.yaml)

**Type:** Automation

Extracts a PIN from calendar event attributes using a user-provided template and sets it on a Lock Code Manager code slot. Optionally clears the PIN when the calendar event ends.

### Setup

1. Import this blueprint using the button above.
2. Create a new automation from the blueprint and configure it with your LCM config entry, calendar entity, slot number, and a PIN template.
3. When a calendar event starts, the PIN is extracted and set on the slot. When it ends (if enabled), the PIN is cleared.

### Inputs

| Input | Description | Default |
|-------|-------------|---------|
| **Lock Code Manager config entry** | The LCM config entry that manages your lock(s). | *(required)* |
| **Slot number** | The code slot number. Can be a static number or a Jinja2 template using calendar event attributes. | *(required)* |
| **Calendar entity** | The calendar entity whose events provide PIN codes. | *(required)* |
| **PIN template** | A Jinja2 template that extracts a PIN from calendar event attributes. Must evaluate to a non-empty string. | *(required)* |
| **Clear PIN when event ends** | When enabled, the PIN is cleared when the calendar event ends. | `true` |

### Available Template Variables

Your PIN and slot number templates can use these variables:

| Variable | Description |
|----------|-------------|
| `message` | Calendar event summary/title |
| `description` | Calendar event description |
| `location` | Calendar event location |
| `start_time` | Event start time |
| `end_time` | Event end time |
| `all_day` | Whether the event is an all-day event |

### Example PIN Templates

- Extract a 4-digit PIN from description: `{{ description | regex_findall('\b\d{4}\b') | first | default('') }}`
- Use the first 4 characters of the event title: `{{ message[:4] if message | length >= 4 else '' }}`

---

## Combining Blueprints and Condition Logic

These blueprints can be combined with each other and with Home Assistant's built-in features for more advanced workflows. Each blueprint controls a different aspect of the same slot independently.

### Example: Calendar access with usage limit

Give a cleaning crew a code that's only active during scheduled times and expires after a set number of uses:

1. **Calendar Condition** — Create a binary sensor from your cleaning schedule calendar. Assign it as the condition entity for slot 3. The code is only active during scheduled cleaning events.
2. **Slot Usage Limiter** — Set up a usage counter for slot 3 with a limit of 5 uses and auto-reset on re-enable.

How it works:
- When a cleaning event starts, the calendar condition turns ON → LCM activates the code on the lock
- Each time the code is used, the usage limiter decrements the counter
- If the crew uses the code 5 times, the slot is disabled (even during an active event)
- When the event ends, the calendar condition turns OFF → LCM clears the code
- Next event: the slot is re-enabled → counter resets to 5

### Example: Dynamic guest codes from a booking calendar

Combine all three blueprints for a fully automated guest access system:

1. **Calendar Condition** on slot 3 → code only active during the booking
2. **Calendar PIN Setter** on slot 3 → PIN extracted from the booking description (e.g. "Check-in code: 5678")
3. **Slot Usage Limiter** on slot 3 → max 10 uses during the stay

### Combining conditions with groups

LCM's condition entity accepts any `binary_sensor`. Use Home Assistant's [Group](https://www.home-assistant.io/integrations/group/) integration to combine multiple conditions into one:

- Create a **group** of binary sensors (e.g. calendar condition + presence sensor)
- The group turns ON when **all** members are ON (default) or **any** member is ON
- Assign the group entity as the condition entity for the slot

**Example:** Code active only during a calendar event AND when the home is in "away" mode:
1. Calendar Condition → `binary_sensor.guest_calendar_active`
2. Template sensor → `binary_sensor.home_is_away` (based on alarm state)
3. Group → `binary_sensor.guest_access_conditions` (all must be ON)
4. Assign the group as the slot's condition entity

### Using templates for custom logic

For logic that doesn't fit neatly into blueprints or groups, create a [Template binary sensor](https://www.home-assistant.io/integrations/template/) and assign it as the condition entity:

```yaml
template:
  - binary_sensor:
      - name: "Slot 3 Active"
        state: >
          {{ is_state('calendar.guest_bookings', 'on')
             and states('input_number.guest_uses') | int > 0
             and is_state('alarm_control_panel.home', 'armed_away') }}
```

This gives full Jinja2 flexibility for combining any Home Assistant states into a single condition.
