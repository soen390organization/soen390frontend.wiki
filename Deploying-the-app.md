# Deploying the Ionic App to Android & iOS

This guide walks through deploying an Ionic app to a real Android/iOS device or emulator using Capacitor.

---

## Prerequisites

Ensure the following are installed:

- Node.js & npm
- Ionic CLI
- Android Studio (with SDK) for Android deployment
- Java JDK
- A physical Android/iOS device with USB Debugging **or** emulator
- Xcode for iOS deployment

---

## Deploying the App to Android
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

## Deploying the App to iOS
### Install CocoaPods (Mac Only)

```bash
sudo gem install cocoapods
```
---
### Install Capacitor & Add iOS Platform
```bash
npm install @capacitor/ios@7.1.0
ionic cap add ios
ionic cap copy
ionic cap sync
```
---
### Open Xcode 

```bash
ionic cap open iOS
```
---
### Run the app on iOS
In Xcode:

1. Select a connected device or choose a simulator from the toolbar.
2. Click the Run button (the play icon) to build and deploy the app.
---
## Tips

- Always match Capacitor versions across core, CLI, and Android/iOS