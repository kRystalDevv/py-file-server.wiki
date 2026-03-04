# py-file-server Wiki

Welcome to the documentation for **py-file-server**.

This wiki is organized so a new user can get running quickly, while power users and contributors can still find deeper operational and architectural details.

## What this project is

py-file-server is a lightweight file sharing web app for local, LAN, and public sharing. In the current refactored release, it supports:

- Explicit runtime modes: local, lan, public
- JSON based persisted settings
- Optional tunnel based public sharing
- Concurrency controls for downloads
- Console monitoring and runtime hotkeys
- Safer path handling for shared files
- Optional admin routes
- Automated tests

## Start here

If you are new to the project, read these pages first:

1. [Installation](Installation)
2. [Quick Start](Quick-Start)
3. [Running the Server](Running-the-Server)
4. [Configuration](Configuration)
5. [Modes and Usage](Modes-and-Usage)

## Main sections

### User docs
- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Running the Server](Running-the-Server)
- [Configuration](Configuration)
- [Modes and Usage](Modes-and-Usage)
- [Downloads and Performance](Downloads-and-Performance)
- [Monitoring and Logs](Monitoring-and-Logs)
- [Security Basics](Security-Basics)
- [Updating and Releases](Updating-and-Releases)

### Troubleshooting
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

### Developer docs
- [Architecture Overview](Architecture-Overview)
- [Project Structure](Project-Structure)
- [CLI Reference](CLI-Reference)
- [Testing](Testing)

## Recommended reader paths

### I just want to run it
Read:
1. [Installation](Installation)
2. [Quick Start](Quick-Start)
3. [Running the Server](Running-the-Server)

### I want to tune it for LAN use
Read:
1. [Modes and Usage](Modes-and-Usage)
2. [Downloads and Performance](Downloads-and-Performance)
3. [Monitoring and Logs](Monitoring-and-Logs)
4. [Troubleshooting](Troubleshooting)

### I want to understand the codebase
Read:
1. [Architecture Overview](Architecture-Overview)
2. [Project Structure](Project-Structure)
3. [CLI Reference](CLI-Reference)
4. [Testing](Testing)

## Notes

- This wiki is written around the refactored `release/1.3.0` layout.
- The legacy single-file entrypoint still exists for compatibility, but the application runtime is now organized as a package.

## Related pages

- [Quick Start](Quick-Start)
- [Architecture Overview](Architecture-Overview)
- [Troubleshooting](Troubleshooting)
