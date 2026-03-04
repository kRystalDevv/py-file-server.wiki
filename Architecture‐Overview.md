# Architecture Overview

This page gives a high-level map of the refactored application design.

## Big picture

The refactor moves the project from a mostly single-file implementation into a modular package structure with clearer separation of concerns.

At a high level, the app now has these responsibilities:

- startup and orchestration
- CLI parsing
- configuration loading and validation
- web server behavior
- download concurrency control
- monitoring and metrics
- security checks
- optional tunnel management

## Main architectural flow

1. Parse command-line arguments
2. Load persisted settings
3. Merge CLI overrides
4. Validate the final runtime settings
5. Create the application and shared runtime state
6. Start the web server
7. Optionally start monitor and browser behaviors
8. Enforce download concurrency and path safety during requests

## Key design improvements in the refactor

### Clear settings model
The config layer now has a well-defined merge and validation path.

### Explicit runtime modes
Mode behavior is no longer implicit. The app treats local, LAN, and public operation as first-class choices.

### Download concurrency guardrails
The app now distinguishes between total request capacity and simultaneous heavy downloads.

### Safer path resolution
The request layer uses shared-root confinement to keep file access inside the intended directory tree.

### Better operational controls
The app includes monitor-driven runtime controls and more deliberate logging behavior.

## Architectural goals

The current structure suggests these goals:
- easier maintenance
- safer defaults
- better operational clarity
- fewer hidden couplings
- improved testability

## Related pages

- [Project Structure](Project-Structure)
- [CLI Reference](CLI-Reference)
- [Testing](Testing)
