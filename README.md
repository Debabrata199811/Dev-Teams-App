# Dev Teams Android Project (Starter)

This is an Android Kotlin starter app with a simple Admin/Rider demo interface and GitHub Actions workflow to build a debug APK.

## Build APK from GitHub
1. Upload/extract these project files into your `Dev-Teams-App` repository (the ZIP itself is not a runnable Android project unless extracted).
2. Ensure `.github/workflows/android.yml` is included.
3. Open the repository's **Actions** tab and enable Actions if prompted.
4. Run the workflow named **Build Dev Teams APK** (or push a commit).
5. When the run succeeds, open the workflow run → **Artifacts** → download `dev-teams-debug-apk`.
6. Extract the artifact ZIP and install the `.apk` on your Android phone. Android may ask to allow installs from that browser/file manager.

## Important
This is a UI starter/demo only. It does NOT yet provide real rider GPS uploads, a cloud admin dashboard, real order/OTP database, secure authentication, or group voice calling. Those require backend configuration, permissions, and a calling service. Do not use this demo for actual employee tracking until consent, security, and production setup are in place.
