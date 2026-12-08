# Waveshare ESP32-C5-LCD-1.47 – Board-Profil (GhostESP)

Stand: 2026-12-08. Kein Commit/Push in diesem Auftrag.

## Geänderte / neue Dateien

| Pfad | Art |
|------|-----|
| `configs/sdkconfig.WaveshareC5_147` | **neu** – Board-sdkconfig |
| `build.py` | Eintrag in `get_build_targets()` |
| `main/core/esp_comm_manager.c` | GhostLink-UART-Defaults für Template `Waveshare C5 1.47` |
| `BUILD_NOTES.md` | **neu** – diese Datei |

## Pin-Verifikation (Waveshare-Demo, nicht nur Wiki)

Quellenbasis: offizielles Repo [waveshareteam/ESP32-C5-LCD-1.47](https://github.com/waveshareteam/ESP32-C5-LCD-1.47) (geklont zur Prüfung). Die Wiki-Zip unter `docs.waveshare.com` war aus dieser Umgebung nicht direkt abrufbar (Cloudflare / 404).

| Signal | GPIO | Verifiziert | Quelle (URL + Datei/Zeile) |
|--------|------|-------------|----------------------------|
| SPI CLK | **7** | ja | `https://github.com/waveshareteam/ESP32-C5-LCD-1.47` – `examples/arduino/08_board_showcase/08_board_showcase.ino` Z.32 (`LCD_SPI_SCLK (7)`); auch `HARDWARE_REFERENCE.md` Z.24 |
| SPI MOSI | **6** | ja | dieselbe `.ino` Z.33 (`LCD_SPI_MOSI (6)`); `HARDWARE_REFERENCE.md` Z.25 |
| LCD CS | **23** | ja | `.ino` Z.35; `HARDWARE_REFERENCE.md` Z.26 |
| LCD DC | **24** | ja | `.ino` Z.36; `HARDWARE_REFERENCE.md` Z.27 |
| LCD RST | **26** | ja | `.ino` Z.37; `HARDWARE_REFERENCE.md` Z.28 |
| Backlight | **10** | ja | `.ino` Z.38; `HARDWARE_REFERENCE.md` Z.29 |
| Panel ST7789 172×320 | — | ja | `.ino` Z.29–30; `README.md` im Repo |
| Column-Gap X / Y | **34 / 0** | ja | `.ino` Z.39–40; `HARDWARE_REFERENCE.md` Z.31 |
| Rotation (Arduino_GFX) | **3** (Landscape) | ja | `.ino` Z.41 (`LCD_ROTATION_LANDSCAPE (3)`); `HARDWARE_REFERENCE.md` Z.33–34 |
| WS2812 Daten | **8** | ja | `examples/arduino/04_ws2812_rgb/04_ws2812_rgb.ino` Z.10 (`#define RGB_PIN (8)`); `HARDWARE_REFERENCE.md` Z.44 |
| microSD CLK / MOSI / MISO / CS | **7 / 6 / 5 / 4** | ja | `08_board_showcase.ino` Z.43–46; `HARDWARE_REFERENCE.md` Z.40–43 |

### Abweichung zur Ausgangsannahme im Auftrag

- Im Profil `sdkconfig.WaveshareC5_147`: **MOSI=6, CLK=7** (wie Waveshare). Das frühere GhostESP-Profil `NM-CYD-C5` hatte **MOSI=7 / CLK=6** (anderes CYD-Board) – für dieses Waveshare-Board nicht übernehmen.

### Unbestätigt / offen (ohne Board am Tisch)

- Ob GhostESP-Orientierung `LANDSCAPE_INVERTED` + `LV_TFT_DISPLAY_X_OFFSET=34` pixelgenau der Arduino-Rotation 3 entspricht (nur logisch aus Demo abgeleitet, **nicht am Display gemessen**).
- `LV_COLOR_16_SWAP=y` (wie `NM-CYD-C5`): Waveshare-Demo erwähnt RGB565-Byte-Reihenfolge am Panel (`01_lcd_panel_basic`); exakte Übereinstimmung mit LVGL ohne Hardwaretest **UNBESTÄTIGT**.
- Freiheit von **GPIO11/12** für GhostLink nur aus Pinliste abgeleitet (nicht im Schaltplan dieser Session gegen andere Belegung geprüft).
- Chip-Suffix **ESP32-C5HF4** vs. **ESP32-C5FH4**: im Waveshare-README als Dokumentenkonflikt markiert (`HARDWARE_REFERENCE.md` Z.12).

## Profil-Entscheidungen (`sdkconfig.WaveshareC5_147`)

- Basis abgeleitet von `sdkconfig.NM-CYD-C5` (ST7789 + C5-Display-Muster), angepasst an Waveshare-Pins und **ohne PSRAM**.
- **PSRAM:** `CONFIG_SPIRAM` aus (4 MB Flash, kein PSRAM laut Waveshare).
- **Partition:** `partitions.csv` (Single-App ~4 MB, **kein OTA**, kein `ELF_LOADER`/16 MB-XIP).
- **Display:** ST7789, 320×172, `LANDSCAPE_INVERTED`, Offsets X=34 Y=0, Hardware-RST GPIO26, Backlight GPIO10.
- **Touch:** aus (`CONFIG_USE_TOUCHSCREEN` aus, `LV_TOUCH_CONTROLLER_NONE`).
- **LED:** Neopixel GPIO8, 1 LED.
- **SD:** GPIO4/5/6/7, `CONFIG_SHARED_TFT_SD_SPI=y` (LCD und SD teilen CLK/MOSI).
- **RAM-Trim:** `CUSTOM_DISPLAY_BUFFER_BYTES=5120`, `LV_MEM_SIZE_KILOBYTES=20`, `# CONFIG_LV_DRAW_COMPLEX is not set`.

## GhostLink (UART)

- Default **TX=GPIO6 / RX=GPIO7** kollidiert mit Display-SPI → im Template **`Waveshare C5 1.47`** in `esp_comm_manager.c` auf **UART1 TX=GPIO11, RX=GPIO12** (wie `NM-CYD-C5`), solange Defaults oder 6/7 gewählt sind.
- Runtime-Änderung weiter per `commsetpins`.

## Build

```bash
idf.py set-target esp32c5
cp configs/sdkconfig.WaveshareC5_147 sdkconfig
idf.py build
```

Alternativ: `python build.py` und Board **「Waveshare C5 1.47」** wählen.

### Build-Versuch in dieser Session

- `idf.py --version`: **nicht verfügbar** (`command not found`, `IDF_PATH` unset, keine Standard-Installation unter `~/esp` / `C:/Espressif/...` gefunden).
- **`idf.py build` wurde nicht ausgeführt.**

## RAM- / Flash-Risiken

- **4 MB Flash, ~3,9 MB App-Partition:** GhostESP mit Screen + Wi‑Fi/BLE ist knapp; OTA und SD-App-XIP bewusst abgeschaltet.
- **Kein PSRAM:** LVGL/Wi‑Fi/LwIP teilen sich internes RAM; kleiner Draw-Buffer (5120 B) → mehr CPU-Refresh, UI kann ruckeln.
- **`LV_MEM` 20 KB:** komplexe Screens können alloc-Fehler liefern.
- **`LV_DRAW_COMPLEX` aus:** Schatten/Gradienten-Features in LVGL eingeschränkt.
- **Shared SPI (LCD+SD):** SD-Zugriffe können Display kurz suspendieren; Bus auf 4 MHz begrenzt (GhostESP-Doku zu `SHARED_TFT_SD_SPI`).
- **Nicht am Gerät getestet:** Backlight-Polarität, Farben, Touch-freies UI-Layout für 320×172.