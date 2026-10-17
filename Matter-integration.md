# Matter Integration

Lock Code Manager supports Matter locks with PIN credential support via the [Matter](https://www.home-assistant.io/integrations/matter/) integration.

## How It Works

Matter lock PINs are **write-only** — the lock accepts PIN codes but never reveals them back. This means:

- LCM can set and clear PINs on the lock
- The lock reports whether a credential slot is occupied, but not the actual PIN value
- The code sensor shows the configured PIN (from LCM config) rather than the on-lock value
- LCM remembers what it last wrote to each slot, so a PIN it wrote counts as in sync and is not re-sent after a Home Assistant restart

## Requirements

- Home Assistant 2026.9.0 or later
- A Matter lock with PIN credential support
- The Matter integration configured and connected in Home Assistant

## How LCM Tags Lock Users

LCM identifies its own Matter users by writing a tag into the user name field: `lcm:<slot>:<name>`. Matter limits user names to a few bytes, so LCM keeps names to 9 bytes of UTF-8 and shortens the display name to fit. If the lock rejects the name, LCM falls back to `lcm<slot>` (for example `lcm3`), then to just the slot number (`3`). This lets LCM coexist with other Matter controllers (or keypad-enrolled users) on the same lock — LCM never deletes or modifies users whose names don't carry its tag.

Two lifecycle consequences worth knowing:

- **Lock-side users persist across PIN clear/replace cycles**. Clearing a user's PIN deletes the credential but leaves the lock-side user record in place as a stable anchor.
- **Removing a user from LCM removes only LCM's PINs**. LCM removes only PINs that Home Assistant's own Matter fabric created on the tagged user. If the lock-side user holds nothing else, LCM deletes it. If it also holds credentials added another way (a PIN from the vendor's app or another controller, an RFID card, a fingerprint), LCM keeps the user and those credentials and removes its tag from the name. If removal fails, LCM retries it, and raises a [repair](Repair-Issues) if it keeps failing.
- **Matter credential indices are opaque**. LCM does not pin the Matter credential index to its internal slot number; Matter auto-allocates and LCM discovers the credential by walking the tagged user's credential list. You may see the on-lock credential index differ from LCM's slot number, which is expected.

On upgrade from an earlier version, LCM adopts existing pre-tagged users at their old `credential_index == slot` position so existing PINs don't get orphaned.

## Supported Operations

| Operation | Supported | Notes |
|-----------|-----------|-------|
| Set PIN | ✅ | Via Matter DoorLock cluster commands |
| Clear PIN | ✅ | Via Matter DoorLock cluster commands |
| Read PIN | ❌ | Matter spec does not allow reading back PINs |
| Push updates | ✅ | Via DoorLock LockUserChange events (occupancy only, not PIN values) |
| Code slot events | ✅ | Via DoorLock LockOperation events (keypad PIN usage) |

## Limitations

- **PINs are write-only**: LCM cannot verify the actual PIN on the lock. After a write, LCM reads the slot back to confirm it is occupied, and treats the PIN as correct.
- **Occupancy-only push updates**: LCM detects credential changes (add/clear/modify) in real time via LockUserChange events, but cannot see the actual PIN value. External changes are detected immediately rather than waiting for the next poll.
- **Restart behavior**: PINs are not re-sent on restart. LCM remembers what it wrote and compares that with the configured PIN.
- **PIN changes while masked**: When you change a configured PIN, LCM detects the change and re-sets the new PIN, even though it can't read the old one back.

## Event Subscriptions

LCM subscribes to two DoorLock cluster events:

- **LockOperation** (event ID 2): Fires when a PIN is used to lock or unlock. LCM updates the user's `credential_used` event entity and fires events for automations, enabling the **Slot Usage Limiter** blueprint for Matter locks.
- **LockUserChange** (event ID 4): Fires when a credential is added, modified, or cleared. LCM pushes occupancy updates to the coordinator immediately, so changes are detected in real time rather than waiting for the next poll.

Note: only PIN credential events are tracked. Other credential types (RFID, fingerprint, etc.) are not currently handled.

## Verified Locks

Matter lock support is new. If you have tested LCM with a specific Matter lock, please open an issue or PR to add it to this list.

## Troubleshooting

### Lock not detected

Ensure the Matter integration is loaded and the lock entity appears in Home Assistant. LCM detects Matter locks by their entity domain (`lock.*` from the `matter` integration).

### "Does not advertise PIN credential support" error

The lock does not support PIN credentials (it may only support RFID or biometric credentials). This is a hardware/firmware limitation.
