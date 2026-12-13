# MiniApp

A minimal Android demo app. The app label and package do not contain any personal nickname.

## Build the APK in the cloud

1. Create a new GitHub repository.
2. Upload the contents of this folder to the repository (keep the `.github` folder).
3. Open the repository's **Actions** tab.
4. Select **Build Android APK**, then choose **Run workflow** (or push to `main`).
5. When the workflow finishes, open its run and download the artifact named `MiniApp-debug-apk`.
6. Extract the downloaded ZIP to get `app-debug.apk`.

This produces a debug APK for testing. For public distribution, create a signed release APK and publish it through a download page / object storage such as Cloudflare R2.

## App details

- Display name: MiniApp
- Package: `com.example.miniapp`
- Version: `1.0`
- Minimum Android: 6.0 (API 23)
