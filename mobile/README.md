# Muddasir-Kashmiri Mobile

Initial Android application scaffold for **Muddasir-Kashmiri Home v0.1**.

## Current scope

- Kotlin + Jetpack Compose Android application.
- Package: `com.muddasirkashmiri.mobile`.
- First UI target: the user-confirmed `Medium_Phone` Android Virtual Device.
- Initial screen is a visual concept only. The AI assistant, application drawer and settings tiles are not wired to system services yet.
- This app is an intermediate launcher/system-experience prototype, not a customized Android OS or AOSP system image.

## Open in Android Studio

Open this `mobile/` directory as an existing Gradle project. Ensure Android SDK Platform 36 and JDK 17 are installed. Android Studio may prompt to sync Gradle and install missing SDK components.

The repository scaffold intentionally does not include generated build outputs, local SDK paths, signing material or credentials.

## Next implementation steps

1. Sync and compile the project in Android Studio.
2. Resolve any environment-specific Gradle or SDK issues.
3. Install and launch on `Medium_Phone`.
4. Capture a baseline screenshot and record the tested versions.
5. Iterate on responsive layout, accessibility and launcher behavior.
