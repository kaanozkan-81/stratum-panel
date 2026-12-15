<div align="center">

# Stratum Firewall (Stratum FW)

**Free, Zero-Subscription Network Security & Routing Appliance OS on FreeBSD 15.1-RELEASE, Kernel `pf`, OpenZFS & FastAPI**

<p align="center">
  <a href="https://demo.stratumfw.com"><img src="https://img.shields.io/badge/Live_Demo-demo.stratumfw.com-38bdf8?style=for-the-badge" alt="Live Demo"></a>
  <a href="https://hotspot.stratumfw.com"><img src="https://img.shields.io/badge/Stratum_Hotspot-Cloud_RADIUS_%26_5651-0ea5e9?style=for-the-badge" alt="Stratum Hotspot"></a>
  <a href="https://stratumfw.com/product/ai-assistant/"><img src="https://img.shields.io/badge/AI_Assistant-16_Read--Only_MCP_Tools-f59e0b?style=for-the-badge" alt="AI Assistant"></a>
  <a href="https://stratumfw.com/plusclouds/"><img src="https://img.shields.io/badge/Cloud_Edition-Powered_by_PlusClouds-10b981?style=for-the-badge" alt="Cloud Edition"></a>
  <a href="./CHANGELOG.md"><img src="https://img.shields.io/badge/Release-v0.46.0-6366f1?style=for-the-badge" alt="Release v0.46.0"></a>
</p>

<br>

<a href="https://demo.stratumfw.com">
  <img src="./docs/images/hero.jpg" alt="Stratum Firewall Flagship Showcase" width="100%">
</a>

</div>

## Overview

**Stratum Firewall** is a self-contained `amd64` firewall, multi-vendor VPN hub, cloud-ready appliance, and layered threat-defense gateway built on **FreeBSD 15.1-RELEASE**, stateful `pf`, and **OpenZFS**, managed through an asynchronous **Python 3.12 / FastAPI** control plane with zero PHP and **`$0/year`** recurring licensing.

* **Current Release:** `v0.46.0` (December 12, 2026 — Standard & Cloud Edition Channels) — [Full Release History (`CHANGELOG.md`)](./CHANGELOG.md)
* **Interactive Live Demo (FreeBSD 15.1 VM, Light & Dark UI, no signup):** [https://demo.stratumfw.com](https://demo.stratumfw.com)
* **Offline VGA `.iso` & Headless `115200 8N1` Serial `.img` Installers:** [https://stratumfw.com/download/](https://stratumfw.com/download/)
* **48-Chapter Bilingual User Manual (EN & TR):** [English Manual](https://stratumfw.com/manual/) · [Türkçe Kullanım Kılavuzu](https://stratumfw.com/tr/manual/)
* **Stratum Hotspot Cloud RADIUS & Guest Wi-Fi Portal:** [https://hotspot.stratumfw.com](https://hotspot.stratumfw.com) ([Documentation](https://stratumfw.com/hotspot/))
* **Open by Design:** Every generated daemon configuration (`config.json`, `pf.conf`, `swanctl.conf`, `wg*.conf`, `unbound.conf`, `squid.conf`) lives in plain, auditable text on disk. Core FastAPI panel sources are maintained in a private build tree during active development, while documentation, release notes, and issue tracking are open here on GitHub.

## New in `v0.41.1 – v0.43.1`: Stratum Hotspot Captive Portal, WAN IPv6 (PPPoE) & Cloud Edition

<p align="center">
  <img src="./docs/images/cloud_ipv6_hotspot_architecture.svg" alt="Stratum Firewall v0.41.1 - v0.43.1 Architecture: Stratum Hotspot, WAN IPv6 over PPPoE, and Cloud Edition" width="100%">
</p>

* **Native Stratum Hotspot & MikroTik RADIUS Captive Portal (`v0.43.0`):** `Services > Captive Portal` can stand directly in place of a MikroTik router in front of [**Stratum Hotspot**](https://hotspot.stratumfw.com) (or any RADIUS hotspot built for MikroTik) with **zero server changes** — adding **MAC-address sign-in** (`AA:BB:CC:DD:EE:FF` for allowed-MAC lists, printers, smart TVs, and headless devices; 5m refused / 1m unanswered retry), **5651 connection syslog** streaming over UDP `5514` in MikroTik firewall-log format (deduplicated first packets, up to **3,000 records/s**), per-zone **`Called-Station-Id`**, dual `WISPr-Bandwidth-Max-Up/Down` + `Mikrotik-Rate-Limit` enforcement, and a proactive warning if a zone interface lacks a pass rule.
* **Closed-by-Default WAN IPv6 & IPv6 over PPPoE (`v0.42.0 – v0.42.1`):** `Interfaces > WAN > IPv6 configuration` supports **`DHCPv6`** (`/48` to `/64` delegated prefix), **`SLAAC`**, **`Static`** (global or `fe80::` gateway), and **`None`** (default), plus **IPv6 over PPPoE** (`DHCPv6` or `SLAAC` negotiated via **`IPv6CP`** with stable **`RFC 7217`** private addresses on bridge-mode fibre lines). IPv6 stays strictly closed by default (web panel, SSH, and internal services unreachable over IPv6; forwarding off), `dhcpcd` operates on the WAN for IPv6 only without touching IPv4/`resolv.conf`/NTP, Ethernet WAN IPv6 changes apply live without dropping IPv4 sessions, and virtual-NIC DHCP WANs automatically restart their DHCP client when moved across ports.
* **Stratum FW Cloud Edition & PlusClouds Agent (`v0.41.1` & `v0.43.1`):** Dedicated cloud installer (`stratum-fw-cloud-<version>-amd64.iso`) and signed update channel (carrying the same version as the standard channel from `0.43.0` on). Features a **10-second zero-touch disk install** (never overwrites an existing Stratum FW disk; skips the setup wizard), boot-time **`cidata` / `pc-meta-data.json`** auto-configuration by MAC address (preserving customer rules, NAT, VPNs, and DHCP, with instant first-boot completion in `v0.43.1` that keeps DHCP/DNS running uninterrupted), **22 `stratum.*` JSON operations** without panel login, the self-healing **`plusclouds-agent`** daemon ([`kaanozkan-81/stratum.agent`](https://github.com/kaanozkan-81/stratum.agent)), and **`stratum-cloud seal --yes --poweroff`** golden-template sealing.

## Layer-7 Download Control, Application Control & Zero-Trust VLANs (`v0.38.0 – v0.40.1`)

<p align="center">
  <img src="./docs/images/download_control_architecture.svg" alt="Stratum Firewall HTTP/HTTPS Download Control & Zero-Trust VLAN Architecture" width="100%">
</p>

* **HTTP/HTTPS Download Control & Disguised Executable Detection (`v0.40.0 – v0.40.1`):** Explicit Squid proxy (`:3128`) on selected internal VLANs with a dedicated **Inspection CA** (`.cer` GPO / `.crt` PEM), first-byte magic-signature inspection (including `gzip`/`deflate`-compressed streams) that blocks `.exe` programs disguised as `.pdf`/`.jpg` while letting plain-text payloads (such as Google `response.bin` JSON) pass cleanly, **Monitor** and **Block** modes, 1-click default **Bypass list** (`gov.tr`, banks, OS updates), 1–365 day admin-audited **Downloads** tab, fail-open safety, and immediate mid-Apply error rollback.
* **Every Interface Starts Closed (`v0.39.6`):** Fresh installations and factory resets keep LAN and VLANs isolated like a zone-based firewall (preserving LAN web-panel anti-lockout and DHCP), paired with the **`Internet (not private networks)`** destination and 1-click **`Allow internet access`**.
* **Capsicum Application Control, HTTPS Block Page & Web Filter Keywords (`v0.38.0 – v0.39.5`):** Out-of-path `stratum-dpi 1.2` (`nDPI` + TLS `ClientHello` / QUIC `Initial`) inside a FreeBSD **Capsicum** sandbox across 430+ applications, branded HTTPS block pages via an isolated `_stratumbp` daemon (`Block Page CA`), and real-time **Web Filter > Keywords** catching domain-hopping sites on the first Unbound DNS query.

## Built-In Read-Only AI Assistant & Reachability-Aware IDS (`16 MCP Tools`)

Ask about your firewall in plain natural language under **Diagnostics -> AI Assistant** (*"what was blocked in the last hour and from where?"*, *"is WAN2 healthy?"*, *"which applications used the most bandwidth today?"*):

<p align="center">
  <img src="./docs/images/ai_ui.jpg" alt="Stratum Firewall Built-in Read-Only AI Assistant" width="100%">
</p>

| Privacy-by-Design IP Masking & Local Ollama | 5-Layer Security Guard (`$0/Year` Threat Defense) |
| :---: | :---: |
| <img src="./docs/images/ai_privacy.jpg" alt="Stratum AI Assistant Privacy Filter and Local Ollama" width="100%"> | <img src="./docs/images/security_guard.jpg" alt="Stratum Security Guard 5-Layer Defense in Depth" width="100%"> |

* **Strictly Read-Only (`16 MCP Tools`):** Queries live firewall state — including deterministic rule/NAT counts and **Application Control usage** — citing every tool executed; **cannot modify any configuration** and links directly to the relevant panel page when changes are needed.
* **5 AI Providers Incl. Air-Gapped Local `Ollama`:** Supports **Anthropic Claude**, **OpenAI**, **DeepSeek**, **Google Gemini**, and an on-premise **Ollama** server on your LAN where **zero prompts or telemetry leave your network**.
* **Automatic Public IP Aliasing (`PUB-1`) & Reachability-Aware IDS:** Masks public IPv4 addresses before cloud requests and restores them locally; holds chats in RAM for 1 hour without writing to disk; and suppresses Suricata notification noise on closed WAN ports while keeping events visible as **`Port closed`**.

## Multi-Vendor Site-to-Site VPN & Kernel Telemetry

| Multi-Vendor IPsec (`enc0`) & WireGuard S2S (`wg1+`) | Unified S2S Tunnel & Kernel Crypto Telemetry |
| :---: | :---: |
| <img src="./docs/images/s2s_topo.jpg" alt="Multi-Vendor Site-to-Site IPsec and WireGuard Topology" width="100%"> | <img src="./docs/images/s2s_panel.jpg" alt="Live IPsec and WireGuard S2S Status Panel" width="100%"> |

## Core Capabilities

* **5-Layer Security Guard (`$0/Year`):** **63** bidirectional `pf` IP reputation feeds (`Spamhaus DROP`, `abuse.ch Feodo`, `Emerging Threats`), **5-RIR** weekly GeoIP country rules, **93** Unbound RPZ DNSBL feeds, **56** daily UT1 Web Filter categories + Keywords + Force DNS/Safe Search, and **52** Suricata `Emerging Threats Open` IPS/IDS rule categories (`netmap` inline / `pcap` watch).
* **Multi-Vendor VPN & Zero Custom Cryptography:** Kernel WireGuard (`if_wg` remote access `wg0` + dedicated site-to-site `wg1+`), `strongSwan` + FreeBSD kernel ESP (`enc0`) `IKEv2`/`IKEv1` IPsec interoperable with FortiGate/Cisco/MikroTik, and OpenVPN remote access with full OPNsense PKI takeover — all keys generated strictly via **OpenSSL** (`openssl` & Python `cryptography`).
* **120s Safe-Apply & Atomic OpenZFS Boot Environments:** Pre-flight validation (`pfctl -n`, `nginx -t`, `unbound-checkconf`, `dnsmasq --test`, `sshd -t`), automatic 120-second rollback (180s on CLI) plus instant rollback on mid-Apply errors, and bootable OpenZFS snapshots (`bectl`) before every signed online or offline (`.sfu`) update.
* **Enterprise Operations Ready:** 30-day `Between networks` inter-VLAN traffic matrix, privilege-separated RADIUS/Hotspot Captive Portal, 1-click OPNsense `config.xml` migration, scheduled `AES-256-GCM` encrypted SFTP/SMB backups (`.stbk`), local-QR TOTP 2FA, and 4-role RBAC (`Administrator`, `Operator`, `Read-Only`, `VPN-only`).

## Architecture Overview

| Layer | Component |
| :--- | :--- |
| **Operating System** | FreeBSD 15.1-RELEASE (`amd64`), OpenZFS root, atomic Boot Environments (`bectl`), Capsicum sandboxing |
| **Packet Filter, DPI & Proxy** | `pf` + `dummynet`, Suricata (`netmap` / `pcap`), `stratum-dpi 1.2` (`nDPI`), Squid (`:3128` Download Control + `Inspection CA`) |
| **Control Plane & Web UI** | Python 3.12, FastAPI, Jinja2, Uvicorn behind Nginx; modular vanilla JS (`gridstack`), dark/light themes, EN & TR |
| **Networking, IPv6 & VPN** | `dnsmasq`, `Unbound` (DNSSEC, RPZ, Keywords), `mpd5` (PPPoE + `IPv6CP`), WAN-only `dhcpcd` (`DHCPv6`/`SLAAC`), `strongSwan` (`enc0`), `if_wg`, OpenVPN |
| **Editions & Cloud Agent** | Standard Edition (`.iso` VGA / `.img` Serial) & **Cloud Edition** (`cidata` auto-config, 22 `stratum.*` JSON ops, `plusclouds-agent`, `stratum-cloud seal`) |

## Latest Articles & Documentation

* **EN Blog:** [Stratum Firewall: Native Stratum Hotspot Captive Portal, WAN IPv6 over PPPoE & Cloud Edition](https://stratumfw.com/blog/stratum-firewall-hotspot-captive-portal-wan-ipv6-pppoe-cloud-edition/)
* **TR Blog:** [Stratum Firewall: Stratum Hotspot Uyumlu Captive Portal, PPPoE Üzerinde WAN IPv6 ve Cloud Edition](https://stratumfw.com/tr/blog/stratum-firewall-hotspot-captive-portal-wan-ipv6-pppoe-cloud-edition/)
* **Release Archive:** [CHANGELOG.md](./CHANGELOG.md) · [stratumfw.com Download & Release Notes](https://stratumfw.com/download/#changelog)
* **Cloud Backbone:** [Powered by PlusClouds](https://stratumfw.com/plusclouds/)

## Security & Vulnerability Disclosure

See [Security & Verification](https://stratumfw.com/product/security/) and [`/.well-known/security.txt`](https://stratumfw.com/.well-known/security.txt), or report vulnerabilities privately to **security@stratumfw.com**.

© 2026 Kaan Özkan. All rights reserved.
