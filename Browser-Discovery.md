# Browser Discovery

The app doesn't maintain a hardcoded list of browsers. It asks macOS which applications can handle `http` and `https` URLs, then filters and sorts the results.

## Discovery process

1. Query `NSWorkspace` for all application URLs registered to open `http://example.com`.
2. Query again for `https://example.com`.
3. Intersect the two sets. An app must handle both schemes to count as a browser.
4. Remove the app's own bundle identifier (so Browser Switch doesn't list itself).
5. Remove any bundle ID that `NSWorkspace` can't resolve to an installed application path.

## Deduplication

Some browsers install to multiple locations (e.g., `/Applications/Google Chrome.app` and `~/Applications/Google Chrome.app`), or macOS registers the same browser under slightly different paths. The app deduplicates by display name.

For each group of candidates sharing the same display name (case-insensitive, trimmed), the app keeps the one from the most preferred install location:

1. `/Applications/` (system-wide) -- rank 0
2. `~/Applications/` (per-user) -- rank 1
3. Anything else -- rank 2

If two candidates share the same rank, the one with the shorter path wins. If paths are the same length, alphabetical order breaks the tie.

Display names are resolved from the app bundle's `CFBundleDisplayName`, then `CFBundleName`, then the filename minus the `.app` extension.

## Sort order

Safari and Chrome are pinned to the top of the list, in that order (by bundle ID: `com.apple.Safari`, `com.google.Chrome`). All other browsers follow in alphabetical order by display name, with bundle ID as a tiebreaker.

The pinning order is defined in the `preferredBrowserOrder` array and is not currently configurable by the user.

## Re-scanning

The menu rebuilds the browser list every time it opens. If you install or remove a browser while the app is running, the change appears the next time you click the menu bar icon.

The Settings submenu also includes "Scan for New Browsers," which forces an immediate menu rebuild. In practice this does the same thing as closing and reopening the menu, but it exists as an explicit action for clarity.
