# Lunar Plasma

Lunar Plasma is a Lua library for inspecting and controlling a KDE Plasma desktop. It provides one interface for sound, notifications, power management, keyboard layouts, displays, wallpapers, Wi-Fi, and Bluetooth.

The library is designed for scripts that inspect desktop state, change settings, and react to events without implementing each D-Bus or command-line integration separately.

> [!IMPORTANT]
> Lunar Plasma is early-development software. The public API may change between releases.

## Start here

1. [Install Lunar Plasma](Installation-and-Uninstallation).
2. [Load the library and learn its return conventions](Getting-Started).
3. Choose an API module from the reference below.
4. Explore the [complete examples](Examples).

## API reference

- [Sound](Sound), control the volume and mute state of the default audio output.
- [Notifications](Notifications), send desktop notifications.
- [Power Management](Power-Management), inspect battery state, select power profiles, perform system power actions, and control display brightness.
- [Keyboard](Keyboard), inspect and select configured keyboard layouts.
- [Desktop](Desktop), inspect displays and control wallpapers.
- [Wi-Fi](Wi-Fi), inspect and control the Wi-Fi radio and active connection.
- [Bluetooth](Bluetooth), inspect and control the default adapter and inspect known devices.

## Project resources

- [Source code](https://github.com/Vaithre/lunar-plasma)
- [Releases](https://github.com/Vaithre/lunar-plasma/releases)
- [Changelog](https://github.com/Vaithre/lunar-plasma/blob/main/CHANGELOG.md)
- [Roadmap](https://github.com/Vaithre/lunar-plasma/blob/main/ROADMAP.md)
- [Issue tracker](https://github.com/Vaithre/lunar-plasma/issues)

Lunar Plasma is licensed under the [GNU Lesser General Public License v3.0](https://github.com/Vaithre/lunar-plasma/blob/main/LICENSE.md).
