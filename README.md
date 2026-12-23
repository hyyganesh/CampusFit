# CampusFit — Android app

Premium dark-mode college outfit inspiration app built with Kotlin + Jetpack Compose.

## Included features
- Outfit inspiration cards with photos and style tips
- Filters for vibe, occasion, weather, collection and budget
- Saved outfits (currently in-memory; they reset when the app process is cleared)
- My Style profile with local photo picker and style notes
- Shopping inspiration search for similar items
- Responsive Android UI

## Important limitations
- Outfit matching is rule-based, not AI-powered.
- Style notes are currently collected in the profile screen but are not yet used by the recommendation logic.
- Photos load from Unsplash and shopping searches open Google Shopping results, so internet access is needed.
- The profile photo picker selects an image locally; no photo is uploaded to a server.
- A full local Android build was not run as part of this package review.

## Build an APK using GitHub Actions (phone-friendly cloud build)
This project includes `.github/workflows/android-apk.yml`.

1. On your phone, open GitHub in Chrome and sign in.
2. Create a new repository, for example `CampusFit`.
3. Upload the project files and folders from this ZIP to the repository root. Keep the `app` folder and the Gradle files at the root.
4. Make sure `.github/workflows/android-apk.yml` is also uploaded. If the mobile uploader hides dot-folders, use **Add file → Create new file** in GitHub and create the path `.github/workflows/android-apk.yml`, then paste the workflow contents from this ZIP.
5. Open the repository's **Actions** tab, choose **Build CampusFit APK**, tap **Run workflow**, and confirm.
6. When the run finishes successfully, open that run and download the `CampusFit-debug-APK` artifact.
7. Extract the downloaded artifact ZIP. Install `app-debug.apk` on your Android phone. Android may ask you to allow installation from that browser or file manager.

The workflow builds a debug APK in GitHub's cloud; it does not require Android Studio or a laptop. A debug APK is suitable for testing, not Play Store release.

## Local development
Open the project in Android Studio, use JDK 17 and Gradle 8.9, install Android SDK Platform 35, then run `assembleDebug`.
