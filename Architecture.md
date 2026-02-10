# Architecture

## Build system

Browser Switch is a Swift Package Manager project, not a traditional Xcode `.xcodeproj`. The package definition lives in `Package.swift` and declares a single executable target (`BrowserSwitchMenuBarApp`) and a test target (`BrowserSwitchMenuBarAppTests`).

You can open the folder in Xcode and it will generate a workspace and scheme automatically. You can also build entirely from the command line with `swift build`.

The `.app` bundle is assembled by `scripts/build-app.sh`, which compiles the binary, creates the `Contents/MacOS` and `Contents/Resources` directories, copies the executable, and generates an `Info.plist` at build time. There is no hand-maintained `.plist` file in the repo.

## Source files

All source lives under `Sources/BrowserSwitchMenuBarApp/`:

**main.swift** (~630 lines) -- the application entry point and the entirety of the UI layer. Contains `BrowserSwitchMenuBarApp`, an `NSObject` subclass that acts as both `NSApplicationDelegate` and `NSMenuDelegate`. Owns the status item, menu construction, browser switching, internet info display, power tools, and the Option-key polling timer. The last four lines of the file create the `NSApplication`, assign the delegate, and call `app.run()`.

**BrowserDiscovery.swift** -- pure logic for ordering and deduplicating browser candidates. No UI, no side effects. Takes a preferred order list and a set of candidates, returns sorted bundle IDs. Also handles install-location ranking for deduplication.

**InternetInfo.swift** -- the `InternetInfo` model, its menu line generation (`menuLines()`), and the JSON decoder for the `wtfismyip.com` response. The decoder maps the API's field names (e.g., `YourFuckingIPAddress`) to clean Swift properties. The `menuLines()` method decides which lines are visible by default and which require the Option key.

**SystemVPNStatus.swift** -- VPN detection via `scutil --nc list` and `netstat -rn -f inet`. Contains the `SystemVPNStatus` enum (`.connected`, `.disconnected`, `.unknown`) and parsers for both command outputs. The parsers are static methods, making them testable without running actual system commands.

## Frameworks

- **AppKit** -- menu bar UI, status item, alerts, about panel
- **CoreServices** -- `LSSetDefaultHandlerForURLScheme` for setting the default browser
- **Network** -- `NWPathMonitor` for detecting network changes
- **ServiceManagement** -- `SMAppService` for login item registration (macOS 13+)

## App lifecycle

The app sets its activation policy to `.accessory` on launch, which means no Dock icon. The `LSUIElement` key in Info.plist reinforces this. The app creates a single `NSStatusItem` with a variable-length button and builds the menu once. After that, the menu rebuilds on every open via `menuWillOpen(_:)`.

A `NWPathMonitor` runs on a background queue and dispatches internet info and VPN refreshes to the main thread when the network path changes. Both refresh paths are throttled (60 seconds for internet info, 5 seconds for VPN) to avoid redundant work on rapid network transitions.

## Tests

Tests live under `Tests/BrowserSwitchMenuBarAppTests/` and cover the pure-logic modules:

- `BrowserDiscoveryTests` -- ordering, deduplication, install location ranking
- `InternetInfoTests` -- JSON decoding, menu line generation
- `SystemVPNStatusTests` -- parsing of `scutil` and `netstat` output

The tests do not exercise the UI layer or make network requests.
