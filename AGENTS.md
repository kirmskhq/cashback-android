# Instructions for coding agents

Read [README.md](README.md) (Russian and English) for features, stack and layout. This file lists what
is easy to break. People keep their data only on their phone, so a bad update can lose it for good.

## Commands

You need JDK 17 or later and the Android SDK (platform 35), set through `ANDROID_HOME` or
`local.properties`. There is no CI, so run both before you finish:

```sh
sh ./gradlew testDebugUnitTest
sh ./gradlew assembleDebug
```

`gradlew` is not marked executable in git, hence `sh`. On Windows use `gradlew.bat`. Unit tests cover
only the reminder dates. Database upgrades and screens need a device or emulator; if you didn't check
them there, say so.

## Database changes

The database is in `app/src/main/java/com/mo/cashback/data/AppDatabase.kt`.

- For any change to an entity, raise `version`, add a migration, register it in `addMigrations()`,
  and commit the new file that the build writes to `app/schemas/`.
- Never add `fallbackToDestructiveMigration()`: it wipes people's data. Never edit a schema file that
  is already in `app/schemas/`.
- Built-in banks, categories and promos are inserted only when the database is first created. To
  give a new one to existing users, add it to the list **and** write a migration.
- Old migrations read today's `catalogBanks` and `seedPromos`. After changing those lists or the
  `Bank` or `Promo` fields, check that an upgrade from version 1 still works. Insert with
  `INSERT OR IGNORE`, because an earlier step may already have added the row.

## Product rules

- The app is offline: no accounts, analytics or `INTERNET` permission. Ask the owner before adding a
  permission or a dependency.
- The interface is in Russian only. Put new text in `app/src/main/res/values/strings.xml`.
- Data access goes through `CashbackRepository`. There is one `ViewModel` per screen and no
  dependency injection framework.
- Reminders must survive a reboot and an app update (`BootCompletedReceiver`).

## Releases

Only when the owner asks. Raise `versionCode` and `versionName` in `app/build.gradle.kts`, add an entry
to [CHANGELOG.md](CHANGELOG.md), and update the version in both halves of the README. The two halves
say the same thing, so change them together. Never commit an APK, a keystore or `local.properties`.
