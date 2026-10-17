# Adding and Removing Locks

Each Lock Code Manager config entry manages a set of locks and a set of users. The user configuration applies to **every** lock in the entry, so adding or removing a lock changes which locks the entry's users are synced to — it does not change the user configuration itself.

All of the flows below start from **Settings → Devices & Services → Lock Code Manager**, then selecting the config entry.

## Adding a lock

1. Click **Configure** on the config entry.
2. Add the lock to the **Locks** selector.
3. Submit.

Before saving, LCM reads the new lock to check the slots this entry's users already hold:

- **The lock already has codes in those slots** — the lock is refused with *"Lock … already has codes in slots this configuration uses"*, naming the slots. LCM never overwrites a code it did not create. Clear those slots on the lock (from its keypad, the lock maker's app, or the [lock codes card](Custom-Cards#lock-codes-card-customlcm-lock-codes)), then add the lock again.
- **The lock could not be read** — the lock is refused with *"Could not read the existing codes on …"*. Wake the lock or check it is reachable, then try again.

### Locks that can't report their codes

Some locks never say what a slot holds — for example a Zigbee2MQTT lock that answers `not_supported_255`, or a ZHA lock that answers with status `0xFF`. LCM cannot see a code set at such a lock's keypad, so when you add one (or set up an entry, add users, or reconfigure locks) the flow tells you which slots LCM will use and that **any keypad code in those slots will be replaced**. This is a notice, not a question: saving goes ahead. On the [lock codes card](Custom-Cards#lock-codes-card-customlcm-lock-codes) those slots show as *Not reported*.

LCM remembers, across restarts, whether a lock has ever reported a code. A lock that has is treated as one that can report, and a slot it then can't describe counts as taken. If a lock that really can't report was once mistaken for one that can, new users can't be placed on it. Call [`hard_refresh_usercodes`](Services-and-Actions#hard_refresh_usercodes) with `forget_reporting: true` on that lock to reset it. Don't do this on a lock that does report its free slots.

## Removing a lock

1. Click **Configure** on the config entry.
2. Remove the lock from the **Locks** selector.
3. Submit.

LCM removes the entities it created for that lock and unlinks the lock's device from the config entry. The user configuration is untouched and continues to apply to the remaining locks.

Since **5.3.0** you may remove **every** lock. An entry with no locks still holds its users, PINs and conditions, and still answers `lock_code_manager.use_credential` — which is what a keypad Lock Code Manager cannot talk to needs. See [[External Keypads|External-Keypads]].

> **PINs are cleared from the lock.** Removing a lock clears every credential Lock Code Manager wrote to it, the same way removing a user does. LCM keeps trying after the lock leaves the entry: a lock that is not answering is cleared once it is back. If the lock answers but does not clear the slot after two tries, a *Code not removed* repair is raised (see [[Repair Issues|Repair-Issues#code-not-removed-from-slot]]). Two cases are not covered — clear the codes at the lock itself:
>
> - Home Assistant restarts before the clear goes through on a lock no entry lists any more. The clear is dropped, with a warning in the log.
> - The lock was removed through the repair flow below. It is already gone from Home Assistant, so nothing can reach it.

## Recovering when a lock entity was deleted outside LCM

If a configured lock entity no longer exists — for example the device was removed from Home Assistant, or a Z-Wave lock was excluded and re-included under a new entity ID — the config entry fails to load with:

```
Unable to start because lock lock.example can't be found
```

This is expected: LCM refuses to start with a lock list it can't resolve, and instead starts a repair flow so you can fix the list.

1. Go to **Settings → Devices & Services → Lock Code Manager** (the entry shows a reconfigure notice; it also appears under **Settings → System → Repairs**).
2. Open the flow. The dialog shows the entry's current lock list.
3. Remove the missing lock — or replace it with its new entity ID, if the lock was re-added under a different name.
4. Submit. The entry reloads automatically.

> **Note:** LCM 4.3.0 and earlier have a bug where opening this dialog fails with an error ([#1348](https://github.com/raman325/lock_code_manager/issues/1348)). Upgrade to a newer release; if you cannot upgrade, use the last-resort procedure below.

## Re-paired locks

If a lock is re-paired and comes back under the **same entity ID** (for example a Zigbee2MQTT lock re-joined under the same friendly name, or a lock moved to another Zigbee integration), Home Assistant sees it as a new device. LCM notices and sets the lock up again on the new device on its own; you don't need to edit the entry.

Two repairs can appear:

- **Check slots … on re-paired lock** — LCM was still clearing a code from, or writing a code to, some slots on the old device when it was re-paired. That work was dropped. If it is the same physical lock, a removed user's code may still be in those slots. Check them and clear any code that shouldn't be there. See [[Repair Issues|Repair-Issues#check-slots-on-re-paired-lock]].
- **Reload Lock Code Manager to use re-paired lock** — a read of the lock was still running during the switch, so LCM is still using the old device. Reload Lock Code Manager. See [[Repair Issues|Repair-Issues#reload-lock-code-manager-to-use-re-paired-lock]].

A lock re-added under a **different** entity ID is not picked up this way; see [Recovering when a lock entity was deleted outside LCM](#recovering-when-a-lock-entity-was-deleted-outside-lcm).

## Last resort: manually editing the config entry

Only do this if the repair flow above is unavailable (e.g. you are stuck on an affected version). Editing Home Assistant's storage by hand is unsupported by Home Assistant and a typo can corrupt **all** of your config entries.

1. Stop Home Assistant.
2. Back up `/config/.storage/core.config_entries`.
3. Open the file and find the Lock Code Manager entry (search for `"domain": "lock_code_manager"`).
4. Remove the missing entity ID from the `locks` list — check both the entry's `data` and `options` objects, as the lock list may appear in either.
5. Save and start Home Assistant.
