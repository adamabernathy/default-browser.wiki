# Menu Bar Interface

## The icon

Browser Switch uses the SF Symbol `circle.grid.2x2.topleft.checkmark.filled` as its menu bar icon. It renders as a template image, so it adapts to light and dark menu bars automatically. The tooltip reads "Browser Switch."

## Menu layout

When you click the icon, the menu opens with this structure:

1. **Browser list** -- one row per detected browser, each showing the app's icon and display name. The currently active default browser has a checkmark. Clicking any row sets that browser as the system default for both `http` and `https` URL schemes.

2. **Separator**

3. **Network context** -- VPN status, ISP, and location. IP address and Tor exit status are hidden unless you hold the Option key (see [Option Key Power Tools](Option-Key-Power-Tools.md)). This section only appears once the app has fetched data from `wtfismyip.com`.

4. **Power Tools separator and items** -- hidden by default, visible only while Option is held. See [Option Key Power Tools](Option-Key-Power-Tools.md).

5. **Settings submenu** -- Run on Startup and Scan for New Browsers. See [Settings](Settings.md).

6. **About** -- opens the standard macOS about panel showing app name, version, icon, and copyright.

7. **Quit** (keyboard shortcut: Cmd+Q)

## How browser switching works

When you select a browser, the app calls `LSSetDefaultHandlerForURLScheme` for both `http` and `https` with the selected browser's bundle identifier. macOS may show a confirmation dialog the first time you switch. After that, the checkmark moves to the newly selected browser.

The app checks which browser is currently set by asking `NSWorkspace` which application would open `https://example.com`. If that fails, it tries `http://example.com` as a fallback.

## Menu rebuild

The entire menu is rebuilt from scratch every time it opens. This means browser additions or removals, network state changes, and VPN status are always current when you interact with the menu. The rebuild also resets the Option-key power tools to their hidden state until you hold Option again.
