# Examples

These examples combine Lunar Plasma modules into small desktop automations. They assume that Lunar Plasma is installed in the default location.

## Available examples

- [Apply a work setup](#apply-a-work-setup)
- [Respond to a low battery](#respond-to-a-low-battery)
- [Adjust the desktop by time of day](#adjust-the-desktop-by-time-of-day)
- [Show the active keyboard layout](#show-the-active-keyboard-layout)
- [Show connected hardware](#show-connected-hardware)

## Apply a work setup

Prepare the desktop for a work session with one script:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
local home = os.getenv("HOME")
local display = 1
local wallpaper_options = {
    display = display,
    plugin = "org.kde.image",
}

plasma.sound.set_volume(35)
plasma.power.set_profile("normal")
plasma.power.set_brightness(display, 70)
plasma.keyboard.set_layout("us", "intl")
plasma.desktop.set_wallpaper(home .. "/Pictures/workspace.png", wallpaper_options)
plasma.notification.send({
    title = "Work setup",
    text = "Your desktop is ready",
    icon = "dialog-information",
    sound = "message",
    timeout = 5000,
    type = "success",
})
```

## Respond to a low battery

Apply power-saving settings when the charge is low and the system is not charging:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
local battery = plasma.power.get_battery_status()
local display = 1

if battery and battery.present and
    battery.state ~= "charging" and battery.percentage <= 20 then
    plasma.power.set_profile("saving")
    plasma.power.set_brightness(display, 35)
    plasma.notification.send({
        title = "Low battery",
        text = "Power saving settings have been applied",
        icon = "dialog-warning",
        sound = "message",
        timeout = 5000,
        type = "warning",
    })
end
```

## Adjust the desktop by time of day

Use a lighter setup during the day and a quieter one at night:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
local home = os.getenv("HOME")
local hour = tonumber(os.date("%H"))
local wallpaper_options = {
    display = 1,
    plugin = "org.kde.image",
}

if hour >= 7 and hour < 19 then
    plasma.desktop.set_wallpaper(home .. "/Pictures/day.png", wallpaper_options)
    plasma.power.set_profile("normal")
    plasma.sound.set_volume(40)
else
    plasma.desktop.set_wallpaper(home .. "/Pictures/night.png", wallpaper_options)
    plasma.power.set_profile("saving")
    plasma.sound.set_volume(20)
end
```

## Show the active keyboard layout

Move to the next configured layout and show its name in a notification:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")

plasma.keyboard.select_next_layout()
local layout = plasma.keyboard.get_active_layout()

if layout then
    plasma.notification.send({
        title = "Keyboard layout",
        text = layout.name,
        icon = "input-keyboard",
        sound = "message",
        timeout = 5000,
        type = "info",
    })
end
```

## Show connected hardware

Print the active Wi-Fi network, connected Bluetooth devices, and connected displays:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
local wifi = plasma.wifi.get_status()

if wifi and wifi.connected then
    print("Wi-Fi:", wifi.network)
else
    print("Wi-Fi: not connected")
end

local devices = plasma.bluetooth.list_connected_devices()

if devices then
    for _, device in ipairs(devices) do
        print("Bluetooth:", device.name)
    end
end

local displays = plasma.display.list_displays()

if displays then
    for _, display in ipairs(displays) do
        if display.connected then
            print("Display:", display.name)
        end
    end
end
```

Executable examples are also available in the repository's [`examples` directory](https://github.com/Vaithre/lunar-plasma/tree/main/examples).
