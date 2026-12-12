# ToDoApp

[![en](https://img.shields.io/badge/lang-en-blue.svg)](README.md)
[![ru](https://img.shields.io/badge/lang-ru-red.svg)](README.ru.md)
[![wakatime](https://wakatime.com/badge/user/1d230f86-133e-401a-ace9-7805218f18d8/project/65aeb806-8e59-4e25-b954-7ae03f15a76e.svg)](https://wakatime.com/badge/user/1d230f86-133e-401a-ace9-7805218f18d8/project/65aeb806-8e59-4e25-b954-7ae03f15a76e)

An Android task list built at the [Yandex Summer School of Mobile Development](https://yandex.ru/yaintern/schools/mobile). Create and edit tasks offline, mark them complete and sign in with Yandex ID from Settings to sync your list.

Find release APKs in the [Telegram channel](https://t.me/gribtodoappyandexsummerschool).

## Build and run

Use JDK 17 and Android SDK Platform 34. Create an untracked `secrets.properties` in the repository root before opening the project in Android Studio or running Gradle. The build reads this file during configuration, including for debug builds and unit tests. Keep all seven entries.

```properties
YANDEX_CLIENT_ID=

TELEGRAM_BOT_API=
TELEGRAM_CHAT_ID=

KEY_STORE_PATH=
KEY_STORE_PASSWORD=
KEY_ALIAS=
KEY_PASSWORD=
```

- Set `YANDEX_CLIENT_ID` to the client ID from [Yandex ID](https://id.yandex.ru/) for sign-in.
- The Telegram reporter uses the bot token and chat ID. Leave both empty for local testing.
- For the `release-signed` variant, supply the keystore path, passwords and alias. Keep the keystore outside the repository. For debug builds you can leave these four values empty.

Run the unit tests from the project root. Connect a device or start an emulator running Android 8.0 (API 26) or later before installing the debug APK. On Windows, replace `./gradlew` with `.\gradlew.bat`.

```sh
./gradlew :core:utils:testDebugUnitTest :core:data:testDebugUnitTest :core:network:testDebugUnitTest
./gradlew :app:installDebug
```

Open the app from the launcher. While signed out and offline, save a task, close the app and reopen it. The task should still be in the list. Edit its text and mark it complete to check both changes.

## Stack

Kotlin, Jetpack Compose, [Collapsing Toolbar](https://github.com/onebone/compose-collapsing-toolbar), Dagger 2, Room, DataStore, WorkManager, Ktor, Kotlinx Serialization and the [Yandex Login SDK](https://yandex.ru/dev/id/doc/ru/mobileauthsdk/about).

## Contributing

Read [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md). Create a topic branch from `master` and open a pull request targeting `master` for review and manual merge.

See the [architecture](docs/architecture.md), [decision log](docs/decisions/README.md) and [changelog](CHANGELOG.md).

## CI and manual delivery

Pull requests automatically check naming and documentation. Changes to the application also run `bash ./gradlew --no-daemon :app:assembleDebug` without delivery credentials. Signed APK delivery to Telegram requires a manual [**Deliver signed APK**](.github/workflows/pr-build.yml) run in GitHub Actions on `master` (`workflow_dispatch`). Review the revision and destination before starting it. Neither pushes nor pull requests deliver artifacts.
