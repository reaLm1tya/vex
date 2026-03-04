# Вариант B: подпись через папку (для GitHub Actions → AltStore)

Сборка IPA в GitHub Actions использует эту папку для подписи, если секрет `CODESIGNING_ZIP_BASE64` не задан.

## Что положить сюда

1. **certs/** — сертификат разработчика:
   - Один файл `.p12` (Development или Distribution).
   - Пароль при экспорте лучше оставить пустым (как ожидает `ImportCertificates.py`).

2. **profiles/** — provisioning profiles:
   - Файлы `.mobileprovision` для приложения и расширений.
   - **Важно:** в профилях должны быть `team_id` и `bundle_id`, совпадающие с теми, что в `build-system/appcenter-configuration.json` (сейчас `team_id: C67CF9S4VU`, `bundle_id: ph.telegra.Telegraph`).
   - Нужны профили для: основное приложение (Telegram), Intents, NotificationContent, NotificationService, Share, WatchApp, WatchExtension, Widget, BroadcastUpload — в зависимости от того, что вы собираете.

Если используете свой Apple Developer аккаунт, измените `team_id` и `bundle_id` в `build-system/appcenter-configuration.json` под свои значения и создайте профили под этот bundle id.

## Безопасность

- Файлы `.p12` и `.mobileprovision` — секретные. Для открытого репозитория лучше использовать **вариант A** (секрет `CODESIGNING_ZIP_BASE64`).
- Для приватного репозитория можно хранить подпись здесь и не коммитить их в git (добавьте в `.gitignore`), но тогда в CI подпись не будет — нужен либо секрет, либо коммит в приватный репо.

## После заполнения

Запустите в GitHub: **Actions** → **Build IPA** → **Run workflow**. Артефакт **Telegram-IPA** можно установить через AltStore.
