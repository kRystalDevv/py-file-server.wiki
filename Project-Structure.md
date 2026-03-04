# Project Structure

This page describes the high-level role of the main project areas in the refactored release.

## Root level

The project root includes:
- compatibility entry scripts
- setup or run helpers
- documentation files
- dependency declarations
- the main package directory
- the test suite

## Main package

### `fileshare_app/`
This is the core application package.

Typical responsibilities inside it include:
- app startup
- CLI handling
- runtime orchestration

### `fileshare_app/core/`
This is where the refactored internal modules live.

Based on the current layout, the core package covers concerns such as:
- configuration
- server logic
- metrics
- security
- tunnel lifecycle

## Tests

### `tests/`
The project now includes automated tests for key behaviors such as:
- configuration validation
- CLI mapping
- security checks
- browse behavior
- concurrency controls
- client context handling

## Why this structure matters

This structure is easier to extend than a single monolithic script because:
- each concern has a clearer home
- behavior is easier to reason about
- testing becomes more practical
- future refactors can be more targeted

## Related pages

- [Architecture Overview](Architecture-Overview)
- [Testing](Testing)
- [Updating and Releases](Updating-and-Releases)
