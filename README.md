# OTA Update Server — ESP32_V3_Mobile

Public repository for OTA updates of the mobile EV charging station.

## Structure

- `manifest.json` — version manifest with checksums
- `firmware.bin` — ESP32 firmware (app)
- `littlefs.bin` — LittleFS filesystem image

## Manifest URL

- GitHub Raw: `https://raw.githubusercontent.com/nicbublik/ota-mobile/main/manifest.json`
- Production: `https://ecofactortech.com/ota/manifest.json` (planned)
