# Power Management

The Power Management API inspects battery and power-source state, selects power profiles, requests system power actions, and reads or changes display brightness.

> [!IMPORTANT]
> `plasma.power.suspend()`, `plasma.power.shutdown()`, and `plasma.power.reboot()` act on the current system. The desktop or operating system may request authorization before completing an action.

The examples on this page assume that Lunar Plasma has already been loaded:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
```

## Available functions

- [Set the active power profile](#plasmapowerset_profileprofile), `plasma.power.set_profile(profile)`
- [Get the active power profile](#plasmapowerget_profile), `plasma.power.get_profile()`
- [Get the complete battery status](#plasmapowerget_battery_status), `plasma.power.get_battery_status()`
- [Check whether a battery is present](#plasmapoweris_battery_present), `plasma.power.is_battery_present()`
- [Get the battery percentage](#plasmapowerget_battery_percentage), `plasma.power.get_battery_percentage()`
- [Get the battery state](#plasmapowerget_battery_state), `plasma.power.get_battery_state()`
- [Check whether the battery is charging](#plasmapoweris_battery_charging), `plasma.power.is_battery_charging()`
- [Get the remaining battery time](#plasmapowerget_battery_time_remaining), `plasma.power.get_battery_time_remaining()`
- [Get the battery warning level](#plasmapowerget_battery_warning_level), `plasma.power.get_battery_warning_level()`
- [Get the active power source](#plasmapowerget_power_source), `plasma.power.get_power_source()`
- [Check whether the system is using battery power](#plasmapoweris_on_battery), `plasma.power.is_on_battery()`
- [Check whether AC power is connected](#plasmapoweris_ac_connected), `plasma.power.is_ac_connected()`
- [Suspend the system](#plasmapowersuspend), `plasma.power.suspend()`
- [Shut down the system](#plasmapowershutdown), `plasma.power.shutdown()`
- [Reboot the system](#plasmapowerreboot), `plasma.power.reboot()`
- [Set display brightness](#plasmapowerset_brightnessdisplay-value), `plasma.power.set_brightness(display, value)`
- [Get display brightness](#plasmapowerget_brightnessdisplay), `plasma.power.get_brightness(display)`

### `plasma.power.set_profile(profile)`

Selects the active system power profile. Profile management must be available, and the requested profile must be supported by the current hardware and operating system.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `profile` | string | `"saving"`, `"normal"`, `"performance"`, `"power-saver"`, or `"balanced"` | Power profile to activate. `"power-saver"` is an alias for `"saving"`; `"balanced"` is an alias for `"normal"`. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The power profile was selected successfully. |
| Failure | `nil, error_message` | The profile is invalid, unavailable, unsupported, or could not be selected by the power backend. |

#### Example

```lua
local profile = "saving"

if plasma.power.set_profile(profile) then
    print("Power profile set to " .. profile)
end
```

### `plasma.power.get_profile()`

Returns the active system power profile using the normalized Lunar Plasma name. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `profile` | `"saving"`, `"normal"`, or `"performance"`. |
| Failure | `nil, error_message` | The profile could not be read or the backend returned an invalid profile. |

#### Example

```lua
local profile = plasma.power.get_profile()

if profile then
    print("Power profile: " .. profile)
end
```

### `plasma.power.get_battery_status()`

Returns the complete aggregate battery and power-source state reported by UPower. Peripheral batteries, such as those in Bluetooth headphones or input devices, are not included. The absence of a system battery is represented by `present = false` and is not considered an error. This function takes no parameters.

#### Returned table

When a system battery is present, the returned table has the following structure:

```lua
{
    present = true,
    percentage = 73.4,
    state = "discharging",
    source = "battery",
    time_remaining = 7200,
    warning_level = "none",
}
```

| Field | Type | Description |
|---|---|---|
| `present` | boolean | Whether UPower reports an aggregate system battery. |
| `percentage` | number or nil | Current charge from `0` to `100`, or `nil` when no battery is present. |
| `state` | string | Current battery state. |
| `source` | string | Active power source: `"battery"`, `"ac"`, or `"unknown"`. |
| `time_remaining` | integer or nil | Relevant charge or discharge estimate in seconds, or `nil` when unavailable. |
| `warning_level` | string | Current UPower warning level. |

Possible `state` values are `"unknown"`, `"charging"`, `"discharging"`, `"empty"`, `"fully-charged"`, `"pending-charge"`, and `"pending-discharge"`.

Possible `warning_level` values are `"unknown"`, `"none"`, `"discharging"`, `"low"`, `"critical"`, and `"action"`.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `status` | A battery status table. |
| Failure | `nil, error_message` | The battery status could not be read or the backend returned invalid values. |

#### Example

```lua
local battery = plasma.power.get_battery_status()

if battery.present then
    print(battery.percentage, battery.state)
else
    print("No system battery")
end
```

### `plasma.power.is_battery_present()`

Returns whether UPower reports an aggregate system battery. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `present` | `true` when a system battery is present or `false` otherwise. |
| Failure | `nil, error_message` | The battery status could not be read. |

#### Example

```lua
local present = plasma.power.is_battery_present()

if present then
    print("System battery detected")
end
```

### `plasma.power.get_battery_percentage()`

Returns the current aggregate battery charge. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `percentage` | A number from `0` to `100`. |
| Failure | `nil, error_message` | No system battery is available or the battery status could not be read. |

#### Example

```lua
local percentage = plasma.power.get_battery_percentage()

if percentage then
    print("Battery: " .. percentage .. "%")
end
```

### `plasma.power.get_battery_state()`

Returns the current aggregate battery state. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `state` | One of the battery states documented in the battery status table. |
| Failure | `nil, error_message` | No system battery is available or the battery status could not be read. |

#### Example

```lua
local state = plasma.power.get_battery_state()

if state then
    print("Battery state: " .. state)
end
```

### `plasma.power.is_battery_charging()`

Returns whether the aggregate battery is currently charging. A system without a battery returns `false`. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `charging` | `true` when charging or `false` when not charging or no battery is present. |
| Failure | `nil, error_message` | The battery status could not be read. |

#### Example

```lua
if plasma.power.is_battery_charging() then
    print("Battery charging")
end
```

### `plasma.power.get_battery_time_remaining()`

Returns the relevant UPower time estimate. While charging, this is the estimated time until full. While discharging, it is the estimated time until empty. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `seconds` | A non-negative integer number of seconds. |
| Failure | `nil, error_message` | No system battery is available, no estimate is available, or the battery status could not be read. |

#### Example

```lua
local seconds = plasma.power.get_battery_time_remaining()

if seconds then
    print("Battery time remaining: " .. seconds .. " seconds")
end
```

### `plasma.power.get_battery_warning_level()`

Returns the current UPower warning level for the aggregate battery. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `warning_level` | One of the warning levels documented in the battery status table. |
| Failure | `nil, error_message` | No system battery is available or the battery status could not be read. |

#### Example

```lua
local warning = plasma.power.get_battery_warning_level()

if warning then
    print("Battery warning level: " .. warning)
end
```

### `plasma.power.get_power_source()`

Returns the active system power source. This function also works on systems without a battery and takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `source` | `"battery"`, `"ac"`, or `"unknown"`. |
| Failure | `nil, error_message` | The power-source status could not be read. |

#### Example

```lua
local source = plasma.power.get_power_source()

if source then
    print("Power source: " .. source)
end
```

### `plasma.power.is_on_battery()`

Returns whether the system is currently drawing power from its battery. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `on_battery` | `true` when using battery power or `false` otherwise. |
| Failure | `nil, error_message` | The active power source could not be read. |

#### Example

```lua
if plasma.power.is_on_battery() then
    print("Running on battery")
end
```

### `plasma.power.is_ac_connected()`

Returns whether the system is connected to AC power. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `ac_connected` | `true` when connected to AC power or `false` otherwise. |
| Failure | `nil, error_message` | The active power source could not be read. |

#### Example

```lua
if plasma.power.is_ac_connected() then
    print("Connected to AC power")
end
```

### `plasma.power.suspend()`

Requests a system suspend through the available power management service. Execution normally continues after the system resumes. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The suspend request was accepted. |
| Failure | `nil, error_message` | No supported suspend backend is available, authorization failed, or the request was rejected. |

#### Example

```lua
if plasma.power.suspend() then
    print("System resumed")
end
```

### `plasma.power.shutdown()`

Requests a complete system shutdown through the available power management service. The request may require authorization. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The shutdown request was accepted. |
| Failure | `nil, error_message` | No supported shutdown backend is available, authorization failed, or the request was rejected. |

#### Example

```lua
if plasma.power.shutdown() then
    print("Shutdown requested")
end
```

### `plasma.power.reboot()`

Requests a system restart through the available power management service. The request may require authorization. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The reboot request was accepted. |
| Failure | `nil, error_message` | No supported reboot backend is available, authorization failed, or the request was rejected. |

#### Example

```lua
if plasma.power.reboot() then
    print("Reboot requested")
end
```

### `plasma.power.set_brightness(display, value)`

Sets the brightness of one display to an absolute percentage. Display numbers are one-based, so `1` refers to the first display reported by ScreenBrightness, which may differ from the KScreen display order.

Connector names and KScreen UUIDs are not mapped to brightness devices by position. Use a ScreenBrightness selector; unmatched or ambiguous selectors return an error.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `display` | string or integer | A ScreenBrightness ID, object path, unique label, or positive one-based monitor number | Display whose brightness will be changed. Examples include `1`, `"monitor 1"`, `"screen 2"`, and `"display0"`. |
| `value` | integer | `0` to `100` | Absolute brightness percentage. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The brightness was changed successfully. |
| Failure | `nil, error_message` | A parameter is invalid, the display was not found, brightness control is unavailable, or the backend could not change it. |

#### Example

```lua
local display = 1
local brightness = 75

if plasma.power.set_brightness(display, brightness) then
    print("Brightness set to " .. brightness .. "%")
end
```

### `plasma.power.get_brightness(display)`

Returns the current brightness of one display as a normalized percentage. Display numbers are one-based, so `1` refers to the first display reported by ScreenBrightness, which may differ from the KScreen display order.

Connector names and KScreen UUIDs are not mapped to brightness devices by position. Use a ScreenBrightness selector; unmatched or ambiguous selectors return an error.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `display` | string or integer | A ScreenBrightness ID, object path, unique label, or positive one-based monitor number | Display whose brightness will be read. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `brightness` | An integer from `0` to `100`. |
| Failure | `nil, error_message` | The selector is invalid, the display was not found, brightness control is unavailable, or the backend returned invalid brightness data. |

#### Example

```lua
local display = 1
local brightness = plasma.power.get_brightness(display)

if brightness then
    print("Brightness: " .. brightness .. "%")
end
```
