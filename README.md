# JARVIS AI starter (Android + Windows)

A Flutter starter app with a futuristic HUD, tap-to-talk speech input, spoken replies, Hindi/English mode, local time/date commands, and an optional AI backend.

## Important: what is included

- Flutter app source in `lib/main.dart`
- Voice input using `speech_to_text`
- Voice output using `flutter_tts`
- Hindi/English language toggle
- Basic local commands: time, date, hello, help
- Optional FastAPI backend that connects to the OpenAI Responses API
- The microphone is only requested when you tap the central JARVIS core. This is not an always-listening wake-word app.
- Windows speech recognition is experimental in the speech package; text input and text-to-speech can still be used if speech input does not work on a particular Windows setup.

## 1. Install tools

Install Flutter and Android Studio for Android builds. For Windows desktop builds, install Visual Studio 2022 with the **Desktop development with C++** workload. Follow Flutter's official install guide and run:

```bash
flutter doctor
```

## 2. Create the Flutter project

Open a terminal in a working folder:

```bash
flutter create --platforms=android,windows jarvis_ai
```

Copy this starter folder's `lib/` directory and `pubspec.yaml` into the new `jarvis_ai/` project, replacing the generated files.

Then run inside the project:

```bash
flutter pub get
```

## 3. Android microphone permission

Open `android/app/src/main/AndroidManifest.xml`. Add the permissions and `<queries>` shown in `android_setup/AndroidManifest_permissions.xml` in the correct locations. Do not paste the XML comments as a replacement for your whole manifest.

For Android, `speech_to_text` requires microphone permission. The phone's speech recognition service and language packs must be available. The package documents that Android speech recognition may stop after a short pause.

## 4. Run on Android

Connect your Android phone with USB debugging enabled, or use an Android emulator:

```bash
flutter devices
flutter run
```

The app's default backend address is `http://10.0.2.2:8000/chat`, which is the Android-emulator route to your computer.

For a real phone, connect phone and computer to the same trusted Wi-Fi network, find the computer's local IPv4 address, and change `aiEndpoint` in `lib/main.dart` to:

```dart
static const String aiEndpoint = 'http://YOUR_COMPUTER_LAN_IP:8000/chat';
```

Allow the backend port through your computer firewall only on a trusted private network. Do not expose this development server to the public internet.

## 5. Run on Windows

In a Windows terminal:

```powershell
flutter config --enable-windows-desktop
flutter run -d windows
```

For Windows, change `aiEndpoint` in `lib/main.dart` to:

```dart
static const String aiEndpoint = 'http://127.0.0.1:8000/chat';
```

Windows speech recognition support in the current `speech_to_text` plugin is still beta/experimental. Enable Windows online speech recognition and microphone access in Windows privacy settings if you want to test it. You can still type questions and hear spoken responses.

## 6. Enable AI answers (optional)

The app works without the AI backend for its built-in time/date/hello/help commands. For general AI answers, run the backend on your computer.

In a separate terminal:

```bash
cd backend
python -m venv .venv
```

Activate the environment:

Windows PowerShell:
```powershell
.venv\Scripts\Activate.ps1
```

macOS/Linux:
```bash
source .venv/bin/activate
```

Install packages:
```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env`, then put your API key in `.env`. Keep this file private and do not send it to anyone or upload it to source control. API usage may incur charges depending on your account and model access.

Start the server (from the `backend` folder):
```bash
uvicorn server:app --host 0.0.0.0 --port 8000
```

The Flutter app sends the spoken/text question to this local backend. The API key stays on the backend, not in the mobile or desktop app.

## 7. Try these commands

- "What time is it?"
- "What's today's date?"
- "Hello JARVIS"
- "Help"
- Switch to Hindi and try: "समय क्या हुआ है?"

## Troubleshooting

- If the mic does not work, check app microphone permission and the device's speech-recognition service.
- If Hindi recognition fails, install/enable Hindi speech input on the device.
- If AI says it cannot connect, start the backend and verify the correct `aiEndpoint`.
- On a real Android phone, `10.0.2.2` will not work; use the computer's LAN IP instead.
- This is a starter project, not a finished app-store release. App launching, alarms, music controls, web search, wake-word detection, and cross-device sync need additional platform-specific permissions and implementation.

## References

- Flutter install: https://docs.flutter.dev/get-started/install
- Speech recognition package: https://pub.dev/packages/speech_to_text
- Text-to-speech package: https://pub.dev/packages/flutter_tts
- OpenAI API quickstart: https://developers.openai.com/api/docs/quickstart
- OpenAI API key safety: https://developers.openai.com/api/reference/overview


## Build an Android APK using GitHub (no Flutter installation on your phone)

1. On your Android phone, open GitHub and create a **new private repository**.
2. Upload all files from this project into the repository. Make sure the hidden
   `.github/workflows/android-apk.yml` file is included. If the GitHub mobile
   upload screen does not show hidden folders, use GitHub's browser website in
   desktop mode or upload the ZIP contents from a computer.
3. Open the repository's **Actions** tab and allow workflows if GitHub asks.
4. Choose **Build JARVIS Android APK** and tap **Run workflow**. You can also
   push/commit a change to the `main` branch to trigger the build.
5. When the run finishes successfully, open that workflow run, find **Artifacts**,
   and download `jarvis-ai-release-apk`.
6. Extract the downloaded artifact ZIP. It contains `app-release.apk`.
7. Tap the APK to install it. Android may ask you to allow installation from
   your browser or file manager; only enable this for the file you downloaded
   from your own GitHub build, then turn the permission off again.

The APK is for personal testing and is not signed with a Play Store release key.
Keep API keys private: never paste them into this repository. The cloud workflow
builds the Android app only; an online AI backend must be hosted separately for
full cloud-AI replies. The starter's default backend address is for an emulator,
not a physical phone, so update the API endpoint to your hosted backend before
expecting AI chat to work on your phone. Local built-in commands can still work.
