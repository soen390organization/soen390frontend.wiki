# Deploying the Ionic App to Android

This guide walks through deploying an Ionic app to a real Android device or emulator using Capacitor.

---

## Prerequisites

Ensure the following are installed:

- Node.js & npm
- Ionic CLI
- Android Studio (with SDK)
- Java JDK
- A physical Android device with USB Debugging **or** emulator

---

## Project Setup & Build

### 1. Install Capacitor & Add Android Platform

```bash
npm install @capacitor/core@7.1.0 @capacitor/cli@7.1.0 @capacitor/android@7.1.0
ionic build --configuration=maps
ionic cap add android
ionic cap copy
ionic cap sync
```
---

## Open Android Studio

```bash
ionic cap open android
```

Android Studio will open the native Android project. Wait for Gradle sync to finish.

---

## Add Location Permissions

Open `android/app/src/main/AndroidManifest.xml` and add:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

![image](https://github.com/user-attachments/assets/ad065a22-47a9-4d17-816b-c6ed3fbfbfdc)

---

## Run the App

From Android Studio:

- Choose a device or emulator from the toolbar
- Click the green **Run** button

![image](https://github.com/user-attachments/assets/8bb47882-daa7-47f8-82ab-16b7e6f392a2)

---

## Rebuilding After Frontend Changes

Each time you modify your Ionic frontend:

```bash
ionic build configuration=maps
ionic cap copy 
ionic cap sync
```

---

## Generate APK

To generate an APK:

```
Build > Build Bundle(s) / APK(s) > Build APK(s)
```

Then locate the APK in the output directory.

---

## Tips

- Always match Capacitor versions across core, CLI, and Android
---

