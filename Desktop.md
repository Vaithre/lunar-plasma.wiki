# Desktop

The Desktop API controls wallpapers in the current Plasma (that's all of it for now).

The examples on this page assume that Lunar Plasma has already been loaded:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
```

## Available functions

- [List wallpapers](#plasmadesktoplist_wallpapers), `plasma.desktop.list_wallpapers()`
- [Get the wallpaper for one display](#plasmadesktopget_wallpaperdisplay), `plasma.desktop.get_wallpaper(display)`
- [Set a wallpaper](#plasmadesktopset_wallpaperpath-options), `plasma.desktop.set_wallpaper(path, options)`

### `plasma.desktop.list_wallpapers()`

Returns the current wallpaper configuration for every display managed by Plasma. Entries are ordered by one-based Plasma screen number. This function takes no parameters.

#### Returned wallpaper table

Each array entry has the following structure:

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
