# Display

The Display API inspects displays associated with the current Plasma session and their available modes.

The examples on this page assume that Lunar Plasma has already been loaded:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
```

## Available functions

- [List displays](#plasmadisplaylist_displays), `plasma.display.list_displays()`
- [Get a display by connector name](#plasmadisplayget_displayname), `plasma.display.get_display(name)`
- [Get the primary display](#plasmadisplayget_primary_display), `plasma.display.get_primary_display()`
- [List modes supported by a display](#plasmadisplaylist_display_modesdisplay), `plasma.display.list_display_modes(display)`

### `plasma.display.list_displays()`

Returns every display reported by KScreen, including connected displays that are currently disabled. This function takes no parameters.

#### Returned display table

Each array entry has the following structure:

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

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `displays` | A non-empty array of display tables ordered by KScreen output position. |
| Failure | `nil, error_message` | Display information could not be read, a returned display was invalid, or no displays are available. |

#### Example

```lua
local displays = plasma.display.list_displays()

for _, display in ipairs(displays) do
    print(display.name, display.connected, display.enabled)
end
```

### `plasma.display.get_display(name)`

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
local display = plasma.display.get_display("HDMI-A-1")

if display then
    print(display.name, display.connected)
end
```

### `plasma.display.get_primary_display()`

Returns the primary display in the current KScreen configuration. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `display` | The primary display table. |
| Failure | `nil, error_message` | Displays could not be read or no primary display is available. |

#### Example

```lua
local display = plasma.display.get_primary_display()

if display then
    print("Primary display: " .. display.name)
end
```

### `plasma.display.list_display_modes(display)`

Returns every mode supported by a display table returned by this module.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `display` | table | A display table with a non-empty `name` field | Display whose modes will be returned. |

#### Returned display mode table

Each array entry has the following structure:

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

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `modes` | A non-empty array of display mode tables. |
| Failure | `nil, error_message` | The table is invalid, modes could not be read, a returned mode was invalid, or the display has no available modes. |

#### Example

```lua
local display = plasma.display.get_primary_display()
local modes = plasma.display.list_display_modes(display)

for _, mode in ipairs(modes) do
    print(mode.width, mode.height, mode.refresh_rate)
end
```
