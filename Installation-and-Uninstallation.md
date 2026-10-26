# Installation and Uninstallation

Lunar Plasma is installed for the current user in `~/.local/opt/lunar-plasma`

## Requirements

A standard KDE Plasma installation already includes many of the services used by Lunar Plasma. Lua, Bash, and GNU coreutils run the library, while individual API modules use system services and command-line tools when needed.

| Feature | Main dependency |
|---|---|
| Lua API | Lua 5.4, Bash, and GNU coreutils |
| Sound | `pactl` |
| Notifications | `notify-send` |
| Plasma D-Bus integration | A compatible `qdbus` command, `busctl`, or `gdbus` depending on the operation |
| Displays | `kscreen-doctor` |
| Keyboard layouts | Plasma D-Bus interfaces or `setxkbmap` |
| Power profiles | Power Profiles Daemon or TuneD |
| Wi-Fi | NetworkManager and `nmcli` |
| Bluetooth | BlueZ and `bluetoothctl` |
| Battery information | UPower |

Only install the dependencies required by the features you intend to use. For example, **BlueZ is not required if you don't have bluetooth in your system**.

### Arch Linux and Arch-based distributions

```bash
sudo pacman -S --needed lua bash libpulse libnotify qt6-tools libkscreen xorg-setxkbmap power-profiles-daemon networkmanager bluez-utils upower
```

### Fedora and Fedora-based distributions

```bash
sudo dnf install lua bash pulseaudio-utils libnotify qt6-qttools libkscreen xorg-x11-xkb-utils power-profiles-daemon NetworkManager bluez upower
```

### Debian and Debian-based distributions

```bash
sudo apt install lua5.4 bash pulseaudio-utils libnotify-bin qdbus-qt6 libkscreen-bin x11-xkb-utils power-profiles-daemon network-manager bluez upower
```

## Install

Clone the `release` branch for the current tested version and run the installer from the project directory:

```bash
git clone --branch release https://github.com/Vaithre/lunar-plasma.git
cd lunar-plasma
chmod +x install.sh
./install.sh
```

## Verify the installation

Load the installed library and print its version:

```bash
lua -e 'local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua"); print(plasma.version)'
```

Run the deterministic test suite from the source:

```bash
lua tests/test_all.lua
```

See [Tests](Tests) for contribution checks, real-system verification, and the available system-test flags.

## Update or reinstall

From the release checkout, pull the latest version and run the installer again:

```bash
git pull --ff-only
./install.sh
```

## Uninstall

Run the uninstaller from the release checkout:

```bash
chmod +x uninstall.sh
./uninstall.sh
```

The uninstaller asks for confirmation and removes the complete directory:

```text
~/.local/opt/lunar-plasma
```

> [!WARNING]
> Files stored manually inside that directory are removed with the installation.

## Tested distributions

| Distribution | Status |
|---|---|
| Fedora 44 | Successfully tested |
| Arch Linux | Successfully tested |
| Kubuntu | Successfully tested |
