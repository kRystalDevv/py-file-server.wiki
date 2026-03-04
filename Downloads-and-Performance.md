# Downloads and Performance

This page explains how py-file-server balances the web UI against large file downloads.

## The core problem this feature solves

Large file downloads are long-running requests. If downloads consume all available request-handling capacity, lightweight page requests can become slow or blocked.

To prevent that, the refactored app separates total worker capacity from the maximum number of simultaneous downloads.

## Two key settings

### Worker threads
This controls the total request-handling capacity available to the app.

### Max concurrent downloads
This caps how many large file streams are allowed at the same time.

The app requires max concurrent downloads to stay lower than total worker threads so page loads and other lightweight requests can still be served.

## Why this matters

Without a download ceiling:
- one or more large downloads can monopolize request handling
- the homepage may become slow or inaccessible
- the UI feels frozen even though the app is technically still running

With a download ceiling:
- the web interface stays more responsive
- download traffic remains bounded
- the server keeps capacity for browsing and control requests

## Tuning guidance

### If the page becomes unresponsive during downloads
- increase total worker capacity moderately
- keep the download limit below total worker capacity
- test with real client devices instead of guessing

### If the machine feels overloaded
- lower the worker count
- lower the download limit
- test again under realistic load

### If downloads are frequently rejected or delayed
- you may need a higher download limit
- but raise it carefully so the UI still has headroom

## Good testing method

Run a small load test:
1. Start the server
2. Open the site from several machines
3. Start one or more large downloads
4. Keep trying to browse from another machine
5. Adjust settings only after observing real behavior

## Operational principle

The right goal is not "allow infinite downloads."
The right goal is:
- keep the web UI responsive
- allow reasonable download concurrency
- avoid exhausting the machine

## Related pages

- [Configuration](Configuration)
- [Monitoring and Logs](Monitoring-and-Logs)
- [Troubleshooting](Troubleshooting)
