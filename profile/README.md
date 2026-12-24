<p align="center">
  <img src="https://raw.githubusercontent.com/sarproto/.github/main/assets/banner-org.svg" alt="SarProto — Open-Source VPN Ecosystem" width="100%" />
</p>

<p align="center">
  <a href="https://sarproto.github.io/"><img src="https://img.shields.io/badge/docs-sarproto.github.io-6C9CFF?style=for-the-badge" alt="Documentation" /></a>
  <a href="https://github.com/sarproto/sp-panel/releases/latest"><img src="https://img.shields.io/github/v/release/sarproto/sp-panel?color=8B5CF6&label=sp-panel&style=for-the-badge" alt="sp-panel Release" /></a>
  <a href="https://github.com/sarproto/sarproto/releases/latest"><img src="https://img.shields.io/github/v/release/sarproto/sarproto?color=10D99B&label=sarproto&style=for-the-badge" alt="sarproto Release" /></a>
  <a href="https://github.com/sarproto/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-0B0F1A?style=for-the-badge" alt="Licenses" /></a>
</p>

**SarProto** is an open-source, self-hosted VPN ecosystem uniting a **next-generation QUIC/TLS 1.3 protocol** written in Rust, a **one-command web control panel** (Python + zero-dependency Go), and **native desktop & mobile clients** for Windows, macOS, Android, and iOS.

## Architecture

```mermaid
flowchart LR
    Admin["Self-Hosted Admin<br/>sp-panel (Python + Go)"] -->|exports sar:// & tt://| Clients
    subgraph Transport ["Transport Engines"]
        TT["TrustTunnel v1.3.x<br/>(Apache-2.0, H2/H3)"]
        SP["SARPROTO v0.2.0<br/>(Rust QUIC + TLS 1.3)"]
    end
    Admin --> TT
    subgraph Clients ["Native Clients (.NET 10 + sp-client-shared)"]
        WIN["Windows WPF<br/>(Wintun / DPAPI)"]
        MAC["macOS Avalonia<br/>(Keychain / TUN)"]
        AND["Android<br/>(VpnService / Keystore)"]
        IOS["iOS<br/>(NEPacketTunnelProvider)"]
    end
    Clients --> TT
    Clients -. roadmap .-> SP
```

## Repositories & Downloads

| Project | Description | Latest | Docs |
| --- | --- | --- | --- |
| [**sarproto**](https://github.com/sarproto/sarproto) | QUIC/TLS 1.3 stealth tunnel protocol & Rust server/client CLIs (Ed25519 channel-bound auth, SOCKS5/IPv6, SSRF ACL) | [Release](https://github.com/sarproto/sarproto/releases/latest) | [Protocol →](https://sarproto.github.io/protocol/) |
| [**sp-panel**](https://github.com/sarproto/sp-panel) | Self-hosted web control panel (Python/Flask + Caddy/ACME + Xray) & standalone Go `sp-server-panel` | [Release](https://github.com/sarproto/sp-panel/releases/latest) | [Panel →](https://sarproto.github.io/panel/) |
| [**sp-client-windows**](https://github.com/sarproto/sp-client-windows) | Windows VPN client (WPF / .NET 10) with Wintun TUN, smart routing, system proxy & DPAPI | [Download](https://github.com/sarproto/sp-client-windows/releases/latest) | [Windows →](https://sarproto.github.io/clients/windows) |
| [**sp-client-macos**](https://github.com/sarproto/sp-client-macos) | macOS VPN client (Avalonia / .NET 10) for Apple Silicon & Intel with Keychain & TUN | [Download](https://github.com/sarproto/sp-client-macos/releases/latest) | [macOS →](https://sarproto.github.io/clients/macos) |
| [**sp-client-android**](https://github.com/sarproto/sp-client-android) | Native Android VPN client (`VpnService`, Android Keystore, adaptive icons, signed APK/AAB) | [Download](https://github.com/sarproto/sp-client-android/releases/latest) | [Android →](https://sarproto.github.io/clients/android) |
| [**sp-client-ios**](https://github.com/sarproto/sp-client-ios) | Native iOS VPN client (`NEPacketTunnelProvider`, Keychain Sharing, on-demand kill switch) | [Download](https://github.com/sarproto/sp-client-ios/releases/latest) | [iOS →](https://sarproto.github.io/clients/ios) |
| [**sp-client-shared**](https://github.com/sarproto/sp-client-shared) | Portable `.NET 10` core libraries: deep links, routing engine, HTTP/SOCKS5 router & ViewModels | [Packages](https://github.com/sarproto/sp-client-shared/releases/latest) | [Shared Core →](https://sarproto.github.io/clients/shared-core) |
| [**sarproto.github.io**](https://github.com/sarproto/sarproto.github.io) | Official English documentation website powered by VitePress & GitHub Pages | [Live Site](https://sarproto.github.io/) | [Docs →](https://sarproto.github.io/) |

## One-Command Server Setup

Install **sp-panel** on a fresh Debian or Ubuntu server (x86-64 or ARM64):

```bash
curl -fsSL -o /tmp/sp-bootstrap.sh https://github.com/sarproto/sp-panel/releases/latest/download/bootstrap.sh
sudo bash /tmp/sp-bootstrap.sh
```

Add `--domain panel.example.com` for managed HTTPS with Caddy, then:

1. Sign in and click **Sp → Create node**.
2. Export a **`sar://` or `tt://`** link (or QR code) from **Clients**.
3. Paste the link into any SarProto client and tap the shield orb to connect.

## Engineering Pillars

- **Standard cryptography only** — QUIC v1, TLS 1.3 (`ring`), Ed25519 channel-bound transcripts, AES-256-GCM OS vaults, and SHA-256 release checksums.
- **No black boxes** — open-source across protocol, panel, shared libraries, and every OS client.
- **Cross-platform consistency** — shared `UiContract`, dual `sar://` / `tt://` compatibility, and automated CI/E2E pipelines.

## Community & Security

- 📚 **Documentation:** [sarproto.github.io](https://sarproto.github.io/)
- 🔒 **Security Policy:** [SECURITY.md](https://github.com/sarproto/.github/blob/main/SECURITY.md)
- 🤝 **Contributing:** [CONTRIBUTING.md](https://github.com/sarproto/.github/blob/main/CONTRIBUTING.md)
- 💬 **Support:** [SUPPORT.md](https://github.com/sarproto/.github/blob/main/SUPPORT.md)

*Clients and `sp-panel` integrate upstream [TrustTunnel](https://github.com/TrustTunnel/TrustTunnel) (`v1.3.1`) and [TrustTunnelClient](https://github.com/TrustTunnel/TrustTunnelClient) (`v1.3.0`) under Apache-2.0.*
