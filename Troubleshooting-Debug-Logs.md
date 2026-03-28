# Troubleshooting: Debug Logs

Debug logs capture the detailed decision-making inside Lock Code Manager — when codes are set/cleared, why a slot was enabled/disabled, and how entity states are evaluated. They are essential for diagnosing issues.

## Enabling Debug Logging

Add the following to your `configuration.yaml` and restart Home Assistant:

```yaml
logger:
  default: warning
  logs:
    custom_components.lock_code_manager: debug
```

This enables debug logging for all LCM modules (config flow, providers, entity platforms, etc.).

## Capturing Logs for a Bug Report

1. Enable debug logging as shown above and restart HA.
2. Reproduce the issue.
3. Go to **Settings → System → Logs** and click **Load full logs**.
4. Filter or search for `lock_code_manager`.
5. Copy the relevant log lines into your bug report.

> **Tip:** You can also download the full log file from **Settings → System → Logs → Download full log**. This is helpful for intermittent issues where you need the complete timeline.

## Temporary Debug Logging (No Restart)

If you don't want to edit `configuration.yaml`, you can enable debug logging temporarily via **Developer Tools → Services**:

**Service:** `logger.set_level`

```yaml
custom_components.lock_code_manager: debug
```

This resets when HA restarts.

## What to Include in a Bug Report

- All `lock_code_manager` log lines from **before** the issue occurs through the issue itself. Context leading up to the problem is often more useful than the error alone.
- If the logs are long, attach them as a file rather than pasting inline.
- **Do not redact entity IDs or state values** unless they contain sensitive information (like PINs). Entity names and states are critical for diagnosis.
- **Do redact PINs** if they appear in the logs.

## Lock Integration Logs

If the issue involves codes not being set on the lock itself, you may also want to enable debug logging for your lock's integration:

```yaml
logger:
  default: warning
  logs:
    custom_components.lock_code_manager: debug
    # Add your lock integration's logger, e.g.:
    homeassistant.components.zwave_js: debug
```

[[← Back to Troubleshooting|Troubleshooting]]
