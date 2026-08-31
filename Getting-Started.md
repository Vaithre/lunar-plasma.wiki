# Getting Started

This page explains how to load Lunar Plasma, access its modules, and handle function results.

> [!CAUTION]
> Only run scripts from trusted sources. Lunar Plasma does not restrict what a Lua script can do on the current system.

## Load the library

Load the public entry point with `dofile`. Lua does not expand `~`, so use the `HOME` environment variable for the default installation path:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
```

The entry point resolves its internal Lua modules and backend scripts automatically.

Scripts stored in the project's `examples` directory locate `lunar-plasma.lua` in the parent directory. They can be run from the project root or from inside `examples` without installing Lunar Plasma first.

## Read the installed version

The installed version is available through `plasma.version`:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")

print(plasma.version)
```

## Available modules

| Module | Purpose |
|---|---|
| [`plasma.sound`](Sound) | Control the default audio output. |
| [`plasma.notification`](Notifications) | Send desktop notifications. |
| [`plasma.power`](Power-Management) | Inspect battery and power-source state, control profiles and system power actions, and adjust display brightness. |
| [`plasma.keyboard`](Keyboard) | Read and change keyboard layouts. |
| [`plasma.desktop`](Desktop) | Control desktop related things. |
| [`plasma.display`](Display) | Inspect displays and their available modes. |
| [`plasma.wifi`](Wi-Fi) | Inspect and control Wi-Fi state. |
| [`plasma.bluetooth`](Bluetooth) | Inspect the Bluetooth adapter and devices, and control the adapter state. |

## Return conventions

Functions that change state return `true` when the operation succeeds:

```lua
if plasma.sound.set_volume(50) then
    print("Volume changed")
end
```

When an operation fails, functions return two values:

```lua
nil, error_message
```

`error_message` is a string describing the validation or backend error.

Functions that read state return the requested value as their first result. On failure, they also return `nil, error_message`:

```lua
local volume, err = plasma.sound.get_volume()

if volume == nil then
    print(err)
end
```

The examples throughout this wiki intentionally focus on the simplest successful use. Each function reference separately documents all success and failure return values.

## Index conventions

Display and keyboard layout indexes start at `1` in the Lua API.

## First script

Create a file named `volume.lua`:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
local level = 50

if plasma.sound.set_volume(level) then
    print("Volume set to " .. level .. "%")
end
```

Run it with Lua:

```bash
lua volume.lua
```

Continue with the [Sound API](Sound) or explore the other modules in the sidebar.
