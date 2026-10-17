# UI Strategies

Strategies are Lovelace generators: you write a small block of YAML, and Home Assistant calls into Lock Code Manager at render time to produce the views, sections, and cards. The strategy reads your LCM config entries directly, so it stays in sync as users and locks are added or removed without you having to edit the dashboard.

> **Changed in 5.0.** The generated dashboard is user-centric: it produces
> [user cards](Custom-Cards#user-card-customlcm-user) rather than slot cards,
> and adds an [Add user card](Custom-Cards#add-user-card-customlcm-add-user)
> in its own section between the users and the locks. The strategy *type*
> names below are unchanged, and so are the option names — including
> `use_slot_cards`, which still selects the modern card over the legacy
> entities-card layout. See [[Upgrading to 5.0|Upgrading-to-5.0]].

LCM ships **four** strategies, all under the `custom:lock-code-manager*` family. They differ in **what scope of your LCM data** they render:

| Strategy | Scope | Output |
|---|---|---|
| [Dashboard strategy](#dashboard-strategy) | The **entire integration** — every LCM config entry it discovers | A full dashboard: one view per config entry, plus an optional *User Codes* view aggregating every lock |
| [View strategy](#view-strategy) | A **single config entry** | One view containing user cards (and optionally lock-codes cards) for that entry |
| [Slot section strategy](#slot-section-strategy) | A **single slot** in a single config entry | One slot card inside a `sections`-type view |
| [Lock section strategy](#lock-section-strategy) | A **single lock entity** | One lock-codes card inside a `sections`-type view |

In practical terms: pick the dashboard strategy if you want LCM to own a whole dashboard end-to-end. Pick the view strategy if you have multiple config entries (e.g. one for *House*, one for *Guest cottage*) but only want one of them on a particular dashboard. Pick the section strategies for surgical placement alongside non-LCM cards.

For the user-facing decision guide, see [[Add a UI for lock code management|Add-a-UI-for-lock-code-management]].

---

## Dashboard strategy

**Type:** `custom:lock-code-manager`

Generates a complete dashboard:

- One view per LCM config entry (user cards stacked, then an Add user card, optionally followed by lock-codes cards).
- An optional **User Codes** view containing one lock-codes card per managed lock.

```yaml
strategy:
  type: custom:lock-code-manager
```

> **HA 2026.5+:** the dashboard strategy registers itself with Home Assistant's dashboard picker, so you can also add it from **Settings → Dashboards → Add Dashboard** by selecting **Lock Code Manager** from the strategy list. That picker uses default options — drop into the Raw configuration editor with the YAML above to customize them. See [[Add a UI for lock code management|Add-a-UI-for-lock-code-management#quick-start-dashboard-strategy]].

### Dashboard strategy options

| Option | Type | Default | Description |
|---|---|---|---|
| `code_display` | `masked` \| `unmasked` \| `masked_with_reveal` | `masked_with_reveal` | Code-display mode applied to every user card and lock-codes card. See [[Custom Cards#code-display-modes\|Custom-Cards#code-display-modes]]. |
| `use_slot_cards` | bool | `true` | Use the modern user card. Set `false` for the pre-2.0 entities-card layout (see [Legacy mode](#legacy-mode)). |
| `show_conditions` | bool | `true` | Show the *Conditions* section in user cards. |
| `show_lock_status` | bool | `true` | Show the *Lock status* section in user cards. |
| `show_code_sensors` | bool | `true` | Includes per-lock code sensors in the generated dashboard. In the modern layout this is a no-op (the user card no longer renders per-lock codes); still consumed by the legacy `use_slot_cards: false` entities-card layout. Accepted for backward compatibility either way. |
| `show_lock_sync` | bool | `true` | Within *Lock status*, show per-lock sync state (synced, out of sync, syncing, suspended). |
| `collapsed_sections` | array of `condition` \| `conditions` \| `lock_status` | `[]` | Sections that start collapsed in user cards. (Both `condition` and `conditions` are accepted for the conditions section.) |
| `show_per_configuration_lock_cards` | bool | `true` | Append lock-codes cards to each per-config-entry view. |
| `show_all_lock_cards_view` | bool | `true` | Add the *User Codes* view that shows every lock's full code list. |
| `condition_helpers` | `Record<config_entry_id, Record<slot_num, entity_id[]>>` | none | Extra helper entity IDs (toggles, schedules, etc.) shown alongside the configured condition entity inside the user card. Lets users flip helpers from the dashboard without editing the user. |

### Deprecated dashboard options

These still work as backward-compatibility aliases but should be replaced:

| Deprecated | Use instead |
|---|---|
| `include_code_slot_sensors` | `show_code_sensors` |
| `include_in_sync_sensors` | `show_lock_sync` |
| `code_data_view_code_display` | `code_display` |
| `show_all_codes_for_locks` | `show_all_lock_cards_view` and/or `show_per_configuration_lock_cards` |

### Example

```yaml
strategy:
  type: custom:lock-code-manager
  code_display: masked_with_reveal
  show_all_lock_cards_view: true
  show_per_configuration_lock_cards: false
  collapsed_sections:
    - lock_status
  condition_helpers:
    01HZK9X4GR3PQ8YFAB6V0CZ7TM:
      4: [input_boolean.guest_arrived, schedule.guest_quiet_hours]
```

---

## View strategy

**Type:** `custom:lock-code-manager` (in a `views[].strategy` slot)

Generates a single view for **one** config entry. Use this to add LCM into a dashboard you already maintain.

```yaml
views:
  - strategy:
      type: custom:lock-code-manager
      config_entry_title: House Locks
    icon: mdi:lock-smart
    title: Lock Codes
```

### View strategy options

Either `config_entry_id` *or* `config_entry_title` is required — not both.

| Option | Type | Default | Description |
|---|---|---|---|
| `config_entry_id` | string | — | LCM config entry ID. Use this for stability across renames. |
| `config_entry_title` | string | — | LCM config entry title. Convenient for hand-edited YAML. |
| `code_display` | `masked` \| `unmasked` \| `masked_with_reveal` | `masked_with_reveal` | Code-display mode for every card the view emits. |
| `use_slot_cards` | bool | `true` | Use the modern user card vs. legacy entities cards. |
| `show_conditions` | bool | `true` | Show the *Conditions* section in slot cards. |
| `show_lock_status` | bool | `true` | Show the *Lock status* section in slot cards. |
| `show_code_sensors` | bool | `true` | No-op in the modern slot-card layout; consumed by the legacy `use_slot_cards: false` entities-card layout. Accepted for backward compatibility. |
| `show_lock_sync` | bool | `true` | Show per-lock sync state inside *Lock status*. |
| `collapsed_sections` | array of `condition` \| `conditions` \| `lock_status` | `[]` | Sections that start collapsed. |
| `show_lock_cards` | bool | `true` | Append lock-codes cards below the slot cards. |
| `condition_helpers` | `Record<slot_num, entity_id[]>` | none | Extra helper entity IDs to surface in each slot card, keyed by slot number. |

### Deprecated view options

| Deprecated | Use instead |
|---|---|
| `include_code_slot_sensors` | `show_code_sensors` |
| `include_in_sync_sensors` | `show_lock_sync` |
| `code_data_view_code_display` | `code_display` |
| `show_all_codes_for_locks` | `show_lock_cards` |

---

## Section strategies

For dashboards using `type: sections` views, LCM provides two strategies that each emit a **single card** inside a grid section. They're a thin wrapper over the corresponding [custom card](Custom-Cards) — useful when you want strategy-style auto-resolution of types but in a hand-built sections layout. If you'd rather just place the cards directly, use them from [[Custom Cards|Custom-Cards]].

### Slot section strategy

**Type:** `custom:lock-code-manager-slot`

Renders a single [user card](Custom-Cards#user-card-customlcm-user). Identify the user with `user_entity_id`, `name`, or (deprecated) `slot`; if more than one is given, `user_entity_id` wins, then `name`.

| Option | Type | Default | Description |
|---|---|---|---|
| `config_entry_id` | string | — *(required)* | LCM config entry the user belongs to. |
| `user_entity_id` | string | — | An entity belonging to the user to display. Survives renames. Give this, `name`, or (deprecated) `slot`. |
| `name` | string | — | The user to display, matched ignoring case and punctuation. |
| `slot` | int | — | *Deprecated.* The user's slot number. Still accepted; prefer `user_entity_id` or `name`. |
| `code_display` | `masked` \| `unmasked` \| `masked_with_reveal` | `masked_with_reveal` | Code-display mode. |
| `use_slot_cards` | bool | `true` | Use the modern slot card vs. legacy entities card. |
| `show_conditions` | bool | `true` | Show the *Conditions* section. |
| `show_lock_status` | bool | `true` | Show the *Lock status* section. |
| `show_code_sensors` | bool | `true` | *Deprecated.* No longer rendered by the slot card; accepted for backward compatibility. |
| `show_lock_sync` | bool | `true` | Show per-lock sync state inside *Lock status*. |
| `show_lock_count` | bool | `true` | Show the lock-count badge in the card header. |
| `collapsed_sections` | array of `condition` \| `conditions` \| `lock_status` | `[]` | Sections that start collapsed. |
| `condition_helpers` | array of entity IDs | none | Extra helper entities surfaced inside the slot card. |

```yaml
views:
  - type: sections
    title: Lock Codes
    sections:
      - strategy:
          type: custom:lock-code-manager-slot
          config_entry_id: 01HZK9X4GR3PQ8YFAB6V0CZ7TM
          name: Raman
      - strategy:
          type: custom:lock-code-manager-slot
          config_entry_id: 01HZK9X4GR3PQ8YFAB6V0CZ7TM
          user_entity_id: switch.all_locks_guest_enabled
          collapsed_sections: [lock_status]
```

### Lock section strategy

**Type:** `custom:lock-code-manager-lock`

Renders a single lock-codes card.

| Option | Type | Default | Description |
|---|---|---|---|
| `lock_entity_id` | lock entity | — *(required)* | The lock to display codes for. |
| `code_display` | `masked` \| `unmasked` \| `masked_with_reveal` | `masked_with_reveal` | Code-display mode. |

```yaml
views:
  - type: sections
    title: All Lock Codes
    sections:
      - strategy:
          type: custom:lock-code-manager-lock
          lock_entity_id: lock.front_door
          code_display: masked
      - strategy:
          type: custom:lock-code-manager-lock
          lock_entity_id: lock.back_door
```

---

## Legacy mode

Setting `use_slot_cards: false` on the dashboard, view, or slot-section strategy falls back to the pre-2.0 layout, which uses Home Assistant's stock entities cards instead of the modern slot card. This exists for users who hand-customized the old layout and aren't ready to migrate.

```yaml
strategy:
  type: custom:lock-code-manager
  use_slot_cards: false
  show_code_sensors: true
```

> **Recommended add-on:** install the [fold-entity-row](https://github.com/thomasloven/lovelace-fold-entity-row) custom card. The legacy layout looks much cleaner with collapsible related-entity rows.

Legacy mode receives bug fixes but no new features — `condition_helpers`, `show_lock_count`, and the modern sync-status display are slot-card-only.
