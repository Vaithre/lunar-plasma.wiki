# Wi-Fi

The Wi-Fi API inspects and controls the NetworkManager Wi-Fi radio and active connection.

The examples on this page assume that Lunar Plasma has already been loaded:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
```

## Wi-Fi status table

`plasma.wifi.get_status()` returns a table with the following structure:

```lua
{
    enabled = true,
    connected = true,
    network = "Lunar Network",
}
```

| Field | Type | Description |
|---|---|---|
| `enabled` | boolean | Whether the Wi-Fi radio is enabled. |
| `connected` | boolean | Whether a Wi-Fi connection is active. |
| `network` | string or nil | Active network SSID, or `nil` when disconnected. |

## Available functions

- [Get the complete Wi-Fi status](#plasmawifiget_status), `plasma.wifi.get_status()`
- [Check whether Wi-Fi is enabled](#plasmawifiis_enabled), `plasma.wifi.is_enabled()`
- [Check whether Wi-Fi is connected](#plasmawifiis_connected), `plasma.wifi.is_connected()`
- [Get the active network name](#plasmawifiget_active_network), `plasma.wifi.get_active_network()`
- [Enable Wi-Fi](#plasmawifienable), `plasma.wifi.enable()`
- [Disable Wi-Fi](#plasmawifidisable), `plasma.wifi.disable()`
- [Toggle the Wi-Fi state](#plasmawifitoggle), `plasma.wifi.toggle()`

### `plasma.wifi.get_status()`

Returns the complete Wi-Fi radio and connection state. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `status` | A Wi-Fi status table. |
| Failure | `nil, error_message` | The Wi-Fi backend could not return a valid status. |

#### Example

```lua
local wifi = plasma.wifi.get_status()

if wifi.connected then
    print("Connected to " .. wifi.network)
end
```

### `plasma.wifi.is_enabled()`

Returns whether the Wi-Fi radio is enabled. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `enabled` | `true` when enabled or `false` when disabled. |
| Failure | `nil, error_message` | The Wi-Fi status could not be read. |

#### Example

```lua
local enabled = plasma.wifi.is_enabled()

if enabled ~= nil then
    print("Wi-Fi enabled: " .. tostring(enabled))
end
```

### `plasma.wifi.is_connected()`

Returns whether Wi-Fi has an active connection. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `connected` | `true` when connected or `false` when disconnected. |
| Failure | `nil, error_message` | The Wi-Fi status could not be read. |

#### Example

```lua
local connected = plasma.wifi.is_connected()

if connected then
    print("Wi-Fi is connected")
end
```

### `plasma.wifi.get_active_network()`

Returns the SSID of the active Wi-Fi network. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `network` | The active network SSID as a string. |
| Failure | `nil, error_message` | Wi-Fi is disconnected or its status could not be read. |

#### Example

```lua
local network = plasma.wifi.get_active_network()

if network then
    print("Connected to " .. network)
end
```

### `plasma.wifi.enable()`

Enables the Wi-Fi radio through NetworkManager. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | Wi-Fi was enabled successfully. |
| Failure | `nil, error_message` | The Wi-Fi backend could not enable the radio. |

#### Example

```lua
if plasma.wifi.enable() then
    print("Wi-Fi enabled")
end
```

### `plasma.wifi.disable()`

Disables the Wi-Fi radio through NetworkManager. This disconnects any active Wi-Fi connection. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | Wi-Fi was disabled successfully. |
| Failure | `nil, error_message` | The Wi-Fi backend could not disable the radio. |

#### Example

```lua
if plasma.wifi.disable() then
    print("Wi-Fi disabled")
end
```

### `plasma.wifi.toggle()`

Switches the Wi-Fi radio to the opposite enabled state. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The Wi-Fi state was changed successfully. |
| Failure | `nil, error_message` | The Wi-Fi backend could not change the radio state. |

#### Example

```lua
if plasma.wifi.toggle() then
    print("Wi-Fi state changed")
end
```
