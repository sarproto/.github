# SPUI

Open-source VPN clients and a self-hosted control panel for **SPUI** — a fast, modern proxy/VPN engine.

## Projects

| Repository | What it is |
| --- | --- |
| [spui-panel](https://github.com/trusttunnel-ui/spui-panel) | Self-hosted web control panel: endpoints, certificates, subscriptions, backups, one-command install |
| [spui-client-windows](https://github.com/trusttunnel-ui/spui-client-windows) | Windows client (WPF) with one-tap shield, routing rules and TUN/Proxy modes |
| [spui-client-macos](https://github.com/trusttunnel-ui/spui-client-macos) | macOS client (Avalonia) |
| [spui-client-android](https://github.com/trusttunnel-ui/spui-client-android) | Android client (native VpnService) |
| [spui-client-ios](https://github.com/trusttunnel-ui/spui-client-ios) | iOS client (NetworkExtension) |
| [sarproto](https://github.com/trusttunnel-ui/sarproto) | Next-generation tunnel protocol for SPUI (QUIC, TLS 1.3, roaming) |
| [spui-client-shared](https://github.com/trusttunnel-ui/spui-client-shared) | Shared portable .NET layer: models, routing, subscriptions, view models |

## Quick start

Install the panel on a fresh Linux server:

```bash
curl -fsSL -o /tmp/spui-bootstrap.sh https://github.com/trusttunnel-ui/spui-panel/releases/latest/download/bootstrap.sh
sudo bash /tmp/spui-bootstrap.sh
```

Then download a client for your platform from the releases:
[Windows](https://github.com/trusttunnel-ui/spui-client-windows/releases) ·
[macOS](https://github.com/trusttunnel-ui/spui-client-macos/releases) ·
[Android](https://github.com/trusttunnel-ui/spui-client-android/releases) ·
[iOS](https://github.com/trusttunnel-ui/spui-client-ios/releases)

## Links

- Panel documentation: [spui-panel/README.md](https://github.com/trusttunnel-ui/spui-panel#readme)
- Shared client architecture: [spui-client-shared/docs/PORTING.md](https://github.com/trusttunnel-ui/spui-client-shared/blob/main/docs/PORTING.md)
- License: MIT (client code)
