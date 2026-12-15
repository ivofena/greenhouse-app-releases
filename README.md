# Greenhouse app releases

Android APK files for the greenhouse controller app. No source code or firmware lives here.

The app checks this repo's releases for a newer version, shows "Update available", downloads the APK
and asks the phone to install it.

## How a release must look

- **Tag:** `app-vX.Y.Z` (for example `app-v1.4.0`), higher than the version on the phone.
- **File:** one `.apk` attached, named `greenhouse-X.Y.Z-debug.apk` (or `greenhouse-X.Y.Z.apk`).
- **Published:** drafts and pre-releases are skipped, so a pre-release can be used for testing first.
- **Same signing key** as the installed app, or Android refuses to install it over the old one.
- The release text is shown in the app as "What's new" (first 2000 characters).

## Publishing one

```
gh release create app-v1.4.0 greenhouse-1.4.0-debug.apk \
  --repo ivofena/greenhouse-app-releases --title "1.4.0" --notes "What changed"
```
