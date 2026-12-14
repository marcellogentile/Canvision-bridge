# Board and wiring

The CANVision firmware runs on the **Waveshare ESP32-S3-ETH**. Waveshare's own documentation (schematic, pinout,
dimensions and datasheets) is on their [wiki](https://www.waveshare.com/wiki/ESP32-S3-ETH) and
[product page](https://www.waveshare.com/esp32-s3-eth.htm). This page covers what the firmware does with the board.

![How the bridge connects](../images/wiring.svg)

## The board

| | |
|---|---|
| MCU | ESP32-S3R8: dual-core, WiFi, 8 MB octal PSRAM (used for camera frames) |
| Flash | The firmware needs at least 8 MB |
| Ethernet | WIZnet W5500 on SPI, 10/100 Mbit/s, RJ45 jack |
| Power and programming | USB-C (native USB) |
| Camera | DVP camera connector; the firmware supports an OV5640 5 MP autofocus module |
| Buttons | BOOT and RESET, on the long edges |
| Size | 72.8 × 21.0 mm |

## How the firmware uses it

- **WiFi access point** `CANVision-xxxxxx`, WPA2, on channels 1–11. The last six characters are the end of the
  board's MAC address.
- **Ethernet and WiFi are bridged at layer 2.** A DHCP server on the bridge (192.168.4.1/24) gives addresses to both
  sides, so the CANsub and your phone are on the same network.
- **The CANsub** is found by mDNS (or from its DHCP lease) and its identity is checked against CSS Electronics'
  root certificate before the bridge trusts it.
- **Web interface and REST API** on HTTPS, port 443, with a certificate generated on the board on first start.
  Port 80 only redirects to HTTPS. mDNS name: `canvision-xxxxxx.local`.

## Pins

| Function | GPIO | Notes |
|---|---|---|
| Output 1–4 | 4, 5, 6, 7 | 3.3 V logic, all OFF at power-up. Drive a relay module or a transistor, not a load directly. |
| Input 1–4 | 16, 17, 44, 43 | Dry contact to GND. Internal pull-up, 20 ms debounce. "On" means the contact is closed. |
| Camera | 1, 2, 3, 8, 15, 18, 38–42, 45–48 | Used by the camera connector. Do not wire anything else to them. |
| W5500 | 9–14 | Ethernet controller |
| USB | 19, 20 | USB-C |
| BOOT | 0 | Also the password-reset button, for 30 s after power-up |
| PSRAM | 33–37 | Internal |

**Two traps:**

- **GPIO 4–7 are also the microSD card lines.** Keep the microSD slot empty, or a card and the outputs fight
  over the same pins. A future version will let you choose between the four I/O pins and an SD card for logging.
- **GPIO 43 is driven HIGH for about 0.3 s at every boot** (it is the chip's serial TX). A contact closed to GND
  at that moment shorts it, so put a **1 kΩ resistor in series** with input 4.

Labels for each pin can be set in the web interface (**I/O Labels**) or over the API, and are kept across restarts
and updates.
