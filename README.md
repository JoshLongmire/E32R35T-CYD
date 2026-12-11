# 3.5 inch CYD Marauder

Custom [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder) build for the LCDWiki 3.5 inch ESP32-32E display (E32R35T). One USB-C port, resistive touch, ST7796 320x480, XPT2046.

The board target is `MARAUDER_CYD_3_5_INCH`. Firmware source is in [`ESP32Marauder`](ESP32Marauder).

## What changed

Stock firmware for this board had battery support compiled out, no use for the BOOT button, and a status bar laid out for a smaller screen. GPS was detected once at boot on GPIO 21 and GPIO 25, which are not the serial header on this module.

- **Battery.** The onboard sense pin is IO34. The board divides the cell with two 100k resistors, and the firmware multiplies the ADC reading by 2. The tray shows the percent and the cell voltage.
- **BOOT button.** GPIO 0 goes back one menu. If a scan is running, the button stops it first.
- **Top tray.** Channel, cell voltage, chip temperature in Fahrenheit, uptime, and RAM percent (`35%`, not `D:35%`). The GPS icon and satellite count sit just left of the battery percent. The skull, Wi-Fi, SD, and touch icons shift left so none of them are covered or cut off.
- **GPS.** The 4-pin serial header is the USB UART: the pin labeled RX is IO3, the pin labeled TX is IO1. The USB chip drives IO3, so the GPS module's TX wire goes on the pin labeled TX. The firmware listens on IO1 first, then IO3, and keeps listening after boot. **WiFi → Sniffers → Wardrive** shows up after a real NMEA sentence is parsed. An SD card stores the log. It is not required to show the menu.
- **Temperature** is the ESP32 reading, converted to Fahrenheit.

There is no charger-status pin. The tray does not say FULL, BAT, or LOW.

## Wiring

| Function | Connection |
| --- | --- |
| Battery | 2-pin battery connector on the board. Sense is already wired to IO34. |
| GPS power and ground | 5V and GND on the serial header if the module expects 5V. A 3.3V-only module uses the 3.3V pin on the other header. |
| GPS TX | Pin labeled **TX** (IO1) |
| GPS RX | Pin labeled **RX** (IO3) |

The flashing LED on the GPS module only means the module has a fix. The tray icon is what shows that the display received a sentence. Green means a fix. Red means the module is heard and has no fix yet.

## Photos

Put pictures of the board in [`photos/`](photos/). That folder is what shows up on GitHub.

After a picture is in the folder, show it on this page:

```markdown
![Front of the board](photos/front.jpg)
```

Useful names: `front.jpg`, `back.jpg`, `gps-wiring.jpg`, `battery.jpg`.

## Build and flash

Arduino-ESP32 **2.0.11**. Core 3.x will not build this tree.

Board package `esp32:esp32:d32`, partition scheme Minimal SPIFFS (`min_spiffs`). Upload address for the app is `0x10000`. This board enumerates as COM9.

```text
arduino-cli compile --fqbn "esp32:esp32:d32:PartitionScheme=min_spiffs" --warnings none --build-path ESP32Marauder/build ESP32Marauder/esp32_marauder
arduino-cli upload -p COM9 --fqbn "esp32:esp32:d32:PartitionScheme=min_spiffs" --input-dir ESP32Marauder/build ESP32Marauder/esp32_marauder
```

The local Arduino CLI, core, and libraries in `tools/` are not part of the git repo. TFT_eSPI has to be set to `User_Setup_cyd_3_5_inch.h` (ST7796, 320x480).

If an upload fails while the GPS module is plugged into the serial header, unplug the GPS data wire and try again. That header is the same UART the USB chip uses to program the board.
