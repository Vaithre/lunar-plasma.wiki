# Notifications

The Notifications API sends messages through the current desktop notification service. Notifications can include a custom icon, sound, timeout, and type.

The examples on this page assume that Lunar Plasma has already been loaded:

```lua
local plasma = dofile(os.getenv("HOME") .. "/.local/opt/lunar-plasma/lunar-plasma.lua")
```

## Available functions

- [Send a desktop notification](#plasmanotificationsendoptions), `plasma.notification.send(options)`

### `plasma.notification.send(options)`

Sends a notification through the current desktop notification server. The `title` and `text` options are required. All other options are optional.

#### Parameters

| Parameter | Type | Accepted values | Description |
|---|---|---|---|
| `options` | table | A notification options table | Notification content and presentation settings. |

The `options` table accepts the following fields:

| Option | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `title` | string | Yes | N/A | Non-empty notification title. |
| `text` | string | Yes | N/A | Non-empty notification body. |
| `icon` | string | No | Type-specific icon | Icon name or file path. An empty string uses the type-specific icon. |
| `sound` | string | No | No sound | Sound theme name or sound file path. An empty string disables notification sound. |
| `timeout` | integer | No | `-1` | Visibility time in milliseconds. Values must be `-1` or greater; `-1` uses the notification server default. |
| `type` | string | No | `"info"` | `"info"`, `"warning"`, `"error"`, or `"success"`. |

The notification type selects the default icon and urgency. A custom `icon` overrides the default icon.

#### Returns

| Outcome | Return values | Description |
|---|---|---|
| Success | `true` | The notification was sent to the notification backend. |
| Failure | `nil, error_message` | The options are invalid or the notification backend could not send the notification. |

#### Example

```lua
plasma.notification.send({
    title = "Download complete",
    text = "Your files are ready",
    icon = "dialog-information",
    sound = "message",
    timeout = 5000,
    type = "success",
})
```
