<p align="center">
  <img src="https://raw.githubusercontent.com/sartun-vpn/.github/main/assets/banner-org.svg" alt="SarTun — Open-Source VPN Ecosystem" width="100%" />
</p>

<p align="center">
  <a href="https://sartun-vpn.github.io/"><img src="https://img.shields.io/badge/docs-sartun-vpn.github.io-6C9CFF?style=for-the-badge" alt="Documentation" /></a>
  <a href="https://github.com/sartun-vpn/st-panel/releases/latest"><img src="https://img.shields.io/github/v/release/sartun-vpn/st-panel?color=8B5CF6&label=st-panel&style=for-the-badge" alt="st-panel Release" /></a>
  <a href="https://github.com/sartun-vpn/sartun/releases/latest"><img src="https://img.shields.io/github/v/release/sartun-vpn/sartun?color=10D99B&label=sartun&style=for-the-badge" alt="sartun Release" /></a>
  <a href="https://github.com/sartun-vpn/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-0B0F1A?style=for-the-badge" alt="Licenses" /></a>
</p>

**SarTun** is an open-source, self-hosted VPN ecosystem uniting a **next-generation QUIC/TLS 1.3 protocol** written in Rust, a **one-command web control panel** (Python + zero-dependency Go), and **native desktop & mobile clients** for Windows, macOS, Android, and iOS.

## Architecture

```mermaid
flowchart LR
    Admin["Self-Hosted Admin<br/>st-panel (Python + Go)"] -->|exports sar:// & tt://| Clients
    subgraph Transport ["Transport Engines"]
        TT["TrustTunnel v1.3.x<br/>(Apache-2.0, H2/H3)"]
        ST["SARTUN v0.3.0<br/>(Rust QUIC + TLS 1.3)"]
    end
    Admin --> TT
    subgraph Clients ["Native Clients (.NET 10 + st-client-shared)"]
        WIN["Windows WPF<br/>(Wintun / DPAPI)"]
        MAC["macOS Avalonia<br/>(Keychain / TUN)"]
        AND["Android<br/>(VpnService / Keystore)"]
        IOS["iOS<br/>(NEPacketTunnelProvider)"]
    end
    Clients --> TT
    Clients -. roadmap .-> ST
```

## Repositories & Downloads

| Project | Description | Latest | Docs |
| --- | --- | --- | --- |
| [**sartun**](https://github.com/sartun-vpn/sartun) | QUIC/TLS 1.3 stealth tunnel protocol & Rust server/client CLIs (Ed25519 channel-bound auth, SOCKS5/IPv6, SSRF ACL) | [Release](https://github.com/sartun-vpn/sartun/releases/latest) | [Protocol →](https://sartun-vpn.github.io/protocol/) |
| [**st-panel**](https://github.com/sartun-vpn/st-panel) | Self-hosted web control panel (Python/Flask + Caddy/ACME + Xray) & standalone Go `st-server-panel` | [Release](https://github.com/sartun-vpn/st-panel/releases/latest) | [Panel →](https://sartun-vpn.github.io/panel/) |
| [**st-client-windows**](https://github.com/sartun-vpn/st-client-windows) | Windows VPN client (WPF / .NET 10) with Wintun TUN, smart routing, system proxy & DPAPI | [Download](https://github.com/sartun-vpn/st-client-windows/releases/latest) | [Windows →](https://sartun-vpn.github.io/clients/windows) |
| [**st-client-macos**](https://github.com/sartun-vpn/st-client-macos) | macOS VPN client (Avalonia / .NET 10) for Apple Silicon & Intel with Keychain & TUN | [Download](https://github.com/sartun-vpn/st-client-macos/releases/latest) | [macOS →](https://sartun-vpn.github.io/clients/macos) |
| [**st-client-android**](https://github.com/sartun-vpn/st-client-android) | Native Android VPN client (`VpnService`, Android Keystore, adaptive icons, signed APK/AAB) | [Download](https://github.com/sartun-vpn/st-client-android/releases/latest) | [Android →](https://sartun-vpn.github.io/clients/android) |
| [**st-client-ios**](https://github.com/sartun-vpn/st-client-ios) | Native iOS VPN client (`NEPacketTunnelProvider`, Keychain Sharing, on-demand kill switch) | [Download](https://github.com/sartun-vpn/st-client-ios/releases/latest) | [iOS →](https://sartun-vpn.github.io/clients/ios) |
| [**st-client-shared**](https://github.com/sartun-vpn/st-client-shared) | Portable `.NET 10` core libraries: deep links, routing engine, HTTP/SOCKS5 router & ViewModels | [Packages](https://github.com/sartun-vpn/st-client-shared/releases/latest) | [Shared Core →](https://sartun-vpn.github.io/clients/shared-core) |
| [**sartun-vpn.github.io**](https://github.com/sartun-vpn/sartun-vpn.github.io) | Official English documentation website powered by VitePress & GitHub Pages | [Live Site](https://sartun-vpn.github.io/) | [Docs →](https://sartun-vpn.github.io/) |

## One-Command Server Setup

Install **st-panel** on a fresh Debian or Ubuntu server (x86-64 or ARM64):

```bash
curl -fsSL -o /tmp/st-bootstrap.sh https://github.com/sartun-vpn/st-panel/releases/latest/download/bootstrap.sh
sudo bash /tmp/st-bootstrap.sh
```

Add `--domain panel.example.com` for managed HTTPS with Caddy, then:

1. Sign in and click **St → Create node**.
2. Export a **`sar://` or `tt://`** link (or QR code) from **Clients**.
3. Paste the link into any SarTun client and tap the moon orb to connect.

## Engineering Pillars

- **Standard cryptography only** — QUIC v1, TLS 1.3 (`ring`), Ed25519 channel-bound transcripts, AES-256-GCM OS vaults, and SHA-256 release checksums.
- **No black boxes** — open-source across protocol, panel, shared libraries, and every OS client.
- **Cross-platform consistency** — shared `UiContract`, dual `sar://` / `tt://` compatibility, and automated CI/E2E pipelines.

## Community & Security

- 📚 **Documentation:** [sartun-vpn.github.io](https://sartun-vpn.github.io/)
- 🔒 **Security Policy:** [SECURITY.md](https://github.com/sartun-vpn/.github/blob/main/SECURITY.md)
- 🤝 **Contributing:** [CONTRIBUTING.md](https://github.com/sartun-vpn/.github/blob/main/CONTRIBUTING.md)
- 💬 **Support:** [SUPPORT.md](https://github.com/sartun-vpn/.github/blob/main/SUPPORT.md)

*Clients and `st-panel` integrate upstream [TrustTunnel](https://github.com/TrustTunnel/TrustTunnel) (`v1.3.1`) and [TrustTunnelClient](https://github.com/TrustTunnel/TrustTunnelClient) (`v1.3.0`) under Apache-2.0.*
