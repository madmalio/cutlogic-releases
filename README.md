# CutLogic Releases
This repository hosts public installers and release notes for **CutLogic**.
- Source code is kept in a separate private repository.
- This repo is used only for downloadable release assets and changelogs.
## Download
### Latest Windows Installer
Use the latest stable installer URL:
https://github.com/madmalio/cutlogic-releases/releases/latest/download/CutLogic-amd64-installer.exe
## Release Notes
Each version includes release notes in the GitHub Release page.
- View all releases: https://github.com/madmalio/cutlogic-releases/releases
- Latest release: https://github.com/madmalio/cutlogic-releases/releases/latest
## For Existing Users
If you already have CutLogic installed:
- Open the app
- Go to **Settings > License > App Updates**
- Check for updates or use the startup update prompt
## Maintainer Workflow
For each new release:
1. Build installer from the private source repo.
2. Create a new release in this repo with tag format: `vX.Y.Z` (example: `v1.0.1`).
3. Upload installer asset with exact filename:
   - `CutLogic-amd64-installer.exe`
4. Paste release notes in Markdown.
## Notes
- Keep the installer filename consistent so automatic updates continue working.
- This repository does not contain application source code
