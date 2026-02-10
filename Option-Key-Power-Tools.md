# Option Key Power Tools

Hold the Option key while the menu is open to reveal a set of hidden commands. Release Option and they disappear. This works in real time while the menu is visible, not just at the moment you click the icon.

## How the detection works

When the menu opens, the app starts a `Timer` that polls `NSEvent.modifierFlags` every 50 milliseconds on the `.eventTracking` run loop mode. This is necessary because macOS doesn't deliver standard key events while a menu is open. The timer stops when the menu closes.

If the Option key state changes mid-menu, the hidden items toggle visibility immediately and the menu redraws.

## Hidden items

### Toggle Desktop Icons

Shows or hides all icons on the macOS desktop. The label changes to reflect the current state ("Hide Desktop Icons" or "Show Desktop Icons"), and the icon switches between an eye and a slashed eye.

Under the hood, this writes the `CreateDesktop` boolean to `com.apple.finder` via `/usr/bin/defaults`, then kills Finder with `/usr/bin/killall Finder` so the change takes effect. Finder restarts automatically.

If either command fails, the app shows an alert.

### Toggle Stage Manager

Enables or disables macOS Stage Manager. Same pattern as desktop icons: the label and icon reflect the current state.

This writes `GloballyEnabled` to `com.apple.WindowManager`, then kills Dock. Dock restarts automatically, and Stage Manager turns on or off.

### IP address

The internet info section normally shows ISP and Location. When Option is held, the `IP:` line becomes visible, showing your public IP address as reported by `wtfismyip.com`.

### Tor exit status

Also hidden by default. Shows `Tor Exit: Yes` or `Tor Exit: No` based on the same API response.

## Why these are hidden

These are power-user actions that most people don't need on a daily basis. Toggling desktop icons or Stage Manager through a defaults-write-and-process-kill cycle is a blunt instrument. Hiding them behind Option keeps the default menu clean and prevents accidental clicks.
