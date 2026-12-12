# ATAKPilot2 Releases

Release builds of ATAKPilot2, a DJI flight app with built-in TAK Server integration.

This repository holds signed APKs only. The app's "Check for Updates" button reads the newest release here.

## Releases

- Each release is tagged `v<Major.Minor.Patch>-<shortcommit>`, for example `v1.32.0-27262df`.
- Each release has one asset: `ATAKPilot2-v<version>-<commit>-release-minified.apk`.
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

Managed devices receive updates through their MDM. The app only reports that a new version is available; it never installs anything itself.
