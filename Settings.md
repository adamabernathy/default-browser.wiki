# Settings

The Settings submenu contains two items.

## Run on Startup

Registers the app as a login item using `SMAppService.mainApp` (macOS 13+). When enabled, Browser Switch launches automatically when you log in.

The checkbox reflects three possible states from `SMAppService.status`:

- **On** (checkmark) -- the login item is registered and enabled.
- **Mixed** (dash) -- the login item is registered but the user needs to approve it in System Settings > General > Login Items. macOS sometimes requires explicit approval for new login items.
- **Off** -- the login item is not registered.
- **Disabled** -- if `SMAppService` reports `.notFound`, the menu item is grayed out. This can happen if the app isn't installed in a standard location or if the bundle identifier doesn't match what macOS expects.

On macOS 12, the menu item is grayed out with a `.off` state. `SMAppService` was introduced in macOS 13, so the login item feature is unavailable on older systems. Attempting to toggle it shows an alert explaining the requirement.

## Scan for New Browsers

Forces an immediate rebuild of the menu, re-running the full browser discovery process. This is functionally identical to closing and reopening the menu, since the menu rebuilds on every open. It exists as an explicit action so users don't have to wonder whether the list is stale.
