# Arkose Labs API Tracker

Automated tracker for Arkose Labs `api.js` (used in Roblox, X, Uber, etc.).

## Current Versions

| Service | Version | Build ID | Enforcement Hash |
| --- | --- | --- | --- |
| roblox_register | 4.9.0 | d72cda81fe07be3d5dfb6d8183d133b2 | d72cda81fe07be3d5dfb6d8183d133b2 |
| roblox_login | 4.9.0 | d72cda81fe07be3d5dfb6d8183d133b2 | d72cda81fe07be3d5dfb6d8183d133b2 |
| match_login | 4.8.0 | 7bfaad520050a583ecb874670763164e | 7bfaad520050a583ecb874670763164e |
| uber_login | 4.9.0 | d72cda81fe07be3d5dfb6d8183d133b2 | d72cda81fe07be3d5dfb6d8183d133b2 |
| snapchat_register | 4.4.2 | 719702df-f02c-490a-b25b-636f30148a1c | 9775dee111b6f5b2341a8bdde2d8f28f |
| x_register | 4.5.1 | 6b24fdc60569ac7c0c502ba987ca6465 | 6b24fdc60569ac7c0c502ba987ca6465 |
| roblox_join | 4.9.0 | d72cda81fe07be3d5dfb6d8183d133b2 | d72cda81fe07be3d5dfb6d8183d133b2 |
| roblox_recovery | 4.9.0 | d72cda81fe07be3d5dfb6d8183d133b2 | d72cda81fe07be3d5dfb6d8183d133b2 |
| adobe_register | 4.9.0 | d72cda81fe07be3d5dfb6d8183d133b2 | d72cda81fe07be3d5dfb6d8183d133b2 |

## How it works
- **Schedule:** Runs every 30 minutes via GitHub Actions.
- **Tracking:** Extracts the internal semantic version, build ID, and enforcement hash from the JS file.
- **Persistence:** Updates `versions.json` and saves the updated script to the `data/` folder.

## Files
- `versions.json`: JSON database of all detected versions and timestamps.
- `data/latest.js`: The most recently fetched `api.js`.
- `data/api_X_X_X.js`: Versioned archive of the SDK.

---
*Automatically updated by [GitHub Actions](.github/workflows/update-api.yml)*
