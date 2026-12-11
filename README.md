# Android example: event gate check

Matches ticket holders to their photo at the entrance. I put this together in Kotlin for Android.

Fast capture at the gate. Staff get a manual fallback when the match fails.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Gotchas

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

Thanks for reading. Pull requests with small fixes are fine.
