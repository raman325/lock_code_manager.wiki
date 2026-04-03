# Z-Wave Integration

Lock Code Manager supports Z-Wave locks via the [Z-Wave JS](https://www.home-assistant.io/integrations/zwave_js/) integration in Home Assistant.

## How It Works

Z-Wave locks store PIN codes in numbered user code slots. Lock Code Manager reads, sets, and clears these codes via the Z-Wave JS driver. Most Z-Wave locks support push updates — when a code is used or changed, the lock notifies Home Assistant immediately.

Some Z-Wave locks mask PIN codes (returning `****` instead of the actual value). Lock Code Manager handles this transparently — masked codes are treated as "occupied but unreadable" and the configured PIN is shown in the sensor display.

## Requirements

- The [Z-Wave JS](https://www.home-assistant.io/integrations/zwave_js/) integration configured in Home Assistant
- A Z-Wave lock with user code support

## Supported Operations

| Operation | Supported | Notes |
|-----------|-----------|-------|
| Set PIN | Yes | Via Z-Wave JS `set_lock_usercode` service |
| Clear PIN | Yes | Via Z-Wave JS `clear_lock_usercode` service |
| Read PIN | Varies | Some locks return actual PINs, others mask them |
| Push updates | Yes | Real-time notifications for code changes and usage |
| Code slot events | Yes | Reports which code was used to unlock |

## Features

- **Push updates**: Code changes and lock operations are reported in real time (no polling delay)
- **Code slot events**: The `pin_used` event entity fires when a specific code is used, enabling automations like the Slot Usage Limiter blueprint
- **Duplicate code detection**: Detects when a lock rejects a code because it duplicates an existing one
- **Drift detection**: Periodically verifies codes on the lock match the configured values

## Limitations

- **Masked PINs**: Some Z-Wave locks (e.g. certain Schlage models via Z-Wave) mask PIN values. Lock Code Manager cannot read the actual PIN back but handles sync correctly.
- **Lock-specific behavior**: Different Z-Wave lock brands may handle user code slots differently (e.g. slot numbering, status reporting).

## Troubleshooting

### Codes not syncing

Check that the Z-Wave JS integration is loaded and the lock entity is available. Verify the lock's node is not in a failed state in the Z-Wave JS control panel.

### "Code rejected" errors

The lock rejected the PIN. Common causes: PIN too short/long for the lock, duplicate PIN already on another slot, or the slot is firmware-disabled.

### Masked PINs showing as "unknown"

This is normal for locks that mask their codes. The code sensor shows the configured PIN for display purposes. The sync indicator assumes the code is correct after a successful set.
