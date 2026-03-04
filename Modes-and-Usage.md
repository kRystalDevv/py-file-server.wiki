# Modes and Usage

py-file-server has three explicit runtime modes.

## local

### Purpose
Use local mode for testing on the same machine only.

### Characteristics
- loopback-only host requirement
- tunnel disabled
- safest starting point for validation

### Use local mode when
- you are testing a fresh install
- you are validating config changes
- you do not want network access yet

## lan

### Purpose
Use LAN mode when other devices on the same network need access.

### Characteristics
- binds to a network-facing host
- intended for internal sharing
- good fit for home, office, or lab environments

### Use LAN mode when
- multiple devices on the same network need the app
- you want to test concurrency from other machines
- you want local hostname or LAN-IP based access

## public

### Purpose
Use public mode when outside access is intentionally required.

### Characteristics
- enables public-sharing behavior
- expects tunnel-enabled operation
- should be treated as an exposure decision

### Use public mode when
- you need remote access from outside your LAN
- you understand the security implications
- you want a shareable outside URL

## Choosing the right mode

Ask these questions:

1. Is access needed only on this machine?
2. Is access needed only on the local network?
3. Is outside access actually necessary?

If only the first answer is yes, use **local**.
If the second answer is yes, use **lan**.
If the third answer is yes, use **public**.

## Common mistakes

- Using public mode when LAN mode would be enough
- Testing first in LAN mode instead of local mode
- Forgetting that mode-specific validation changes how host and tunnel settings behave

## Related pages

- [Configuration](Configuration)
- [Security Basics](Security-Basics)
- [Troubleshooting](Troubleshooting)
