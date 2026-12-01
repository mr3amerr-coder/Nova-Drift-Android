# Nova Drift: Android project

A one-tap orbit game packaged as a native Android app (WebView, no internet permission).
GitHub Actions builds an installable APK and a Play-ready AAB on every push.

## Get the APK
1. Create a GitHub repository and push this folder to the `main` branch.
2. Open **Actions > Build Android**, wait for the green check, then download the `nova-drift-android` artifact.
3. Copy `app-debug.apk` to your phone and install it (allow installs from your browser or file manager).

## Release build for Google Play
1. Create an upload key once and keep the file safe:
   `keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000`
2. Encode it: `base64 -w0 upload.jks` (Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("upload.jks"))`).
3. In the repository open **Settings > Secrets and variables > Actions** and add `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` (use `upload`) and `KEY_PASSWORD`.
4. Push a tag: `git tag v1.0.0 && git push --tags`. The workflow signs the build and attaches `app-release.apk` and `app-release.aab` to a GitHub Release. Upload the `.aab` in Play Console.

Without these secrets the release build is signed with the debug key. That is fine for testing, but Google Play rejects it.

## Before you submit
- Change `applicationId` in `app/build.gradle` to your own unique id, for example `com.yourname.novadrift`. Leave `namespace` as it is.
- The app targets Android 16 (API 36), the level Google Play requires for new apps since 31 August 2026.
- Personal developer accounts created after 13 November 2023 must run a closed test with at least 12 testers for 14 days before applying for production access.
- Host `PRIVACY.md` (GitHub Pages works), put your email in it, and paste its URL into Play Console. Data safety answer: no data collected.
- `store/icon-512.png` is the store icon. You still need a 1024x500 feature graphic and at least two phone screenshots.
- `versionCode` follows the GitHub run number, so every upload increases automatically.
