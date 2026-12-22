# TrustTunnel UI

Open-source VPN clients and a self-hosted control panel for **TrustTunnel** — a fast, modern proxy/VPN engine.

## Projects

| Repository | What it is |
| --- | --- |
| [ttui-panel](https://github.com/trusttunnel-ui/ttui-panel) | Self-hosted web control panel: endpoints, certificates, subscriptions, backups, one-command install |
| [ttui-client-windows](https://github.com/trusttunnel-ui/ttui-client-windows) | Windows client (WPF) with one-tap shield, routing rules and TUN/Proxy modes |
| [ttui-client-macos](https://github.com/trusttunnel-ui/ttui-client-macos) | macOS client (Avalonia) |
| [ttui-client-android](https://github.com/trusttunnel-ui/ttui-client-android) | Android client (native VpnService) |
| [ttui-client-ios](https://github.com/trusttunnel-ui/ttui-client-ios) | iOS client (NetworkExtension) |
| [sarproto](https://github.com/trusttunnel-ui/sarproto) | Next-generation tunnel protocol for TrustTunnel UI (QUIC, TLS 1.3, roaming) |
| [ttui-client-shared](https://github.com/trusttunnel-ui/ttui-client-shared) | Shared portable .NET layer: models, routing, subscriptions, view models |

## Quick start

Install the panel on a fresh Linux server:

```bash
curl -fsSL -o /tmp/ttui-bootstrap.sh https://github.com/trusttunnel-ui/ttui-panel/releases/latest/download/bootstrap.sh
sudo bash /tmp/ttui-bootstrap.sh
```

Then download a client for your platform from the releases:
[Windows](https://github.com/trusttunnel-ui/ttui-client-windows/releases) ·
[macOS](https://github.com/trusttunnel-ui/ttui-client-macos/releases) ·
[Android](https://github.com/trusttunnel-ui/ttui-client-android/releases) ·
[iOS](https://github.com/trusttunnel-ui/ttui-client-ios/releases)

## Links

- Panel documentation: [ttui-panel/README.md](https://github.com/trusttunnel-ui/ttui-panel#readme)
- Shared client architecture: [ttui-client-shared/docs/PORTING.md](https://github.com/trusttunnel-ui/ttui-client-shared/blob/main/docs/PORTING.md)
- License: MIT (client code)
