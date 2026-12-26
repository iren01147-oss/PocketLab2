# Little Basil Bistro

A native Android restaurant-management game built from scratch with a lightweight Android WebView shell and a self-contained HTML/CSS/JavaScript game.

## Build an APK
1. Open the **Actions** tab.
2. Run **Build Android APK** (or push a commit to `main`).
3. Download the `little-basil-debug-apk` artifact from the completed workflow run.
4. Install the APK on an Android device. For first-time installation, Android may ask you to allow installs from the browser/file manager.

The game works offline. Progress is saved locally on the device.

## Project structure
- `app/src/main/java/com/littlebasil/bistro/MainActivity.java` — Android WebView host.
- `app/src/main/assets/index.html` — game interface and gameplay.
- `.github/workflows/android.yml` — cloud APK build.

## Tech
Android / Java 17 / Gradle / HTML Canvas + CSS. No third-party runtime services or API keys.
