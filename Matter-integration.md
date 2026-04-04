# Matter Integration

Lock Code Manager supports Matter locks that have the User Management (USR) feature with PIN credential support via the [Matter](https://www.home-assistant.io/integrations/matter/) integration.

## How It Works

Matter lock PINs are **write-only** — the lock accepts PIN codes but never reveals them back. This means:

- LCM can set and clear PINs on the lock
- The lock reports whether a credential slot is occupied, but not the actual PIN value
- The code sensor shows the configured PIN (from LCM config) rather than the on-lock value
- On Home Assistant restart, LCM re-sets all configured PINs to guarantee correctness

## Requirements

- Home Assistant 2026.4.0 or later
- A Matter lock with User Management (USR) feature and PIN credential support
- The Matter integration configured and connected in Home Assistant

## Supported Operations

| Operation | Supported | Notes |
|-----------|-----------|-------|
| Set PIN | Yes | Via `matter.set_lock_credential` service |
| Clear PIN | Yes | Via `matter.clear_lock_credential` service |
| Read PIN | No | Matter spec does not allow reading back PINs |
| Push updates | Yes | Via DoorLock LockUserChange events (occupancy only, not PIN values) |
| Code slot events | Yes | Via DoorLock LockOperation events (keypad PIN usage) |

## Limitations

- **PINs are write-only**: LCM cannot verify the actual PIN on the lock. The sync indicator assumes the PIN is correct after a successful set.
- **Occupancy-only push updates**: LCM detects credential changes (add/clear/modify) in real time via LockUserChange events, but cannot see the actual PIN value. External changes are detected immediately rather than waiting for the next poll.
- **Restart behavior**: On HA restart, all configured PINs are re-set to the lock. This is a one-time operation per restart and ensures the lock has the correct PINs.
- **PIN changes while masked**: When you change a configured PIN, LCM detects the change and re-sets the new PIN, even though it can't read the old one back.

## Event Subscriptions

LCM subscribes to two DoorLock cluster events:

- **LockOperation** (event ID 2): Fires when a PIN is used to lock or unlock. LCM creates `pin_used` events for automations, enabling the **Slot Usage Limiter** blueprint for Matter locks.
- **LockUserChange** (event ID 4): Fires when a credential is added, modified, or cleared. LCM pushes occupancy updates to the coordinator immediately, so changes are detected in real time rather than waiting for the next poll.

Note: only PIN credential events are tracked. Other credential types (RFID, fingerprint, etc.) are not currently handled.

## Verified Locks

Matter lock support is new. If you have tested LCM with a specific Matter lock, please open an issue or PR to add it to this list.

## Troubleshooting

### Lock not detected

Ensure the Matter integration is loaded and the lock entity appears in Home Assistant. LCM detects Matter locks by their entity domain (`lock.*` from the `matter` integration).

### "Does not support user management" error

The lock's Matter DoorLock cluster does not have the USR (User Management) feature enabled. This is a hardware/firmware limitation.

### "Does not support PIN credentials" error

The lock supports user management but not PIN credentials (it may only support RFID or biometric credentials).
