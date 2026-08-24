# Sound

The Sound API controls the system's default audio output. It can read and change the volume and mute state.

The examples on this page assume that Lunar Plasma has already been loaded:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
```

## Available functions

- [Set the volume to a specific level](#plasmasoundset_volumevalue), `plasma.sound.set_volume(value)`
- [Get the current volume](#plasmasoundget_volume), `plasma.sound.get_volume()`
- [Mute the default audio output](#plasmasoundmute), `plasma.sound.mute()`
- [Unmute the default audio output](#plasmasoundunmute), `plasma.sound.unmute()`
- [Check whether the output is muted](#plasmasoundis_muted), `plasma.sound.is_muted()`
- [Toggle the mute state](#plasmasoundtoggle_mute), `plasma.sound.toggle_mute()`
- [Increase the current volume](#plasmasoundincrease_volumeamount), `plasma.sound.increase_volume(amount)`
- [Decrease the current volume](#plasmasounddecrease_volumeamount), `plasma.sound.decrease_volume(amount)`

### `plasma.sound.set_volume(value)`

Sets the default audio output to an absolute volume. The mute state is not changed.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `value` | integer | `0` to `100` | Absolute volume percentage. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The volume was changed successfully. |
| Failure | `nil, error_message` | The value is invalid or the sound backend could not change the volume. |

#### Example

```lua
local level = 75

if plasma.sound.set_volume(level) then
    print("Volume set to " .. level .. "%")
end
```

### `plasma.sound.get_volume()`

Returns the current volume of the default audio output. The returned volume is independent of the mute state. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `volume` | An integer from `0` to `100`. |
| Failure | `nil, error_message` | The sound backend could not read a valid volume. |

#### Example

```lua
local volume = plasma.sound.get_volume()

if volume then
    print("Volume: " .. volume .. "%")
end
```

### `plasma.sound.mute()`

Mutes the default audio output without changing its stored volume. Unmuting restores playback at the existing level. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The default audio output was muted successfully. |
| Failure | `nil, error_message` | The sound backend could not mute the output. |

#### Example

```lua
if plasma.sound.mute() then
    print("Sound muted")
end
```

### `plasma.sound.unmute()`

Unmutes the default audio output without changing its stored volume. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The default audio output was unmuted successfully. |
| Failure | `nil, error_message` | The sound backend could not unmute the output. |

#### Example

```lua
if plasma.sound.unmute() then
    print("Sound unmuted")
end
```

### `plasma.sound.is_muted()`

Returns the current mute state of the default audio output without changing it. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `muted` | `true` when the output is muted or `false` when it is unmuted. |
| Failure | `nil, error_message` | The sound backend could not read a valid mute state. |

#### Example

```lua
local muted = plasma.sound.is_muted()

if muted ~= nil then
    print("Muted: " .. tostring(muted))
end
```

### `plasma.sound.toggle_mute()`

Switches the default audio output to the opposite mute state. The stored volume is not changed. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The mute state was changed successfully. |
| Failure | `nil, error_message` | The sound backend could not change the mute state. |

#### Example

```lua
if plasma.sound.toggle_mute() then
    print("Mute state changed")
end
```

### `plasma.sound.increase_volume(amount)`

Reads the current volume and increases it by the requested number of percentage points. The resulting volume is capped at `100`.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `amount` | integer | `0` to `100` | Number of percentage points to add. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The volume was increased successfully. |
| Failure | `nil, error_message` | The amount is invalid, the current volume could not be read, or the new volume could not be set. |

#### Example

```lua
local amount = 10

if plasma.sound.increase_volume(amount) then
    print("Volume increased by " .. amount .. "%")
end
```

### `plasma.sound.decrease_volume(amount)`

Reads the current volume and decreases it by the requested number of percentage points. The resulting volume is limited to `0`.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `amount` | integer | `0` to `100` | Number of percentage points to subtract. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The volume was decreased successfully. |
| Failure | `nil, error_message` | The amount is invalid, the current volume could not be read, or the new volume could not be set. |

#### Example

```lua
local amount = 10

if plasma.sound.decrease_volume(amount) then
    print("Volume decreased by " .. amount .. "%")
end
```
