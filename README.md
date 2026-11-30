# Expense & Goals Tracker

A lightweight, offline-first mobile expense and savings goals tracker built with **Flutter**, **Riverpod**, **Drift (SQLite)**, and **Supabase Cloud Auth**.

🌐 **Landing Page & Interactive Preview:** [https://expense-track-mobile-app.pages.dev/](https://expense-track-mobile-app.pages.dev/)

## Features

- **Dashboard & Monthly Summary:** Track total income, total expenses, net savings, and target expense status with Today / This Week / This Month breakdowns and category pills.
- **Savings Goals:** Create and track active and completed financial goals with progress bars.
- **Monthly History & Filters:** Filter transactions by date (`All`, `Today`, `Yesterday`, or custom calendar date) and review monthly summaries.
- **Offline-First Storage (Drift SQLite):** Fast, reliable local persistence with zero loading delays.
- **Supabase Cloud Auth & Guest Mode:** Sign in with an online account or fall back seamlessly to offline Guest Mode.
- **Multi-Currency Support:** Switch between `USD`, `BDT`, `EUR`, `GBP`, `INR`, `CAD`, `AUD`, `JPY`, `SAR`, and `AED`.
- **Auto-Update Checker & Notifications:** Built-in release update alerts and local reminders.

## 📱 Download (Android)

Latest Release: **v2.0.2** (< 10 MB)

| Architecture | Recommended For | Download |
|---|---|---|
| `arm64-v8a` | Android 10–15 (most 64-bit phones) | [Download APK](https://github.com/khademul-menaliam/expence_calculate_mobile_app/releases/download/v2.0.2/app-arm64-v8a-release.apk) |
| `armeabi-v7a` | Android 5.0–9 (32-bit devices) | [Download APK](https://github.com/khademul-menaliam/expence_calculate_mobile_app/releases/download/v2.0.2/app-armeabi-v7a-release.apk) |
| `x86_64` | Emulators & x86 tablets | [Download APK](https://github.com/khademul-menaliam/expence_calculate_mobile_app/releases/download/v2.0.2/app-x86_64-release.apk) |

Or browse all versions on [GitHub Releases](https://github.com/khademul-menaliam/expence_calculate_mobile_app/releases).

## 🛠️ Build from Source

```bash
git clone --branch v2 --single-branch https://github.com/khademul-menaliam/expence_calculate_mobile_app.git
cd expence_calculate_mobile_app
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
```

## Tech Stack

- **Framework:** Flutter (Material 3)
- **State Management:** `flutter_riverpod`
- **Local Database:** `drift` + `sqlite3_flutter_libs`
- **Notifications:** `flutter_local_notifications`
- **Preferences:** `shared_preferences`

## Author

- **Khademul Islam** — [khademulislam.netlify.app](https://khademulislam.netlify.app/)
