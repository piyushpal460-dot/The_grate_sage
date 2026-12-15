# THE GREAT SAGE — Android starter project

A native Android adaptation of the uploaded Python assistant concept.

## Included
- Sci-fi dark dashboard and animated voice orb
- Android SpeechRecognizer microphone input (tap-to-talk)
- Android TextToSpeech voice output
- Gemini `generateContent` integration using `gemini-2.5-flash`
- Simple, explicit app-launch allowlist: YouTube, Chrome, WhatsApp, Spotify, Maps, Gmail
- Explicit web search command: `search web for ...`

## Build
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this folder (`TheGreatSage`) in Android Studio.
3. Let Gradle sync finish.
4. Connect an Android phone with USB debugging enabled, or use an emulator.
5. Press **Run**. To create an APK, use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## First launch
1. Allow microphone permission when prompted.
2. Tap **API KEY** and enter a Gemini API key.
3. Tap **MIC** to speak, or type a message and tap **SEND**.

Get a key through Google AI Studio. Keep it private. This prototype stores the key locally in app preferences and sends it directly to Google's Gemini API. A production release should use a secure backend proxy rather than shipping a personal API key in a distributable app.

## Example commands
- `Explain black holes simply`
- `Open YouTube`
- `Open Chrome`
- `Search web for today's science news`

## Important differences from the Python desktop version
The uploaded Python script uses desktop-specific packages (`pyautogui`, `pygame`, `subprocess`, and desktop application mappings). Android does not support those desktop controls. This Android version uses Android-native speech, TTS, intents, and a small app-launch allowlist instead.

The wake-word loop from the Python version is not included: reliable always-on wake-word detection requires a dedicated on-device wake-word engine and careful background microphone/foreground-service handling. This build uses a deliberate tap-to-talk control so the microphone is active only when requested.

## Notes
- This is an Android Studio source project, not a prebuilt/signed APK.
- Internet access and a working Gemini API key are required for AI answers.
- Speech recognition availability and voice quality depend on the Android device and installed speech/TTS services.
