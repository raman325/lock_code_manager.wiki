# Troubleshooting: Device Diagnostics

Diagnostics are a snapshot that helps maintainers understand your setup without needing access to your system. For a Lock Code Manager bug report, please attach **both** of these:

- **Lock Code Manager's diagnostics** — what LCM is doing: each lock's state as LCM sees it, and each user's configuration.
- **Your lock device's diagnostics** — what the lock's own integration (e.g., Z-Wave JS) knows about the lock: its capabilities, supported features and entities.

## Downloading Lock Code Manager diagnostics

1. Go to **Settings → Devices & Services → Lock Code Manager**.
2. Click the three-dot menu (⋮) on the config entry.
3. Select **Download diagnostics**.

This covers every lock and every user in that config entry. If you have more than one config entry, download it for the entry the problem is in.

For each lock it includes whether the lock is answering, whether LCM considers it offline, what the lock last reported for each slot, and each managed slot's sync status, whether LCM has stopped trying it (a hold), how many tries it has used, and whether a clear is still owed. For each user it includes their name, enabled state, and what each lock reports for their slot.

You can also download diagnostics for a single user: open the user's device on the entry's page, then **⋮ → Download diagnostics**.

PINs are never included in plain text — they appear as `pin#xxxxxxxx` hashes, the same as in [[debug logs|Troubleshooting-Debug-Logs]].

## Downloading lock device diagnostics

1. Go to **Settings → Devices & Services**.
2. Find the integration that provides your lock (e.g., **Z-Wave JS**).
3. Click on the integration, then click on your **lock device**.
4. Click the three-dot menu (⋮) in the top-right corner.
5. Select **Download diagnostics**.
6. Attach the downloaded JSON file to your bug report.

> **Note:** HA automatically redacts sensitive information in diagnostics downloads. If you're concerned about any remaining data, review the JSON before uploading.

The lock device diagnostics help us understand:

- **Device capabilities** — What features the lock reports (user codes, code slots, etc.)
- **Entity details** — Which entities exist for the device and their configurations
- **State values** — Current states that may be relevant to the issue
- **Integration-specific data** — Protocol-level details (e.g., Z-Wave command classes, node configuration)

## Multiple Locks

If you manage multiple locks with LCM and the issue is specific to one lock, download device diagnostics for the affected lock. If the issue involves synchronization across locks, download device diagnostics for all of them. Lock Code Manager's entry diagnostics already cover every lock in the entry.

[[← Back to Troubleshooting|Troubleshooting]]
