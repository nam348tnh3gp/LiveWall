# LiveWall
Open this folder in Android Studio (Ladybug or newer), let Gradle sync, then Run.
Min SDK 28. Languages: English / Tiếng Việt (switch in the app).

## Signing
Release APKs are signed with the public key in `release.keystore` (alias `livewall`, password `livewall`).
Its certificate is `tgfn-livewall-public.cer`; verify an APK with `apksigner verify --print-certs LiveWall.apk`.
SHA-256: `77:E0:A5:07:91:13:9C:4F:37:25:54:E1:23:53:55:27:A8:ED:53:0B:AA:F5:44:1A:22:BD:C5:4F:13:5F:CA:5D`
The private key is public on purpose (stable signature for updates), so it proves nothing about who built an APK.
