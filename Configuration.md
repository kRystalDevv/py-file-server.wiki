# Configuration

py-file-server uses a JSON-based settings model in the refactored release.

## Configuration model

Settings come from three layers:

1. built-in defaults
2. persisted JSON settings
3. command-line overrides for the current run

The effective runtime settings are built by merging these layers in that order.

## Persisted settings

The settings file stores the values you want to reuse across runs, such as:

- mode
- host
- port
- directory
- tunnel behavior
- browser auto-open
- monitor on or off
- admin routes on or off
- worker thread count
- max concurrent downloads

## Important validation rules

The app validates the final settings before startup.

Key rules include:
- mode must be one of `local`, `lan`, or `public`
- host must be valid for the selected mode
- port must be in a valid range
- the shared directory must exist or be creatable
- local mode must use a loopback host
- public mode requires tunnel support to be enabled
- max concurrent downloads must be lower than total worker thread count

## Practical configuration advice

### Keep local mode strict
Use local mode only for same-machine testing. It should stay loopback-only.

### Use LAN mode for internal sharing
LAN mode is the normal choice for other computers on the same network.

### Use public mode intentionally
Public mode should be treated as external exposure, not just a convenience toggle.

### Leave capacity for the UI
Do not allocate all worker capacity to downloads. The app is designed with a separate max-downloads ceiling so lightweight page requests can still be served.

## Suggested configuration workflow

1. Start with defaults
2. Override only what you need
3. Test locally
4. Test from a second machine if using LAN mode
5. Persist the final settings once you are satisfied

## Related pages

- [Running the Server](Running-the-Server)
- [Modes and Usage](Modes-and-Usage)
- [Downloads and Performance](Downloads-and-Performance)
