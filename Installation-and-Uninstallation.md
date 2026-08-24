# Installation and Uninstallation

Lunar Plasma is installed for the current user in `~/.local/opt/lunar-plasma`. Administrator privileges are not required by the installer.

## Requirements

A standard KDE Plasma installation already includes many of the services used by Lunar Plasma. Lua and Bash run the library, while individual API modules use system services and command-line tools when needed.

| Feature | Main dependency |
|---|---|
| Lua API | Lua 5.4 and Bash |
| Sound | `pactl` |
| Notifications | `notify-send` |
| Plasma D-Bus integration | A compatible `qdbus` command, `busctl`, or `gdbus` depending on the operation |
| Displays | `kscreen-doctor` |
| Keyboard layouts | Plasma D-Bus interfaces or `setxkbmap` |
| Power profiles | Power Profiles Daemon or TuneD |
| Wi-Fi | NetworkManager and `nmcli` |
| Bluetooth | BlueZ and `bluetoothctl` |
| Battery information | UPower |

Only install the dependencies required by the features you intend to use. For example, BlueZ is not required when a script does not use the Bluetooth API.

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

### NixOS

Add the required packages and services to the system configuration:

```nix
environment.systemPackages = with pkgs; [
  lua54
  pulseaudio
  libnotify
  kdePackages.qttools
  kdePackages.libkscreen
  xorg.setxkbmap
  networkmanager
  bluez
  upower
];

services.power-profiles-daemon.enable = true;
```

## Obtain Lunar Plasma

Use the release branch or a release archive for a tested release. Use the main branch only when you want the latest development changes.

### Release branch

```bash
git clone --branch release https://github.com/Vaithre/lunar-plasma.git
cd lunar-plasma
```

### Release archive

Download an archive from the [GitHub releases page](https://github.com/Vaithre/lunar-plasma/releases), then extract it:

```bash
tar -xzf "lunar-plasma-[VERSION].tar.gz"
cd "lunar-plasma-[VERSION]"
```

Replace `[VERSION]` with the downloaded release version.

### Main branch

```bash
git clone https://github.com/Vaithre/lunar-plasma.git
cd lunar-plasma
```

## Install

Run the installer from the project directory:

```bash
chmod +x install.sh
./install.sh
```

The installer asks for confirmation before creating or replacing the installation directory.

### Installation modes

| Mode | Installed content |
|---|---|
| Quick installation | Runtime files required to use Lunar Plasma. This is the recommended mode. |
| Custom installation | Runtime files plus any selected documentation, tests, and examples. |

The runtime is installed in:

```text
~/.local/opt/lunar-plasma
```

If the directory already contains an installation, the installer warns that its contents will be replaced. It prepares and verifies the new installation before removing the previous backup.

## Verify the installation

Load the installed library and print its version:

```bash
lua -e 'local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua"); print(plasma.version)'
```

If the custom installation includes tests, the deterministic test suite can be run from the installation directory:

```bash
cd ~/.local/opt/lunar-plasma
lua tests/test_all.lua
```

> [!CAUTION]
> `lua tests/test_all.lua --test-on-system` tests real desktop integrations and may temporarily change volume, mute state, keyboard layout, brightness, and wallpaper. Use it only when those system changes are acceptable.

## Update or reinstall

Obtain the desired version and run its `install.sh` script again. The installer asks before replacing the existing installation and restores the previous installation if verification of the replacement fails.

## Uninstall

Run the uninstaller from a Lunar Plasma source or release directory:

```bash
chmod +x uninstall.sh
./uninstall.sh
```

The uninstaller asks for confirmation and removes the complete directory:

```text
~/.local/opt/lunar-plasma
```

Files stored manually inside that directory are removed with the installation. The uninstaller refuses to remove the path when it is a symbolic link or does not match the expected installation location.

## Tested distributions

| Distribution | Status |
|---|---|
| Fedora 44 | Successfully tested |
| Arch Linux | Successfully tested |
| Kubuntu | Successfully tested |
