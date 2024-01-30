If you decide to use the UI option when configuring Lock Code Manager, the UI will step you through the configuration. If you decide to use the YAML approach, refer to the following format:

```yaml
1:  # slot number is the top level key
  name: fake_name  # this is optional but assigns a friendly name to the slot which will be used in the events
  pin: 1234  # this is optional if the slot is disabled using the enabled switch, but if you attempt to enable it, you will need to set this first
  enabled: true  # defaults to true, set to false to disable the PIN
  calendar: calendar.my_local_calendar  # this is optional. If excluded, the integration will not use a calendar to manage this slot. If provided, it needs to be a valid calendar entity ID.
  number_of_uses: 15  # this is optional. If excluded, the integration will not track the number of uses for a slot. If provided, it needs to be a positive number > 0.
2:  # bare minimum config for a slot
  enabled: false
```