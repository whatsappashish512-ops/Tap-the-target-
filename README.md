# Tap the Target — Android App
**Developer:** Ashish  
**Package ID:** `com.ashish.tapthetarget`

This is a complete, offline-ready Android Studio project wrapping your custom **Tap the Target** game (with custom launcher icons, 5 background themes, 3 difficulty modes, lives, combos, bombs, bonus stars, and pause/resume).

## How to build the installable APK

1. Extract this `.zip` file.
2. Open **Android Studio** and select **Open**, then choose the extracted `TapTheTarget_Android_Ashish` folder.
3. Wait for Gradle sync to finish.
4. In the top menu, click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Click **locate** in the notification to grab `app-debug.apk`, copy it to your Android phone, and tap to install!

## What's inside
- `app/src/main/assets/index.html` — Complete offline game (Developed by Ashish)
- `app/src/main/java/com/ashish/tapthetarget/MainActivity.java` — WebView host with saved high scores/themes
- `app/src/main/res/mipmap-*/ic_launcher.png` — Custom launcher icons for all Android screen densities
- `app/src/main/AndroidManifest.xml` — App name, icon, and portrait lock
