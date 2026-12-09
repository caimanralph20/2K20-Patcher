# libnba2k20 Patcher for Android

This Android Studio project wraps the supplied `libnba2k20 patcher` HTML tool in an Android WebView. The patch engine runs locally on the device. Selecting a library opens Android's file picker; saving a patched library opens Android's Save dialog.

## Build without a PC (GitHub Actions)

1. On your phone, sign in to GitHub and create a **public or private** repository, for example `libnba2k20-patcher`.
2. Upload the **contents** of this project folder to the repository (the `.github/workflows/android.yml` file must be included). The default branch should be named `main`.
3. Open the repository's **Actions** tab. If prompted, enable Actions.
4. Select **Build Android APK** and tap **Run workflow**. You can also trigger it by pushing a commit to `main`.
5. When the run finishes successfully, open that run and download the artifact named `libnba2k20-patcher-debug-apk`.
6. Extract the ZIP on your phone and install `app-debug.apk`. Android may ask you to allow installation from your browser or file manager.

The workflow builds a debug APK. It is suitable for installing and testing; it is not a Play Store release build.

## Build with Android Studio

Open this folder in Android Studio and run the `app` configuration, or run:

```bash
gradle :app:assembleDebug
```

The APK is created at `app/build/outputs/apk/debug/app-debug.apk`.

## Notes

- Package ID: `com.libnba2k20.patcher`
- Minimum Android version: Android 6.0 (API 23)
- The original `.so` is not overwritten. The patcher creates a separate `_patched.so` file.
- Keep backups of original libraries and test patched files carefully.
