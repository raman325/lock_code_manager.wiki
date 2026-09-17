# Zigbee2MQTT Integration

Lock Code Manager supports Zigbee locks running [Zigbee2MQTT](https://www.zigbee2mqtt.io/) via the [MQTT](https://www.home-assistant.io/integrations/mqtt/) integration.

## How It Works

Zigbee2MQTT exposes lock PIN codes through MQTT topics. Lock Code Manager communicates with the lock by publishing and subscribing to these topics using the Home Assistant MQTT integration. Each lock is identified by its Zigbee2MQTT friendly name, which is resolved from the device registry.

PIN codes are **readable** on most Zigbee locks — the lock reports both occupancy and the actual PIN value. However, some models or firmware versions may mask PINs depending on the `expose_pin` setting in Zigbee2MQTT.

## Requirements

- [Zigbee2MQTT](https://www.zigbee2mqtt.io/) running and connected to Home Assistant via the [MQTT](https://www.home-assistant.io/integrations/mqtt/) integration
- A Zigbee lock that supports PIN codes (e.g., Yale, Kwikset, or similar models with the DoorLock cluster)
- The lock entity must appear as `lock.*` from the `mqtt` integration in Home Assistant

## Supported Operations

| Operation | Supported | Notes |
|-----------|-----------|-------|
| Set PIN | ✅ | Via MQTT publish to `zigbee2mqtt/<friendly_name>/set` |
| Clear PIN | ✅ | Via MQTT publish to `zigbee2mqtt/<friendly_name>/set` |
| Read PIN | Depends | Available when `expose_pin` is enabled in Zigbee2MQTT; otherwise occupancy-only |
| Push updates | ✅ | Via MQTT subscription to `zigbee2mqtt/<friendly_name>` |
| Code slot events | Yes | Via lock/unlock actions with user identification |

## Push Updates

Lock Code Manager subscribes to the lock's MQTT topic and receives real-time updates when:

- A PIN code is added, modified, or cleared on the lock
- The lock reports its current user/PIN state

This means changes made at the lock keypad, via the Zigbee2MQTT frontend, or through other tools are detected quickly without waiting for the next poll.

Polling still occurs as a fallback (every 5 minutes) and a hard refresh runs every hour to catch any missed updates.

## MQTT Topic Structure

Lock Code Manager uses the standard Zigbee2MQTT topic layout:

- **Subscribe**: `zigbee2mqtt/<friendly_name>` — receives state updates including `users` and `pin_code` data
- **Get**: `zigbee2mqtt/<friendly_name>/get` — requests current PIN state for individual slots
- **Set**: `zigbee2mqtt/<friendly_name>/set` — sets or clears PIN codes

The base topic (`zigbee2mqtt`) is auto-detected from the device registry. Custom base topics are supported.

## Limitations

- **Optimistic updates**: After setting a PIN, Lock Code Manager optimistically assumes success. MQTT QoS 0 does not guarantee delivery, so if the message is lost, the actual state may diverge until the next hard refresh (up to 1 hour). This is the same pattern used by other push-based providers.
- **Code slot events**: Lock/unlock actions with PIN identification are mapped to Lock Code Manager events via MQTT action messages.
- **`expose_pin` setting**: If `expose_pin` is disabled in Zigbee2MQTT (the default on some lock models), the lock only reports whether a slot is occupied, not the actual PIN value. Lock Code Manager treats unreadable PINs as `UNREADABLE_CODE` and re-sets them on restart to guarantee correctness.
- **Sequential slot queries**: PIN codes are fetched one slot at a time to avoid overwhelming the Zigbee mesh. This is slower than parallel queries but more reliable.
- **Timeout handling**: If a slot query times out (10 seconds), the slot is reported as `UNREADABLE_CODE` rather than empty, preventing unnecessary re-programming.

## Zigbee2MQTT Configuration

### expose_pin

Some lock models have `expose_pin` disabled by default. To enable it:

1. Open the Zigbee2MQTT frontend
2. Navigate to your lock device
3. Go to the **Settings (specific)** tab
4. Enable **Expose pin**

When `expose_pin` is enabled, Lock Code Manager can read back the actual PIN values and verify they match the configured PINs. When disabled, it relies on occupancy status and optimistic updates.

### last_seen (recommended)

Turn on **Last seen** in Zigbee2MQTT. Any format works:

1. Open the Zigbee2MQTT frontend
2. Go to **Settings** > **Advanced**
3. Set **Last seen** to `ISO_8601`, `ISO_8601_local` or `epoch` (the default is `disable`)

Or in Zigbee2MQTT's `configuration.yaml`:

```yaml
advanced:
  last_seen: ISO_8601
```

**Why:** some Zigbee locks accept PIN codes but never answer requests to read them back (see [Locks that don't report their codes](#locks-that-dont-report-their-codes)). Before Lock Code Manager decides a lock is one of these, it asks the lock whether it is locked, to make sure the lock is in range rather than just unreachable. Zigbee2MQTT also resends a device's saved state on its own, for example 30 seconds after Home Assistant starts, and without `last_seen` that resend looks the same as a fresh reply. If it arrives while Lock Code Manager is waiting, a lock that is actually out of range can be taken for one that doesn't report its codes. With `last_seen` on, Lock Code Manager ignores replies older than its question.

## Locks that don't report their codes

Some Zigbee locks implement setting PIN codes but not reading them. Lock Code Manager detects these on its own; there is nothing to configure. After five code reads in a row go unanswered from a lock that has never answered one, Lock Code Manager asks the lock whether it is locked, and if it answers, asks one code read again. If that is silent too, Lock Code Manager remembers that this lock doesn't report its codes, and:

- Stops asking for every slot, and asks for one slot about once an hour in case the lock starts answering. The first answer undoes the classification.
- Treats a slot as in sync when the PIN Lock Code Manager last wrote there matches the configured PIN.
- Asks you before adding users to it. Because it can't see the lock's codes, adding a user means treating the slots it can't see as free, and a new user may be given a slot that already holds a code entered at the keypad, overwriting it. For a lock you already manage, the question is a repair (**Settings** > **System** > **Repairs**); while you set up a new entry, the setup dialog asks it. Until you allow it, adding a user to that lock fails with a message pointing to the repair. Your answer is remembered with the lock. If the lock ever starts answering, it is read like any other lock and the question no longer applies.

A lock that has answered even once is never classified this way. Later silence is treated as the lock being unreachable.

## Verified Locks

Zigbee2MQTT lock support is new. The following locks have been tested:

- Yale YMF40A with Zigbee module

If you have tested Lock Code Manager with a specific Zigbee lock, please open an issue or PR to add it to this list.

## Troubleshooting

### Lock not detected

Ensure the MQTT integration is loaded and the lock entity appears in Home Assistant as `lock.*` from the `mqtt` platform. Lock Code Manager identifies Zigbee2MQTT devices by their device registry identifiers (must contain `zigbee2mqtt_*`).

### "Could not determine MQTT topic"

Lock Code Manager could not resolve the Zigbee2MQTT friendly name from the device registry. Ensure the lock has a device entry with a name that matches its Zigbee2MQTT friendly name.

### PINs not syncing

1. Check that the MQTT integration is connected (Settings > Integrations > MQTT)
2. Verify the lock is online in the Zigbee2MQTT frontend
3. Check Home Assistant logs for MQTT publish/subscribe errors
4. If PINs show as "unreadable", enable `expose_pin` in Zigbee2MQTT settings

### Timeout errors during PIN retrieval

Zigbee mesh congestion or a sleeping end device can cause timeouts. Lock Code Manager will retry on the next poll cycle. If timeouts are frequent, check your Zigbee mesh quality and ensure the lock has good signal strength.
