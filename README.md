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

## Build an APK using GitHub Actions (works from a phone)
1. On github.com, create a new repository (tick "Add a README file").
2. Choose **Add file > Upload files**, upload this whole ZIP (do not extract it), and commit.
3. Choose **Add file > Create new file**, name it `.github/workflows/build.yml`, paste the contents of `build.yml`, and commit.
4. Open **Actions > Build CampusFit APK > Run workflow**.
5. When the run succeeds, download `CampusFit-debug-APK`, extract it and install `app-debug.apk`.

A debug APK is for testing, not Play Store release.

## Local development
Open the project in Android Studio, use JDK 17 and Gradle 8.9, install Android SDK Platform 35, then run `assembleDebug`.
