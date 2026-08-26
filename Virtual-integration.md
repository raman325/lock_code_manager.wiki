The [Virtual](https://github.com/twrecked/hass-virtual) integration allows users to set up "virtual" entities of different types. One of those entity types is locks.

The reason support for this integration was added is because it can be used to test Lock Code Manager functionality without affecting your main locks. Because Virtual locks don't have support for setting and clearing user codes, the way this works is that user codes are persisted to disk as you set them. If you remove a Virtual lock from your configuration, the file will be removed to keep your file system clean.

If you are curious about Lock Code Manager and don't want to impact any existing locks functionality, I would encourage you to try setting up Lock Code Manager with Virtual locks first!

PS - the way Virtual locks integrate with LCM is not set in stone. If you have ideas on how to make support for these locks better, please open an issue.

## Anchoring a keypad-only setup

Virtual locks have a second use beyond trying things out. If you check codes
from an external keypad with `lock_code_manager.use_credential` and have no real
lock, add a Virtual lock to the config entry: it gives the entry slot capacity to
allocate against, somewhere for users and PINs to live, and an entity to name as
the `target` so uses are recorded on each user's credential used entity. See
[[External Keypads|External-Keypads]].
