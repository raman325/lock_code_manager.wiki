# Unsupported Condition Entity Integrations

Some integrations create switch or binary_sensor entities that appear compatible with
Lock Code Manager but have state semantics that don't map to access control.

For supported entity types and useful integrations, see [[Using Condition Entities|Using-Condition-Entities]].

## scheduler-component

**Integration:** [nielsfaber/scheduler-component](https://github.com/nielsfaber/scheduler-component)

**Why it's not supported:**

The scheduler-component is designed for **task execution** - triggering actions at specific times.
Lock Code Manager needs **time windows** - periods when access is allowed.

| Scheduler State | What It Means | Access Control? |
|-----------------|---------------|-----------------|
| `on` | Schedule is enabled, waiting for its trigger time | Does not mean "allow access now" |
| `triggered` | The scheduled action just executed | Does not mean "access window is open" |
| `off` | Schedule is disabled | Wrong context |
| `completed` | Schedule finished (single-run or paused) | Wrong context |

**What to use instead:** See [[Using Condition Entities|Using-Condition-Entities]] for supported
alternatives like the native [Schedule helper](https://www.home-assistant.io/integrations/schedule/).

## Adding New Integrations to This List

If you find another integration that creates entities incompatible with LCM's access control
model, please [open an issue](https://github.com/raman325/lock_code_manager/issues) with:

1. Integration name and link
2. Entity domain (switch, binary_sensor, etc.)
3. State values and their meanings
4. Why these states don't map to "access allowed" / "access denied"
