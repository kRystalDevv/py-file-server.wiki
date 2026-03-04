# Monitoring and Logs

py-file-server includes console monitoring and configurable request logging.

## Monitor mode

When monitor mode is enabled, the app provides a live console view that helps you understand current activity.

Typical monitor value includes:
- active download visibility
- overall transfer awareness
- recent activity context
- server state awareness
- runtime control hotkeys

## Runtime hotkeys

In monitor mode, the app supports hotkeys for live control:

- `Q` quit with confirmation
- `P` change the shared folder path
- `T` toggle subdirectory traversal
- `O` switch server port
- `L` cycle request log verbosity

These controls are useful for administration without constantly restarting the app.

## Request logging levels

The app supports multiple logging verbosity levels:

- `no`
- `basic`
- `medium`
- `full`

Use lower verbosity for quieter operation and higher verbosity when diagnosing issues.

## What to look for in logs

### Repeated failed requests
This may indicate:
- bad paths
- blocked resources
- client-side stale links
- hostile probing if publicly exposed

### Slow or hanging behavior
Look for:
- too many simultaneous downloads
- repeated retries
- capacity saturation
- port or access mismatch issues

### Unexpected client identity details
If your deployment uses a trusted proxy path, logging may reflect forwarded client details. Make sure you understand which request path is trusted.

## Related pages

- [Downloads and Performance](Downloads-and-Performance)
- [Security Basics](Security-Basics)
- [Troubleshooting](Troubleshooting)
