# Lock Code Manager Development Guide

This guide covers development topics for Lock Code Manager, including how to add support for new lock integrations.

## Architecture Overview

Lock Code Manager uses a **provider pattern** to abstract lock-specific implementations.
Each supported lock integration (Z-Wave JS, Matter, ZHA, Virtual, etc.) has a provider
class that inherits from `BaseLock`. Every lock is driven by one `LockWorker`, the only
thing that ever talks to it.

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  Config entry: locks + one user subentry per person                         │
│  ├── Entities (switches, text, sensors, binary sensors, events): views      │
│  └── SlotEntityCoordinator (one per user)                                   │
│       └── tells each lock what the slot wants: its PIN while active, else   │
│           nothing (ha/runtime.py async_want)                                │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  LockRegistry (sync/registry.py): one per Home Assistant instance           │
│  lock -> its LockWorker; which entry owns which slot on it                  │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  LockWorker (sync/worker.py): one per lock                                  │
│  A queue of jobs, one at a time: read, write, read back, push, probe.       │
│  Decides in sync / out of sync / held, and backs off a lock not answering.  │
└─────────────────────────────────────────────────────────────────────────────┘
                              │ read(slots) / write(slot, pin)
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  ProviderPort (ha/adapter.py): the worker's view of a provider              │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              BaseLock (providers/_base.py)                  │
│  • Reading users and credentials (fresh reads, push)                        │
│  • Writing and clearing PINs; releasing a slot                              │
│  • Connection and setup lifecycle                                           │
│  • Reporting code use                                                       │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
     ┌───────────┐     ┌───────────┐     ┌───────────┐
     │ ZWaveJS   │     │ Virtual   │     │ YourLock  │
     │ Lock      │     │ Lock      │     │ Provider  │
     └───────────┘     └───────────┘     └───────────┘
```

See [[Architecture]] for the full design.

## Key Components

### Provider (`BaseLock`)

The provider is responsible for:

- **Reading usercodes** from the lock device — always fresh, never from a cache
- **Writing and clearing usercodes** on the lock device
- **Releasing a slot** LCM no longer manages, removing only what LCM wrote
- **Monitoring connection state** to the lock
- **Subscribing to events** for real-time updates (optional)
- **Reporting code use** via `async_fire_code_slot_event`

It raises the typed exceptions in `model/exceptions.py` and leaves retrying, pacing and serialization to the worker. See [[Provider State Management]] for the contract.

### Lock worker (`LockWorker`)

One per lock, shared by every entry that holds the lock. It:

- Reads every slot it tracks when it starts, on the provider's poll and drift intervals, and after every write
- Takes push updates from the provider in order
- Writes what differs from what each slot wants, then reads it back to confirm
- Holds a slot after repeated failures and raises a repair; backs off a lock that stops answering, and raises `lock_offline` if it stays gone
- Remembers what it wrote (a salted fingerprint, never the PIN) in the `lock_code_manager.core` store across restarts

### Slot coordinator (`SlotEntityCoordinator`)

One per user (`ha/slot_coordinator.py`). It owns the user's PIN, name, enabled and active state, writes changes back to the user's config subentry, and pushes what the slot wants to each of the entry's locks.

### Entities

Lock Code Manager creates entities for each configured user, grouped under a device named after the user:

| Entity Type | Purpose |
| ----------- | ------- |
| `switch` | Enable/disable the user's code |
| `text` | The user's name |
| `text` | The user's PIN value |
| `binary_sensor` | Whether the code is active (enabled + conditions met) |
| `binary_sensor` | Per-lock sync status (`in_sync`; `sync_status` attribute: in sync, out of sync, syncing, suspended) |
| `sensor` | Current code on the lock (per lock) |
| `event` | `credential_used`: each use of the user's code |

## Development Guides

### Adding a New Provider

See [[Adding a Provider]] for a step-by-step tutorial on adding support for a new lock integration.

### Provider State Management

See [[Provider State Management]] for the read rules, poll vs push vs drift, the exception contract, and the provider hooks.

## File Structure

```text
custom_components/lock_code_manager/
├── __init__.py           # Setup, migration, update passes, services
├── config_flow.py        # Config, options and user subentry flows
├── websocket.py          # Card and dashboard API
├── binary_sensor.py, event.py, sensor.py, switch.py, text.py   # Platforms
├── sync/                 # The engine. No Home Assistant imports.
│   ├── worker.py         # LockWorker, LockPort, LockError, ErrorKind
│   ├── registry.py       # LockRegistry: one worker per lock, slot ownership
│   └── slot.py           # Slot, Status, Repair, Seen, Holds
├── model/                # Types, rules and queries; never imports ha/ or providers/
│   ├── credentials.py    # SlotCredential, User, Credential, WriteResult, ...
│   ├── exceptions.py     # LockCodeManagerError and subclasses
│   ├── queries.py        # configured_owner, slots_configured_on, ...
│   ├── config.py         # EntryConfig
│   └── ...
├── ha/                   # The engine wired into Home Assistant
│   ├── runtime.py        # Lock registry setup, async_want, async_give_up, ...
│   ├── adapter.py        # ProviderPort: a provider as the worker sees it
│   ├── lock_store.py     # LockStore: what workers remember across restarts
│   ├── slot_coordinator.py  # SlotEntityCoordinator
│   ├── allocation.py     # Picking free slot numbers
│   ├── services.py       # Service implementations
│   └── ...
└── providers/            # May import model/, never ha/
    ├── __init__.py       # INTEGRATIONS_CLASS_MAP, resolve_provider_class
    ├── _base.py          # BaseLock
    ├── _mqtt.py          # BaseMqttLock for MQTT bridges
    ├── _util.py          # Tag parsing and other shared helpers
    ├── virtual.py        # Virtual lock provider
    ├── zwave_js.py       # Z-Wave JS provider
    └── ...               # matter.py, zha.py, zigbee2mqtt.py, zwave_js_ui.py, akuvox.py, schlage.py
```

### Layering rules

- `sync/` imports nothing from Home Assistant and nothing else from the package.
- `model/` may use Home Assistant, but never imports `ha/` or `providers/`.
- `providers/` may import `model/`, never `ha/`.

`tests/test_architecture.py` enforces these. It counts every import, including those under `TYPE_CHECKING` and inside functions.

## Testing

Provider tests live in `tests/providers/<provider>/`: `conftest.py`, `test_provider.py` for the provider in isolation, and `test_e2e.py` for the full lifecycle through Home Assistant. Engine tests are in `tests/sync/`.

Providers should include tests for:

1. **Reads**: `async_get_users` / `async_get_usercodes` report the right `SlotCredential` state for each kind of slot
2. **Writes**: `async_set_credential`, `async_delete_credential`, and `async_release_managed_slot` for native-user providers
3. **Connection handling**: `async_is_integration_connected`, disconnection recovery
4. **Push updates** (if supported): event subscription and unsubscription
5. **Error handling**: the right exception types raised

See the [[Adding a Provider]] guide for details.
