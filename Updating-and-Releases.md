This page helps document how to think about updates and release notes for py-file-server.

## Release line focus

The refactored documentation set in this wiki is centered on the `release/1.3.0` structure and feature set.

## What changed in the refactor

The release branch introduced major changes such as:
- modular package layout
- JSON settings instead of YAML
- explicit runtime modes
- concurrency-aware download controls
- improved monitoring controls
- safer file path handling
- a dedicated test suite

## Good release documentation habits

For each new release, record:

- version number
- major new features
- breaking or behavior-changing differences
- config model changes
- CLI changes
- migration notes
- testing notes

## Suggested release note structure

### Added
New features and brand-new capabilities.

### Changed
Behavior updates, refactors, defaults, and workflow changes.

### Fixed
Bug fixes and reliability improvements.

### Removed
Deleted files, deprecated behaviors, and retired legacy pieces.

## Update planning checklist

- [ ] note the old and new version
- [ ] compare CLI options
- [ ] compare config format and defaults
- [ ] compare runtime behavior
- [ ] update troubleshooting docs if behavior changed
- [ ] update architecture docs if modules changed

## Related pages

- [CLI Reference](CLI-Reference)
- [Architecture Overview](Architecture-Overview)
- [Testing](Testing)
