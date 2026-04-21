# ota-mobile

OTA update сервер для мобильной зарядной станции на базе ESP32 —
[ESP32_V3_Mobile](https://github.com/nicbublik/ESP32_V3_Mobile). Хостит
манифест версий, бинарники прошивки ESP32 и образ LittleFS-файловой
системы. Устройства периодически опрашивают `manifest.json` и
автоматически обновляются при появлении новой версии.

![Type](https://img.shields.io/badge/type-OTA%20manifest-blue)
![Target](https://img.shields.io/badge/target-ESP32__V3__Mobile-00979D)
![License](https://img.shields.io/badge/license-Proprietary-lightgrey)

## Как это работает

1. ESP32 устройство запрашивает `https://raw.githubusercontent.com/nicbublik/ota-mobile/main/manifest.json`
2. Проверяет версии в `firmware.version` и `filesystem.version` против локальных
3. Если хоть одна версия новее — скачивает соответствующий `.bin`
4. Проверяет MD5-контрольную сумму
5. Применяет OTA-обновление (firmware через `Update` Arduino API, LittleFS через `LittleFS.begin()` после записи)

## Формат manifest.json

```json
{
    "product": "ESP32_V3_Mobile",
    "firmware": {
        "version": "0.1.5-0",
        "url": "firmware.bin",
        "size": 0,
        "md5": "",
        "changelog": "OTA test: Remote Update module added"
    },
    "filesystem": {
        "version": "0.1.0-5",
        "url": "littlefs.bin",
        "size": 0,
        "md5": "",
        "changelog": "OTA test: Updated settings page with Remote Update card"
    },
    "min_version": "0.1.0",
    "released": "2026-03-11"
}
```

| Поле | Назначение |
|------|-----------|
| `product` | Идентификатор продукта — должен совпадать с `#define PRODUCT_NAME` в прошивке |
| `firmware.version` | Семантическая версия ESP-прошивки (строка для сравнения) |
| `firmware.url` | Путь к бинарнику относительно manifest.json (можно абсолютный) |
| `firmware.size` | Ожидаемый размер в байтах (0 = не проверять) |
| `firmware.md5` | MD5 checksum (пустая строка = не проверять) |
| `firmware.changelog` | Краткое описание для UI (отображается в "Remote Update" карточке) |
| `filesystem.*` | Аналогичные поля для LittleFS-образа |
| `min_version` | Минимальная версия прошивки с поддержкой OTA. Если локальная версия меньше — апдейт отклоняется (защита от bricking устройств с устаревшим загрузчиком) |
| `released` | Дата релиза (ISO format, информационное поле) |

## URL-источники

- **GitHub Raw** (текущий): `https://raw.githubusercontent.com/nicbublik/ota-mobile/main/manifest.json`
- **Production** (планируется): `https://ecofactortech.com/ota/manifest.json`

URL источника задаётся в прошивке ESP32_V3_Mobile на странице **Settings** → **Remote Update** (карточка UI).

## Workflow релиза новой версии

1. В [ESP32_V3_Mobile](https://github.com/nicbublik/ESP32_V3_Mobile) собрать новую прошивку:
   ```bash
   pio run              # firmware.bin
   pio run -t buildfs   # littlefs.bin
   ```
2. Скопировать бинарники в этот репо:
   ```bash
   cp .pio/build/<env>/firmware.bin .../ota-mobile/
   cp .pio/build/<env>/littlefs.bin .../ota-mobile/
   ```
3. Обновить `manifest.json`:
   - bump `firmware.version` или `filesystem.version` (в зависимости от того что менялось)
   - обновить `size` и `md5` (опционально, для проверки целостности)
   - обновить `changelog` — будет показан в UI устройства
   - обновить `released` на текущую дату
4. Коммит + push:
   ```bash
   git add manifest.json firmware.bin littlefs.bin
   git commit -m "release v0.1.5-1"
   git push origin main
   ```
5. Устройства подхватят обновление при следующей проверке (или по нажатию "Check for Updates" в UI)

## Подсчёт MD5

```bash
md5sum firmware.bin
md5sum littlefs.bin
# Вставить значения в manifest.json
```

## Связанные репозитории

- [**ESP32_V3_Mobile**](https://github.com/nicbublik/ESP32_V3_Mobile) — прошивка-клиент,
  которая скачивает и применяет обновления. Содержит класс `RemoteUpdater` +
  UI-страницу `settings.html` с кнопкой "Check for Updates"

## Лицензия

Proprietary. Все права защищены.
