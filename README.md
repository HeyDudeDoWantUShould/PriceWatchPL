# PriceWatch PL v2 — Android APK build

This repository is configured to build a debug APK using GitHub Actions.

## Build
- Push to `main`, or open Actions and manually run **Build PriceWatch PL APK**.
- When the workflow completes, open its run and download the `PriceWatchPL-debug-apk` artifact.
- Extract the artifact ZIP to get `app-debug.apk`, then open it on your Android phone.

## Important
The app currently stores product details and selected source preferences and schedules a WorkManager check every six hours. Retailer live-price adapters are not connected yet. It does not yet fetch live prices from Allegro, Ceneo, Amazon, or other shops.
