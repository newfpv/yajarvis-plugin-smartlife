# Smart Life

**Официальный плагин [YaJarvis](https://github.com/newfpv/YaJarvis)** · Rust · v1.0.2

Лампы, розетки и датчики Smart Life. Команды идут по домашней сети, облако — запасной путь.

[![release](https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-smartlife?color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-smartlife/releases/latest)
[![build](https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-smartlife/release.yml?label=build&color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-smartlife/actions)
[![license](https://img.shields.io/badge/license-MIT-23232e?color=23232e&labelColor=14141b&style=flat-square)](LICENSE)

## Что умеет

- Устройства и команды Smart Life (Tuya).
- Локальное управление по домашней сети, облако Tuya — запасной путь.
- Локальный кеш устройств: команды не ждут облака.
- Подключение аккаунта из панели колонки.

## Примеры

| Скажите | Что будет |
|---|---|
| «Включи лампу в спальне» | Без облака |
| «Выключи розетку» | Готово |
| «Яркость на 30» | Яркость 30% |

## Установка

1. Откройте панель колонки с YaJarvis 0.10.0 или новее.
2. **Плагины → Каталог → Smart Life → Установить.**

Колонка скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-smartlife/releases/latest), сверит `SHA256SUMS` и дальше будет обновлять плагин сама.

## Настройки

Настраивается на странице плагина в панели: «Плагины» → «Smart Life». Там же вход в аккаунт, если он нужен.

## Доступ

- Отдельный процесс, общается с ядром по JSON-RPC через stdin/stdout.

## Как устроен

```
plugin.json      манифест: id, версия, права
lib/             логика плагина (библиотека)
plugin/src/      процесс плагина: JSON-RPC с ядром
build.sh         сборка arm64 и armv7
.github/         тесты, сборка и релиз по тегу
```

## Разработка

```sh
cargo test --locked --workspace   # тесты
sh build.sh                       # dist/jarvis-plugin-arm64.zip и jarvis-plugin-armv7.zip
PLUGIN_ARCHES=android-arm64 sh build.sh   # dist/jarvis-plugin-android-arm64.zip (Android, нужен ANDROID_NDK_HOME)
```

Для `build.sh` нужны Rust, [zig](https://ziglang.org) и `cargo-zigbuild`.

**Выпуск версии.** Поднимите `version` в `plugin.json` и отправьте тег:

```sh
git tag v1.2.3 && git push origin v1.2.3
```

GitHub Actions соберёт архив и `SHA256SUMS` и опубликует релиз. Версию в каталоге обновите в
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра.

Свой плагин можно начать с этого репозитория — как писать плагины, рассказано в [PLUGIN-AGENT.md](https://github.com/newfpv/YaJarvis/blob/main/docs/PLUGIN-AGENT.md).

## Лицензия

MIT
