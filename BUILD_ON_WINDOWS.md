# JARVIS AI — Windows APK Build

## Requirements
- Windows 10/11
- Android Studio (current stable version)
- JDK 17 or the JDK bundled with Android Studio
- Android SDK Platform 36 (and Build Tools installed through SDK Manager)
- Gradle 9.3.1 (only needed once to generate the missing wrapper files)

## Important project notes
- This source ZIP did not include `gradlew`, `gradlew.bat`, or `gradle/wrapper/gradle-wrapper.jar`.
- It also did not include the custom `debug.keystore`. The debug build signing override has been removed so Android Gradle Plugin can use its standard debug signing configuration.
- `.env.example` states that Gemini AI is routed through Firebase AI Logic and no client-side `GEMINI_API_KEY` is required. The README supplied in the original ZIP contained an outdated instruction about creating `.env` with a Gemini key.
- `app/google-services.json` is present. Keep it in the `app` folder.

## Generate the missing Gradle wrapper (one-time setup)
1. Install Gradle 9.3.1 on Windows and ensure `gradle --version` works in Command Prompt or PowerShell.
2. Open PowerShell in this project folder (the folder containing `settings.gradle.kts`).
3. Run:

   `gradle wrapper --gradle-version 9.3.1 --distribution-type bin`

This should create `gradlew`, `gradlew.bat`, and `gradle/wrapper/gradle-wrapper.jar`.

## Build the installable debug APK
1. Open the project folder in Android Studio.
2. Allow Gradle sync to complete. Install Android SDK Platform 36 if prompted (Tools > SDK Manager).
3. In the Android Studio Terminal, run:

   ` .\gradlew.bat assembleDebug `

4. The APK should be created at:

   `app\build\outputs\apk\debug\app-debug.apk`

5. Transfer `app-debug.apk` to your Android phone and install it. If Android asks, allow installation from that file manager/browser.

## If the build fails
Copy the complete first error from the Build output and share it. Do not share passwords, signing keys, or private tokens.

## Release build
Do not use `assembleRelease` yet. A release signing keystore and secure signing credentials must be created/configured first. The debug APK is suitable for testing and direct installation, but it is not the final Play Store release package.
