# Aviv Astra Desktop release metadata

The Windows client reads the public manifest from:

https://raw.githubusercontent.com/maksimlevchenko329-creator/Aviv-Astra-App-Releases/main/desktop/latest.json

The manifest is published automatically only after the stable Windows installer has been uploaded and verified.

Required JSON fields:

- versionName: semantic version, for example 3.19.104
- installerUrl: HTTPS GitHub Release asset URL ending in .exe
- sha256: lowercase SHA-256 digest of the exact installer asset
- releaseNotes: human-readable release summary
- releaseUrl: public GitHub Release page

The client accepts only GitHub-hosted HTTPS EXE files, verifies the full SHA-256 digest and Windows PE header, and only then enables installer launch. This channel is independent from the Android APK manifest at the repository root.
