# smart locker access for Android

Opens a parcel locker for the person who placed the order. Built for Android in Kotlin.

The collector looks at the locker camera, the match runs, and the right door pops open.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Build and run

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Related

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

Lift whatever's useful here into your own project.
