# Tests

The test suite can be used both to check that Lunar Plasma works on the current system and to verify that a contribution has not broken existing behavior. Run commands from the project root, or from the installation directory when tests were included through the custom installer.

## Deterministic tests

Run the complete deterministic suite before submitting a contribution:

```bash
lua tests/test_all.lua
```

These tests validate the Lua API, production backend scripts, entry point, and examples with isolated fixtures and command doubles. They do not depend on the current desktop configuration or modify system settings.

## System flags

Use one of these flags when you also need to check the integrations available on the current computer:

| Flag | Purpose |
|---|---|
| `--test-on-system` | Tests the real Plasma and system backends. Reversible checks may temporarily touch volume, mute state, keyboard layout, brightness, and wallpaper. Suspend, shutdown, reboot, Wi-Fi interruption, and Bluetooth disconnection remain skipped. |
| `--test-disruptive-system` | Includes the real-system tests and additionally changes Wi-Fi, Bluetooth, brightness, and wallpaper to verify state transitions. It may interrupt active connections. Every reversible change is restored and checked, but the flag should only be used when those interruptions are acceptable. |

Run the regular system checks with:

```bash
lua tests/test_all.lua --test-on-system
```

Run the explicitly disruptive checks with:

```bash
lua tests/test_all.lua --test-disruptive-system
```

Hardware-dependent checks are reported as skipped when the required device or service is unavailable. A successful deterministic run shows that the tested behavior remains intact; the system modes additionally show which integrations work in the current environment.
