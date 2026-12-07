# AI Janu Android Starter (v1.0)

This is the first working foundation for AI Janu:
- Native Android app using Kotlin + Jetpack Compose
- Bengali/English and several additional language choices
- On-device text translation using Google ML Kit
- Language-model download on first use
- Copy translated result
- GitHub Actions workflow to build a debug APK

## Important
- The first translation between a language pair needs an internet connection to download the ML Kit models.
- After the required models are downloaded, translation can work on-device/offline.
- Voice, camera OCR, conversation mode, history persistence, and a full offline language manager are NOT included yet. They will be added in later phases.
- This starter has not been compiled or tested on a physical phone in this environment. Build it with the workflow and check the Actions log.

## Build APK using only an Android phone
1. Download and extract this ZIP.
2. Sign in to GitHub in your phone browser and create a new repository named `AI-Janu`.
3. Upload the extracted project files and folders to the repository, preserving the folder structure.
4. Open the repository's **Actions** tab.
5. If prompted, enable GitHub Actions.
6. Select **Build AI Janu APK** and tap **Run workflow**.
7. Wait for the workflow to finish successfully.
8. Open the completed workflow run, scroll to **Artifacts**, and download `AI-Janu-debug-APK`.
9. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
10. Open the APK on your phone to install. Android may ask you to allow installation from that browser/file manager; only proceed for the APK you built from your own repository.

## App identity
- App name: AI Janu
- Application ID: com.aijanu.app
- Version: 1.0
- Minimum Android: API 23

## Next development phases
1. Voice input and text-to-speech
2. Camera + gallery image OCR (Bengali OCR needs a suitable additional solution)
3. Conversation mode
4. History and Favorites using Room
5. Offline language-model management
6. Release signing and Play Store AAB
