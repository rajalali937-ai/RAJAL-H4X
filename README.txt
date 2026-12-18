RS X SENSI - Free Fire MAX Android Project

Design: Black + Blue Gaming theme.
Included UI:
- RS X SENSI dashboard
- Profile toggles: Aim Profile, FPS Profile, Low-Latency Profile, Headshot Profile
- Gun selection: UMP, Desert Eagle, M1887
- Adjustable sensitivity sliders
- Open Free Fire MAX button

IMPORTANT
This ZIP is Android source code, not a compiled APK. It requires Android SDK and Gradle to build.

Build locally with Android Studio:
1. Open this project folder in Android Studio.
2. Allow Gradle sync and install Android SDK 35 if prompted.
3. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Find the APK under app/build/outputs/apk/debug/app-debug.apk.

Build from a phone using GitHub Actions:
1. Create a GitHub repository and upload the contents of this project.
2. Open the repository's Actions tab.
3. Select "Build RS X SENSI APK" and press Run workflow.
4. When it finishes, open the run and download the artifact named RS-X-SENSI-debug-apk.

The app launches the installed Free Fire MAX package (com.dts.freefiremax). The profile switches and sliders are in-app controls; they do not change Free Fire MAX gameplay or game files.

UPDATED IN THIS VERSION
- Added an animated loading screen before the dashboard.
- Fixed the GitHub Actions build setup by installing Gradle 8.9 explicitly.
- Added support for a personal background photo.

PERSONAL BACKGROUND PHOTO
Put your photo in:
app/src/main/res/drawable/rajal_background.jpg
Use a JPG or PNG image. Keep the resource name exactly "rajal_background".
The app will automatically use it as the dashboard background. If the file is
not present, the app uses the built-in blue gradient background.

PERSONAL PHOTO ALREADY INCLUDED
- Your uploaded portrait is installed as the dashboard background at drawable-nodpi/rajal_background.jpg.


FIXES IN THIS REPAIRED PACKAGE
- GitHub Actions explicitly accepts Android SDK licenses and installs API 35/build tools 35.0.0 before building.
- Build runs a clean assembleDebug and fails clearly if the APK artifact is missing.
- Sensitivity sliders support values up to 200.
- The loading-screen callback is cancelled if the Activity is destroyed.

NOTE: Sliders and profile switches are UI-only; they do not change Free Fire MAX internal settings or game files.
