# Building and flashing

The firmware is a single Arduino sketch, `BusDisplay43.ino`. You only need to flash it over USB once; after that, updates come over WiFi (see [updates.md](updates.md)).

## 1. Board package

In the Arduino IDE, open **Tools → Board → Boards Manager**, search for **esp32 by Espressif Systems** and install version **2.0.17**.

Use exactly 2.0.x. Version 3.x changed the APIs the sketch uses and won't compile it. Also make sure it's *esp32 by Espressif Systems*, not *Arduino ESP32 Boards*.

## 2. Libraries

**Sketch → Include Library → Manage Libraries**, then install:

| Library | Version | Note |
|---|---|---|
| **GFX Library for Arduino** (moononournation) | **1.4.9** | Newer versions need core 3.x |
| **U8g2** (olikraus) | latest | Fonts |
| **ArduinoJson** (Benoit Blanchon) | 7.x | |

## 3. Tools menu

| Setting | Value |
|---|---|
| Board | **ESP32S3 Dev Module** |
| USB CDC On Boot | **Enabled** |
| Flash Size | **4MB (32Mb)** |
| Partition Scheme | **Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS)** |
| PSRAM | **OPI PSRAM** |
| Upload Speed | 921600 |

The partition scheme matters twice: the firmware doesn't fit the default one, and only the OTA schemes allow updates over WiFi.

## 4. Upload

Plug the board in, pick its port under **Tools → Port** and click **Upload**. The first build takes a few minutes.

On first start the display asks you to tap four dots to calibrate the touch screen, then opens the setup hotspot. You can redo the calibration any time from the web page (**Display → Calibrate touch**).

## When something goes wrong

| What you see | Cause | Fix |
|---|---|---|
| `Arduino_GFX_Library.h: No such file or directory` | Library missing | Install *GFX Library for Arduino* 1.4.9 |
| `esp32-hal-periman.h: No such file or directory` | GFX library too new for core 2.0.x | Downgrade it to 1.4.9 |
| `'ledcSetup' was not declared`, errors about `FS` | Core 3.x installed | Install esp32 **2.0.17** |
| `Sketch too big … text section exceeds available space` | Default partition scheme | Choose **Minimal SPIFFS (1.9MB APP with OTA)** |
| Red screen: *PSRAM not found* | PSRAM set to QSPI or disabled | **Tools → PSRAM → OPI PSRAM**, upload again |
| Touches land in the wrong place | Not calibrated for this panel | **Display → Calibrate touch** on the web page, then tap the four dots |

## Re-uploading the same version

Uploading over USB always replaces the firmware, whatever version number it has. Your settings (WiFi, stops, favourites, colours) are stored separately and stay.
