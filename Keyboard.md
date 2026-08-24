# Keyboard

The Keyboard API reads and changes the keyboard layouts configured in the current Plasma session.

The examples on this page assume that Lunar Plasma has already been loaded:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
```

## Layout table

Functions that return a keyboard layout use the following structure:

```lua
{
    index = 1,
    id = "latam",
    variant = "",
    name = "Spanish (Latin American)",
}
```

| Field | Type | Description |
|---|---|---|
| `index` | integer | One-based position in the configured layout list. |
| `id` | string | XKB layout identifier. |
| `variant` | string | XKB variant identifier. An empty string means that no variant is configured. |
| `name` | string | Human-readable layout name. |

## Available functions

- [List configured keyboard layouts](#plasmakeyboardlist_layouts), `plasma.keyboard.list_layouts()`
- [Get the active keyboard layout](#plasmakeyboardget_active_layout), `plasma.keyboard.get_active_layout()`
- [Select a keyboard layout](#plasmakeyboardset_layoutlayout-variant), `plasma.keyboard.set_layout(layout, variant)`
- [Select the next layout](#plasmakeyboardselect_next_layout), `plasma.keyboard.select_next_layout()`
- [Select the previous layout](#plasmakeyboardselect_previous_layout), `plasma.keyboard.select_previous_layout()`

### `plasma.keyboard.list_layouts()`

Returns every keyboard layout configured in the current Plasma session. The array follows the same order shown by the desktop layout switcher. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `layouts` | A non-empty array of layout tables. |
| Failure | `nil, error_message` | The layouts could not be read, a returned layout was invalid, or no layouts are configured. |

#### Example

```lua
local layouts = plasma.keyboard.list_layouts()

for _, layout in ipairs(layouts) do
    print(layout.index, layout.name)
end
```

### `plasma.keyboard.get_active_layout()`

Returns the keyboard layout currently selected in Plasma. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `layout` | A layout table for the active layout. |
| Failure | `nil, error_message` | The active layout could not be read or the backend returned an invalid layout. |

#### Example

```lua
local layout = plasma.keyboard.get_active_layout()

if layout then
    print("Active layout: " .. layout.name)
end
```

### `plasma.keyboard.set_layout(layout, variant)`

Selects a keyboard layout already configured in Plasma. A layout can be selected by ID, human-readable name, one-based index, or a layout table returned by this module. The `variant` parameter is optional.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `layout` | string, integer, or table | A non-empty ID or name, a positive one-based index, or a layout table | Layout to select. |
| `variant` | string or nil | Any variant string or `nil` | Optional variant used to distinguish layouts with the same ID. The default is an empty string. |

When `layout` is a table, its `id` and `variant` fields are used. If `id` is missing, `index` is used.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The keyboard layout was selected successfully. |
| Failure | `nil, error_message` | The selector or variant is invalid, the layout is not configured, or the keyboard backend could not select it. |

#### Example

```lua
local layout = "us"
local variant = "intl"

if plasma.keyboard.set_layout(layout, variant) then
    print("Keyboard layout changed")
end
```

### `plasma.keyboard.select_next_layout()`

Selects the next layout in the configured order. After the last layout, Plasma returns to the first one. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The next keyboard layout was selected successfully. |
| Failure | `nil, error_message` | The keyboard backend could not select the next layout. |

#### Example

```lua
if plasma.keyboard.select_next_layout() then
    print("Next layout selected")
end
```

### `plasma.keyboard.select_previous_layout()`

Selects the previous layout in the configured order. Before the first layout, Plasma continues with the last one. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The previous keyboard layout was selected successfully. |
| Failure | `nil, error_message` | The keyboard backend could not select the previous layout. |

#### Example

```lua
if plasma.keyboard.select_previous_layout() then
    print("Previous layout selected")
end
```
