# Schlage Integration

Lock Code Manager supports Schlage WiFi locks (Encode, Encode Plus) via the [Schlage](https://www.home-assistant.io/integrations/schlage/) integration.

## How It Works

Schlage locks manage codes by name. Lock Code Manager tags each code with `lcm:<slot>:` in the name to track which codes it manages. For example, an LCM user named "Guest" whose internal slot number is 3 appears on the lock as `lcm:3:Guest`.

> **Format change in 4.0.0**: Earlier versions used the `[LCM:<slot>] <name>` tag format. LCM still recognizes the old format on read, and rewrites each code to the new canonical `lcm:<slot>:<name>` form on the next write that touches it (set PIN, name change, etc.). Codes LCM doesn't touch after upgrading stay in the old format and continue to work.

PINs are **write-only** — the Schlage cloud API returns masked codes (`****`). This means:

- LCM can set and clear PINs on the lock
- The lock reports whether a code slot is occupied, but not the actual PIN value
- The code sensor shows the configured PIN (from LCM config) rather than the on-lock value
- On Home Assistant restart, LCM re-sets all configured PINs to guarantee correctness

## Requirements

- The [Schlage](https://www.home-assistant.io/integrations/schlage/) integration configured in Home Assistant
- A Schlage WiFi lock (Encode, Encode Plus, or similar)

## Supported Operations

| Operation | Supported | Notes |
|-----------|-----------|-------|
| Set PIN | ✅ | Via `schlage.add_code` service |
| Clear PIN | ✅ | Via `schlage.delete_code` service |
| Read PIN | ❌ | Schlage returns masked codes |
| Push updates | ❌ | Polling every 5 minutes |
| Code slot events | ❌ | Schlage does not report which code was used |

## Limitations

- **PINs are write-only**: LCM cannot verify the actual PIN on the lock.
- **No push updates**: Changes made via the Schlage app are not detected until the next poll (every 5 minutes).
- **No duplicate PINs**: Schlage locks reject setting the same PIN value on multiple codes. Each code must have a unique PIN.
- **Cloud-dependent**: All operations go through the Schlage cloud API.

## Troubleshooting

### Codes not appearing

Ensure the Schlage integration is loaded and the lock entity appears in Home Assistant. LCM detects Schlage locks by their entity domain.

### "Duplicate code name" errors

LCM tags codes with `lcm:<slot>:` prefixes (and recognizes the legacy `[LCM:<slot>] <name>` form). If you manually create a code with the same tagged name, LCM's set operation will fail. Remove the duplicate via the Schlage app.

### "Duplicate PIN value" errors

Schlage does not allow the same PIN on multiple codes. Ensure each LCM user has a unique PIN.
