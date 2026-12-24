# ATAKPilot2 Releases

Release builds of ATAKPilot2, a DJI flight app with built-in TAK Server integration.

This repository holds the signed APKs and the user manual. The app's "Check for Updates" button reads the newest release here.

## User manual

Each release from v1.41.47 on includes a PDF user manual. Open the [latest release](https://github.com/RyanR3/ATAKPilot2-Releases/releases/latest) and download `ATAKPilot2-User-Manual-v<version>.pdf` under **Assets**. The manual has the same version number as the app it describes.

## Releases

- Each release is tagged `v<Major.Minor.Patch>-<shortcommit>`, for example `v1.32.0-27262df`.
- Each release has the APK, `ATAKPilot2-v<version>-<commit>-release-minified.apk`. From v1.41.47 on, it also has the user manual, `ATAKPilot2-User-Manual-v<version>.pdf`, which may be added a little after the APK.
- The release notes list the APK's SHA-256 and the signing certificate.

## Verify an APK before installing

Signing certificate SHA-256:

```
CA:64:18:82:7A:24:63:F2:FF:B1:25:E0:51:78:F2:0C:62:75:B0:3B:A0:03:35:F8:C2:77:47:94:76:B9:F5:4A
```

```sh
shasum -a 256 ATAKPilot2-*.apk          # compare with the release notes
apksigner verify --print-certs ATAKPilot2-*.apk   # compare with the certificate above
```

An APK signed with any other certificate is not an official build.

## Installing

Managed devices receive updates through their MDM. On other devices, **Check for Updates** in the app can download a new version, check it and start the installation. Android asks you to confirm. It never installs an update on its own, and an MDM can turn this off.
