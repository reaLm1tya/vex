# Сборка на Mac (macOS Sequoia, свой Xcode)

Если у вас **macOS 15.x (Sequoia)** и **Xcode**, версия которого не совпадает с `versions.json`, используйте флаги переопределения.

## 1. Проверить версии

```bash
xcodebuild -version
# например: Xcode 16.2 или 26A123
sw_vers
# macOS 15.7.4
```

## 2. Локальная сборка IPA (подпись из папки)

Подставьте свой путь к конфигу и папке с подписью (например `build-system/fake-codesigning`):

```bash
cd /path/to/Telegram-iOS

# Переопределить версию Xcode/Bazel под то, что установлено
python3 build-system/Make/Make.py \
  --overrideXcodeVersion \
  --overrideBazelVersion \
  build \
  --configurationPath=build-system/appcenter-configuration.json \
  --codesigningInformationPath=build-system/fake-codesigning \
  --configuration=release_arm64 \
  --buildNumber=$(($(git rev-list --count HEAD) + $(cat build_number_offset))) \
  --outputBuildArtifactsPath=build/artifacts
```

IPA появится в `build/artifacts/` (Swiftgram.ipa или Telegram.ipa).

## 3. Если не хотите трогать команду — поправить versions.json

В корне репозитория в `versions.json`:

- **macos** — уже стоит `"15"` для Sequoia.
- **xcode** — укажите точную версию из `xcodebuild -version` (первая строка, например `16.2` или `26A123`).

После этого можно вызывать `Make.py` **без** `--overrideXcodeVersion`.

## 4. Импорт сертификатов (если нужен keychain)

Если скрипт требует сертификаты в keychain:

```bash
python3 build-system/Make/ImportCertificates.py --path build-system/fake-codesigning/certs
```

Затем снова запуск `build` как выше.
