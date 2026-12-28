# Nived's Timesheet — Android APK Project

Ready-to-build Android project configured with **GitHub Actions** to compile an `.apk` automatically in the cloud (no PC required).

## Features Included
- App Name: **Nived's Timesheet**
- Native Android WebView with persistent local storage (`localStorage`)
- Native **A4 Landscape PDF Printing** via Android PrintManager (`Save as PDF`)
- Native Photo Upload & Backup JSON Restore file picker
- Adaptive dark charcoal & G4S-red **N** launcher icon

## How to Build APK via GitHub Actions
1. Create a new repository on GitHub (e.g. `NivedsTimesheet`).
2. Upload all extracted files from this project into the repository (keeping folder structure, including `.github/workflows/build-apk.yml`).
3. Open the **Actions** tab and wait for **Build Android APK** to turn green (~2-4 minutes).
4. Tap the finished run -> **Artifacts** -> download **NivedsTimesheet-APK**.
5. Extract the downloaded zip and install `app-debug.apk` on your Samsung S24 Ultra.
