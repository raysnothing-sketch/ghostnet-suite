# GhostNet Suite

Integrated desktop platform for privacy protection and digital fingerprint exposure reduction.

## For recruiters (DE/EN)

- **Role/Focus**: Security/privacy engineering, desktop systems, Rust + TypeScript/Tauri architecture.
- **What I built/contribute to**: a local-first privacy suite combining a Tauri desktop UI, Rust agent, patched Chromium components, and exposure auditing.
- **Engineering highlights**: fail-closed proxy design, Tor routing, DNS/QUIC leak protections, fingerprint standardization, encrypted local storage via OS keyring, no remote telemetry.

## Core features (from repository documentation)

1. **GhostNet Desktop**: centralized dashboard, dynamic privacy score, adaptive modes (Standard/Advanced/Maximum), Tauri 2 + React 19 + TypeScript UI.
2. **GhostNet Network**: Tor routing (Arti Rust / system Tor daemon), local fail-closed proxy (SOCKS5/SOCKS5h/HTTP/WireGuard), Level 1 browser kill switch, DNS leak protection, QUIC/UDP neutralization.
3. **GhostNet Browser**: custom Chromium C++ patches, fingerprint standardization (not spoofing), WebRTC/Canvas/WebGL/Audio/Client Hints restrictions, encrypted cookie/profile containers (`os_crypt_key`).
4. **GhostNet Identity**: isolated profiles (Personal/Professional/Research), disposable ephemeral sessions, 100% local-first, no remote account, no telemetry.
5. **GhostNet Scanner**: real-time exposure diagnostics (IPv4/IPv6, DNS leaks, WebRTC ICE candidates), fingerprint consistency checks, tracker neutralization report, JSON audit export.

## Architecture & technologies

| Component | Technology |
|---|---|
| Desktop shell | Tauri 2 (Rust) |
| UI | React 19, TypeScript, Vite |
| System agent | Rust, Tokio, Serde |
| Local DB | SQLite (`sqlx`) encrypted at rest via OS keyring |
| Browser | Custom Chromium C++ patches |
| Target OS | Windows 11 (64-bit), Ubuntu Linux 24.04+ LTS |

## Quick start

### Prerequisites
- Node.js v20+
- Rust v1.80+ (`x86_64-pc-windows-msvc` on Windows, gcc on Linux)

```bash
cd desktop
npm install
npm run dev
npm run build
```

## License & attribution

- Distributed under **AGPL-3.0-or-later**.
- Includes/evolves technical components from Fury Anti-Detect Browser (Copyright 2026 Bogdan Shapovalov and Fury contributors), reoriented toward privacy engineering and confidentiality standardization.
- See `THIRD-PARTY-NOTICES.md` for third-party attributions.

## Notes for German recruiters

Dieses Projekt demonstriert Security-by-Design und Privacy Engineering in einer Desktop-Architektur: Rust/Tauri, lokale Datenhaltung, fail-closed Netzwerkkontrollen und auditierbare Sicherheitsprüfungen. Die Angaben sind auf die im Repository dokumentierte Architektur und Funktionen beschränkt.
