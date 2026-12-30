# Stratum FW

**A free firewall for your own hardware or virtual machine.** It runs on FreeBSD 15.1 and pf and is managed from a web panel. No licence key, no subscription, no charge per user.

[Website](https://stratumfw.com/) · [Download](https://stratumfw.com/download/) · [Live demo](https://demo.stratumfw.com/) · [User manual](https://stratumfw.com/manual/) · [Türkçe](#türkçe)

[![Stratum FW Control center: the state of the firewall on one page](https://stratumfw.com/images/home/dashboard.webp)](https://demo.stratumfw.com/)

**Current version:** 0.55.34 (29 December 2026). The installer is the same version; install later versions from **System > Update** in the panel. See the [changelog](CHANGELOG.md).

## Try it

- **Without installing:** open the [live demo](https://demo.stratumfw.com/).
- **On a virtual machine or a spare PC:** download the ISO or the USB image from the [download page](https://stratumfw.com/download/) and follow the [installation guide](https://stratumfw.com/blog/free-firewall-iso-installation/).

You need a 64-bit x86 processor, 2 GB of memory (4 GB for the DNS lists and Web Filter, 8 GB for intrusion detection), an 8 GB disk and preferably two network ports. Proxmox, KVM, VMware ESXi, Hyper-V and VirtualBox work too.

## What it does

| Area | Included |
| :--- | :--- |
| Networks | VLANs, interface groups, PPPoE, virtual IPs, static routes, DHCP and DNS for every network |
| Internet lines | Lines probed every second, automatic failover, a chosen line for chosen traffic |
| Rules | Rules by network, country, service and time of day, port forwards, NAT |
| VPN | OpenVPN and WireGuard for remote users, WireGuard and IPsec between sites |
| Protection | DNS Security, Web Filter with a [daily site list for Türkiye](https://stratumfw.com/stratum-intel/), Application Control, Intrusion Detection (Suricata), Download Control, Anti Virus (ClamAV), Zero-Day Protection |
| High Availability | Two devices work as one firewall, with settings and open connections kept in sync. Remote access VPN comes back by itself after a takeover |
| Guest network | Captive portal in Turkish, English, Russian and German |
| Traffic records | Traffic Log: who connected where, when and how much |
| AI Assistant | Answers from the live state of the firewall and prepares rules. You save and apply them. Works with Ollama on your own network too |
| Backup and updates | Encrypted backups to your NAS, signed updates, return to the previous system if an update goes wrong |

## Moving from OPNsense

Import your `config.xml`: interfaces, rules, NAT, aliases, DHCP and DNS come with it. OpenVPN users keep their profiles. The [migration page](https://stratumfw.com/opnsense-migration/) lists what is carried over and what is not.

## What it does not do today

IPv6 on internal networks, IPsec and site-to-site VPN in a High Availability takeover, Web Filter policies by Active Directory group, and a cloud sandbox. The [comparison page](https://stratumfw.com/compare/) says when OPNsense, pfSense, FortiGate or Sophos is the better choice.

## About this repository

It holds the release history, documentation images and the issue tracker. The source code of the panel has not been published.

- **A bug or a request:** open an [issue](https://github.com/kaanozkan-81/stratum-panel/issues).
- **A security problem:** write to [security@stratumfw.com](mailto:security@stratumfw.com), please do not open an issue.
- **Installation, migration or maintenance for your company:** [info@stratumfw.com](mailto:info@stratumfw.com)

© 2026 Kaan Özkan. All rights reserved. [Terms of use](https://stratumfw.com/legal/terms/)

---

## Türkçe

**Kendi donanımınıza veya sanal makinenize kurduğunuz ücretsiz güvenlik duvarı.** FreeBSD 15.1 ve pf üzerinde çalışır, web panelinden yönetilir. Lisans anahtarı, abonelik ve kullanıcı başına ücret yoktur.

- [Web sitesi](https://stratumfw.com/tr/)
- [İndir](https://stratumfw.com/tr/download/) ve [adım adım kurulum](https://stratumfw.com/tr/blog/ucretsiz-guvenlik-duvari-kurulumu/)
- [Canlı demo](https://demo.stratumfw.com/)
- [Türkçe kullanım kılavuzu](https://stratumfw.com/tr/manual/)
- [Stratum Intel: Türkiye için günlük site listesi](https://stratumfw.com/tr/stratum-intel/)
- [OPNsense'ten geçiş](https://stratumfw.com/tr/opnsense-gecisi/)

© 2026 Kaan Özkan. Tüm hakları saklıdır. [Kullanım koşulları](https://stratumfw.com/tr/legal/terms/)
