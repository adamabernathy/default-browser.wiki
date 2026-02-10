# Network and VPN Context

The menu includes a small network context section that shows your VPN status, ISP, and location. This exists so you can glance at the menu bar and know which network identity you're presenting to the web before choosing a browser.

## VPN detection

VPN status is checked through two independent methods. If either reports a connection, the menu shows "VPN: On" with a green checkmark icon.

### Method 1: scutil --nc list

The app runs `/usr/sbin/scutil --nc list`, which outputs macOS's built-in VPN service list. Each line includes a state in parentheses (e.g., `(Connected)`, `(Disconnected)`). The parser extracts the state and service name from each line.

This catches VPN connections managed by macOS's native networking stack, including IKEv2, L2TP, and most commercial VPN clients that register as system network services.

### Method 2: utun route detection

If `scutil` doesn't report a connection, the app runs `/usr/sbin/netstat -rn -f inet` and looks for routing table entries on `utun` interfaces. It checks for default routes (`default`, `0/1`, `128/1`, `128.0/1`) and any CIDR or dotted-quad destinations routed through a `utun` interface with the `U` (up) flag set.

This catches VPN connections that bypass the macOS service registry, most notably OpenConnect-based VPNs (like Cisco AnyConnect) that create `utun` tunnel interfaces directly.

### Refresh behavior

VPN status refreshes on a 5-second throttle. It also refreshes when the network path changes (detected by `NWPathMonitor`) and when the menu opens. A force refresh happens once at app launch.

## Internet info

The app fetches `https://wtfismyip.com/json` to get the user's public-facing network identity. The response includes IP address, ISP, location (city and country), and whether the exit node is a Tor relay.

The JSON fields have colorful names (`YourFuckingIPAddress`, `YourFuckingISP`, etc.) and are decoded into a clean `InternetInfo` struct.

### What's shown by default

- **ISP** -- your internet service provider as seen from the outside
- **Location** -- uses the `YourFuckingLocation` field if present, otherwise falls back to `city, country`

### What's hidden behind Option

- **IP** -- your public IP address
- **Tor Exit** -- whether the exit IP belongs to a known Tor relay

These are hidden because casually exposing your IP address in a menu someone might see over your shoulder is a minor privacy consideration.

### Refresh behavior

Internet info refreshes at most once per 60 seconds. The throttle prevents hammering the API on rapid network changes. A refresh triggers at app launch, on network path changes, and each time the menu opens (subject to the throttle).

### Failure handling

If the API request fails or times out (3-second timeout), the internet info section simply doesn't appear. There's no error message in the menu. The next time the throttle window expires, the app tries again.
