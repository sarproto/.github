# Saturn VPN

Independent, high-speed, censorship-resistant VPN protocol and cross-platform ecosystem built in Rust and .NET 10.

```mermaid
flowchart LR
  Clients["Clients (Windows · macOS · Android · iOS)"] -->|"QUIC/H3 + TCP/TLS H2 fallback"| Server["saturn-server v1.0 (Rust)"]
  Panel["saturn-panel (Python & Go)"] -->|"server.toml + devices.toml + /clients"| Server
  Server -->|"Active-probe defense"| Decoy["HTTP/1.1 · H2 · H3 Decoy"]
  Server -->|"Egress / Xray SOCKS5"| Internet["Internet"]
```

## Repositories

- **[saturn](https://github.com/saturn-vpn/saturn)** — Rust v1.0 protocol core (`saturn-core`), dual-stack QUIC/H3 & TCP/TLS H2 node (`saturn-node`), user-space TUN stack, admin API, and C-ABI/JNI crate (`saturn-ffi`).
- **[saturn-panel](https://github.com/saturn-vpn/saturn-panel)** — Python & zero-dependency Go server panels exporting canonical `saturn://v1` links.
- **[saturn-client-shared](https://github.com/saturn-vpn/saturn-client-shared)** — Portable .NET 10 core, pure-C# RFC 8032 Ed25519, `saturn://v1` codec, local HTTP/SOCKS5 rule router, and MVVM ViewModels.
- **Platform Clients**: `saturn-client-windows` (WPF), `saturn-client-macos` (Avalonia), `saturn-client-android` (Android `VpnService` + `libsaturn_android.so`), `saturn-client-ios` (`NEPacketTunnelProvider` + `SaturnCore.xcframework`).
- **[saturn-vpn.github.io](https://github.com/saturn-vpn/saturn-vpn.github.io)** — Documentation site.
