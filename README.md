<h1><img src="images/logo.png" alt="CANVision logo" height="48" align="absmiddle"> CANVision bridge</h1>

A WiFi bridge with a camera for the [CSS Electronics CANsub](https://www.csselectronics.com/) (2- or 4-channel). It runs on a
**Waveshare ESP32-S3-ETH** board: plug the CANsub into the board's Ethernet port, and any phone or laptop on the
bridge's WiFi reaches the CANsub as if it were cabled to it. An optional 5 MP autofocus camera watches the
instrument cluster, and four outputs and four inputs are available for test rigs. Everything is driven from a web
interface or a REST API over HTTPS.

![The Waveshare ESP32-S3-ETH board, and the printed case from the connector end](images/board_and_case.jpg)

*The Waveshare ESP32-S3-ETH (photo: Waveshare), and the printed case from the connector end, camera in the lid.*

This repository is the release: **firmware images, a browser installer, printable case files, board notes and the
API guide**.

| | |
|---|---|
| **Install the firmware** | [Browser installer](https://marcellogentile.github.io/Canvision-bridge/) · or download [`firmware/`](firmware/) |
| **Print the case** | [`case/case_base.stl`](case/case_base.stl) · [`case/case_lid.stl`](case/case_lid.stl) |
| **Board and wiring** | [`docs/BOARD.md`](docs/BOARD.md) |
| **Build an app on it** | [`docs/API.md`](docs/API.md) |

*On a test vehicle: the camera is strapped to the steering wheel, facing the instrument cluster, and the CANsub sits
on the console.*

![On a test vehicle: the camera strapped to the steering wheel facing the instrument cluster, the CANsub on the console](images/vehicle_setup.jpg)

## What you need

- [Waveshare ESP32-S3-ETH](https://www.waveshare.com/esp32-s3-eth.htm) ([wiki, schematic and pinout](https://www.waveshare.com/wiki/ESP32-S3-ETH))
- A USB-C data cable and a 5 V USB supply
- A CSS Electronics CANsub, 2- or 4-channel, and an Ethernet cable
- Optional: an OV5640 autofocus camera module for the board's camera connector
- To print the case: about 20 cm³ of PETG, 4 × M1.4 self-tapping screws, and a 2.5 mm zip tie to strap it in place

## 1 · Install the firmware

The first install is over USB, from the browser:

1. Open the **[browser installer](https://marcellogentile.github.io/Canvision-bridge/)** in Chrome or Edge on a
   desktop computer.
2. Connect the board with a USB-C data cable, click **Connect**, pick the board's serial port, then choose
   **Install**.
3. If no port appears, put the board in download mode: hold **BOOT**, press and release **RESET**, release
   **BOOT**, and try again. Press **RESET** once when the install finishes.

Prefer the command line? Flash [`firmware/canvision-bridge-factory.bin`](firmware/canvision-bridge-factory.bin)
at offset 0 with Espressif's esptool:

```sh
pip install esptool
esptool --chip esp32s3 write-flash 0x0 canvision-bridge-factory.bin
```

Check the download against [`firmware/SHA256SUMS`](firmware/SHA256SUMS) first: `shasum -a 256 -c SHA256SUMS`.

**Updates after that need no cable.** Download
[`firmware/canvision-bridge-ota.bin`](firmware/canvision-bridge-ota.bin) and install it under
**Settings → Firmware update**. Update images are signed; the bridge rejects any image that is not. If an update
fails to start, the bridge rolls back to the version it was running.

## 2 · First start

1. Power the board. It opens a WiFi network named `CANVision-xxxxxx` (the last six digits come from the board's
   MAC address). The password is `canvision`.
2. Join it and open **https://192.168.4.1** (or `https://canvision-xxxxxx.local`).
3. Your browser warns about the certificate. That is expected: each bridge generates its own certificate on first
   start, and no public authority can sign one for a private address. Accept it once.
4. Sign in as `admin` / `admin`. **Set a new admin password straight away**: until you do, every setting is
   read-only. Then change the WiFi password under **Settings**.
5. Plug the CANsub into the Ethernet port. The dashboard finds it within a few seconds, syncs its clock from your
   device, and **Open UI** takes you to the CANsub's own webCAN page through the bridge.

**Forgot a password?** Within 30 seconds of powering up, hold **BOOT** for 5 seconds. The admin password goes back
to `admin` and the WiFi password to `canvision`; labels and camera settings are kept. The 30-second window stops a
stuck button from resetting a unit in service.

## 3 · The web interface

The menu at the top has four pages. They adapt to a phone screen as well as a laptop.

### Dashboard

![Dashboard](images/ui_dashboard.png)

- **The bridge at a glance:** WiFi clients on the left, the bridge in the middle (its address, MAC and firmware),
  and the CANsub on the right once it is found, with its ID, firmware and an **Open UI** link to its webCAN page.
- **Connected clients:** every device on the bridge's WiFi, with signal strength, plus the CANsub on Ethernet.
- **Clock sync:** the CANsub's time and its offset from your device. **Sync now** sends your device's clock again;
  it is also sent each time you open the interface.
- **Outputs and inputs:** switch each output on or off, and see each input's state (open or closed) live.

### Camera

![Camera](images/ui_camera.png)

- **Live view** of the camera with its resolution and autofocus state. **Snapshot** saves a full-resolution JPEG,
  **Focus now** runs autofocus once, and **Pause** stops the stream.
- **Image:** resolution from 320 × 240 up to 2560 × 1920, JPEG quality, brightness, contrast, saturation,
  sharpness and effects.
- **Focus:** continuous autofocus, or off.
- **Exposure and colour:** auto exposure and gain with their limits, white balance and presets.
- **Orientation and correction:** mirror, flip, lens correction and noise reduction.
- **Save settings** keeps them across restarts; **Defaults** puts them back. Without a camera, the page says
  "Camera not installed".

### I/O Labels

![I/O Labels](images/ui_labels.png)

Give each output and input a name, such as "Ignition" or "Door switch". The names appear on the dashboard and in
the API, so apps built on the bridge show the same labels.

### Settings

![Settings](images/ui_settings.png)

- **Admin password:** change it here. Until the factory `admin` password is changed, every other setting is
  read-only.
- **WiFi access point:** the network name is fixed per unit; the password can be changed. Saving restarts the WiFi,
  so every device has to rejoin with the new password.
- **Encryption:** HTTPS is on by default. Turning it off moves the interface to plain `http://` and sends
  passwords and video unencrypted over the air, so only do it for troubleshooting. The bridge restarts either way.
- **Firmware update:** shows the installed version and which of the two firmware slots it runs from. Choose
  `canvision-bridge-ota.bin` from the [latest release](https://github.com/marcellogentile/Canvision-bridge/releases/latest)
  and click **Upload & install**. The bridge checks the file, writes it to the other slot and restarts, which takes
  about a minute. Keep it powered meanwhile. If the new version does not start, the bridge goes back to the
  previous one by itself. After the update, the page reloads once the bridge is back.

## 4 · Print the case

Two parts that snap together, sized for the Waveshare board with the camera carried on a bracket in the base
(pictured at the top of this page).
Outside: 76.6 × 28.8 × 23.1 mm (35.2 mm across the zip-tie lugs).

| | |
|---|---|
| Material | **PETG** |
| Nozzle / layer | 0.4 mm / 0.2 mm |
| Walls | 4 perimeters |
| Supports | **None** |
| Orientation | Base **floor down**, lid **top face down** |

Files: [`case_base.stl`](case/case_base.stl), [`case_lid.stl`](case/case_lid.stl), and STEP models for editing:
[`case_assembly.step`](case/case_assembly.step) and [`case_with_board.step`](case/case_with_board.step) (with a
simplified stand-in of the board and camera, for fit checks).

**Assembly**

1. Peel the backing off the camera module's adhesive pad and stick the module into the nest on the bracket, lens up,
   with its ribbon cable leaving toward the open front edge. The nest's rim lines it up with the hole in the lid.
2. Lower the board in **microSD end first**, Ethernet end held high, then press the Ethernet end down onto the four
   standoffs. Fix it with four M1.4 self-tapping screws.
3. Connect the camera ribbon to the board's camera connector.
4. Snap the lid on. The lugs at each end take a 2.5 mm zip tie; the lid cannot come off while the case is strapped.

The BOOT and RESET buttons are reached through the holes in the side walls with a pin or paper clip.

## REST API

Everything the web interface does is available to your own app over HTTPS on port 443. Sign in with
`POST /api/login`, then send `Authorization: Bearer <token>` with every call. The certificate is self-signed per
unit: pin it on first pairing rather than turning verification off.

**[`docs/API.md`](docs/API.md)** is the integration guide for the camera and the I/O, with examples. The other
routes:

| Method | Path | Does |
|---|---|---|
| POST | `/api/login` · `/api/logout` | Start or end a session |
| GET | `/api/session` | Who is signed in, and whether the default passwords are still set |
| PUT | `/api/auth/password` | Change the admin password (8–64 characters) |
| GET | `/api/status` | Bridge, Ethernet link, CANsub state, WiFi clients, time |
| PUT | `/api/time` | Set the clock from your device; the bridge passes it to the CANsub |
| PUT | `/api/wifi/password` | Change the WiFi password (8–63 characters) |
| GET | `/api/firmware` | Running version and partition |
| POST | `/api/firmware` | Upload a signed update image |
| POST | `/api/reboot` | Restart the bridge |
| PUT | `/api/tls` | Turn HTTPS off or back on (on by default) |

## Good to know

- **Keep the microSD slot empty.** Its pins are the four outputs. A future version will let you choose between
  the four I/O pins and an SD card for logging.
- The bridge has no battery-backed clock. It takes the time from your phone or computer when you open the
  interface, and passes it on to the CANsub.
- Radio: WiFi channels 1–11.

## Licence

The case files, documentation and images are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The firmware images are free to install on your own
devices but may not be modified or redistributed. See [`LICENSE.md`](LICENSE.md).

CANsub and webCAN are trademarks of CSS Electronics; ESP32-S3-ETH is a product of Waveshare. This project is not
affiliated with either. CANVision is a product of Automotive Data Solutions Inc.
