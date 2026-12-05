# RespeGram build pipeline

Reproducible CI builds of RespeGram clients from the upstream source forks:

- **Android APK** — `serrov3061/Static-Android` @ `7cef05f8` + `android.patch`
  (RespeGram rebrand, server `31.76.79.20:2398`, RSA `0x20f22a9b08e09d29`,
  new avatar/launcher icons).
- **Windows EXE** — built in `customadres-eng/respegram-desktop`
  (`serrov3061/Static-Desktop` + rebrand, RespeGram server, new icons).

## Android

1. Release `respegram-android-patch` holds `android.patch`.
2. Run the `RespeGram APK` workflow.
3. Download the `RespeGram-13.2.1-debug` artifact (debug-signed, installable).

Patch is generated from the local rebranded tree with:

```sh
git diff --binary 7cef05f8 HEAD > android.patch
```
