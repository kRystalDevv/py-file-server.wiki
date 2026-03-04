# Installation

This page covers the basic setup flow for py-file-server.

## Requirements

Before installing, make sure you have:

- A supported Python environment
- Network access suitable for your chosen runtime mode
- A folder you plan to share
- Any optional public-sharing dependencies if you intend to use public mode

## Basic installation flow

1. Get the project files.
2. Install the Python dependencies.
3. Confirm the main entrypoint starts successfully.
4. Run the app in local mode first.
5. After local mode works, move to LAN or public mode if needed.

## Recommended first run

Start with local mode before trying LAN or public access.

Why this helps:
- It confirms your Python environment is working
- It isolates network issues from app issues
- It lets you verify the shared folder, UI, and downloads safely

## Installation checklist

- [ ] Python is installed and available
- [ ] Project files are present
- [ ] Dependencies are installed
- [ ] A shared directory exists
- [ ] The app launches without startup errors
- [ ] The web interface opens locally

## Common first-run issues

### The app does not start
Check:
- Python version and path
- Installed dependencies
- Port conflicts
- Invalid config values

### The shared folder does not work
Check:
- The path exists
- The path points to a directory, not a file
- You have permission to read the folder

### The browser opens but the page fails
Check:
- Whether the server actually bound to the expected host and port
- Whether a saved settings file is forcing a different mode or directory

## Next steps

After installation, continue with:

1. [Quick Start](Quick-Start)
2. [Running the Server](Running-the-Server)
3. [Configuration](Configuration)

## Related pages

- [Quick Start](Quick-Start)
- [Troubleshooting](Troubleshooting)
- [Configuration](Configuration)
