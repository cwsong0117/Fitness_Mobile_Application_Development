# FitTrack (GamFui Fitness)

A Flutter fitness and nutrition tracker built as a school project. Users log workouts,
GPS-tracked runs, meals, water and weight, and see their daily progress. The backend is
[Supabase](https://supabase.com) (Postgres, Auth and Storage).

Main repository: [WeiHao3705/Mobile_Application_Development](https://github.com/WeiHao3705/Mobile_Application_Development)

## Features

| Area | What it does |
|---|---|
| Accounts | Sign up, login, password reset by email link, admin dashboard |
| Home | Daily calories and macros, hydration progress, BMI card |
| Exercise | Exercise library with images and videos, workout plans, workout logging with a rest timer |
| Aerobic | GPS-tracked run, walk and ride with a live map and route image; manual indoor sessions (treadmill, track, swimming) |
| Nutrition | Foods and meals with photos, daily goals, nutrition analysis charts |
| Profile | Weight log, water intake history, BMI calculator, profile photo |
| Other | Meal reminder notifications, sharing |

## Tech stack

- Flutter 3.44 (Dart `^3.11`), state with [provider](https://pub.dev/packages/provider)
- Supabase: Postgres tables, Auth, Storage buckets
- Maps and location: `flutter_map` (OpenStreetMap tiles), `geolocator`, `geocoding`
- Charts: `fl_chart`, `syncfusion_flutter_gauges`
- Notifications: `flutter_local_notifications`

## Getting started

### 1. Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) on the stable channel (tested with 3.44.9)
- Android Studio with the Android SDK, then accept the licenses:
  ```bash
  flutter doctor --android-licenses
  ```
- An Android emulator or phone (recommended), or Chrome for the web build
- Run `flutter doctor` and fix anything it reports for the platform you want

### 2. Get the code

```bash
git clone https://github.com/WeiHao3705/Mobile_Application_Development.git
```
```bash
cd Mobile_Application_Development
```
```bash
flutter pub get
```

### 3. Run it

```bash
flutter devices
```
```bash
flutter run -d <device-id>
```

| Target | Status |
|---|---|
| Android | Recommended. GPS tracking, notifications and the camera need a phone or emulator |
| Web (Chrome / Edge) | Works for most screens. GPS tracking and notifications are limited. The first debug build takes a few minutes |
| Windows desktop | Currently fails to build, see [Known issues](#known-issues) |
| iOS | Not tested. Background location is not configured |

## Backend (Supabase)

The app connects to the team's Supabase project set in
[`lib/config/supabase_config.dart`](lib/config/supabase_config.dart), so it works right after
cloning.

- The key in that file is the **anon (public) key**. It is designed to ship inside apps and is
  protected by Row Level Security. Never put the `service_role` key in the app or the repo.
- Free Supabase projects **pause after about a week without activity**. If login suddenly fails
  with connection errors, open the Supabase dashboard and restore the project.

### Using your own Supabase project

1. Create a project at [supabase.com](https://supabase.com).
2. Open **SQL Editor**, paste [`supabase/schema.sql`](supabase/schema.sql) and run it. It creates
   all tables, security policies and storage buckets. Only run it on a **new, empty** project.
3. **Authentication → Providers → Email**: turn off "Confirm email" while developing.
4. **Authentication → URL Configuration**: add `com.gamfui.fitness://reset-callback` as a
   redirect URL so password reset links open the app.
5. Copy the project URL and anon key from **Settings → API** into
   `lib/config/supabase_config.dart`.
6. The exercise library starts empty and the repo has no seed data. Export the `Exercise`
   table as CSV from the team's project (**Table Editor → Export → CSV**), then import it into
   yours with **Table Editor → Import data from CSV**.

To make an account an admin, run this in the SQL Editor:

```sql
UPDATE "User" SET is_admin = true WHERE username = 'your-username';
```

`schema.sql` was rebuilt from the app's code, so column types are best guesses. If an insert
fails, compare the table with the error message and adjust.

## Project structure

```
lib/
  config/       Supabase URL and anon key
  controllers/  ChangeNotifier state (auth, meals, food, GPS tracking)
  models/       Data classes matching the Supabase tables
  repository/   Supabase queries, one repository per table
  services/     Business logic: location, notifications, image upload, caching
  theme/        AppColors and light/dark themes
  utils/        Small helpers, e.g. manual session calculations
  views/        Screens, plus dialogs/ and widgets/
supabase/       schema.sql for setting up a new backend
test/           Unit and widget tests
assets/audio/   Rest timer sound
```

Requests flow **view → controller → service → repository → Supabase**.
[`nutritionModule.md`](nutritionModule.md) traces the meal, food and analytics features through these layers.

## Tests and checks

```bash
flutter analyze
```
```bash
flutter test
```

`flutter analyze` reports many info-level lints (deprecated `withOpacity`, `print` calls and
similar) but should show **no errors**. Keep it that way.

## Known issues

**Windows build fails.** Two separate problems:

- `Cannot open include file: 'jni.h'`: the `jni` plugin needs a JDK. Set `JAVA_HOME` to an
  installed JDK folder that contains `include\jni.h`. For one PowerShell session:
  ```powershell
  $env:JAVA_HOME = "C:\Program Files\Java\<your-jdk-folder>"
  ```
- `error STL1011 ... <experimental/coroutine> ... deprecated`: the Visual Studio 2026 compiler
  rejects old code in the `audioplayers_windows` and `permission_handler_windows` plugins. Use
  Android or web until the plugins are upgraded.

Windows builds also need **Developer Mode** turned on (Settings → System → For developers),
because Flutter plugins use symlinks.

**Generated plugin files show as modified.** After building on Windows, files under
`windows/flutter/`, `linux/flutter/` and `macos/Flutter/` often change only in line endings.
Don't commit them. Restore them with:

```bash
git checkout -- windows/flutter linux/flutter macos/Flutter
```

**GPS doesn't work indoors.** Satellites can't reach the phone inside buildings. Use
**"Indoors or no GPS? Log manually"** on the aerobic start page for treadmill, indoor track or
pool sessions.

**Android warns about sensitive permissions when installing.** The debug APK asks for location,
exact alarms (meal reminders) and notifications, which Play Protect or phone security apps may
flag. Choose "Install anyway", or install over USB with `flutter run` (on Xiaomi phones, turn on
"Install via USB" in Developer options).

## More documentation

- [`nutritionModule.md`](nutritionModule.md): meal, food and analytics features traced from button to repository
- [`NUTRITION_ANALYSIS_GUIDE.md`](NUTRITION_ANALYSIS_GUIDE.md): daily, weekly and monthly nutrition analysis
- [`SHARED_PREFERENCES_AND_NOTIFICATIONS_GUIDE.md`](SHARED_PREFERENCES_AND_NOTIFICATIONS_GUIDE.md): search history and notifications

## Contributing

1. Fork the main repository and create a branch from `main`.
2. Run `flutter analyze` and `flutter test` before you push.
3. Open a pull request into `main` of the main repository.

Conventions:

- Use colors from `AppColors` or the theme rather than hard-coded `Color(...)` values.
- Database access goes in `lib/repository/`, not in views.
- Never commit secrets (the `service_role` key, passwords) or build output.
