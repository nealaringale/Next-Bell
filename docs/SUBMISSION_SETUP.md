# Next-Bell submission repository

This repository contains the current project snapshot imported from
`nealaringale/NextBell` on the `hackathon` branch.

## Android build

GitHub Actions runs Android unit tests, lint, and student/Admin debug APK
builds with JDK 17, Android SDK 35/36, and Gradle 8.13. It uploads both APKs
as workflow artifacts. Trigger it from **Actions → Build NextBell Hackathon
Project** or push to `main` / `hackathon`.

This submission repository does not build Play Store AABs and does not require
upload-keystore credentials. Debug APKs use Android's standard debug signing.

## Firebase configuration

The Android workflow accepts `NEXTBELL_GOOGLE_SERVICES_JSON_BASE64` as an
optional Actions secret. When present, it writes the decoded value to
`android/app/google-services.json` during CI. That file is git-ignored.

The imported code currently uses bundled on-device ML Kit OCR and local
storage. It does not currently include the Firebase Android Gradle plugin or
Firebase SDK dependencies, so the secret is not required to compile or run
the existing app and does not enable Firebase functionality on its own.
Only add Firebase SDK/plugin configuration when Firebase is actually used
in the codebase.

## Project map

- Android app and Admin companion: `android/`
- Browser prototype: `src/`
- Local timetable import details: `docs/AI_TIMETABLE_IMPORT.md`
- Source snapshot: `nealaringale/NextBell` `hackathon` branch, commit
  `d950c73df01097b7e2f4a199d7816ad20c968f04`
