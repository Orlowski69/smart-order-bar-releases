# Smart Order Bar — Releases

Download and update channel for **Smart Order Bar**, a Windows desktop app for
sales forecasting and purchase automation in bars and restaurants
(Electron + Python sidecar, local TimesFM forecasting).

The application source code is private. This repository hosts release
artifacts only.

## Download

Take the latest `SmartOrderBar-Setup-<version>.exe` from
[Releases](https://github.com/Orlowski69/smart-order-bar-releases/releases)
and run it. The installer is per-user (no administrator rights required).

## Updates

Installed copies check this repository's releases automatically and offer an
in-app update. Each release includes `latest.yml` and a `.blockmap` file for
differential downloads, so keep all three files attached to the release.

## Notes

- Windows 10/11, x64.
- The installer is not code-signed yet, so Windows SmartScreen may show an
  "Unknown publisher" warning.
- User data (database, backups, model cache) is stored in
  `%LOCALAPPDATA%\SmartOrderBar` and is kept on uninstall.
