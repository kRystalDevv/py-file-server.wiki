# Running the Server

This page explains the main ways to start and operate py-file-server.

## Main entrypoints

The project currently supports two practical entry patterns:

- The compatibility entry script
- The package-based application entry

The compatibility entrypoint is useful if older launch habits or scripts still expect the old filename. The package runtime reflects the newer internal project structure.

## Core runtime concepts

When starting the app, you are deciding:

- runtime mode
- host
- port
- shared directory
- tunnel behavior
- whether the browser opens automatically
- whether monitoring is enabled
- whether admin routes are enabled
- worker thread count
- maximum concurrent downloads

## Typical startup flow

1. Read persisted settings from JSON if available
2. Apply defaults when no settings file exists
3. Apply CLI overrides for the current run
4. Validate the final settings
5. Start the web app
6. Optionally start the console monitor
7. Optionally open the browser

## Good operating habits

- Start in local mode first when testing changes
- Use LAN mode only after confirming local behavior
- Keep admin routes disabled unless you explicitly need them
- Treat public mode as an intentional exposure step
- Avoid setting download concurrency equal to total worker capacity

## When changing settings

Decide whether a change should be:

- temporary for one run
- persisted for future runs

Use temporary overrides while experimenting, then save only once you know the setup is correct.

## Live operations

When monitor mode is enabled, the server supports runtime controls such as:

- quitting cleanly
- changing the shared folder path
- toggling subdirectory traversal
- switching ports
- cycling request logging verbosity

These controls are especially useful during local testing and active administration.

## Related pages

- [Configuration](Configuration)
- [Modes and Usage](Modes-and-Usage)
- [Monitoring and Logs](Monitoring-and-Logs)
