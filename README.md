# AcqKLink dongle-BT

Wearable sensor interface for Acq*Knowledge*. The AcqKLink dongle-BT receives
data from supported Bluetooth sensors and the companion app publishes it to
Acq*Knowledge* over Lab Streaming Layer (LSL).

## Download

**[Download AcqKLink-dongle-BT.zip](https://github.com/tsmalbeen/AcqKLink-dongle-BT/raw/main/download/AcqKLink-dongle-BT.zip)**

The zip holds one folder with the Windows app (`AcqKLink-dongle-BT.exe`) and
the user guide (`AcqKLink-dongle-BT-User-Guide.pdf`).

SHA-256 of the current `AcqKLink-dongle-BT.zip`:
`dacf82ab78d82849e2666763e15135d749ea6c5f2a4676d10d4b8d905c6af1ab`

## What you need

- Acq*Knowledge* 5.0.10 or above, with the Lab Streaming Layer (LSL) feature enabled
- Windows 10 or 11 (64-bit) and a free USB port
- The AcqKLink dongle-BT
- One or more supported sensors: Polar H10 chest strap, Wellue FS20F pulse oximeter (up to 4 at a time)

The app is a single executable: no installer, no Python, no driver to install.
It needs the Microsoft Edge WebView2 Runtime, which is already present on
Windows 11 and on up-to-date Windows 10.

## Quick start

1. Download the zip, extract it (right-click → **Extract All…**), and run
   `AcqKLink-dongle-BT.exe` from the extracted folder.
2. Plug the dongle into a USB port. The app finds it on its own.
3. Switch a sensor on and click **Add device…** to pair it.
4. In Acq*Knowledge*, open **Devices → Connected Hardware** and connect the LSL device.

The user guide, in the same folder as the app, covers naming
channels, publishing the streams, and troubleshooting.

## First launch on Windows

- **"Windows protected your PC"**: click **More info**, then **Run anyway**.
- **Windows Firewall prompt**: allow access. LSL needs the network to publish the streams.
