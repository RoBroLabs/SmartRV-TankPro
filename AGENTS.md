# SmartRV TankPro

Robin's central RoBroLabs rules apply as well; this file adds what is particular to this repository.

Open hardware and firmware for monitoring and controlling RV and boat water tanks: ESP32-C3 controllers and a touchscreen display. Public repository.

## Layout

- `firmware/src/controller/` (ESPHome), `firmware/src/display/CYD/` (PlatformIO, LVGL), `firmware/src/display/calibration/`
- `hardware/` (READMEs and images for the current v3 design; its design and fabrication files are not in the repository; `legacy/` holds the old v1 and v2 files), `releases/` (prebuilt binaries), `docs/`

## Commands

- Controller, in `firmware/src/controller/esphome/`: `esphome compile tankpro.yaml`
- Display, in `firmware/src/display/CYD/`: `pio run -e cyd_s3`
- Touch calibration, in `firmware/src/display/calibration/`: `pio run -e cyd_touch_calib`
- There are no automated tests, lint command or CI.

## Branches and releases

- `main` only; changes go through a pull request.
- There is no release automation. Binaries are committed under `releases/vX.Y.Z/` and changes recorded in the `CHANGELOG.md` files. Do not tag or publish without Robin's word.

## Stricter rules

- The controller drives a valve. Keep the failsafe shut-off and fault handling, and say plainly whether a change was tested on real hardware.
- Never commit `secrets.yaml`, Wi-Fi details or keys.
- Never commit `.pio/` or `.esphome/` build folders.
- Licences differ: current hardware is CERN OHL-W v2 (`LICENSE-HARDWARE`), software and firmware are MIT (`LICENSE`), and `hardware/legacy/v1-v2/` is GPLv3 (its own `LICENSE`).
