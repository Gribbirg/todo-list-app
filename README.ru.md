# Список дел

[![en](https://img.shields.io/badge/lang-en-blue.svg)](README.md)
[![ru](https://img.shields.io/badge/lang-ru-red.svg)](README.ru.md)
[![wakatime](https://wakatime.com/badge/user/1d230f86-133e-401a-ace9-7805218f18d8/project/65aeb806-8e59-4e25-b954-7ae03f15a76e.svg)](https://wakatime.com/badge/user/1d230f86-133e-401a-ace9-7805218f18d8/project/65aeb806-8e59-4e25-b954-7ae03f15a76e)

Приложение для Android, разработанное в [Летней школе мобильной разработки Яндекса](https://yandex.ru/yaintern/schools/mobile). Без интернета можно создавать и редактировать задачи, отмечать их выполненными. Чтобы синхронизировать список, войдите через Яндекс ID в настройках.

Скачать APK можно в [Telegram-канале](https://t.me/gribtodoappyandexsummerschool).

## Сборка и запуск

Установите JDK 17 и Android SDK Platform 34. До открытия проекта в Android Studio или запуска Gradle создайте в корне проекта файл `secrets.properties`. Не добавляйте его в Git. Gradle читает файл на этапе настройки даже для отладочной сборки и модульных тестов. Сохраните все семь полей.

```properties
YANDEX_CLIENT_ID=

TELEGRAM_BOT_API=
TELEGRAM_CHAT_ID=

KEY_STORE_PATH=
KEY_STORE_PASSWORD=
KEY_ALIAS=
KEY_PASSWORD=
```

- Для входа укажите идентификатор клиента из [Яндекс ID](https://id.yandex.ru/) в поле `YANDEX_CLIENT_ID`.
- Плагин отчётов в Telegram использует токен бота и идентификатор чата. Для локальной проверки оставьте оба значения пустыми.
- Для варианта `release-signed` укажите путь к хранилищу ключей, пароли и псевдоним ключа. Храните ключи вне репозитория. Для отладочной сборки можно оставить эти четыре значения пустыми.

Запустите модульные тесты из корня проекта. Перед установкой отладочного APK подключите устройство или запустите эмулятор с Android 8.0 (API 26) или новее. В Windows замените `./gradlew` на `.\gradlew.bat`.

```sh
./gradlew :core:utils:testDebugUnitTest :core:data:testDebugUnitTest :core:network:testDebugUnitTest
./gradlew :app:installDebug
```

Откройте приложение из списка установленных программ. Без входа в аккаунт и без интернета сохраните задачу, закройте приложение и откройте его снова. Задача должна остаться в списке. Измените её текст и отметьте задачу выполненной. Убедитесь, что оба изменения видны в списке.

## Стек

Kotlin, Jetpack Compose, [Collapsing Toolbar](https://github.com/onebone/compose-collapsing-toolbar), Dagger 2, Room, DataStore, WorkManager, Ktor, Kotlinx Serialization и [SDK авторизации Яндекса](https://yandex.ru/dev/id/doc/ru/mobileauthsdk/about).

## Участие в разработке

Прочитайте [AGENTS.md](AGENTS.md) и [CONTRIBUTING.md](CONTRIBUTING.md). Создайте тематическую ветку от `master` и откройте pull request в `master`. После ревью изменения объединяют вручную.

См. [архитектуру](docs/architecture.md), [журнал решений](docs/decisions/README.md) и [историю изменений](CHANGELOG.md).

## CI и ручная доставка

Для каждого PR автоматически проверяются название ветки, заголовок и документация. При изменениях приложения дополнительно выполняется `bash ./gradlew --no-daemon :app:assembleDebug` без учётных данных для доставки. Отправка подписанного APK в Telegram выполняется только при ручном запуске [**Deliver signed APK**](.github/workflows/pr-build.yml) в GitHub Actions на ветке `master` (`workflow_dispatch`). Перед запуском проверьте ревизию и получателя. Открытие PR и отправка коммитов доставку не запускают.
