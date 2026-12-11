# omen-tray

A system tray app for HP OMEN laptops with 4-zone RGB keyboards on Linux. It is a front end for the
[omen-rgb-keyboard](https://github.com/OmenLinux/omen-rgb-keyboard) kernel driver.

- The tray icon shows the current zone colours as four stripes. It turns grey when the backlight is off.
- **Left-click** opens a settings window with a colour picker for each zone, a "set all zones" button,
  brightness, animation mode and speed.
- **Right-click** opens a quick menu with colour presets, brightness steps and all 12 animation modes.
- Changes made elsewhere (Fn+F4, the shell, the KDE brightness slider) show up within a few seconds.

This is a community project. It is not affiliated with HP or with the driver project.

## Requirements

- The [omen-rgb-keyboard](https://github.com/OmenLinux/omen-rgb-keyboard) driver, loaded.
- Its udev rule (`install-udev-rules.sh` in the driver repo), with your user in the `input` group.
  The app writes the driver's sysfs files directly and needs no root.
- Python 3 and PyQt6: `python-pyqt6` on Arch, `python3-pyqt6` on Fedora and Debian/Ubuntu.
- A desktop with a system tray. It was tested on KDE Plasma 6 (Wayland). GNOME needs the
  AppIndicator extension.

## Install

```bash
git clone https://github.com/Gr33nOpo55um/omen-tray.git
cd omen-tray
./install.sh --autostart   # installs to ~/.local, adds an app menu entry, starts at login
omen-tray                  # start it now
```

Leave out `--autostart` if you don't want it to start at login. `./install.sh --uninstall` removes it.

## How it works

The app reads and writes the driver's files in `/sys/devices/platform/omen-rgb-keyboard/rgb_zones/`:
`zone00`–`zone03`, `all`, `brightness`, `animation_mode` and `animation_speed`. The driver saves its
state to disk, so your settings come back after a reboot. Slider changes are sent 150 ms after you
stop moving them, so dragging doesn't trigger a disk write for every step.

To try it without the hardware, point it at a copy of those files:

```bash
OMEN_RGB_SYSFS=/path/to/fake/rgb_zones ./omen_tray.py
```

## Not supported yet

- Editing the colour groups of the `gradient` mode. Set them with the driver's `gradient_config` file.
- Fan and thermal-profile controls.

## License

GPL-3.0, the same as the driver.
