# Akuvox Integration

Lock Code Manager supports Akuvox smart locks and intercoms via the Local Akuvox integration.

## How It Works

Akuvox devices manage users with PINs. Lock Code Manager tags each user with `[LCM:<slot>]` in the name to track which users it manages. For example, a user named "Guest" on slot 3 becomes `[LCM:3] Guest`.

Unlike most other providers, Akuvox PINs are **readable** — LCM can read back the actual PIN value from the device, not just whether a slot is occupied.

## Requirements

- The [Local Akuvox](https://github.com/pjaudiomv/hass-local-akuvox) custom integration configured in Home Assistant
- An Akuvox smart lock or intercom with PIN code support

## Supported Operations

| Operation | Supported | Notes |
|-----------|-----------|-------|
| Set PIN | Yes | Via `local_akuvox.modify_user` service |
| Clear PIN | Yes | Via `local_akuvox.delete_user` service |
| Read PIN | Yes | PINs are readable from the device |
| Push updates | No | Polling every 2 minutes |
| Code slot events | No | Webhook events not yet wired up |

## Limitations

- **No push updates**: Changes made at the device are not detected until the next poll (every 2 minutes).
- **Local users only**: LCM only manages local users (source_type=1), not cloud-provisioned users.
- **Polling-based**: All state is refreshed via polling the device API.

## Troubleshooting

### Users not detected

Ensure the Local Akuvox integration is loaded and the lock entity appears in Home Assistant. LCM only manages local users — cloud-provisioned users are ignored.

### User tagging failed

If LCM cannot tag a user during setup, it will log a warning and skip that user. The user can be manually tagged by renaming it with the `[LCM:<slot>]` prefix via the Akuvox app or integration.
