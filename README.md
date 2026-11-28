# Yotsuba

Yotsuba is a lightweight discipline tracker that runs as a static web app. It helps you build routines, plan focused work, and review your progress without requiring an account.

## What it includes

- Daily habit check-ins, streaks, custom habits, and an archive that keeps historical check-ins.
- A task list with due dates, priority, editing, and focus-session links.
- A focus timer, personal metrics, progress views, missions, points, and rewards.
- Dark and light themes, installable PWA support, and offline app-shell caching.

## Run or install

The app has no build step. Serve this folder from an HTTPS static host, then open the site in a browser. Use the browser's **Install app** or **Add to Home Screen** action to install it. The service worker caches the app shell after it has loaded once, so the interface can reopen offline.

## Your data and backups

Habit and task data is saved in local storage in the current browser profile. Yotsuba does not send tracker data to a shared cloud database, and data does not automatically sync between devices. In the **Points** tab, use **Download backup (.json)** to move your data. Restore the file on another device to transfer it; restoring replaces that browser's current tracker data.

The backup contains personal tracker data. Store it somewhere private. If you previously used a hosted version with automatic sync, the data already cached in a browser remains there; export it before clearing browser data or switching profiles.

The optional AI chat is separate from tracker storage. When configured, only chat messages you send are sent to the PC endpoint you provide.

## Android APK

The `android/` project packages the web app locally for Android. Follow [android/README.md](android/README.md) to build or install it. The Android app keeps its own local tracker data, separate from browser data.

## Customize

Use **Customize your habits** below the daily checklist to add, archive, or restore habits. New habits can include an area or skill label. The **Points** tab controls point values, rewards, and data backups.
