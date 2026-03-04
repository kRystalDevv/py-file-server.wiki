# CLI Reference

This page documents the main command-line options exposed by the refactored runtime.

## Primary options

### `--mode`
Selects the runtime mode.

Expected values:
- `local`
- `lan`
- `public`

### `--host`
Sets the host or IP address to bind.

### `--port`
Sets the listening port.

### `--directory`
Sets the shared folder path.

### `--tunnel`
Controls tunnel behavior.

Expected values:
- `on`
- `off`
- `auto`

### `--no-browser`
Prevents automatic browser opening.

### `--config`
Specifies the JSON settings file path.

### `--save`
Persists the effective runtime settings.

### `--admin-routes`
Enables localhost-only admin routes.

### `--no-monitor`
Disables console monitoring.

### `--threads`
Sets total worker thread capacity.

### `--max-downloads`
Sets the cap for simultaneous download streams.

## Usage principles

- Use CLI overrides for temporary experiments
- Persist only the settings you want long-term
- Treat `--mode` as the primary behavior selector
- Keep `--max-downloads` lower than `--threads`

## Example usage patterns

### Local testing
Use local mode with a simple shared folder.

### LAN sharing
Use LAN mode with a reachable host and a realistic test folder.

### Public sharing
Use public mode only when external access is intended.

## Related pages

- [Configuration](Configuration)
- [Modes and Usage](Modes-and-Usage)
- [Running the Server](Running-the-Server)
