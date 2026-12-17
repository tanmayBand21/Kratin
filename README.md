# Medicine Manager & Reminder

An Android application for managing medicine schedules for multiple family members on one device. It stores profile and medicine records locally and provides scheduled reminders.

> **Status:** Academic/personal Android project. The existing Android build configuration is legacy and has not yet been verified on current Android versions.

## Features

- Create and manage multiple family-member profiles.
- Add, update, and delete medicine records for each profile.
- Store medicine quantity, reminder time, selected days, and enabled state.
- Display users and their medicines in RecyclerView lists.
- Persist data locally with SQLite through Android's `SQLiteOpenHelper`.
- Trigger reminder notifications using an Android `BroadcastReceiver`.

## Technology

- **Language:** Java
- **Platform:** Android
- **UI:** XML layouts, AndroidX AppCompat, RecyclerView, Material Components
- **Persistence:** SQLite
- **Build:** Gradle

## Project structure

```text
app/src/main/
  java/com/example/medmanager/
    mydatabase/       # SQLite database helper
    *Activity.java    # Screens and reminder flow
    *Adapter.java     # RecyclerView adapters
  res/
    layout/           # Screen and dialog layouts
    values/           # App resources and themes
  AndroidManifest.xml
```

## Getting started

1. Clone this repository.
2. Open the project in Android Studio.
3. Allow Android Studio to sync Gradle and install the required Android SDK components.
4. Start an emulator or connect an Android device.
5. Run the `app` configuration.

### Existing build configuration

The current project declares compile SDK 30, target SDK 30, minimum SDK 16, and Gradle wrapper 6.5. These are legacy settings and may require toolchain adjustments in a modern Android Studio installation.

## Data model

The SQLite database defines two primary tables:

- `USER`: family-member profile records.
- `MEDICINE`: medicine details associated with a user through `USER_ID`.

Medicine records include a name, quantity, schedule time, selected days, and an enabled flag.

## Testing and verification

Test source-set directories exist, but meaningful automated test coverage has not been confirmed. Build and runtime behaviour should be verified before describing this project as production-ready.

## Recommended next improvements

- Upgrade Android Gradle Plugin, Gradle wrapper, compile SDK, and target SDK as a compatible set.
- Review exact-alarm and notification permission behaviour on modern Android versions.
- Verify reminder restoration after device restart.
- Add tests for database operations and reminder scheduling.
- Review lifecycle handling, database cursor cleanup, and resource management.
- Replace externally hosted screenshots with screenshots owned by this project author.

## Disclaimer

This application is a reminder and record-keeping aid. It is not a medical device and does not provide medical advice. Users should follow instructions from qualified healthcare professionals.
