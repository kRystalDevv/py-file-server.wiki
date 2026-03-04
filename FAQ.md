# FAQ

## What mode should I use first?
Start with **local**. It is the safest and simplest way to verify the app works.

## When should I use LAN mode?
Use **lan** when other devices on the same local network need access.

## When should I use public mode?
Use **public** only when you intentionally want outside access.

## Why does the app separate worker capacity from max downloads?
Because large file transfers are long-running requests, and without a separate ceiling they can block normal page access.

## Why is max downloads required to stay below total worker count?
To reserve handling capacity for the UI and other lightweight requests.

## Why are admin routes disabled by default?
Because administrative functionality should not be exposed unless it is explicitly needed.

## Why does local mode reject some host values?
Because local mode is designed to stay loopback-only.

## Why does public mode require tunnel-enabled behavior?
Because public mode is defined as an externally reachable sharing mode.

## What changed in the refactor?
Major changes include:
- package-based structure
- JSON config
- explicit runtime modes
- better concurrency controls
- runtime monitor hotkeys
- safer path handling
- automated tests

## Where should I look if something breaks after a config change?
Start with:
1. [Configuration](Configuration)
2. [Modes and Usage](Modes-and-Usage)
3. [Troubleshooting](Troubleshooting)

## Related pages

- [Troubleshooting](Troubleshooting)
- [Configuration](Configuration)
- [Modes and Usage](Modes-and-Usage)
