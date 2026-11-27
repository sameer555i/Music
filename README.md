# LocalWave — iPhone-inspired local music player

A native Android Java starter project for playing music stored on the phone. The interface uses a clean, light, iOS-inspired visual style (not Apple's proprietary assets).

## Features
- Scans the device's shared audio library through Android MediaStore.
- Lists music tracks and starts local playback.
- Background playback using a foreground media-playback service.
- Media-style notification with Previous / Play-Pause / Next controls.
- Lock-screen media controls through Android MediaSessionCompat.
- Android 13+ audio and notification permissions are declared.

## Build APK on GitHub
1. Create a new GitHub repository and upload the contents of this ZIP (not the ZIP itself).
2. Open **Actions** and run **Build Android APK** (or push to the main branch).
3. Download `LocalWave-debug-apk` from the workflow run's Artifacts section.

## Build locally
Use Android Studio with JDK 17 and Android Gradle Plugin 8.7.3. Open the project folder and run `:app:assembleDebug`.

## Notes
- Android controls notification appearance; exact iPhone behavior cannot be reproduced on Android.
- The app scans audio files indexed by MediaStore. Files in unsupported locations or formats may not appear.
- This is a starter version. Album artwork, search, playlists, equalizer, repeat/shuffle and a full-screen Now Playing screen can be added next.
