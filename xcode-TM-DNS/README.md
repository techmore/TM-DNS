# xcode-TM-DNS

The native macOS app for [TM-DNS](../README.md), a local DNS-layer firewall. The app is a SwiftUI window and menu bar item that talk to the TM-DNS service API (default `http://127.0.0.1:8080`) to show DNS activity, hosts, block lists, audit events, and primary/secondary pairing.

## Build

Open `xcode-TM-DNS.xcodeproj` in Xcode and run. The product name is `TM-DNS` and the deployment target is macOS 26.4. The app needs a running TM-DNS service to show data. To build the installer with the daemon and this app together, run `scripts/build-pkg.sh` from the repository root.

## Layout

| Path | What it is |
|---|---|
| `xcode-TM-DNS/TMDNSApp.swift` | App entry point, window, and menu bar item |
| `xcode-TM-DNS/ContentView.swift` | All views |
| `xcode-TM-DNS/TMDNSService.swift` | API client, polling, and update check |
| `xcode-TM-DNS/TMDNSModels.swift` | Data models |
| `xcode-TM-DNSTests/`, `xcode-TM-DNSUITests/` | Test targets |
| `xcode-TM-DNS.xcodeproj/` | Xcode project |

Part of [Techmore](https://techmore.github.io/pages/repos/).
