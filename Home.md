# Browser Switch Wiki

Browser Switch is a macOS menu bar utility for changing your default web browser without opening System Settings. It sits in the menu bar, shows every browser macOS knows about, and lets you switch with one click.

This wiki covers the app's visible features, its hidden Option-key commands, how it detects browsers and network state, and how the build and release pipeline works.

## Pages

- [Installation](https://github.com/adamabernathy/browser-selector/wiki/Installation) -- install from source, uninstall, and prerequisites
- [Menu Bar Interface](https://github.com/adamabernathy/browser-selector/wiki/Menu-Bar-Interface) -- what you see when you click the icon
- [Option Key Power Tools](https://github.com/adamabernathy/browser-selector/wiki/Option-Key-Power-Tools) -- hidden commands revealed by holding Option
- [Settings](https://github.com/adamabernathy/browser-selector/wiki/Settings) -- Run on Startup and Scan for New Browsers

### Dev Stuff

- [Architecture](https://github.com/adamabernathy/browser-selector/wiki/Architecture) -- code structure, frameworks, and build system
- [Browser Discovery](https://github.com/adamabernathy/browser-selector/wiki/Browser-Discovery) -- how browsers are found, deduplicated, and ordered
- [Network and VPN Context](https://github.com/adamabernathy/browser-selector/wiki/Network-and-VPN-Context) -- how the app detects VPN, ISP, location, and IP
- [CI and Releases](https://github.com/adamabernathy/browser-selector/wiki/CI-and-Releases) -- GitHub Actions, signing, and notarization