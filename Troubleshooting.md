# Troubleshooting

This section helps you diagnose issues with Lock Code Manager and file effective bug reports.

## Before Filing an Issue

1. **Check Settings → System → Repairs** — Lock Code Manager raises a repair when it stops trying a slot, can't clear a code, loses contact with a lock, or can't set a lock up. Each one says what happened and what to do. See [[Repair Issues|Repair-Issues]].
2. **Check the wiki** — Many questions are answered in the [[Features|Home#features]] documentation.
3. **Update to the latest version** — Your issue may already be fixed. Check [releases](https://github.com/raman325/lock_code_manager/releases) for recent changes.
4. **Reproduce with debug logging** — Enable debug logs *before* reproducing the issue so you capture the full trace. See [[Troubleshooting: Debug Logs|Troubleshooting-Debug-Logs]].
5. **Gather diagnostics** — Download Lock Code Manager's diagnostics and your lock device's diagnostics so maintainers can see what LCM is doing and what HA knows about the lock. See [[Troubleshooting: Device Diagnostics|Troubleshooting-Device-Diagnostics]].
6. **For frontend issues** — Open the browser console *before* reproducing to capture JavaScript errors. See [[Troubleshooting: Browser Console Logs|Troubleshooting-Browser-Console-Logs]].

## Filing a Bug Report

Use the [bug report template](https://github.com/raman325/lock_code_manager/issues/new?template=bug_report.yml) to file an issue. A good bug report includes:

- **Clear description** of what happened vs. what you expected
- **Steps to reproduce** the issue
- **Debug logs** captured while reproducing (see [[Troubleshooting: Debug Logs|Troubleshooting-Debug-Logs]])
- **Diagnostics** from Lock Code Manager and from your lock device (see [[Troubleshooting: Device Diagnostics|Troubleshooting-Device-Diagnostics]])
- **Browser console logs** for frontend/dashboard issues (see [[Troubleshooting: Browser Console Logs|Troubleshooting-Browser-Console-Logs]])
- **HA and LCM versions**

## Subpages

- [[Repair Issues|Repair-Issues]] — What each Lock Code Manager repair means and what to do

- [[Troubleshooting: Debug Logs|Troubleshooting-Debug-Logs]] — How to enable debug logging for LCM
- [[Troubleshooting: Device Diagnostics|Troubleshooting-Device-Diagnostics]] — How to download Lock Code Manager and lock device diagnostics
- [[Troubleshooting: Browser Console Logs|Troubleshooting-Browser-Console-Logs]] — How to capture browser console logs for frontend issues
