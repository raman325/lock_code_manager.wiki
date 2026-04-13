If you decide to use the UI option when configuring Lock Code Manager, the UI will step you through the configuration. If you decide to use the YAML approach, refer to the following format:

```yaml
1:  # slot number is the top level key
  name: fake_name  # this is optional but assigns a friendly name to the slot which will be used in the events
  pin: "1234"  # this is optional if the slot is disabled using the enabled switch, but if you attempt to enable it, you will need to set this first. Be sure to use quotes!
  enabled: true  # this is optional and defaults to true, set to false to disable the PIN
  entity_id: calendar.my_local_calendar  # optional condition entity - see "Using Condition Entities" in wiki
  number_of_uses: 15  # this is optional. If excluded, the integration will not track the number of uses for a slot. If provided, it needs to be a positive number > 0.
2:  # bare minimum config for a slot
  enabled: false
3:  # This will cause an error because you need to have a PIN defined if the slot is enabled.
  enabled: true
4: null  # The equivalent of slot 3
```

> **Note (v1.0.0+):** The `calendar` key has been renamed to `entity_id` and now supports additional entity types beyond calendars. See [[Using Condition Entities|Using-Condition-Entities]] for details. Existing configurations using `calendar` will be automatically migrated.

## Dashboard Configuration

The LCM dashboard strategy supports additional properties for customizing the UI. The `condition_helpers` property lets you display helper entity controls (such as `input_datetime` pickers) inline within slot cards. See [[Displaying Condition Helper Controls Inline|Using-Condition-Entities#displaying-condition-helper-controls-inline]] for configuration examples at the dashboard, view, and card levels.

| Key | Type | Description |
|-----|------|-------------|
| `condition_helpers` | map | Maps config entry IDs (dashboard level) or slot numbers (view/card level) to lists of helper entity IDs to display inline in the slot card. |
