# TSLogRepro – Minimal repro for SubstituteLogger crash (Android SDK 35)

Minimal Cordova app to reproduce:

**Crash:** `ClassCastException: org.slf4j.helpers.SubstituteLogger cannot be cast to ch.qos.logback.classic.Logger` in `com.transistorsoft.locationmanager.logger.TSLog`, on Android with compileSdk/targetSdk 35, typically on process restart (kill app from recents, then relaunch).

**Plugin:** [cordova-background-geolocation](https://github.com/transistorsoft/cordova-background-geolocation) **4.17.6**

---

## Prerequisites

- Node.js
- Cordova CLI (`npm install -g cordova`) or use `npx cordova`
- Android SDK with API 35
- A valid [TransistorSoft license](https://transistorsoft.com) for background-geolocation (or use a trial key)

---

## Setup and build

1. **Clone this repo**
   ```bash
   git clone https://github.com/YOUR_USERNAME/TSLogRepro-SDK35.git
   cd TSLogRepro-SDK35
   ```

2. **Add your license key**  
   Edit `config.xml` and replace `YOUR_LICENSE_KEY_HERE` with your license key in the `cordova-background-geolocation` plugin `LICENSE` variable.

3. **Install dependencies and add Android platform**
   ```bash
   npm install
   npx cordova platform add android
   ```

4. **Build**
   ```bash
   npx cordova build android
   ```

5. **Install** the APK from `platforms/android/app/build/outputs/apk/debug/app-debug.apk` on a device or emulator.

---

## How to reproduce the crash

1. Launch the app (first launch may or may not crash).
2. Send to background (Home), then **kill the app from recents** (swipe away).
3. **Relaunch** the app. The crash often occurs on this relaunch.

If it does not crash, repeat kill + relaunch or use Settings → Force stop then relaunch.

---

## What’s in this repo

- **config.xml** – Cordova config with Android SDK 35 and cordova-background-geolocation 4.17.6.
- **www/index.html** – Minimal UI that calls `BackgroundGeolocation.ready()` on `deviceready`.
- **package.json** – cordova-android 13.x; plugins are installed from config.xml when you add the platform.

`platforms/` and `node_modules/` are not committed; add the platform and install deps as above.
