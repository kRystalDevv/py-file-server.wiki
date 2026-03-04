This page covers the core security ideas in py-file-server.

## Shared-root confinement

The application locks download path resolution to the shared root. This helps prevent path traversal attempts from escaping the intended shared directory.

In practical terms, users should only be able to access content inside the configured share directory.

## Admin routes

Admin routes are disabled by default in the refactored release. When enabled, they are intended to remain restricted to loopback access.

This is a safer default than exposing admin functionality broadly.

## Mode awareness

Security expectations depend on the chosen mode:

- **local** is the safest testing mode
- **lan** is for internal network exposure
- **public** should be treated as deliberate external exposure

Use the narrowest mode that fits your need.

## Folder sharing hygiene

Even with safe path handling, you should still:
- share only the folder you actually intend to expose
- avoid mixing sensitive and public files in one tree
- verify subdirectory behavior before enabling broad browsing
- test access from a second machine if using LAN mode

## Public exposure mindset

If you use a public-facing mode, treat the app as externally reachable infrastructure. That means:
- review what is shared
- review logs regularly
- keep defaults conservative
- avoid enabling extra functionality unless necessary

## Related pages

- [Modes and Usage](Modes-and-Usage)
- [Monitoring and Logs](Monitoring-and-Logs)
- [Troubleshooting](Troubleshooting)
