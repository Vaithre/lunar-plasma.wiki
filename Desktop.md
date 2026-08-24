# Desktop

The Desktop API inspects displays associated with the current Plasma session and controls wallpapers.

The examples on this page assume that Lunar Plasma has already been loaded:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
```

## Display table

Functions that return display information use the following structure:

```lua
{
    index = 1,
    id = 1,
    name = "HDMI-A-1",
    uuid = "7d578311-88c3-4a7b-9d97-63edb6c52725",
    enabled = true,
    connected = true,
    primary = true,
    priority = 1,
    position = {
        x = 0,
        y = 0,
    },
    size = {
        width = 1920,
        height = 1080,
    },
    scale = 1,
    rotation = "normal",
    mode = {
        id = "2",
        width = 1920,
        height = 1080,
        refresh_rate = 144,
    },
}
```

| Field | Type | Description |
|---|---|---|
| `index` | integer | One-based position in the list returned by KScreen. |
| `id` | integer | KScreen output identifier. |
| `name` | string | Connector name, such as `"HDMI-A-1"` or `"eDP-1"`. |
| `uuid` | string | KScreen output UUID. |
| `enabled` | boolean | Whether the output is part of the active desktop configuration. |
| `connected` | boolean | Whether the display is physically connected. |
| `primary` | boolean | Whether the display is the primary enabled output. |
| `priority` | integer | KScreen output priority. |
| `position` | table | Desktop coordinates in the `x` and `y` fields. |
| `size` | table | Configured width and height in pixels. |
| `scale` | number | Current display scale. |
| `rotation` | string | Normalized rotation name. |
| `mode` | table or nil | Active mode, or `nil` when the display has no active mode. |

Possible `rotation` values are `"normal"`, `"left"`, `"inverted"`, `"right"`, `"flipped"`, `"flipped90"`, `"flipped180"`, and `"flipped270"`.

A connected display may be disabled. `connected` describes the physical connection, while `enabled` describes whether Plasma currently uses the output.

## Display mode table

`plasma.desktop.list_display_modes()` returns mode tables with the following structure:

```lua
{
    id = "2",
    width = 1920,
    height = 1080,
    refresh_rate = 144,
    preferred = false,
    current = true,
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string | KScreen mode identifier. |
| `width` | integer | Horizontal resolution in pixels. |
| `height` | integer | Vertical resolution in pixels. |
| `refresh_rate` | number | Refresh rate in hertz. |
| `preferred` | boolean | Whether the display reports this as a preferred mode. |
| `current` | boolean | Whether this mode is currently active. |

## Wallpaper table

Functions that return wallpaper information use the following structure:

```lua
{
    display = 1,
    plugin = "org.kde.image",
    uri = "file:///home/user/Pictures/wallpaper.png",
    path = "/home/user/Pictures/wallpaper.png",
}
```

| Field | Type | Description |
|---|---|---|
| `display` | integer | One-based Plasma screen number. |
| `plugin` | string | Plasma wallpaper plugin currently in use. |
| `uri` | string or nil | Complete wallpaper URI reported by Plasma, or `nil` when Plasma uses its default without an explicit image. |
| `path` | string or nil | Wallpaper URI with the `file://` prefix removed, or `nil` when no explicit image is configured. |

## Available functions

- [List displays](#plasmadesktoplist_displays), `plasma.desktop.list_displays()`
- [Get a display by connector name](#plasmadesktopget_displayname), `plasma.desktop.get_display(name)`
- [Get the primary display](#plasmadesktopget_primary_display), `plasma.desktop.get_primary_display()`
- [List modes supported by a display](#plasmadesktoplist_display_modesdisplay), `plasma.desktop.list_display_modes(display)`
- [List wallpapers](#plasmadesktoplist_wallpapers), `plasma.desktop.list_wallpapers()`
- [Get the wallpaper for one display](#plasmadesktopget_wallpaperdisplay), `plasma.desktop.get_wallpaper(display)`
- [Set a wallpaper](#plasmadesktopset_wallpaperpath-options), `plasma.desktop.set_wallpaper(path, options)`

### `plasma.desktop.list_displays()`

Returns every display reported by KScreen, including connected displays that are currently disabled. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `displays` | A non-empty array of display tables ordered by KScreen output position. |
| Failure | `nil, error_message` | Display information could not be read, a returned display was invalid, or no displays are available. |

#### Example

```lua
local displays = plasma.desktop.list_displays()

for _, display in ipairs(displays) do
    print(display.name, display.connected, display.enabled)
end
```

### `plasma.desktop.get_display(name)`

Returns one display by its exact connector name.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `name` | string | A non-empty connector name such as `"HDMI-A-1"` | Display to return. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `display` | The matching display table. |
| Failure | `nil, error_message` | The name is invalid, displays could not be read, or no display has that connector name. |

#### Example

```lua
local display = plasma.desktop.get_display("HDMI-A-1")

if display then
    print(display.name, display.connected)
end
```

### `plasma.desktop.get_primary_display()`

Returns the primary display in the current KScreen configuration. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `display` | The primary display table. |
| Failure | `nil, error_message` | Displays could not be read or no primary display is available. |

#### Example

```lua
local display = plasma.desktop.get_primary_display()

if display then
    print("Primary display: " .. display.name)
end
```

### `plasma.desktop.list_display_modes(display)`

Returns every mode supported by a display table returned by this module.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `display` | table | A display table with a non-empty `name` field | Display whose modes will be returned. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `modes` | A non-empty array of display mode tables. |
| Failure | `nil, error_message` | The table is invalid, modes could not be read, a returned mode was invalid, or the display has no available modes. |

#### Example

```lua
local display = plasma.desktop.get_primary_display()
local modes = plasma.desktop.list_display_modes(display)

for _, mode in ipairs(modes) do
    print(mode.width, mode.height, mode.refresh_rate)
end
```

### `plasma.desktop.list_wallpapers()`

Returns the current wallpaper configuration for every display managed by Plasma. Entries are ordered by one-based Plasma screen number. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `wallpapers` | A non-empty array containing one wallpaper table per display. |
| Failure | `nil, error_message` | Wallpaper information could not be read, a returned wallpaper was invalid, or no Plasma displays are available. |

#### Example

```lua
local wallpapers = plasma.desktop.list_wallpapers()

for _, wallpaper in ipairs(wallpapers) do
    print(wallpaper.display, wallpaper.path)
end
```

### `plasma.desktop.get_wallpaper(display)`

Returns the wallpaper assigned to one display. The optional `display` parameter accepts a one-based Plasma screen number or a connector name. When omitted, the first display is used.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `display` | integer, string, or nil | A positive one-based screen number, a non-empty connector name, or `nil` | Display whose wallpaper will be returned. The default is `1`. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `wallpaper` | A wallpaper table. |
| Failure | `nil, error_message` | The selector is invalid, the connector could not be resolved, the display was not found, or wallpaper information could not be read. |

#### Example

```lua
local display = "DVI-D-1"
local wallpaper = plasma.desktop.get_wallpaper(display)

if wallpaper then
    print(wallpaper.path)
end
```

### `plasma.desktop.set_wallpaper(path, options)`

Sets an image as wallpaper on every display by default. The optional second parameter can be an options table, a connector name, or a one-based Plasma screen number.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `path` | string | A non-empty local image path or `file://` URI | Wallpaper image to apply. |
| `options` | table, string, integer, or nil | An options table, connector name, positive one-based screen number, or `nil` | Optional target and plugin configuration. The default targets all displays. |

The options table accepts the following fields:

| Option | Type | Default | Description |
|---|---|---|---|
| `display` | string, integer, or nil | All displays | Connector name or positive one-based Plasma screen number. |
| `plugin` | string | `"org.kde.image"` | Non-empty Plasma wallpaper plugin identifier. This is useful when restoring a previously read wallpaper. |

Passing a connector name or display number directly is shorthand for `{ display = value }`.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The wallpaper was changed successfully. |
| Failure | `nil, error_message` | A parameter or option is invalid, the connector could not be resolved, the image does not exist, or the backend could not change the wallpaper. |

#### Example

```lua
local wallpaper = "/home/user/Pictures/wallpaper.png"
local options = {
    display = "DVI-D-1",
    plugin = "org.kde.image",
}

if plasma.desktop.set_wallpaper(wallpaper, options) then
    print("Wallpaper changed")
end
```
