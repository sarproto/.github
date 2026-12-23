# SP

Open-source VPN clients and a self-hosted control panel for **SP** — a fast, modern proxy/VPN engine.

## Projects

| Repository | What it is |
| --- | --- |
| [sp-panel](https://github.com/sarproto/sp-panel) | Self-hosted web control panel: endpoints, certificates, subscriptions, backups, one-command install |
| [sp-client-windows](https://github.com/sarproto/sp-client-windows) | Windows client (WPF) with one-tap shield, routing rules and TUN/Proxy modes |
| [sp-client-macos](https://github.com/sarproto/sp-client-macos) | macOS client (Avalonia) |
| [sp-client-android](https://github.com/sarproto/sp-client-android) | Android client (native VpnService) |
| [sp-client-ios](https://github.com/sarproto/sp-client-ios) | iOS client (NetworkExtension) |
| [sarproto](https://github.com/sarproto/sarproto) | Next-generation tunnel protocol for SP (QUIC, TLS 1.3, roaming) |
| [sp-client-shared](https://github.com/sarproto/sp-client-shared) | Shared portable .NET layer: models, routing, subscriptions, view models |

## Quick start

Install the panel on a fresh Linux server:

```bash
curl -fsSL -o /tmp/sp-bootstrap.sh https://github.com/sarproto/sp-panel/releases/latest/download/bootstrap.sh
sudo bash /tmp/sp-bootstrap.sh
```

Then download a client for your platform from the releases:
[Windows](https://github.com/sarproto/sp-client-windows/releases) ·
[macOS](https://github.com/sarproto/sp-client-macos/releases) ·
[Android](https://github.com/sarproto/sp-client-android/releases) ·
[iOS](https://github.com/sarproto/sp-client-ios/releases)

## Links

- Panel documentation: [sp-panel/README.md](https://github.com/sarproto/sp-panel#readme)
- Shared client architecture: [sp-client-shared/docs/PORTING.md](https://github.com/sarproto/sp-client-shared/blob/main/docs/PORTING.md)
- License: MIT (client code)
