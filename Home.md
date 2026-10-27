# Lock Code Manager Wiki

Welcome to the Lock Code Manager wiki!

## Getting Started

- [[Configuration-Structure]] - Users, locks, and the fields each user has
- [[Adding-and-Removing-Locks]] - Add, remove and replace the locks a configuration manages
- [[Upgrading-to-7.0]] - The new sync engine, codes LCM leaves alone, locks that can't report their codes, and what to check after upgrading
- [[Upgrading-to-6.0]] - Users on the entry's page, the removed slot-addressed actions and event, and what to change first
- [[Upgrading-to-5.0]] - What changed when configuration became user-centric, and how to upgrade safely
- [[Migrating-from-keymaster]] - Step-by-step guide for switching from keymaster to LCM

## UI

- [[Add-a-UI-for-lock-code-management]] - Overview and decision guide for the dashboard, strategies, and cards
- [[UI-Strategies]] - Dashboard, view, and section strategies (let LCM generate UI from your config)
- [[Custom-Cards]] - User card, add-user card and lock-codes card (compose your own dashboard)

## Features

- [[Managing-Guests-and-Rentals]] - Patterns for guest codes that come and go
  - [[Recipes|Managing-Guests-and-Rentals-Recipes]] - Paste-able automations: a booking calendar, an ad-hoc guest, a code good for a fixed number of entries
- [[Services-and-Actions]] - All registered actions: add and remove users, set/clear PINs, check a code entered elsewhere, generate random PINs
- [[Blueprints]] - Usage limiting, calendar-driven PINs, acting on any credential use, and more
- [[Tracking-lock-state-change-events]] - The credential-used event and each user's event entity, for automations
- [[Using-Condition-Entities]] - Control PIN access with calendars, schedules, and more
- [[Unsupported-Condition-Entity-Integrations]] - Condition entities that don't work with LCM

## Advanced

- [[Advanced-Usage]] - Managing multiple config entries and automation tips
- [[Architecture]] - How providers, the per-lock sync worker and the config entry fit together

## Development

- [[Development-Guide]] - How the code is organized, where the developer guides are, and how to run the tests
- [[Adding-a-Provider]] - Step-by-step guide to add support for a new lock integration
- [[Provider-State-Management]] - The provider reference: reads, writes, push and poll, exceptions, hooks

## Troubleshooting

- [[Troubleshooting]] - Guidance for diagnosing issues and filing bug reports
- [[Repair-Issues]] - What each Lock Code Manager repair means and how to resolve it
- [[Troubleshooting-Debug-Logs]] - How to enable debug logging for LCM
- [[Troubleshooting-Device-Diagnostics]] - How to download diagnostics for your lock device
- [[Troubleshooting-Browser-Console-Logs]] - How to capture browser console logs for frontend issues

## FAQ

- [[Rekeying your locks|Tutorial-‐-Instructions,-How-to-get-your-Keys-Matched-for-Smart-Locks,-What-do-know.]] - Getting your physical keys matched across locks
- [[PIN-Codes-Visible-in-Activity-Log]] - Why PINs are visible in the device activity log
- [[Why-is-'x'-not-supported?-Will-it-be-supported-in-the-future?]]
- [[Unsupported-Integrations]] - Lock integrations that cannot currently be supported

## Supported Integrations

- [[Akuvox-integration]] - Akuvox smart locks and intercoms
- [[External-Keypads]] - Check and record codes entered at ESPHome keypads, Z-Wave alarm keypads and other readers — no lock required
  - [[ESPHome|External-Keypads-ESPHome]] - ESPHome keypad recipes
  - [[Z-Wave alarm keypads|External-Keypads-Z-Wave]] - A Ring Alarm Keypad v2 arming and disarming Alarmo
- [[Matter-integration]] - Matter-compatible locks
- [[Schlage-integration]] - Schlage WiFi locks
- [[Virtual-integration]] - Virtual locks: a credential store, and a way to try LCM without a real lock
- [[Z-Wave-integration]] - Z-Wave locks
- [[Z-Wave JS UI (MQTT)|Z-Wave-JS-UI-(MQTT)]] - Z-Wave locks bridged via zwave-js-ui's MQTT gateway
- [[ZHA-integration]] - Zigbee Home Automation locks
- [[Zigbee2MQTT-integration]] - Zigbee2MQTT (MQTT-bridged) locks

---

If there is content missing that you'd like to see, please [open an issue](https://github.com/raman325/lock_code_manager/issues).
