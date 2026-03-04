# Quick Start

This is the fastest path from project files to a working shared folder.

## 1. Pick a starting mode

Use the simplest mode first:

- **local** for testing on the same machine
- **lan** for other devices on your network
- **public** only when you intentionally want outside access

If you are not sure, start with **local**.

## 2. Pick the folder to share

Choose a folder that:
- already exists
- contains files safe to expose to your intended audience
- is easy to recognize during testing

## 3. Launch the app

Start the server with your chosen mode and folder.

On first run, the app will create default persisted settings if they do not already exist.

## 4. Verify the basics

Confirm all of the following:
- the app starts without errors
- the browser opens the correct address
- the shared files appear in the file list
- downloads work
- the page remains usable while idle

## 5. Move to the correct target mode

Once local testing works:
- move to **lan** if other computers on your network need access
- move to **public** only if external access is required

## Suggested first tests

### Local test
- Open the app from the same machine
- Browse the shared folder
- Download a small file
- Download a large file

### LAN test
- Open the app from a second machine on the same network
- Confirm the page loads
- Confirm file browsing works
- Confirm a download completes

### Public test
- Confirm the intended public URL is reachable
- Confirm access behaves as expected
- Confirm logging and monitor output reflect real client activity

## After Quick Start

Read these next:
- [Running the Server](Running-the-Server)
- [Modes and Usage](Modes-and-Usage)
- [Downloads and Performance](Downloads-and-Performance)

## Related pages

- [Installation](Installation)
- [Running the Server](Running-the-Server)
- [Modes and Usage](Modes-and-Usage)
