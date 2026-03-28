# Blueprints

Lock Code Manager provides Home Assistant blueprints for common automation patterns. Import them using the buttons below, or copy the YAML files from the [`blueprints/`](https://github.com/raman325/lock_code_manager/tree/main/blueprints) directory in the repository.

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

> **Tip:** This blueprint provides an `input_number`-based alternative to the built-in [[Number of Uses|Using-"Number-of-Uses"]] feature. Use this if you want external visibility into the remaining count or need to programmatically reset it.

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
