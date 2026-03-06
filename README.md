# Capacitor Android APK Build Guide

This guide explains how to install, configure, and build an Android APK using Capacitor.

---

## 1. Prerequisites

Make sure the following tools are installed:

* Node.js (LTS version recommended)
* npm (comes with Node.js)
* Android Studio
* Android SDK (installed via Android Studio)

### Verify Node Installation

```bash
node -v
npm -v
```

---

## 2. Create or Prepare Your Project

### Option A: Create a New Capacitor App

```bash
npm init @capacitor/app
```

Follow the prompts to configure your app.

### Option B: Add Capacitor to an Existing Web Project

Install dependencies:

```bash
npm install @capacitor/core @capacitor/cli
```

Initialize Capacitor:

```bash
npx cap init
```

Configure your `capacitor.config.ts` (or `.json`):

```ts
webDir: 'dist' // or build/www depending on your project
```

---

## 3. Build Web Assets

Capacitor wraps your built web files.

For framework projects (React, Vue, etc.):

```bash
npm run build
```

For plain HTML projects, ensure files are inside the configured `webDir`.

---

## 4. Add Android Platform

Run this once:

```bash
npx cap add android
```

This creates an `/android` directory in your project.

---

## 5. Sync Web Code to Android

Whenever you update your web code:

```bash
npx cap sync android
```

Alternative (copy only):

```bash
npx cap copy android
```

---

## 6. Open Project in Android Studio

```bash
npx cap open android
```

---

## 7. Build Debug APK (Testing)

Inside Android Studio:

1. Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**
2. Wait for the build to complete
3. Click **Locate** to find the APK

Default location:

```
android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 8. Build Release APK (Production)

Inside Android Studio:

1. Go to **Build → Generate Signed Bundle / APK**
2. Select **APK**
3. Create or select a keystore
4. Choose release build type
5. Complete the wizard

Release APK location:

```
android/app/build/outputs/apk/release/app-release.apk
```

---

## 9. Typical Development Workflow

```bash
npm run build
npx cap sync android
npx cap open android
```

Then build from Android Studio.

---

## 10. Optional: Build from Command Line (Debug)

From the `android` directory:

```bash
./gradlew assembleDebug
```

On Windows:

```bash
gradlew.bat assembleDebug
```

---

## 11. Notes

* Always run `npm run build` before syncing.
* Always run `npx cap sync android` after updating web assets.
* APK signing is required for Play Store submission.
* For Play Store, consider generating an Android App Bundle (AAB) instead of APK.

---

## Done 🎉

Your Android APK is now ready for testing or distribution.
