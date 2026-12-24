<p align="center">
  <img src="https://raw.githubusercontent.com/saturn-vpn/.github/main/assets/banner-org.svg" alt="Saturn — Open-Source VPN Ecosystem" width="100%" />
</p>

<p align="center">
  <a href="https://saturn-vpn.github.io/"><img src="https://img.shields.io/badge/docs-saturn-vpn.github.io-6C9CFF?style=for-the-badge" alt="Documentation" /></a>
  <a href="https://github.com/saturn-vpn/saturn-panel/releases/latest"><img src="https://img.shields.io/github/v/release/saturn-vpn/saturn-panel?color=8B5CF6&label=saturn-panel&style=for-the-badge" alt="saturn-panel Release" /></a>
  <a href="https://github.com/saturn-vpn/saturn/releases/latest"><img src="https://img.shields.io/github/v/release/saturn-vpn/saturn?color=10D99B&label=saturn&style=for-the-badge" alt="saturn Release" /></a>
  <a href="https://github.com/saturn-vpn/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-0B0F1A?style=for-the-badge" alt="Licenses" /></a>
</p>

**Saturn** is an open-source, self-hosted VPN ecosystem uniting a **next-generation QUIC/TLS 1.3 protocol** written in Rust, a **one-command web control panel** (Python + zero-dependency Go), and **native desktop & mobile clients** for Windows, macOS, Android, and iOS.

## Architecture

```mermaid
flowchart LR
    Admin["Self-Hosted Admin<br/>saturn-panel (Python + Go)"] -->|exports saturn:// & tt://| Clients
    subgraph Transport ["Transport Engines"]
        TT["TrustTunnel v1.3.x<br/>(Apache-2.0, H2/H3)"]
        Saturn["SATURN v0.3.0<br/>(Rust QUIC + TLS 1.3)"]
    end
    Admin --> TT
    subgraph Clients ["Native Clients (.NET 10 + saturn-client-shared)"]
        WIN["Windows WPF<br/>(Wintun / DPAPI)"]
        MAC["macOS Avalonia<br/>(Keychain / TUN)"]
        AND["Android<br/>(VpnService / Keystore)"]
        IOS["iOS<br/>(NEPacketTunnelProvider)"]
    end
    Clients --> TT
    Clients -. roadmap .-> Saturn
```

## Repositories & Downloads

| Project | Description | Latest | Docs |
| --- | --- | --- | --- |
| [**saturn**](https://github.com/saturn-vpn/saturn) | QUIC/TLS 1.3 stealth tunnel protocol & Rust server/client CLIs (Ed25519 channel-bound auth, SOCKS5/IPv6, SSRF ACL) | [Release](https://github.com/saturn-vpn/saturn/releases/latest) | [Protocol →](https://saturn-vpn.github.io/protocol/) |
| [**saturn-panel**](https://github.com/saturn-vpn/saturn-panel) | Self-hosted web control panel (Python/Flask + Caddy/ACME + Xray) & standalone Go `saturn-server-panel` | [Release](https://github.com/saturn-vpn/saturn-panel/releases/latest) | [Panel →](https://saturn-vpn.github.io/panel/) |
| [**saturn-client-windows**](https://github.com/saturn-vpn/saturn-client-windows) | Windows VPN client (WPF / .NET 10) with Wintun TUN, smart routing, system proxy & DPAPI | [Download](https://github.com/saturn-vpn/saturn-client-windows/releases/latest) | [Windows →](https://saturn-vpn.github.io/clients/windows) |
| [**saturn-client-macos**](https://github.com/saturn-vpn/saturn-client-macos) | macOS VPN client (Avalonia / .NET 10) for Apple Silicon & Intel with Keychain & TUN | [Download](https://github.com/saturn-vpn/saturn-client-macos/releases/latest) | [macOS →](https://saturn-vpn.github.io/clients/macos) |
| [**saturn-client-android**](https://github.com/saturn-vpn/saturn-client-android) | Native Android VPN client (`VpnService`, Android Keystore, adaptive icons, signed APK/AAB) | [Download](https://github.com/saturn-vpn/saturn-client-android/releases/latest) | [Android →](https://saturn-vpn.github.io/clients/android) |
| [**saturn-client-ios**](https://github.com/saturn-vpn/saturn-client-ios) | Native iOS VPN client (`NEPacketTunnelProvider`, Keychain Sharing, on-demand kill switch) | [Download](https://github.com/saturn-vpn/saturn-client-ios/releases/latest) | [iOS →](https://saturn-vpn.github.io/clients/ios) |
| [**saturn-client-shared**](https://github.com/saturn-vpn/saturn-client-shared) | Portable `.NET 10` core libraries: deep links, routing engine, HTTP/SOCKS5 router & ViewModels | [Packages](https://github.com/saturn-vpn/saturn-client-shared/releases/latest) | [Shared Core →](https://saturn-vpn.github.io/clients/shared-core) |
| [**saturn-vpn.github.io**](https://github.com/saturn-vpn/saturn-vpn.github.io) | Official English documentation website powered by VitePress & GitHub Pages | [Live Site](https://saturn-vpn.github.io/) | [Docs →](https://saturn-vpn.github.io/) |

## One-Command Server Setup

Install **saturn-panel** on a fresh Debian or Ubuntu server (x86-64 or ARM64):

```bash
curl -fsSL -o /tmp/saturn-bootstrap.sh https://github.com/saturn-vpn/saturn-panel/releases/latest/download/bootstrap.sh
sudo bash /tmp/saturn-bootstrap.sh
```

Add `--domain panel.example.com` for managed HTTPS with Caddy, then:

1. Sign in and click **Saturn → Create node**.
2. Export a **`saturn://`, `saturn://`, or `tt://`** link (or QR code) from **Clients**.
3. Paste the link into any Saturn client and tap the kinetic orb to connect.

## Engineering Pillars

- **Standard cryptography only** — QUIC v1, TLS 1.3 (`ring`), Ed25519 channel-bound transcripts, AES-256-GCM OS vaults, and SHA-256 release checksums.
- **No black boxes** — open-source across protocol, panel, shared libraries, and every OS client.
- **Cross-platform consistency** — shared `UiContract`, dual `saturn://` / `saturn://` / `tt://` compatibility, and automated CI/E2E pipelines.

## Community & Security

- 📚 **Documentation:** [saturn-vpn.github.io](https://saturn-vpn.github.io/)
- 🔒 **Security Policy:** [SECURITY.md](https://github.com/saturn-vpn/.github/blob/main/SECURITY.md)
- 🤝 **Contributing:** [CONTRIBUTING.md](https://github.com/saturn-vpn/.github/blob/main/CONTRIBUTING.md)
- 💬 **Support:** [SUPPORT.md](https://github.com/saturn-vpn/.github/blob/main/SUPPORT.md)

*Clients and `saturn-panel` integrate upstream [TrustTunnel](https://github.com/TrustTunnel/TrustTunnel) (`v1.3.1`) and [TrustTunnelClient](https://github.com/TrustTunnel/TrustTunnelClient) (`v1.3.0`) under Apache-2.0.*
