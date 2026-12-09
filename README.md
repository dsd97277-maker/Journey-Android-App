# Journey Android App

Kotlin + Jetpack Compose native Android project.

## Build APK
The GitHub Actions workflow `.github/workflows/build-apk.yml` builds the debug APK when project source files are pushed to `main`, or when manually dispatched.

Expected APK: `app/build/outputs/apk/debug/app-debug.apk`

## Project source
Upload the contents of the provided `Journey_GitHub_Upload.zip` archive to the repository root. Preserve the directory structure, especially `app/`, `gradle/`, and `.github/workflows/`.


Build workflow includes a compatibility patch for the blank itinerary note field.
