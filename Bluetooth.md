# Bluetooth

The Bluetooth API inspects and controls the default BlueZ adapter and reads its known devices. This version can enable or disable the adapter, but it does not pair, trust, connect, disconnect, block, or remove devices.

The examples on this page assume that Lunar Plasma has already been loaded:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
```

## Adapter status table

`plasma.bluetooth.get_status()` returns a table with the following structure:

```lua
{
    enabled = true,
    discoverable = false,
    discovering = false,
    address = "AA:BB:CC:DD:EE:FF",
    name = "Lunar Adapter",
}
```

| Field | Type | Description |
|---|---|---|
| `enabled` | boolean | Whether the default Bluetooth adapter is powered. |
| `discoverable` | boolean | Whether other devices can discover the adapter. |
| `discovering` | boolean | Whether the adapter is scanning for devices. |
| `address` | string | Bluetooth address of the default adapter. |
| `name` | string | Human-readable adapter name. |

## Device table

Functions that return a Bluetooth device use the following structure:

```lua
{
    address = "11:22:33:44:55:66",
    name = "Lunar Headphones",
    paired = true,
    trusted = true,
    connected = true,
    blocked = false,
}
```

| Field | Type | Description |
|---|---|---|
| `address` | string | Bluetooth device address. |
| `name` | string | Human-readable device name. |
| `paired` | boolean | Whether the device is paired. |
| `trusted` | boolean | Whether BlueZ considers the device trusted. |
| `connected` | boolean | Whether the device is currently connected. |
| `blocked` | boolean | Whether the device is blocked. |

## Available functions

- [Get the default adapter status](#plasmabluetoothget_status), `plasma.bluetooth.get_status()`
- [Check whether Bluetooth is enabled](#plasmabluetoothis_enabled), `plasma.bluetooth.is_enabled()`
- [Enable Bluetooth](#plasmabluetoothenable), `plasma.bluetooth.enable()`
- [Disable Bluetooth](#plasmabluetoothdisable), `plasma.bluetooth.disable()`
- [Toggle the Bluetooth state](#plasmabluetoothtoggle), `plasma.bluetooth.toggle()`
- [List known Bluetooth devices](#plasmabluetoothlist_known_devices), `plasma.bluetooth.list_known_devices()`
- [List connected Bluetooth devices](#plasmabluetoothlist_connected_devices), `plasma.bluetooth.list_connected_devices()`
- [Get a Bluetooth device](#plasmabluetoothget_devicedevice), `plasma.bluetooth.get_device(device)`
- [Check whether a device is connected](#plasmabluetoothis_connecteddevice), `plasma.bluetooth.is_connected(device)`

### `plasma.bluetooth.get_status()`

Returns the state of the default Bluetooth adapter. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `status` | A Bluetooth adapter status table. |
| Failure | `nil, error_message` | The adapter status could not be read or the backend returned invalid status data. |

#### Example

```lua
local bluetooth = plasma.bluetooth.get_status()

if bluetooth then
    print(bluetooth.name, bluetooth.enabled)
end
```

### `plasma.bluetooth.is_enabled()`

Returns whether the default Bluetooth adapter is enabled. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `enabled` | `true` when enabled or `false` when disabled. |
| Failure | `nil, error_message` | The Bluetooth adapter status could not be read. |

#### Example

```lua
local enabled = plasma.bluetooth.is_enabled()

if enabled ~= nil then
    print("Bluetooth enabled: " .. tostring(enabled))
end
```

### `plasma.bluetooth.enable()`

Enables the default Bluetooth adapter. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | Bluetooth was enabled successfully. |
| Failure | `nil, error_message` | The Bluetooth backend could not enable the adapter. |

#### Example

```lua
if plasma.bluetooth.enable() then
    print("Bluetooth enabled")
end
```

### `plasma.bluetooth.disable()`

Disables the default Bluetooth adapter. Connected Bluetooth devices are disconnected. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | Bluetooth was disabled successfully. |
| Failure | `nil, error_message` | The Bluetooth backend could not disable the adapter. |

#### Example

```lua
if plasma.bluetooth.disable() then
    print("Bluetooth disabled")
end
```

### `plasma.bluetooth.toggle()`

Switches the default Bluetooth adapter to the opposite enabled state. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The Bluetooth state was changed successfully. |
| Failure | `nil, error_message` | The Bluetooth backend could not change the adapter state. |

#### Example

```lua
if plasma.bluetooth.toggle() then
    print("Bluetooth state changed")
end
```

### `plasma.bluetooth.list_known_devices()`

Returns every device known by the default Bluetooth adapter. An adapter with no known devices returns an empty array. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `devices` | An array of Bluetooth device tables, which may be empty. |
| Failure | `nil, error_message` | The known devices could not be read or a returned device was invalid. |

#### Example

```lua
local devices = plasma.bluetooth.list_known_devices()

for _, device in ipairs(devices) do
    print(device.name, device.address)
end
```

### `plasma.bluetooth.list_connected_devices()`

Returns every connected device known by the default Bluetooth adapter. No active connections produce an empty array. This function takes no parameters.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `devices` | An array of connected Bluetooth device tables, which may be empty. |
| Failure | `nil, error_message` | The connected devices could not be read or a returned device was invalid. |

#### Example

```lua
local devices = plasma.bluetooth.list_connected_devices()

for _, device in ipairs(devices) do
    print(device.name)
end
```

### `plasma.bluetooth.get_device(device)`

Returns one known Bluetooth device. The selector may be a Bluetooth address or a device table previously returned by this module.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `device` | string or table | A Bluetooth address such as `"11:22:33:44:55:66"`, or a device table | Device to read. Bluetooth addresses are normalized to uppercase. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `device` | A Bluetooth device table. |
| Failure | `nil, error_message` | The selector is invalid, the device is unknown, or the backend returned invalid device data. |

#### Example

```lua
local address = "11:22:33:44:55:66"
local device = plasma.bluetooth.get_device(address)

if device then
    print(device.name, device.connected)
end
```

### `plasma.bluetooth.is_connected(device)`

Returns whether one known Bluetooth device is connected. It accepts the same selectors as `get_device()`.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `device` | string or table | A Bluetooth address or device table | Device whose connection state will be checked. |

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `connected` | `true` when connected or `false` when disconnected. |
| Failure | `nil, error_message` | The selector is invalid, the device is unknown, or its state could not be read. |

#### Example

```lua
local address = "11:22:33:44:55:66"
local connected = plasma.bluetooth.is_connected(address)

if connected then
    print("Device connected")
end
```
