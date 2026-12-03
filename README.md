# Klyro Android wrapper

This Android project opens the public Klyro website in a native Android WebView.
It keeps JavaScript and browser storage enabled for Supabase sign-in, and supports choosing profile images from the Android file picker.

Website loaded by the app: https://klyrochatting.netlify.app/

## Get the APK using GitHub Actions

1. Open the repository's **Actions** tab.
2. Select **Build Klyro APK**.
3. Wait for the workflow to finish.
4. Open the completed run and download the **Klyro-debug-APK** artifact.
5. Extract the downloaded ZIP. The installable file inside is `app-debug.apk`.

The workflow runs automatically whenever you push a commit to `main` or `master`.

## Build locally

Open this folder in Android Studio and build the `app` module, or use Gradle 8.9 with JDK 17 and Android SDK Platform 35:

```bash
gradle assembleDebug
```

The APK is created at `app/build/outputs/apk/debug/app-debug.apk`.

## Notes

- This is a **debug APK** for personal testing, not a Play Store release build.
- The APK loads the deployed Netlify site. Website updates appear in the app after the site is redeployed; the APK usually does not need rebuilding for website-only changes.
- The app needs an internet connection to load Klyro.
