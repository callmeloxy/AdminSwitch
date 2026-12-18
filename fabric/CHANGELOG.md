# Changelog

## 1.0.0

### Summary

First release of Admin Switch: toggle your own OP status on and off in-game, with a command or a rebindable key, restricted to a UUID whitelist.

### Added

- Added `/adminswitch on`, `/adminswitch off` and `/adminswitch toggle` to give or remove your own OP status

- Added `/adminswitch status` to show whether you are allowed and currently OP

- Added `/adminswitch uuid` to display the exact UUID the server sees for you

- Added `/adminswitch reload` to reload the config without restarting

- Added a client keybind to toggle OP (F8 by default), rebindable in Options > Controls > Admin Switch

- Added a UUID whitelist in `config/adminswitch/adminswitch.json`, with no limit on the number of players

- Added optional console logging of every use (`logUsage`)

- Added optional notification to other operators (`broadcastToOps`)

- Added English and French translations

### Notes

- Requires Fabric API.

- Minecraft 1.21.1, Fabric, Java 21.

- Required on the server. Optional on the client, only needed for the keybind.

- Only add players you fully trust to the whitelist: they can give themselves OP.

- On offline-mode servers, use `/adminswitch uuid` to get the correct UUID.
