# SPEAK UP! — Android starter project

A small Android speaking-practice app built with Kotlin + Jetpack Compose.

## Build from an Android phone using GitHub Actions

1. Download and extract this ZIP on your phone (for example, with a file manager that can extract ZIP files).
2. Create a GitHub account if you do not already have one, then create a **new public repository** named `speak-up-android`.
3. Upload the **contents inside the `SpeakUp` folder** to the repository. Make sure `.github/workflows/build-apk.yml` is included. If the GitHub mobile website hides dot-folders, use GitHub's browser desktop view or upload the workflow file separately.
4. Open the repository's **Actions** tab and enable workflows if GitHub asks.
5. Choose **Build SPEAK UP APK** → **Run workflow**.
6. When the run finishes successfully, open it and download the `speak-up-debug-apk` artifact. Extract that downloaded ZIP to get `app-debug.apk`.
7. Tap `app-debug.apk` to install. Android may ask you to allow installs from your browser or file manager; only allow it for the app you used to download the APK.

## Features in this starter
- Android SpeechRecognizer with English (US) recognition to capture spoken sentences.
- Displays the recognized transcript.
- Android TextToSpeech reads the sentence aloud.
- A small offline grammar reminder for a few common patterns.
- Beginner/intermediate/advanced labels and daily life/school/travel prompts.

## Important limitations
This starter does **not** provide professional pronunciation scoring, accent grading, or full AI grammar correction. Speech recognition may mishear words and the local grammar checker only catches a few patterns. Detailed coaching would need a speech-assessment service and/or a secure AI backend. Never put a private API key directly in an Android app.

Package: `com.ipah.speakup`
Minimum Android: 8.0 (API 26)
