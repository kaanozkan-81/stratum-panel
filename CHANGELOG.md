# Changelog

All notable changes to Stratum FW are listed here, newest first. Stratum FW updates itself from the signed
update server (System > Update) or from an offline update file (`.sfu`); every update creates a ZFS boot
environment, so the previous version can be booted again at any time.

The standard edition updates from the standard channel; the Cloud Edition from its own channel.

## 0.55.32 – 0.55.34 — 29 December 2026

- **New installation files:** the ISO and IMG are now version 0.55.34.
- **The filters apply to devices that use Download Control as well.** A browser that used the firewall as its proxy got around the Web Filter, DNS Security and Safe Search. This is fixed: the policy of the device’s network, user or group applies.
- A blocked site shows the warning page through the proxy too, over HTTPS as well. These visits are recorded under the device’s own address.
- **DNS answers within seconds when it has to start again.** With large lists, this could take up to 2.5 minutes on a small processor. The large lists are now loaded while DNS answers. Until they are loaded, a few minutes at most, they do not block yet. Your own lists and small lists work from the first second.
- On firewalls without enough free memory, DNS starts as before.
- Web Filter > Lists and settings fits the screen, and sites found by keywords have a table of their own.
- If you come from 0.55.31 or earlier, press **Apply changes** after the update. DNS and the proxy start again once.

## 0.55.28 – 0.55.31 — 28 December 2026

- **High Availability: the VPN comes back by itself after a takeover.** In our test, the VPN was running on the secondary 25 seconds after the primary lost its power. Handing back took 5 seconds. The password was not asked again.
- Panel and VPN users, OpenVPN certificates, WireGuard keys and the certificates of the Block Page and Download Control are sent to the secondary, encrypted, within a minute after a change.
- OpenVPN answers from the shared WAN address. VPN users get the shared address as DNS server too, so names keep working after a takeover.
- Every start of the VPN server is checked. If it does not run, Apply says FAILED.
- **You can leave the page while an Apply is running.** “Keep changes” no longer appears by mistake. The progress and the result are shown on whichever page you are on.
- Not sent to the secondary yet: IPsec and site-to-site keys, the panel’s own web certificate and captive portal users.

## 0.55.26 – 0.55.27 — 27 December 2026

- **A new category in DNS Security: Stratum Threat Hunter (on trial).** It blocks new phishing and scam sites found by our own hunter. It is off after the update, and nothing changes until you switch it on.
- The firewall takes new finds once an hour. The list is signed. Public bodies and well-known sites cannot be in it.
- The Threat log shows under this name only the sites that no other list knew.
- Block Page has a page of its own under Security. Web Filter, Application Control and DNS Security use it.
- Country lists moved to the **Country groups** tab of Firewall > Aliases. The groups you made stay as they are, and old links still work.

## 0.55.24 – 0.55.25 — 26 December 2026

- **Our own site list for Türkiye:** betting, adult, piracy, games, dating, shopping and more. It completes the ready-made lists.
- The list is renewed every day and the firewall takes it by itself. A list with a wrong signature or checksum is not used, and the last good one stays when there is no connection.
- Betting and adult sites that change their number (name1234.com) are blocked together with their next numbers.
- With **Catch new betting addresses by their name**, new addresses of known betting families are recognised by name. The first visit may open, the site is blocked a few seconds later.
- Sites that the ready-made lists put in the wrong category were corrected: Donanım Arşivi, Google Play, Downdetector, MEGA, Meetup and others.
- On a device with little memory, a category that does not fit is loaded without our additions instead of being left out.

## 0.55.21 – 0.55.23 — 25 December 2026

- **DNS Security and Blocklists on one page:** one switch each for dangerous sites, attacker addresses and ads. The firewall chooses the lists.
- A memory limit for lists: 40% of the device’s memory. A list that does not fit is not loaded, and the page says which one.
- One list of exceptions for DNS Security and attacker addresses. Entries of the former Blocklists page are taken over.
- Large lists are loaded in the background. DNS no longer stops during Apply and list updates.
- List downloads wait for the DNS resolver and try again after a failure. Web Filter shows which categories are not blocked yet, and why.
- A browser with encrypted DNS can no longer go around the Web Filter (with **Devices cannot go around the filter** on).
- Older policies use the new list with Turkish betting sites too. Horse racing and betting tip sites were added.
- Saving a policy starts the download of its lists at once, with the progress at the top of the page.

## 0.55.19 – 0.55.20 — 25 December 2026

- **Web Filter comes with ready-made policies:** Office, Office strict, Basic and Guest Wi-Fi. Nothing is blocked until you switch it on.
- One page chooses the policy of every network, user and group. A policy is a short list of site types with Allow or Block.
- Better lists for adult, betting, piracy and VPN sites.
- Games no longer blocks Google Play, Social networks no longer WhatsApp, Chat no longer Microsoft Teams, Webmail no longer company mail.

## 0.55.15 – 0.55.18 — 25 December 2026

- **Firewall > Countries:** country lists have a page of their own. A country can be chosen directly in rules, port forwards and outbound NAT.
- Default rules can be changed on Firewall > Rules. A change that would lock you out of the panel is refused, with the reason.
- The interface is chosen in the rule form. Rules created by a port forward carry a NAT label.
- **Logs name the rule in words.** Click a line of the Firewall Log to see why a packet was blocked or allowed.
- The Traffic Log shows which rule allowed an open connection.

## 0.55.14 — 24 December 2026

- The High Availability card on the dashboard names the interface whose cable was pulled.

## 0.55.11 – 0.55.13 — 24 December 2026

- PlusClouds AI added as a provider for AI Assistant.
- AI Assistant prepares firewall rules, port forwards and aliases. Saving and applying stay with the administrator.
- A High Availability card on the dashboard shows the state of both devices.

## 0.55.0 – 0.55.9 — 24 December 2026

- When the port of an interface changes, its VLANs move with it.
- Block and Reject rules on the WAN are checked before port forwards, panel and SSH access, and ping.
- **Only** / **Everything except** for source and destination in the rule form.
- A memory warning against switching on every list and category at once.
- Fixes for High Availability and requests from the field.

## 0.53.2 — 24 December 2026

- High Availability: settings are sent from the first device to the second automatically.
- High Availability: the active device hands out DHCP addresses.

## 0.50.0 – 0.51.2 — 18 December 2026

- High Availability: shared CARP addresses and synchronised connection states.
- The **Keep changes** confirmation is gone. **Apply changes** takes effect at once.

## 0.49.0 — 17 December 2026

- Trusted Devices: chosen devices reach the internet without passing through the security filters.

## 0.48 — 17 December 2026

- New dashboard: Control center.
- A DNS resolver that stops answering is restarted automatically.
- Faster Apply.

## 0.47.0 — 15 December 2026

- Zero-Day Protection: recognises harmful files without a signature by their structure.

## 0.46.0 — 15 December 2026

Security in one place: a new Security menu with DNS Security and Anti Virus, the Keep step only where a change can cut access, and fixes found along the way.

### New: Security menu
- DNS Security, Web Filter, Application Control, Anti Virus, Download Control, Intrusion Detection and Blocklists are together under Security. Their pages and addresses are unchanged.

### New: DNS Security (Security > DNS Security)
Every name the devices of the protected networks look up is checked against threat intelligence before they connect. Works in the background; nothing to install on the devices.

- **Threat categories**, each switched on or off: Malware, phishing & botnets · Scams & fake shops · Cryptomining · Abused hosting & dynamic DNS · Ads & trackers (optional).
- **Sources** chosen for licences that allow use in a commercial product (HaGeZi, GPL-3.0; NoCoin, MIT), downloaded by the firewall itself every 6 hours. The threat list size follows the firewall's memory: the full list (about 850,000 names) from 6 GB, the standard list (about 290,000) below.
- **Online check** (off by default): names in none of the lists are checked by Quad9, a non-profit DNS service with threat intelligence from more than 20 partners. Only the name is sent, never which device asked.
- **Stop filter bypass**: DNS of the protected networks is answered by the firewall whatever server a device asks; DNS over HTTPS servers and DNS over TLS (port 853) are blocked.
- **Infected devices**: a device that looks up made-up names (DGA) or tunnels data through DNS is flagged on the Overview and reported through the notifications. Antivirus and reputation lookups are left out. Nothing is cut off.
- **Warning page**: with the Block Page CA, a blocked site shows why it was blocked and the kind of threat; otherwise it simply does not resolve.
- **Overview**: queries answered, threats blocked, devices that asked for threats, bypass attempts stopped, threats over time and by type, the most blocked threats, the devices that need attention. **Threat log**, **Threat sources** (with Update now) and **Exceptions** (never / always block, and a check for any domain).
- The Overview and the Threat log show which device asked for which name: only administrators can open them, and every look is logged.

### New: Anti Virus (Security > Anti Virus)
Files downloaded through the web proxy (Download Control) are scanned by ClamAV before the devices get them.

- A virus found: the device gets a page naming the virus in place of the file (Block), or the file goes through and the virus is recorded (Only record it).
- Programs, scripts, archives and documents are scanned by default (choice of kinds), up to 25 MB (adjustable to 100 MB); larger files pass unscanned so big downloads are not held up. When the scanner cannot answer, the file is handed on: the proxy never breaks downloads.
- Signatures: ClamAV's own (Cisco Talos), updated 12 times a day. The scanner keeps them in memory (about 1.3 GB).
- The page shows the scanner and its signatures, viruses blocked, the most found virus and every detection (device, site, file, virus).
- A second layer next to the antivirus on the devices, not a replacement for it.

### Apply
- The Keep step (automatic revert unless kept within 120 s) is asked only for changes that can cut the way to the firewall or change the system: interfaces, VLANs, virtual IPs, gateways, routes, admin access, system settings, tuning, the anti-lockout rule, updates. The apply bar says which. Everything else is applied at once; if a step fails, the change is reverted automatically.

### Interfaces
- A port or VLAN used by one interface is no longer offered to another in the port lists.

### SSH
- When SSH is open on WAN, an address that opens more than 10 SSH connections at once, or more than 8 a minute, is blocked on WAN for an hour (all ports). Other addresses are not affected.
- Cloud Edition (already in 0.45.1): at the first start SSH is open on WAN on port 22 for root with the platform's password; the platform's SSH keys are added.

### Fixes
- Download Control: Squid could stop at once when its log or pid directory was not its own, while Apply reported success. Both are put right before every start, and Apply now reports a Squid that does not start.
- After an update the Traffic Log collector, the block page server and the download checker are restarted with the new code too.

### Notes
- DNS Security and Anti Virus are off until switched on; nothing changes on existing firewalls.
- Anti Virus needs Download Control's proxy. With DNS Security's full list and Anti Virus on, plan for 8 GB of memory.
- ClamAV is installed with the update (about 100 MB, plus about 300 MB of signatures when Anti Virus is switched on).

## 0.45.0 — 15 December 2026

Field requests from customers and dealers: a cleaner menu and interface screen, FortiGate-style firewall objects, per-user web filtering, a DNS health check and a brand-new Traffic Log.

### New: Traffic Log (Log & Monitor > Traffic Log)
Every connection through the firewall, allowed and blocked, recorded from the day it is switched on.

- **Overview** — connections, data, blocked attempts, attackers and active devices with trends; connections over time; top devices (shown by Network User, Active Directory or DHCP name), top applications, top sites, countries (traffic and attacks), what was blocked and by which rule, and the interfaces. Ranges from 1 hour to "since start".
- **Live sessions** — connections stream in as they end; "Open now" shows the firewall's live connections (long downloads included). Filter by action or by text; a detail panel shows who, where, the application, duration, data, country and the rule that blocked it.
- **World map** — real country outlines; glowing arcs to the countries your traffic goes to and from the countries attacks come from.
- **Interface flows** — a Sankey diagram of what each network's traffic goes to: application groups, internal networks, servers behind the firewall, blocked.
- Sites and applications come from the DNS answers the firewall gives the devices; countries from the regional internet registries' lists.
- pf reports each connection when it ends (pflow); nothing is copied from the traffic itself.
- Switch it on under System > Settings > Logging. Connections are kept 30 days in detail (adjustable) within a disk limit; hourly and daily totals are kept for good.
- The data shows who connected where: only administrators can open it, and every look is logged.

### Interfaces
- Interfaces and VLANs on one screen, Sophos style.
- Physical ports are named Port0, Port1, …; a VLAN shows as "Port1 VLAN 10". No more igb0 or OPT1 in the panel.
- Real link state: a port without a cable shows Down; a VLAN that carried no traffic for 2 minutes shows Down.

### Firewall
- FortiGate-style address objects: one per interface subnet ("LAN address"), following the interface when its subnet changes.
- Built-in services (HTTP, HTTPS, DNS, SSH, RDP, SMB, …) and service groups (Web Access, Email Access, Windows AD, Remote Access), usable in rules.
- Rule summary card: hover the Pass / Block badge for live hits, packets, data and open connections.
- Broadcast / multicast rule per interface: Block (default), Pass or off.

### Network Users and Web Filter
- Firewall > Network Users: users and groups of devices, by IP or MAC address.
- Web Filter policies can target a user or a group.
- Preview: Active Directory sign-ins. The firewall reads who signed in on which computer from the domain controller over WinRM (encrypted), with nothing installed on the controller. Includes a step-by-step Test connection. Web Filter policies for AD users and groups come in the next release.

### DNS
- DNS Resolver health check: when names cannot be resolved, the DNS page and the panel's alerts say why (DNSSEC failing upstream, DNS intercepted or blocked by the upstream network, upstream servers not answering, no internet) and what to do.

### Panel
- The menu is a tree; the Stratum FW logo opens the Dashboard.

### Notes
- The Traffic Log and Active Directory are off until switched on; nothing changes on existing firewalls.

## 0.43.1 - 2026-12-12

### Fixed
- **Cloud Edition: first start.** The platform's settings were applied within seconds, but the start-up then waited
  3 minutes for the services the settings had started (DHCP/DNS, DHCP client, time, log collectors) and stopped them
  when the time ran out: the first start took minutes and DHCP/DNS stayed off until the next restart. The start-up
  now waits only for the settings themselves; the services keep running.

### Notes
- Released on both update channels. Only the Cloud Edition is affected; nothing changes on the standard edition.

## 0.43.0 - 2026-12-12

### Added
- **Captive portal: works with Stratum Hotspot** - the firewall can stand in for a MikroTik router in front of a
  Stratum Hotspot (or any RADIUS hotspot service built for MikroTik): the server needs no changes.
  - **Sign-in by MAC address.** With "Sign in devices by their MAC address" on, devices the RADIUS server accepts by
    their MAC address (Stratum Hotspot: the allowed MAC list) connect without the sign-in page - printers, TVs and
    other devices that never open a page too. As on MikroTik, the user name and password sent are the MAC address
    (AA:BB:CC:DD:EE:FF). A refused address is asked again after 5 minutes, an unanswered one after 1 minute.
  - **5651 connection log.** Every connection a signed-in device opens can be sent to a syslog server (Stratum
    Hotspot: the hotspot server, UDP 5514) in the MikroTik firewall-log line format its collector reads: time, device,
    interface, protocol, inside address and port, MAC address, destination and port. Repeated first packets of the
    same connection are sent once; at most 3000 records per second.
  - **Hotspot name.** The Called-Station-Id sent to the RADIUS server can be set per zone (default: the zone's name).
- Services > Captive Portal warns when an interface of a zone has no pass rule: devices could sign in and still reach
  nothing, as every interface starts closed.

### Notes
- All new options are off by default; existing zones work as before.
- Speed limits from the server are applied in both forms: WISPr-Bandwidth-Max-Up/Down and Mikrotik-Rate-Limit.

## 0.42.1 - 2026-12-12

### Added
- **IPv6 over PPPoE.** A PPPoE WAN can now use IPv6 (Interfaces > WAN > IPv6: DHCPv6 or SLAAC), as on most
  fibre lines with the modem in bridge mode. IPv6 is negotiated on the PPPoE session itself (IPv6CP); the address,
  the default route and the delegated prefix come over the session and are shown on Interfaces > Assignments and
  on the dashboard. After a reconnect, IPv6 is set up again by itself.
- On a PPP connection the firewall uses a stable private IPv6 address (RFC 7217) instead of one built from a
  hardware address.

### Changed
- A static IPv6 address is not offered on PPPoE (DHCPv6 or SLAAC).
- Turning IPv6 on or off on a PPPoE WAN reconnects the PPPoE session once. Without IPv6 the PPPoE configuration is
  exactly as before: installing this update does not reconnect PPPoE.

### Fixed
- **DHCP WAN without an address after moving it between ports.** On virtual network cards (KVM, XenServer, cloud
  images) restarting a port does not drop its link, so FreeBSD did not start the DHCP client again: a WAN moved to
  another port and back stayed without an address. The DHCP client is now started when it is not running.
- Interfaces > WAN: a notice no longer touches the label of the field below it.

## 0.42.0 - 2026-12-12

### Added
- **IPv6 on the WAN (first step of IPv6 support).** Interfaces > WAN has a new **IPv6 configuration** section:
  - **DHCPv6** - an address and a delegated prefix from the provider (most fibre and cable lines). The prefix size
    to ask for (/48 to /64, usually /56 or /60) and whether to ask for an address can be chosen.
  - **SLAAC** - an address from the provider's router advertisements only.
  - **Static** - a fixed IPv6 address with its gateway (a global address or the router's fe80:: address).
  - **None** - the default: IPv6 stays completely off, as before.
- IPv6 is for the firewall itself: it gets an IPv6 address and default route, and the delegated prefix is recorded
  and shown. Internal networks stay IPv4 and nothing is routed over IPv6.
- The WAN's IPv6 address and delegated prefix are shown on Interfaces > Assignments and on the dashboard's WAN card.

### Security
- IPv6 stays closed by default. With IPv6 on the WAN, the firewall still drops every IPv6 packet except what the
  connection needs: neighbour discovery and router advertisements (link-local only), the DHCPv6 client, inbound
  ICMPv6 errors (path MTU discovery), ping when WAN ping is allowed, and connections the firewall opens itself.
  The web panel, SSH and every other service are not reachable over IPv6. IPv6 forwarding stays off.
- The IPv6 client (dhcpcd) works on the WAN only and for IPv6 only: it never touches IPv4, the DNS servers
  (resolv.conf), the host name or the time servers.

### Changed
- Changing the WAN's IPv6 settings does not restart the WAN: IPv4 connections stay up while IPv6 is applied, and an
  unconfirmed change is reverted the same way.
- New dependency: dhcpcd (installed automatically with the update, and included in the install image).

### Notes
- IPv6 over PPPoE followed in 0.42.1.

## 0.41.1 - 2026-12-06

### Added
- **Stratum FW Cloud Edition.** A separate edition for cloud providers, with its own install image
  (`stratum-fw-cloud-<version>-amd64.iso`) and its own signed update channel. The standard edition is unchanged and
  never receives the Cloud Edition's packages.
  - **Configures itself at every start.** The firewall reads the platform's config drive (`cidata`,
    `pc-meta-data.json`): network cards are matched by MAC address, the public network becomes WAN (DHCP) and the
    private networks become LAN / OPT with the platform's address, prefix and MTU; host name and administrator
    password follow the platform. Only what the platform changed is applied; the customer's own rules, NAT, VPN and
    DHCP settings are never overwritten. Internal networks get a DHCP server.
  - **Install and run, no questions.** The Cloud ISO installs itself on the first disk after a 10-second countdown
    (Enter opens the installer menu instead) and restarts into the installed system. The setup wizard never runs in
    the Cloud Edition: the settings come from the config drive. A disk that already holds Stratum FW is never
    overwritten.
  - **Managed by the platform's agent.** 22 `stratum.*` operations, JSON in and out, without signing in to the
    panel: state, sync, firewall rules, port forwards, DHCP and static mappings, OpenVPN users with certificates and
    `.ovpn` profiles, panel access from WAN, passwords. Invalid requests change nothing; passwords and keys are never
    logged.
  - **PlusClouds agent package** (`plusclouds-agent`), built from github.com/kaanozkan-81/stratum.agent: starts at
    boot, restarts itself after 30 seconds if it stops, and its log is rotated daily.
  - **Template images.** `stratum-cloud seal --yes --poweroff` removes every per-machine secret (panel certificate,
    SSH host keys, VPN certificate authority, the agent's copy of the config drive, logs, users other than admin), so
    every machine created from the template makes its own.
  - **Web panel from the internet at the first start.** The panel (not SSH) is reachable from WAN after the first
    start so the customer can make the first settings; once the customer restricts or closes it, it stays that way.

### Fixed
- **Installer: one installation at a time.** On images whose installer runs on both the screen and the serial
  console, two installations could start at once and spoil the disk; the second console now waits for the first.
- **Installer: failed steps stop the installation.** A disk that could not be partitioned, or a ZFS pool that could
  not be created, was reported as "ok" and the installation went on with confusing errors; it now stops at that
  step with the reason.

## 0.41.0 - 2026-12-04

### Added
- **Captive portal: new sign-in page, "Stratum Hotspot" design.** A dark page with an amber accent and the Stratum
  logo that works on phones and laptops. Your own logo, colour, title, message, terms and button text are used as
  before; light accent colours get dark button text automatically.
- **Captive portal: four languages.** The page can be shown in Turkish, English, Russian and German. Visitors switch
  with the buttons at the top of the page and the choice is remembered. In the zone's settings, "Page language" sets the
  default, or Automatic follows the visitor's phone language.
- **Captive portal: guest-code tab.** For zones that sign in with a RADIUS server, the page offers
  "Account" and "Guest code" tabs; a guest code is typed in one box and sent as both user name and password, which
  matches temporary-access codes issued by a hotspot management system.

### Changed
- **Settings > Admin Access: management from the internet without SSH.** "Allow management from WAN (the internet)"
  has a new option, "Include SSH". Without it, only the web panel is reachable from the internet; SSH stays reachable
  from the internal networks. Existing settings do not change: SSH stays included unless "Include SSH" is turned off.

## 0.40.6 - 2026-11-29

### Added
- **System > Power: restart and power-off screens.** After Restart or Power off, the page shows each step as it
  happens instead of a single line of text.
  - **Restart:** stopping the services, restarting, starting up, with a countdown of about two minutes. When the
    firewall is back, the dashboard opens by itself.
  - **Power off:** stopping the services, then shutting down. Every 2 seconds the page checks whether the firewall
    still answers, and says it has powered off once it has gone silent.

### Changed
- **After an update, the Apply bar shows by itself.** When a new version writes some settings files differently,
  the panel now offers Apply ("Stratum FW x.y.z writes some settings differently. Apply to finish the update"),
  so an update can be finished without the command line.
- **The menu keeps its place.** The left menu stays where it was scrolled when another page opens, and the page
  that is open is always in sight.

### Fixed
- **Settings of network ports no longer in the machine are removed.** When a card was taken out, or the disk was
  moved to other hardware, the old port's settings stayed in the system and could give a card put back later its
  old address, possibly one another port uses now. Apply now removes them.

## 0.40.5 - 2026-11-29

### Fixed
- **PPPoE did not connect after a restart.** Stratum FW switched PPPoE on with the setting `mpd5_enable`, but the
  start-up script of mpd5 (the program that runs PPPoE) reads `mpd_enable`. So PPPoE was never started at boot: it
  only came up when an Apply started it. That is why switching the WAN to another type and back to PPPoE "fixed"
  it. The right setting is now written and the wrong one removed. Updating does not drop a PPPoE connection that is
  already up.

## 0.40.4 - 2026-11-29

### Fixed
- **PPPoE: the connection log was empty.** mpd5, which runs the PPPoE connection, wrote its messages at a level the
  system log did not keep, so Diagnostics > Logs > PPPoE showed nothing. It now has a file of its own
  (`/var/log/ppp.log`, kept for a week). The log covers the connection, authentication and address negotiation, so
  a connection that fails can be followed step by step.

## 0.40.3 - 2026-11-29

### Added
- **Realtek RTL8125 / 8126 / 8127 network cards (2.5, 5 and 10 GbE).** Many recent mainboards have one of these on
  board, and FreeBSD has no driver for them out of the box. Stratum FW now ships Realtek's own driver:
  - the installer switches it on when such a card is in the machine, so it works from the first start;
  - on an installed system (a card added, or the disk moved to other hardware) it is switched on at start-up, and
    the console says to restart once to use the card;
  - the console menu names any network card that has no driver.
  The driver is only used when a card needs it. Machines with other network cards are not affected.

## 0.40.2 - 2026-11-29

### Fixed
- **Download Control: the web proxy starts again by itself.** If Squid stopped while Download Control was on, it
  stayed stopped. This happened when Squid started before its network address was there, for example with network
  ports that come up late. Squid is now started again within a minute, and each restart is noted in the system log.
- **Download Control: an Apply could leave no web proxy running.** After a change, Squid was told to re-read its
  settings, and on FreeBSD this could fail to open its port again and stop Squid altogether. Squid is now stopped
  and started again instead, which takes a second or two.
- **Download Control: names covered by another on the bypass list** (turkiye.gov.tr when gov.tr is there) are
  left out of the proxy's list, so its log no longer warns about each.
- **Download Control: checking the sites' certificates.** Squid looked for the list of trusted certificate
  authorities in a file that does not exist on Stratum FW. It now uses the system's own list.

## 0.40.1 - 2026-11-26

### Fixed
- **Download Control: Google's own data was taken for a program.** Google's web services send some of their data
  (JSON) as an attachment named `response.bin`, and in Block mode this was blocked. Parts of Google pages stopped
  working as a result. Now, when a file's name says program, archive or disk image but its content is plainly text,
  the content wins. `.bin` alone no longer means a program; a real program is still recognised by its first bytes.
- **Download Control: compressed transfers.** A file sent gzip- or deflate-compressed is now opened far enough to
  see its first bytes, so a compressed program is recognised as a program as well.

## 0.40.0 - 2026-11-26

### Added
- **Firewall > Download Control - check the files the devices download.** Programs, scripts and other file types
  can be recorded or blocked as they are downloaded, over HTTP and HTTPS.
  - **Web proxy:** the firewall runs a web proxy on its own address in the internal networks you choose (port
    3128). Devices use it once they are set to, for example on a Windows domain with a Group Policy. The panel
    lists the steps. Devices that are not set to use it are not checked.
  - **What the file really is:** the decision uses the file's name, the type the site claims, and the first bytes
    of the file itself. Recognised: Windows, Linux and macOS programs, MSI, APK, JAR, MSIX, ZIP, RAR, 7z, CAB, PDF
    and Office files. The parts of a web page (scripts, pictures, compressed pages) do not count as downloads.
  - **Disguised programs**, for example an .exe named .jpg or .pdf, are recognised by their content. They can be
    blocked whatever file types are chosen.
  - **File types:** programs and installers, scripts and shortcuts, archives, disk images, documents, video and
    audio. Programs and scripts are chosen by default.
  - **Monitor or Block:**
    - **Monitor** records what would be blocked and blocks nothing. Start with Monitor for a few days.
    - **Block** replaces the file with a page saying the download is blocked. The page has the block page's design.
  - **Bypass list:** these sites are never opened and their files are not checked. Use it for banks, government
    (gov.tr), operating system updates, security software, and apps that accept only their own certificate. A
    default list can be added with one click.
  - **Always allowed:** these sites are checked and recorded but never blocked.
  - **Downloads tab:**
    - shows the time, device, site, file, type, size and result;
    - can be searched and filtered;
    - keeps the records for 1 to 365 days (30 by default).
  - Administrators only, and every look at the records is logged.
  - **If the checker stops, downloads go through.** Antivirus software on the PCs keeps doing its own checks.
- **System > Certificates > Inspection CA.** A certificate authority of its own for Download Control, separate from
  the Block Page CA. The proxy uses it to open HTTPS.
  - Install it on the devices that use the proxy: download it as **.cer** for Windows and Group Policy, or as
    **.crt** (PEM).
  - The SHA-256 fingerprint is shown so you can compare it on the devices.
  - Its key never leaves the firewall.

### Changed
- **An Apply that fails half way is undone at once.** If an unexpected error stops an Apply after the current
  state has been saved, the firewall goes back to it right away instead of waiting for a confirmation. The message
  says so. If going back fails too, the message says what to run. The log now shows where the error happened.
- **Squid** (the web proxy) is now part of the installation.

## 0.39.6 - 2026-11-25

### Changed
- **Every interface starts closed.** A new installation (and a factory reset) no longer lets LAN and the VLANs reach
  everything - including each other. Like zone-based firewalls, nothing passes until a rule allows it; the web panel
  stays reachable from LAN (anti-lockout) and DHCP keeps working. Existing installations keep their rules.

### Added
- **Destination "Internet (not private networks)"** in firewall rules: anything except 10.0.0.0/8, 172.16.0.0/12,
  192.168.0.0/16 and 100.64.0.0/10. ("WAN net" is only the WAN link's own subnet, not the internet.)
- **Allow internet access**: an interface without rules shows a note and a button that adds two rules - this firewall
  (DNS, NTP, ping) and the internet, not the other networks.

## 0.39.5 - 2026-11-24

### Added
- **Firewall > Web Filter > Keywords - new sites by their name.** Sites that keep coming back under new names
  (betting sites: site1234.com, site1235.com ...) are found by a word in their name - a brand name or a word such
  as *bahis* or *casino* - as soon as a device asks the firewall's DNS for them.
  - **List them only** (the default): the sites found are listed with the keyword, the time and the first device;
    one click blocks one, ignores it or makes it an exception.
  - **Block them at once**: they go straight into **Your own list** and are blocked within seconds by the
    policies that choose that category, with the block page where the policy shows it.
  - Only the site's own name counts (not its subdomains or top-level domain); exceptions still win.
  - Works without Web Activity: the collector then only watches the DNS queries for the keywords and records
    nothing.

## 0.39.0 - 2026-11-23

### Added
- **Firewall > Application Control > Rules: block applications.** A rule covers interfaces, Stratum categories
  (VPN and proxies, Social media, Games ...), applications by name (also custom ones), and optionally *encrypted
  connections without a server name* - typical of VPN and tunnel apps - with devices as exceptions. The first
  matching rule decides.
  - **Monitor only** (the default for every new rule) blocks nothing and records what would have been blocked.
  - **Block**: applications named by their server name are cut one connection at a time, during the TLS / QUIC
    handshake, and every new try again - nothing else on the same server address is touched. QUIC to that server is
    refused for 10 minutes, so browsers fall back to TCP, where every connection is checked by name. Connections
    without a server name (VPN tunnels) also block that device from that server for 10 minutes. The device sees
    "connection reset" at once.
  - Only names the engine is sure of are acted upon - never a guess from a port or an address. Network services
    (DNS, DHCP, NTP), private addresses and connections already open when the engine started are never touched.
    Every block is lifted when the collector stops or the rule is switched off.
- **Blocked** tab: per device, application and rule, what was blocked or would have been, with counts and times.
- The status line shows the active rules, connections cut and devices blocked; pf errors are shown too.
- AI Assistant: the tool *Application usage* also lists the rules and what they blocked (read-only).
- **Application Control: block page.** A rule in Block mode can show a page saying the site is blocked, instead of a
  connection error. It names the site, the application, the rule, the device and the time.
  - The firewall's DNS (Unbound) answers the names of what the rule blocks with `198.18.0.1` for the rule's networks
    (not for its exceptions); the firewall sends web traffic for that address to the block page. QUIC to it is
    refused, so browsers use HTTPS over TCP at once.
  - HTTPS: the page gets a certificate for the requested name on the spot, signed by the new **Block Page CA**.
    Devices that trust the CA show the page; the others a certificate warning - blocked either way.
  - The names come from nDPI's own domain list for each application (about 1 000 domains) and the custom
    applications.
  - Devices that use another DNS server are still blocked by cutting their connections, as before.
  - Pages shown are counted on the Blocked tab.
- **Application Control > Block page**: your own logo and a wide picture across the top (PNG / JPEG / WebP), organisation name, title, texts, contact
  line, colour, which details are shown and their labels - in any language, with a live preview. Saved changes are in
  use at once, without Apply.
- **System > Certificates > Block Page CA**: create, replace, delete; download as `.cer` (Windows / Group Policy) or
  `.crt` (PEM), with Group Policy steps. The CA key stays on the firewall; a CA in use cannot be deleted.
- **System > Certificates**: download the web panel certificate.

### Changed
- Engine stratum-dpi 1.2: says how far each name can be trusted (server name / payload, partial, port or address
  guess), what the device sent first (TLS ClientHello, QUIC Initial, other, nothing), and hands every new connection
  over at once (it waited in a buffer before).
- A connection whose server name is known is named at once instead of after nDPI's packet limit.
- When nDPI only guessed a name from the port or address, the server name wins.
- Apply reloads the collector's blocks after a pf reload.
- Unbound: the web filter's and Application Control's tags are merged into one list per network.
- Firefox is told not to switch to DNS over HTTPS while a rule shows the block page.

### Security
- The block page server runs as its own unprivileged user (`_stratumbp`), only it and root can read the CA key, and
  its ports cannot be reached directly from any network.

## 0.38.0 - 2026-11-23

### Added
- **Firewall > Application Control > Rules: block applications.** A rule covers interfaces, Stratum categories
  (VPN and proxies, Social media, Games ...), applications by name (also custom ones), and optionally *encrypted
  connections without a server name* - typical of VPN and tunnel apps - with devices as exceptions. The first
  matching rule decides.
  - **Monitor only** (the default for every new rule) blocks nothing and records what would have been blocked.
  - **Block**: applications named by their server name are cut one connection at a time, during the TLS / QUIC
    handshake, and every new try again - nothing else on the same server address is touched. QUIC to that server is
    refused for 10 minutes, so browsers fall back to TCP, where every connection is checked by name. Connections
    without a server name (VPN tunnels) also block that device from that server for 10 minutes. The device sees
    "connection reset" at once.
  - Only names the engine is sure of are acted upon - never a guess from a port or an address. Network services
    (DNS, DHCP, NTP), private addresses and connections already open when the engine started are never touched.
    Every block is lifted when the collector stops or the rule is switched off.
- **Blocked** tab: per device, application and rule, what was blocked or would have been, with counts and times.
- The status line shows the active rules, connections cut and devices blocked; pf errors are shown too.
- AI Assistant: the tool *Application usage* also lists the rules and what they blocked (read-only).

### Changed
- Engine stratum-dpi 1.2: says how far each name can be trusted (server name / payload, partial, port or address
  guess), what the device sent first (TLS ClientHello, QUIC Initial, other, nothing), and hands every new connection
  over at once (it waited in a buffer before).
- A connection whose server name is known is named at once instead of after nDPI's packet limit.
- When nDPI only guessed a name from the port or address, the server name wins.
- Apply reloads the collector's blocks after a pf reload.

## 0.37.2 - 2026-11-22

### Fixed
- **System > Backup > Automatic backup:** *Test connection* answered "Request failed (422)" in 0.37.1, so an SMB or
  SFTP server could not be tested from the page. *Browse*, *Back up now* and the scheduled backups were not affected.

## 0.36.1 - 2026-11-19

### Added
- **Captive portal: sign-in with a RADIUS server** (FreeRADIUS and others). PAP with Message-Authenticator on every
  request; every answer is checked against the shared secret before it is believed. A second server is used when
  the first does not answer. The shared secret is kept in a root-only file and never shown again.
  - **Accounting**: Start, periodic updates and Stop with session time, traffic and the reason (signed out, idle,
    time limit, administrator...), so the RADIUS server's session records - and logs built on them - cover devices
    behind Stratum FW as they do for any other NAS. The server's Class is sent back.
  - The server's **Session-Timeout**, **Idle-Timeout**, **Acct-Interim-Interval** and bandwidth
    (**WISPr-Bandwidth-Max-Up/Down** or **Mikrotik-Rate-Limit**, so an existing MikroTik setup works unchanged) are
    applied to the device.
- **Per-device bandwidth limits** for every zone (download / upload in Mbit/s), with any sign-in method. Each device
  gets its own dummynet queue; a RADIUS server's values win over the zone's.
- Signed-in devices show their traffic and limits.
- **Dashboard: Captive portal panel** - devices signed in per zone, the latest sign-ins, the service state and a
  warning when the RADIUS server does not confirm accounting.

## 0.36.0 - 2026-11-19

### Added
- **Captive portal** (Services > Captive Portal): a sign-in page for guest networks, in the manner of pfSense.
  - Zones: one or more internal interfaces per zone. A device that has not signed in reaches only DNS on the
    firewall, the sign-in page and the zone's allowed destinations; its http:// requests are sent to the page, and
    phones and laptops open it by themselves through their own connectivity checks. After sign-in the interface's
    own firewall rules apply, as for any other device.
  - Sign-in without a password (accept the terms and connect) or with local user accounts: optional expiry date,
    a limit on devices per user, wrong passwords lock the address out for a few minutes.
  - Time limit, idle time (no new traffic) and sign-out when another device takes the address (MAC check);
    when a zone's sign-in method changes, its devices sign in again the new way.
  - The page: title, message, terms of use, button text, colour, logo, English or Turkish; it adapts to phones and
    to dark mode.
  - Exceptions: devices that never sign in (printers, TV boxes) and destinations allowed before sign-in.
  - Signed-in devices are listed live and can be disconnected; operators can manage the user accounts and
    disconnect devices, zones are for administrators. Every sign-in and sign-out goes to the system log.
- Built to keep the guest side small: the page runs as an unprivileged user and knows nothing secret; sign-ins are
  checked by a separate root service over a local socket. Passwords are stored as bcrypt hashes in a root-only
  file and never sent to the browser. Signed-in devices stay connected across pf reloads, Apply and a restart of
  the service.

## v0.35.2 — 2026-11-19

* **Notifications Only for Reachable Intrusion Alerts:** Suricata watches a WAN before `pf` filters it, so an attack aimed at a port the firewall does not open (for example the Realtek SDK exploit on UDP `9034`, CVE-2021-35394) raised a high-severity alert and a Telegram / e-mail message although `pf` dropped the packets. Stratum FW now works out what is really open on its WAN addresses — port forwards with their source addresses and port aliases, WAN pass rules (interface groups included), management from WAN, OpenVPN, WireGuard and IPsec — and notifies only alerts from inside, to inside hosts, or to a port that is open for that source. Anything it cannot work out (a GeoIP source, a protocol without ports) is still notified.
* **Nothing Hidden:** Such alerts stay in the log and on the IDS page marked **Port closed**; the MCP tools and the AI Assistant see the same mark. `System > Settings > Notifications` has a new switch (off by default) to receive them as well.

## v0.35.1 — 2026-11-18

* **Deterministic MCP Rule & Counter Math:** Firewall and NAT rule MCP tools now return exact pre-computed rule counts (`all`, `enabled`, `disabled`) instead of leaving counting to the LLM, and explicitly annotate `0` packet counters (`not matched since last Apply/reload` rather than `never used`). Production-verified with DeepSeek answering in the question's language, masking public IPs, and pointing cleanly to target panel pages.

## v0.35.0 — 2026-11-18

* **Built-In `Diagnostics > AI Assistant`:** Ask about live firewall state in plain language (*"what was blocked in the last hour?"*, *"is WAN2 healthy?"*, *"is any inside device suspicious?"*) through the 15 read-only MCP tools. Cannot modify configuration; displays the exact tools used under each answer and explains where in the panel to make changes.
* **5 AI Providers Including Air-Gapped Local `Ollama`:** Supports Anthropic Claude, OpenAI, DeepSeek, Google Gemini, and an on-premise **Ollama** server on your LAN where zero questions or telemetry leave your network.
* **Privacy-First IP Masking & Ephemeral RAM:** Public IPs are replaced with aliases (`PUB-1`, `PUB-2`...) by default before cloud requests and restored in the displayed answer; no tool returns passwords, keys, or VPN configs; API keys stay in `0600` root-only files (included in encrypted backups) with a **Test** button; Admin-only with 1-hour in-memory chat retention (questions and answers are never logged to disk).

## v0.34.2 — 2026-11-17

* **OpenSSL Key Generation (`cryptography`):** Migrated X25519 / WireGuard helper key generation in the Python control plane to OpenSSL via the audited `cryptography` library so Stratum FW implements zero custom cryptographic primitives of its own.

## 0.34.1 - 2026-11-17

### Fixed
- WireGuard S2S: removing a tunnel's preshared key now also removes it from the running interface. The tunnels are
  updated with "wg syncconf" (unchanged tunnels stay up), which keeps a key it is not given; the configuration now
  always names the key, the all-zero key meaning "none". Before, the old key stayed active and the handshake failed.

### Notes
- WireGuard S2S tested against a MikroTik RouterOS 7 (RB4011), the Stratum FW behind NAT connecting.

## 0.34.0 - 2026-11-16

### Added
- VPN > **WireGuard S2S**: site-to-site WireGuard tunnels to another Stratum FW, OPNsense, pfSense, MikroTik
  RouterOS 7 or Linux. Each tunnel is its own interface (wg1, wg2 ...) with its own keys and port; the remote
  networks are routed into it, and WireGuard accepts from the other side only addresses in those networks.
  - This side's key pair is made when the tunnel is added; only its public key is shown, to give to the other side.
    An optional preshared key ("Generate" makes one in the browser) is kept in a root-only file, never returned.
  - Either side can connect: enter the other side's address where it is reachable; a side behind NAT keeps the
    keepalive on. An optional tunnel address (e.g. 10.203.0.1/30) makes the tunnel itself pingable.
  - Firewall: the tunnel's UDP port is open on the WAN (only from the other side when its address is known); traffic
    from the remote networks to the local networks passes when "allow" is on, otherwise only replies; TCP MSS is
    clamped to the tunnel MTU; policy-routed rules keep the remote networks local.
  - Status per tunnel (connected, last handshake, traffic) on the page and in the dashboard's VPN panel.
  - Remote networks are checked against the local, OpenVPN, WireGuard and IPsec networks (and IPsec's against these
    tunnels), and show up in Firewall Log > Between networks as "WireGuard S2S".
  - A tunnel can be saved disabled before the other side's public key is known, to get this side's key first.
- The road-warrior server (wg0, VPN > WireGuard) is unchanged.

## 0.33.2 - 2026-11-16

### Added
- Dashboard: IPsec tunnels in the VPN connections panel (state, remote gateway and networks, how long up, traffic)
  and "IPsec tunnels up: n of m" in the security list - red when a tunnel is down.

### Notes
- Tested with a laptop behind a Stratum FW reaching file shares and web pages behind another Stratum FW through an
  IKEv2 tunnel.

## 0.33.1 - 2026-11-16

### Added
- VPN > IPsec: **IKEv1** next to IKEv2, for devices that do not speak IKEv2 or are set up with it (the FortiGate
  IPsec wizard's default, older Cisco/ASA and many routers). Main mode by default; aggressive mode only when the
  other side requires it (needed for an IKEv1 peer with a changing address). With IKEv1 every local/remote network
  pair is its own phase 2 entry, and phase 1 is renewed by authenticating again, as IKEv1 requires.

### Fixed
- IPsec: a tunnel's remote network may no longer overlap the OpenVPN or WireGuard tunnel network or a routed internal
  network. Traffic to a remote network is encrypted by the kernel, so the replies to VPN clients in such a network
  went into the IPsec tunnel instead of back to the clients.

### Notes
- 0.33.0 was tested between two Stratum FW firewalls - one behind NAT, one on PPPoE: IKEv2 with NAT traversal,
  traffic through the tunnel, and the reverse direction blocked and logged on enc0 when "allow" is off.

## 0.33.0 - 2026-11-16

### Added
- VPN > **IPsec**: site-to-site tunnels to other firewalls and routers - FortiGate, MikroTik, pfSense/OPNsense,
  Cisco, cloud VPN gateways. IKEv2 with a preshared key, policy based: a tunnel joins chosen local networks
  (interfaces and/or networks entered by hand) with the networks behind the other side. strongSwan does the key
  exchange; the kernel encrypts.
  - Phase 1 and phase 2 settings per tunnel: AES-GCM or AES-CBC, SHA-2 (SHA-1 for old devices), DH groups 14-21 and
    Curve25519 (2 and 5 marked weak), PFS, lifetimes, dead peer detection. The proposals sent are shown as you choose.
  - "One phase 2 entry per network pair" for devices that keep one selector per subnet (FortiGate, Cisco).
  - Connect at start and keep the tunnel up, or wait for the other side (also for peers with a changing address).
    NAT traversal is automatic.
  - Status per tunnel (connected, phase 1 only, connecting, not connected), how long it is up, NAT-T, traffic;
    Connect / Disconnect buttons; the IPsec log on the same page for administrators.
  - Firewall: IKE and ESP are allowed from the peer only; decrypted traffic appears on its own interface (enc0) and
    a tunnel's "allow" option passes traffic from its remote networks to its local networks - everything else from
    the tunnel is blocked and logged like any unknown traffic. Tunnel traffic is never translated (NAT exemption),
    TCP MSS is clamped in the tunnel (default 1350) and policy-routed rules keep tunnel traffic local.
  - The preshared key is kept in a root-only file, never in config.json, never shown again and never returned by
    the API; "Generate" makes a strong key in the browser to copy to the other side. Keys go into encrypted backups.
  - The tunnels' remote networks appear in Firewall Log > Between networks as "IPsec".
- New package dependency: strongSwan.

### Changed
- `stratum-config diff` no longer shows WireGuard keys (and IPsec keys) in plain text.

## 0.32.0 - 2026-11-14

### Added
- Diagnostics > Firewall Log > **Between networks**: the traffic between the internal networks that the firewall
  logs - which network reaches which (passed and blocked), and for each destination address and port how many
  connections from how many devices, first and last seen. Kept for 30 days after it was last seen, whatever the
  firewall log's rotation keeps; updated every minute with the blocklist report. The firewall's own addresses are a
  destination of their own. It is the data for segmenting the VLANs: log what a network sends to the others, allow
  what is really used, block the rest - and see afterwards what the blocking rules stop.

## 0.31.6 - 2026-11-13

### Changed
- Updates no longer restart intrusion detection unless Suricata, a library it uses or its start script was
  updated. Suricata runs no Stratum code: its settings change with Apply and its rules reload without a restart.
  An inline (Block, netmap) engine resets its ports whenever it starts or stops, so every update used to take a
  blocking WAN down for a few seconds.

## 0.31.5 - 2026-11-13

### Added
- Updates: when the new version writes some settings files differently (a Suricata, pf or service setting), the
  update now says so when it finishes - in the update log, under Alerts on the dashboard and as a notification
  ("Apply to activate the update's changes", with the files concerned). Before, such changes waited silently for
  the next Apply.

## 0.31.4 - 2026-11-13

### Fixed
- Intrusion detection: Suricata switched the hardware offloading (checksums, TSO, LRO) of the ports it watches off
  when it started and back on when it stopped. On igb ports every such change resets the port, so each Suricata
  restart - an update, an Apply of IDS settings, a new DHCP address on a WAN - took the watched WAN lines down twice
  for a few seconds, and the gateway monitor switched the default route. Suricata now leaves the ports alone
  (`capture.disable-offloading: false`); offloading is set by Stratum only (System > Settings > Tunables, and
  for Block ports, which need it off).
- Upgrading: the new Suricata setting takes effect with the next Apply (`stratum-config apply`). That Apply resets the
  watched ports one last time, as the old engine restores their flags when it stops; afterwards Suricata restarts
  without touching them.

## 0.31.3 - 2026-11-13

### Changed
- Configuration backups: a change that only adds, renames or moves separators no longer takes one of the 30 kept
  backups, so arranging the rule lists cannot push the backups of real changes out. Moving a rule still makes a
  backup, as it changes the order pf uses.

## 0.31.2 - 2026-11-13

### Changed
- Light theme, easier on the eyes: no pure white any more - an off-white panel on a light grey background, a soft
  grey sidebar and stronger lines. The accent is an orange close to OPNsense's instead of the yellow-brown, with
  white text on the buttons. The dark theme is unchanged.

## 0.31.1 - 2026-11-13

### Added
- NAT > Port Forward: **All / Default / Custom** views. Default entries are the redirects Stratum writes itself
  (Force DNS, with its exception); custom entries are your port forwards.
- NAT > Port Forward and NAT > Outbound (the manual rules): **separators** and **move up / move down** arrows, as on
  Firewall > Rules.

### Changed
- NAT > Outbound: the sections are named "Custom rules (manual)" and "Default rules (automatic)".
- Firewall > Rules and NAT: long descriptions wrap, so the actions column stays in view.

## 0.31.0 - 2026-11-13

### Added
- Firewall > Rules: **All rules / Default / Custom** views. Default rules are the ones Stratum generates from other
  settings (anti-lockout, DHCP, management access, the default deny); custom rules are your own. The last view
  chosen is remembered in the browser.
- Firewall > Rules: **separators**, as in pfSense - named, coloured dividers to group rules ("QR print",
  "Elka automation"). Add, rename, recolour, move and delete them in the list. They only arrange the list: pf.conf
  stays the same.
- Firewall > Rules: **move up / move down** arrows on every rule and separator, next to the existing drag handle.
  A rule moved past a separator joins the group above or below it.

### Changed
- Deleting a rule keeps the separators below it above the same rules. Renaming an interface group carries its
  separators; deleting the group removes them. An OPNsense import starts with no separators.

## 0.30.5 - 2026-11-13

### Fixed
- OpenVPN: a profile downloaded while several external addresses were set ("a, b") had them all on one `remote`
  line, which clients cannot resolve, so the profile did not connect. Each address now gets its own `remote` line,
  tried in order.

## 0.30.4 - 2026-11-12

### Security
- The panel's session cookie is now marked `Secure`: browsers send it over HTTPS only. Before, opening the panel
  with `http://` sent the cookie unencrypted to port 80 before the redirect to HTTPS, where someone on the same
  network could read it.

## 0.30.3 - 2026-11-11

### Fixed
- Bandwidth limits (Firewall > Shaper) on systems installed from the image: `dnctl` and the dummynet start-up
  scripts (FreeBSD-ipfw) were missing. pf still sent the limited networks' traffic to dummynet, and that traffic was
  dropped - only DHCP still worked on those networks. FreeBSD-ipfw is now part of the image and a dependency of the
  package, so an update installs it.
- An apply with bandwidth limits is refused, with the reason, when `dnctl` or the dummynet module is missing, instead
  of loading pf rules that drop the traffic.

## 0.30.2 - 2026-11-11

### Added
- Import from OPNsense: the Unbound DNS blocklists are carried over (the older format and the newer one with several
  blocklists). They replace the DNS blocklist settings of this firewall.
  - Lists with the same source in the catalogue are switched on (by URL, and Steven Black and AdGuard by their
    OPNsense code); other https:// lists become custom lists.
  - The allow list, the block list and the wildcard domains are carried over.
  - OPNsense list codes without the same source here, plain http lists and patterns are listed in the report.
  - A blocklist that OPNsense used only for some networks is noted: Stratum's DNS blocklists apply to every network.

### Fixed
- Import from OPNsense: DNS blocklists in the newer OPNsense format were neither imported nor reported.

## 0.30.1 - 2026-11-11

### Changed
- DHCP: a range may now contain the interface address (and the gateway given to the clients), as in OPNsense; those
  addresses are never handed out. The range is written as two pools around them, so no part of it is lost. The
  dashboard counts the pool size without them.
- Import from OPNsense: such a range is kept whole instead of being cut to its larger part; a range that starts on
  the network address (or ends on the broadcast address) is moved off it.

## 0.30.0 - 2026-11-11

### Added
- Two-factor sign-in (TOTP) under My Account: after the password, the panel asks for the 6-digit code of an
  authenticator app (Google Authenticator, Microsoft Authenticator, 1Password, Bitwarden, ...).
  - Set up with a QR code or by typing the key. The QR code is drawn in the browser from a bundled library;
    the key never leaves the firewall, and it is not shown again after the setup.
  - Each code works only once; a clock difference of 30 seconds either way is accepted.
  - 10 one-time recovery codes for a lost phone, shown once; new ones can be created at any time.
    Signing in with a recovery code raises a notification.
  - Switching two-factor sign-in on ends the user's other sessions.
  - Wrong codes count towards the sign-in protection; the code page expires after 5 minutes.
- Users: a 2FA badge in the list, and administrators can switch off a user's two-factor sign-in (lost phone).
- Console menu: the password reset also offers to switch off two-factor sign-in.

## 0.29.2 - 2026-11-11

### Added
- Services > DNS Resolver > Force DNS through the firewall: the DNS queries of chosen internal networks reach the
  firewall's resolver whatever DNS server a device asks, so the DNS blocklists and the Web Filter cannot be
  bypassed. DNS over TLS is blocked on those networks.
  - An exception alias leaves some servers reachable directly, for example the domain controllers of an
    Active Directory domain.
  - Independent of Web Activity: nothing is recorded.
- Import from OPNsense:
  - A port forward that sends the DNS of internal networks to the firewall becomes Force DNS on those networks,
    with its negated destination alias as the exception.
  - URL table aliases that download a list of the IP blocklist catalogue (for example CINS Army or
    blocklist.de, also under an older host name) switch that IP blocklist on, inbound and outbound, instead of
    being imported empty.

## 0.29.1 - 2026-11-11

### Added
- DHCP on an additional WAN: a second (or third) internet connection can now get its address by DHCP, for example
  from a cable or 4G/5G modem.
  - An additional DHCP WAN never takes the default route or the DNS servers by itself; which WAN carries the
    default route stays the gateway monitor's decision (failover, Interfaces > Gateways).
  - The gateway of its lease is used for failover, for answers to connections that come in on it (reply-to) and
    for policy routing. When the provider hands out another gateway, the firewall rules follow within seconds,
    without an Apply.
- Policy routing: a DHCP WAN can be chosen as the gateway of a rule. Until it has a lease, the rule uses the
  normal routing.
- Import from OPNsense: a DHCP WAN2 is imported without a warning.

## 0.29.0 - 2026-11-11

### Added
- Firewall > Schedules: named time ranges, such as "Mon-Fri 08:00-18:00; Sat 09:00-13:00", that a firewall rule
  can use. As in pfSense, a rule with a schedule only exists during its times.
  - Outside its times, a pass rule no longer allows its traffic and a block rule no longer blocks it; the rules
    below decide.
  - When a schedule ends, the open connections its pass rules allowed are closed.
  - Rules follow the clock within a minute, without an Apply. Times use the firewall's time zone; a range over
    midnight is written as two ranges.
  - The list shows whether each schedule is active now, when it next starts or ends, and how many rules use it.
    Renaming a schedule keeps its rules; a schedule in use cannot be deleted.
  - Rule pages: a Schedule choice for every rule, and a badge in the rule list (green while active).
- Import from OPNsense: rules with a schedule are imported switched off and reported, so they never apply all day.

### Changed
- Policy routing and schedules share one mechanism that rewrites pf.conf without an Apply, only when the running
  pf.conf is exactly what the configuration renders (stratum-pfrefresh, every minute; the gateway monitor still
  runs it at once when a gateway goes down).

## 0.28.9 - 2026-11-11

### Added
- Firewall > NAT > 1:1: an internal host (or network) gets its own public address (or network of the same size),
  both ways. The host goes out with the public address, and traffic to the public address reaches it.
  - A single public address must be a virtual IP on the WAN; a network must be routed to the firewall by the
    provider. The WAN's own address is refused, so access to the firewall itself is never lost.
  - As in pfSense, 1:1 NAT opens nothing by itself: incoming traffic needs a pass rule on the WAN to the
    internal address. The list shows how many WAN rules allow traffic to each host ("closed" when none).
  - Port forwards take precedence for their ports. 1:1 NAT takes precedence over outbound NAT.
- Import from OPNsense: 1:1 NAT entries are listed in the report (not carried over).

## 0.28.8 - 2026-11-11

### Added
- Diagnostics > Firewall Log > Summary: a new tab next to the live log.
  - It covers the last hour or 24 hours and shows the top sources (with their country), the top destination
    ports (with the service name, such as SSH or RDP), the top countries, the top rules, the top destinations
    and the counts per interface, with a chart per hour or per 5 minutes.
  - It can show blocked or passed (logged) packets and can be filtered by interface. A click on an address or a
    port opens the live log filtered to it.
  - The rotated copies of the log are read when the period needs them. The page says when the log does not reach
    back far enough.
  - Countries use the GeoIP data of country aliases; without that data the summary still works, without countries.

### Changed
- Firewall Log: the firewall's own rules are named ("IP blocklist: inbound (WAN)", "Block bogon networks",
  "Broadcast and multicast") instead of their internal labels.

## 0.28.7 - 2026-11-11

### Fixed
- Apply: "rc.conf remove dummynet_enable", "dnctl_*" and "bsnmpd_*" no longer appear on every apply. These
  variables have a default value in FreeBSD's /etc/defaults/rc.conf, and apply took that for a setting to remove.
  Now only variables really set in rc.conf are removed.

## 0.28.6 - 2026-11-11

### Added
- Start-up and shutdown tune: a choice of tunes on System > Settings > General, each with its own closing version
  for shutdown: Stratum (default), Classic beep, Chime (Westminster), Ode to Joy and Für Elise (Beethoven),
  and Arcade. Test plays the chosen tune on the firewall before it is saved.

## 0.28.5 - 2026-11-11

### Added
- Start-up and shutdown tune, as in pfSense and OPNsense: a short rising tune on the PC speaker when the firewall
  has started, and a falling one when it shuts down or restarts (also from System > Power).
  - System > Settings > General: "Play a sound at start-up and shutdown" (on by default) and a Test button.
  - Machines without a PC speaker, such as most virtual machines, stay silent.

## 0.28.4 - 2026-11-11

### Added
- System > Settings > Firewall & NAT: "Also on the WAN" under the option that logs the default block. Switched off,
  packets blocked by the default rule on a WAN are no longer logged: internet scans and late replies of closed
  connections. Blocks on internal interfaces and VPNs are still logged. On by default, so nothing changes until
  it is switched off.

### Changed
- Blocklist report: blocks by an address that is no longer in any list are now shown as "No longer in a list".
  This happens when a list was updated after the block.

## 0.28.3 - 2026-11-11

### Fixed
- Blocklist report: blocked DNS queries were not counted with Unbound 1.26, which logs the matching rule
  (`*.example.com.`) and the action `rpz-nxdomain` before the queried name. The queried name is now read
  correctly. After the update, the DNS log is read once more from the start, so the blocks of the last days
  appear; IP blocks are not counted twice.
- Web Activity: the blocked lookups per device were not counted for the same reason.
- Only blocking actions count as blocks; an allowed name (`rpz-passthru`) is not a block.

## 0.28.2 - 2026-11-11

### Added
- Firewall > Blocklists > Blocked: a report of what the blocklists blocked, similar to pfBlockerNG's reports.
  - It covers the DNS blocklists, the Web Filter and the IP blocklists.
  - It shows how many DNS queries and IP packets were blocked (inbound and outbound) and a chart of blocks per
    hour or day.
  - It shows which list did the blocking, the most blocked domains and addresses, and the devices with the most
    blocks.
  - Every blocked query and packet can be searched and filtered by type, list, domain, address or device.
  - Periods: the last hour, 24 hours or 7 days. Events are kept for 7 days.
  - Administrators only; every view is logged, as with Web Activity. The report can be cleared.
- Dashboard panel "Blocklists": DNS and IP blocks of the last 24 hours and the counts per list. Administrators
  also see the most blocked domains and addresses. Add it from Dashboard > Panels.
- The report is collected every minute from Unbound's log and the firewall log. Each block is matched to the
  list that contains the domain or address, starting with your own block list.

### Changed
- Unbound now logs blocked queries to its own file whenever a DNS blocklist or the Web Filter is on, not only
  with Web Activity. Without Web Activity, only the blocked queries are written there. After updating, this takes
  effect with the next Apply.
- IP blocks are counted only while "Log blocked packets" is on for the IP blocklists (the default).

## 0.28.1 - 2026-11-11

### Added
- Services > Service Status: every service of the firewall in one list, with its status (running, stopped, switched
  off), how long it has been running, memory use and process ID. Administrators can start, stop and restart
  services from here.
  - Stopping asks for a second click. A stopped service stays stopped until it is started again, the next Apply
    that changes it, or a reboot.
  - A service switched off in its settings cannot be started here; its settings page is linked instead.
  - The packet filter, web server, web panel, SSH, system log and scheduler can only be restarted. For the packet
    filter, a restart reloads the rules and fills the IP blocklist table again.
  - Other users can see the list but cannot change anything.

## 0.28.0 - 2026-11-11

### Added
- Notifications (the bell at the top right): each user can mark one notification or all of them as read, remove
  one, or clear the list. These are personal: other users' lists and the event history stay as they are. A newer
  event appears again after clearing.
- After a change is saved, an "Apply changes" button appears next to the page's Save button, as in OPNsense and
  pfSense. It only appears when the configuration really changed, not after actions such as Wake-on-LAN or a
  packet capture.

### Changed
- The bar with Apply changes / Keep changes stays visible under the top bar while the page scrolls, and lights up
  briefly after a save. On narrow screens it stays at the top of the page.
- Opening the notification list no longer marks everything as read; use "Mark all read" or click a notification.

## 0.27.2 - 2026-11-11

### Added
- Firewall rules, policy routing: a pass rule on an internal interface (or a group of internal interfaces) can
  send its traffic through a chosen WAN, for example a guest network over the second provider.
  - Works with WANs that have a static gateway or PPPoE.
  - Traffic of the rule to your own networks (internal and VPN networks, routed networks) and to the firewall
    itself keeps the normal routing, so local access is not sent to the internet provider.
  - If the gateway is down: the traffic uses the default route (failover included) until the gateway is back,
    or, if chosen, stays on that gateway. The gateway monitor switches the rules within seconds; open
    connections stay.
  - The rule list shows the gateway of each rule.
- Import from OPNsense: rule gateways are carried over to the matching WAN. Gateway groups and gateways on WAN
  rules are reported and use the default route.

## 0.27.1 - 2026-11-07

### Added
- Import from OPNsense, "Also import OpenVPN": the OpenVPN server is taken over completely, so the profiles
  already on the users' computers connect unchanged. Tested with a real connection using an OPNsense-style
  profile.
  - What is taken over: the certificate authority with its key, the server certificate, the tls-crypt or
    tls-auth key, every user's certificate, and the VPN users with their OPNsense passwords.
  - VPN users become VPN-only accounts.
  - The settings are carried over too: port, protocol, tunnel network, ciphers, digest, DNS, full tunnel and
    block-outside-dns.
  - The earlier OpenVPN certificates of this firewall are kept in a separate folder.
  - A user who already exists here keeps the password set here.
- OpenVPN users can sign in with password hashes from other systems: bcrypt as PHP writes it (`$2y$`) and
  argon2id. An argon2id password is stored as bcrypt at the first sign-in.
- OpenVPN, several addresses for clients: new profiles get one `remote` line per address, tried in order.
- OpenVPN, Windows clients can be limited to the VPN's DNS servers (`block-outside-dns`).
- OpenVPN, the "TLS client" check of user certificates can be switched off for certificates made by other
  systems.

### Fixed
- OpenVPN with two WANs: a client connecting to the second WAN's address got its answers from the first WAN and
  could not connect. The server now answers from the address the client used (`multihome`), and pf sends the
  answers back through the WAN they came in on.
- OpenVPN profiles check the server's real certificate name instead of a fixed one, which matters with a server
  certificate taken over from another system.

## 0.27.0 - 2026-11-07

### Added
- Interfaces > Virtual IPs: extra addresses on an interface, for example more public addresses of a WAN block
  (/29).
  - A port forward can choose a virtual IP as its destination address, so each public address can forward to
    a different server. NAT reflection follows it.
  - Outbound NAT can translate to a virtual IP.
  - Inside the interface's own network an address is added as /32, as FreeBSD needs.
- Interfaces > Routes: static routes to networks behind another router, through a gateway on a directly
  connected network.
  - Networks reached through a router on an internal interface are NATed to the internet automatically, like
    the interface networks.
- Virtual IPs and routes are not written to rc.conf. `stratum-netextra` keeps the system in line with the
  applied list: it adds what is missing and removes only what it added itself.
  - It runs at boot and after every Apply and rollback, also after interface and routing restarts, which drop
    aliases and routes.
  - Each entry shows whether it is active on the firewall.
- Import from OPNsense: IP alias virtual IPs, static routes (gateways resolved by name) and port forwards to a
  virtual IP are carried over. CARP virtual IPs are listed as not supported.

## 0.26.1 - 2026-11-07

### Fixed
- Host name and country aliases: the update started by Apply or "Update now" could be skipped without a trace
  when the 5-minute host name update was running at that moment, so a new country alias stayed empty until the
  next daily run. Those updates now wait for the running one to finish. Only the 5-minute run still skips when
  another update is busy.

## 0.26.0 - 2026-11-07

### Added
- Firewall > Aliases, Host names: an alias of host names such as `update.example.com`, which may also hold
  addresses and networks.
  - The firewall resolves the names every 5 minutes through its own DNS, so it sees the same addresses as the
    clients.
  - An address stays in the alias for an hour after it was last seen, because CDNs rotate their addresses.
  - A name that cannot be resolved keeps its last addresses, and the page shows it.
- Firewall > Aliases, Countries: all address blocks of the chosen countries, picked from a searchable list.
  Typical use: "only Türkiye may reach this port forward" or "block these countries".
  - The data comes from the five regional internet registries (ARIN, RIPE NCC, APNIC, LACNIC, AFRINIC). It is
    free and needs no licence key.
  - It is downloaded weekly. A failed download keeps the previous data.
- Both alias types are pf tables loaded from a file. Every pf reload reads the last addresses, and updates
  replace the table while pf runs, without Apply.
- The alias list shows how many addresses each of these aliases holds and when it was last updated. The
  "Update now" button refreshes them at once.
- Import from OPNsense: aliases that contain host names become host name aliases, and GeoIP aliases become
  country aliases. They are no longer imported empty.

### Fixed
- The alias page tabs no longer overflow on phones.

## 0.25.1 - 2026-11-07

### Added
- System > Power:
  - Restart and power off, with a confirmation. After a restart the page reconnects by itself.
  - Reset to factory defaults. The reset uses the ports in use now, so a firewall far away comes back
    reachable: WAN by DHCP, LAN 192.168.1.1/24 with DHCP, panel only from the internal networks.
  - Reset options: keep the panel users or start over with a new "admin" password; erase certificates, keys
    and secrets; erase logs and statistics.
  - The reset is confirmed by typing the host name. It is applied without the rollback timer and the firewall
    restarts.
  - Administrators only; every action is logged.
- Diagnostics > ARP Table:
  - Every address the firewall knows, with MAC, interface, expiry and name (from DHCP reservations, leases and
    DNS overrides).
  - Private (random) MAC addresses of phones and laptops are marked.
  - An entry can be deleted.
- Wake-on-LAN, on the ARP Table page: wake a device by MAC address, or with one click from the devices that have
  a DHCP reservation. Operators may use it.
- Diagnostics > Packet Capture: capture one interface into a `.pcap` file for Wireshark.
  - The filter is built from fields (protocol, host or network, port), never free text.
  - Limits on duration, size and packets; one capture at a time.
  - The administrator's own panel and SSH traffic is left out by default.
  - The file is kept for 24 hours at most, in a root-only folder.
  - Administrators only; start, stop and download are logged.

### Fixed
- The search boxes of the States and ARP Table pages had no styling.

## 0.25.0 - 2026-11-07

### Added
- System > Backup > Import from OPNsense: an OPNsense `config.xml` becomes the pending configuration. The import
  carries over interfaces, VLANs, gateways and the default gateway, interface groups, aliases (nested aliases
  resolved), firewall rules (current and older rule format), port forwards, outbound NAT, DHCP ranges and
  reservations (dnsmasq and ISC dhcpd), DNS host and domain overrides, bandwidth limits, host name, domain,
  time zone and DNS and time servers.
- Before anything is saved, the import shows a preview:
  - the network ports of the OPNsense box are assigned to this system's ports, and any port can be left out;
  - a report lists what was imported, what changed on the way and what could not be imported, with the reason.
- Port forwards keep their access limits. In OPNsense a port forward is often allowed by separate WAN rules. In
  Stratum a port forward passes its own traffic, so its source is taken from those WAN rules, and a combined
  alias is created when several rules allow it. A forward that no rule allowed is imported switched off and
  never opened to everyone.
- Aliases that cannot be carried over (URL tables, host names) are imported empty, so block rules that use them
  block nothing and pass rules that use them allow nothing. They are listed in the report.
- The import warns when the LAN address changes, and when an imported network contains this firewall's current
  WAN address (applying would cut the firewall off).
- The file is only read. It is never stored, and nothing secret appears in the report. Users, certificates,
  OpenVPN, IPsec, WireGuard and plugins are listed as not imported. The import is administrator-only and
  logged.

### Fixed
- Form pages with wide tables no longer scroll sideways on phones.

## 0.24.4 - 2026-11-07

### Added
- Intrusion Detection: Watch and Block can now be set per interface, as in pfSense. For example, the WAN can
  only be watched while the local networks block. Mixing the two runs two Suricata engines: one on netmap for
  the blocking interfaces and one reading copies (pcap) for the watch-only interfaces. Suricata allows one
  capture method per process. Both engines load the same rules, and each is supervised and restarted on its
  own. Alerts and statistics of both are shown together, and log rotation and the WAN address update cover
  both.
- With two engines the rules are loaded twice, so memory use is about twice as high. Each engine gets smaller
  memory limits, and the settings page says so. Apply checks both configurations with Suricata before using
  them.

### Fixed
- AI assistant (MCP): the intrusion detection tool always reported "detection only". It now names the
  blocking interfaces and categories.

## 0.24.3 - 2026-11-07

### Fixed
- Intrusion Detection: changes to the rule categories (on, off, Block) did not reach a running Suricata
  until it restarted. The live rule reload sent signal 12, which is SIGUSR2 on Linux but SIGSYS on FreeBSD.
  It now uses SIGUSR2.
- Intrusion Detection: Block on some interfaces together with Watch on others is refused with a clear
  message. Suricata does not allow blocking and watch-only ports in one netmap process, so it failed to
  start and nothing was inspected while the traffic went on.
- Dashboard: an interface without a cable showed as Up; it now shows No cable.

### Added
- Intrusion Detection: the ET Open "Policy" category (software, tools and services a network may not
  allow), off by default.

## 0.24.2 - 2026-11-06

### Fixed
- Intrusion Detection, blocking mode (IPS): Suricata dropped every connection it had not seen start. These
  are connections open before it started, and long-lived connections that sat idle longer than its flow
  timeout, such as the push channels phones keep open. Phones on a blocking network lost their connection
  and dropped off Wi-Fi. Suricata now picks such connections up (midstream), and on any exception
  (`exception-policy: ignore`) it lets the traffic through instead of dropping the flow. Only matches of
  blocking rules are dropped.

## 0.24.1 - 2026-11-05

### Fixed
- Web Filter: the category lists were not downloaded after the first Apply, so the policies blocked nothing
  until the next scheduled update. The download now follows the saved configuration, as the DNS blocklists
  do, and Unbound only reloads the zones it has loaded.

## 0.24.0 - 2026-11-05

### Added
- **Web Filter** (Firewall > Web Filter) blocks site categories through the firewall's DNS resolver (Unbound
  RPZ), with different rules per network.
  - **Policies:** a policy gives one or more networks a set of blocked categories. VPN client networks can be
    policy networks too, and each network belongs to one policy.
  - **Categories:** 55 categories in groups (adult content, security threats, ways around the filter, social
    networks, entertainment, shopping and money, downloads and more), from the UT1 blacklists of Université
    Toulouse Capitole (CC BY-SA 4.0, updated daily) and the Block List Project. Adult content comes as a
    compact list and a very large full list, and the policy page estimates the resolver memory the chosen
    categories need.
  - **Safe Search:** each policy can force safe results on Google (also google.com.tr and other country
    domains), Bing and DuckDuckGo, and restricted mode on YouTube.
  - **Exceptions:** listed sites are never blocked by the web filter and take effect at once, with no
    Apply. The DNS blocklists still apply to them.
  - **Check a site:** shows which categories contain a name and which policies block it.
  - **Blocked report:** blocks per category, site and device for today, 7 or 30 days. It needs Web Activity,
    whose collector now also counts web filter and DNS blocklist blocks. Only administrators see the report,
    and viewing it is logged.
  - **Updates:** category lists update on a schedule (daily by default) and on demand, and a failed download
    keeps the previous list.

## 0.23.0 - 2026-11-05

### Changed
- **New dashboard:** every panel can be moved and resized. Customize lets you drag a panel by its title and
  resize it from its edges or corner on a 12-column grid. Each user has their own layout, saved at once with
  no Apply, and Reset layout brings back the default.
- **Dashboard > Add panels** (a full page) lists every panel, to add or remove. Panels:
  - System, WAN, CPU, Memory, Disk, Temperature, Connections, Blocked
  - Traffic, Protection, Interfaces, Services, DHCP, VPN connections
  - Top blocked sources, Top blocked ports, Recent changes
  - New: Intrusion detection, Gateways (latency, loss, failover), Bandwidth limits (limit and current rate),
    Backup and Web Activity. Backup and Web Activity are for administrators only, and viewing Web Activity
    on the dashboard is logged.
- Panel contents adapt to the panel size: long lists such as VPN connections scroll inside their panel, and
  the traffic graph fills its panel.
- **Notifications at the top right of every page:** a bell with the unread count, the latest events in a
  drop-down, and a short pop-up when a new event arrives. They replace the Alerts panel.
- **Update check icon** on the dashboard: it spins while checking, a click checks now, and it shows the
  result.
- The DHCP and VPN panels are separate. On phones the dashboard shows one column.
- gridstack 12.6.0 (MIT) ships with the panel. Nothing is loaded from the internet.

## 0.22.0 - 2026-11-05

### Added
- **Encrypted backups:** System > Backup can encrypt the downloaded backup with a password (AES-256-GCM, key
  from scrypt). An encrypted backup (.stbk) can also carry the **certificates and secrets** kept outside the
  configuration: OpenVPN CA and user certificates, WireGuard keys, notification secrets, the SNMP community,
  MCP tokens and the panel certificate. Restoring it on a new firewall brings back working VPN profiles.
- Restore asks for the password of an encrypted file and can put the certificates and secrets back. Files
  are only written to their known places.
- **Automatic backup to a server:** an encrypted backup is uploaded on a schedule over SFTP (NAS, Linux or
  Windows OpenSSH server).
  - The firewall uses its own SSH key, and the server's host key is recorded at the first connection.
  - Only the newest N backups of this firewall are kept on the server.
  - Test connection and Back up now buttons, and a last-backup status.
  - A failed backup is retried at the next hour and reported through Notifications.
  - It takes effect without Apply. The password stays in a root-only file and is never shown again.
- The stratum-fw package now depends on py312-cryptography.

## 0.21.1 - 2026-11-05

### Changed
- Intrusion Detection: each interface is now **Off**, **Watch** or **Block** on its own, as in pfSense. For
  example, the WAN can only raise alerts while the local networks block.
- With at least one blocking interface, one Suricata process inspects all watched ports through netmap, so the
  rules are loaded only once: blocking ports in IPS mode, watch-only ports in tap mode (every packet passes).
  VLANs on the same port share its mode.
- The alert list marks a packet as Blocked only on a blocking interface, and names netmap ports after their
  interfaces.
- Settings saved with 0.21.0 carry over: "Detect and block" becomes Block on every watched interface.

## 0.21.0 - 2026-11-05

### Added
- **Inline blocking (IPS)** in Services > Intrusion Detection: the mode "Detect and block" puts Suricata in the
  path of the packets (netmap with the host stack, as in OPNsense). The rules of the categories marked
  **Block** drop what they match; all other categories still only alert. Blocked packets show a "Blocked"
  badge in the alert list.
- Blocking categories take effect at once without a restart. Switching the mode needs Apply, with the usual
  automatic rollback if the firewall becomes unreachable.
- In blocking mode, VLAN and PPPoE interfaces are inspected on their physical port, and hardware offloading
  (TSO, LRO, checksums) is switched off. If Suricata stops, the ports fall back to normal forwarding (fail
  open).
- Apply checks that netmap is available before anything changes.

## 0.20.3 - 2026-11-05

### Changed
- Web Activity: a click anywhere on a device row opens the sites that device used, and a click on a site row
  opens the devices that used it. Ctrl / Cmd + click opens the page in a new tab.

## 0.20.2 - 2026-11-05

### Changed
- Web Activity names VPN clients: an OpenVPN address shows the user ("OpenVPN: name") and a WireGuard address
  the peer ("WireGuard: name"). Both are kept in the DHCP history too, so a VPN address used by different users
  over time stays apart.
- The device count sits next to the title.

## 0.20.1 - 2026-11-05

### Fixed
- Web Activity recorded nothing: syslogd writes only to log files that already exist, so the DNS query log
  was never started. Apply and the collector now create the file (root only) before syslogd reloads.

## 0.20.0 - 2026-11-05

### Added
- **Web Activity** (Diagnostics > Web Activity) shows which device looked up which sites, from the DNS
  queries the firewall's Unbound resolver answers. Each device, day and name is kept with a count and the
  first and last time.
- The Devices tab lists each address with its host name and MAC address, and opens a device page with the
  sites it used. The Sites tab lists each site with the devices that used it. Both tabs filter by period
  (today up to a year), network and search text.
- **DHCP history** records which device (MAC address, host name) held each address and when. It reads the
  DHCP leases and the ARP table, so devices with a fixed address are included. The history can be exported
  as CSV.
- **Send all DNS to the firewall** (optional): pf redirects DNS from the internal networks to the firewall,
  including queries aimed at 8.8.8.8 and the like. It also blocks DNS over TLS (port 853) and tells Firefox
  not to use its own DNS over HTTPS.
- Records are kept for 1 to 730 days (30 by default), in a root-only database on the firewall. The pages
  are open to administrators only, and every look at the data is written to the system log.
- The stratum-fw package now depends on py312-sqlite3.

## 0.19.0 - 2026-11-05

### Added
- **SNMP agent** (System > Settings > SNMP) for monitoring systems such as LibreNMS, Zabbix, PRTG, Observium or
  Cacti: SNMP v1 / v2c, read-only, with the interfaces and their 64-bit traffic counters (IF-MIB), CPU, memory,
  disks and processes (HOST-RESOURCES) and pf statistics. It uses FreeBSD's own bsnmpd.
- It answers only on the addresses of the chosen internal interfaces, never on a WAN, and pf lets queries in
  only from the allowed addresses. The community is stored root-only and never shown again; nothing can be
  changed over SNMP.
- The stratum-fw package now depends on FreeBSD-bsnmp, so updating installs the agent.

## 0.18.0 - 2026-11-05

### Added
- **Bandwidth limits** (Firewall > Shaper): a download and an upload limit for each internal network, shared
  by the whole network (for example 255 Mbit/s for the office VLAN) or for each device on its own (for
  example 20 Mbit/s per guest phone). Decimal values are allowed; an empty field means no limit in that
  direction.
- The limits use FreeBSD's dummynet directly from pf (no second firewall). The pipes are loaded before pf
  at every Apply and by FreeBSD at boot; an Apply that is not kept removes them again.

## 0.17.0 - 2026-11-05

### Added
- **Interface groups** (Interfaces > Groups): a group of interfaces, for example all VLANs or all WANs, gets
  its own tab on Firewall > Rules. Its rules apply to every member interface and are evaluated before each
  interface's own rules, as in pfSense and OPNsense. WAN members keep their reply-to.
- Groups can be renamed (their rules move with them) and deleted once they have no rules. When an interface is
  removed, it simply leaves its groups.
- The MCP tool firewall_rules lists group rules and the interfaces they apply to.

## 0.16.1 - 2026-11-05

### Added
- **WAN failover** (Interfaces > Gateways, shown with two or more WANs): when the gateway that carries the
  default route goes down, the default route moves at once to the best gateway that is up (lowest priority
  number). The preferred gateway takes over again only after it has been online for a set time (60 s by
  default), so a flapping line does not switch back and forth. The connections of the failed gateway can be
  closed so they reopen through the new one at once. Every switch is logged and reported.
- With two or more WANs, answers to connections that come in on a WAN (port forwards, management, pass rules)
  leave through that same WAN (reply-to), whatever the default route is. Static WANs use their gateway, PPPoE
  WANs their link. Systems with one WAN keep exactly the same firewall rules.

### Fixed
- After the update to 0.16.0 the gateway monitor started only with the next Apply or reboot, because the
  update tool of the previous version did not know it. The panel now starts it when it is enabled but not
  running.

## 0.16.0 - 2026-11-05

### Added
- **Gateways** (Interfaces > Gateways): every WAN-type interface has a gateway with live status (online,
  warning, down), latency, packet loss and the last hour as a small graph.
- A new gateway monitor service probes each gateway once per second from the WAN's own address, also when
  nobody has the panel open. A gateway is down when the packet loss or latency over the last 30 seconds
  reaches its limits (20 % and 500 ms by default, set per gateway), or when its interface has no link or
  address; half of a limit shows a warning.
- Per gateway: a description, a monitor address (for providers whose gateway does not answer pings; it is
  always reached through that gateway), the limits, and a priority for the WAN failover that follows in
  0.16.1.
- A gateway that goes down while its link is up, and its recovery, are reported by the notifications.

### Changed
- The dashboard's WAN panel and the MCP tool wan_status now use the gateway monitor (one probe per second
  instead of three every 30 seconds from the panel).

## 0.15.3 - 2026-11-05

### Fixed
- Intrusion detection on a WAN interface raised almost no alerts: the firewall's public address was not part
  of the protected networks (HOME_NET), so traffic from the internet to it did not match most rules. The WAN
  addresses are now included. When a PPPoE or DHCP address changes, the new address is taken over within
  five minutes and Suricata restarts; while a WAN is reconnecting, nothing changes.

## 0.15.2 - 2026-11-05

### Added
- Dashboard: the Protection card shows the intrusion alerts of the last 24 hours (high-severity ones in red)
  and the three most frequent rules, linked to the Alerts page.
- Notifications: a new event for high-severity intrusion alerts, by e-mail or Telegram. Each rule is reported
  at most once every 6 hours, disabled rules never. It can be switched off on System > Settings >
  Notifications like the other events, and the alerts appear in the dashboard's Alerts card.
- MCP: a new tool, ids_alerts, gives AI assistants the intrusion detection state, the last 24 hours in
  numbers, the most frequent rules and the latest alerts, filtered by severity or text.

## 0.15.1 - 2026-11-05

### Fixed
- Intrusion detection could not start on systems installed from the image: Suricata needs the netmap
  library, which the minimal base system did not include. The package now depends on it (FreeBSD-netmap),
  so updating installs it, and new installations include it. The pre-check had stopped the Apply, so no
  system was changed.

## 0.15.0 - 2026-11-05

### Added
- **Intrusion detection** (Services > Intrusion Detection) with Suricata 8 in IDS mode: the traffic of the
  chosen interfaces is compared with the ET Open rules and alerts are raised for malware calling home,
  exploits, scans, phishing, coin miners and more. Nothing is blocked yet; blocking (IPS) follows once the
  alerts have shown which rules fit the network.
- Rule categories in three groups, with a recommended selection (threats on, noisy policy and information
  rules off) and the number of rules in each category.
- Automatic rule updates on a schedule (daily by default), like the blocklists. A new rule set is downloaded
  only when it changed, and it is tested with Suricata before it is used. A failed download or test keeps
  the previous rules.
- Alerts page: newest first, with severity, rule, source, destination and interface, a search and a
  severity filter. A rule that alerts on normal traffic can be disabled with one click and enabled again
  on the Settings tab; the change takes effect at once, without Apply and without a gap in detection.
- Suricata runs supervised and is started again if it stops. Memory limits follow the installed memory.
  Its logs are rotated with the other logs, and failed rule downloads are reported by the notifications.

### Changed
- Opening the MCP address in a web browser now shows a short explanation instead of an empty error page.
- The stratum-fw package now depends on Suricata.

## 0.14.0 - 2026-11-04

### Added
- **MCP server** (Model Context Protocol, System > Settings > MCP): AI assistants such as Claude, ChatGPT,
  Gemini or DeepSeek (through an MCP client) can read the firewall's live state and answer questions like
  "what was blocked in the last hour?" or "which devices are on the guest network?". 14 read-only tools:
  system status, interfaces, WAN status, services, firewall log, blocked-traffic summary, firewall rules,
  NAT rules, DHCP leases, VPN sessions, alerts, configuration changes, blocklists and traffic statistics.
  Nothing can be changed through MCP.
- Access tokens for MCP, one per assistant or computer, optionally limited to given addresses. A token is
  shown once and stored only as a hash; last use, address and number of calls are shown, and a token can be
  revoked at any time. Wrong tokens count as failed sign-ins and block the address.
- Each tool can be switched off, so its data is never sent to an AI provider. Passwords, keys, tokens and
  VPN configurations are never returned.
- The panel certificate can be downloaded for MCP clients that must trust it.

## 0.13.2 - 2026-11-04

### Added
- Dashboard **Alerts**: the latest events (WAN down or up again, new WAN address, blocked sign-ins, failed
  applies, automatic rollbacks, available updates, full disk, high temperature, certificate and blocklist
  problems) with the time and whether each was sent by e-mail or Telegram. Events are now recorded even when
  no notification channel is set up; the last 100 are kept.
- Dashboard **DHCP**: per network, the devices with an active lease, how much of the address pool is in use
  (amber from 75 %, red from 90 %) and the number of static mappings.

## 0.13.1 - 2026-11-04

### Added
- Dashboard **WAN panel**: connection type, gateway, latency and packet loss to the gateway (measured every 30
  seconds, with a curve), how long the connection has been up, today's download and upload, and the live rate;
  latency to the internet (1.1.1.1) in the status strip.
- Dashboard **VPN connections**: every connected OpenVPN user and active WireGuard peer with the address it
  connects from, its VPN address, connection time or last handshake, and the data received and sent.
- Opening the dashboard checks for software updates (at most every 5 minutes), like pfSense, and shows the
  result as soon as it is there.

### Fixed
- Firewall log: on FreeBSD 15 every logged packet was given the name of the wrong rule (often "ipv6-off"),
  because pf now writes rule numbers as "3..1/0". The Firewall Log page, the dashboard and remote syslog
  show the right rule again; entries logged before the update keep their old names.
- Dashboard: the CPU tile no longer opens the traffic graphs; the live traffic under the chart uses the same
  measurement as the interface list.

## 0.13.0 - 2026-11-04

### Changed
- **New dashboard**:
  - Status strip: host name, version and update state, every WAN connection with its address and live
    download / upload, uptime, time of the last configuration change, firewall state.
  - Key figures: CPU with a 5-minute curve, memory, disk, temperature, connections against the state table
    limit, and packets blocked in the last hour with a curve; colours change at warning levels.
  - Traffic of the last hour per interface with average and peak.
  - Protection: IP and DNS blocklists, packets stopped by the IP blocklists, addresses blocked after failed
    sign-ins, OpenVPN users and WireGuard peers online, the rules that blocked most in the last hour.
  - Interfaces with their description as the name, status, link speed, address and live traffic; services
    with a running / stopped summary.
  - Top blocked sources and ports of the last hour, and the latest configuration changes (applied, kept,
    reverted, failed).
  - Works in the dark and light themes and on phones.

## 0.12.6 - 2026-11-04

### Added
- **System > Settings > Networking**: switch off hardware offload (LRO, TSO, checksum) on every physical port -
  set live without restarting the ports and kept after a reboot - with the current state per port; CPU power
  management (adaptive, maximum performance, economy); ARP logging and ARP entry lifetime; IPv6 status.
- **System > Settings > Tunables**: run-time system values (sysctl) that matter on a firewall, with the values
  pfSense uses as a recommendation and the current value of each, plus own run-time tunables. Values are set
  with Apply and kept after a reboot (/etc/sysctl.conf.local); a value set back to default gets the value it
  had before. Values Stratum FW manages itself cannot be changed here.
- All System > Settings tabs are now available.

### Changed
- An existing /etc/sysctl.conf.local is kept as /etc/sysctl.conf.local.stratum-orig; the file is now written
  from Settings > Tunables.

## 0.12.5 - 2026-11-04

### Added
- **Automatic blocklist updates on a schedule** (Firewall > Blocklists, IP and DNSBL): every hour, every 6 or
  12 hours, daily at a chosen hour, weekly on a chosen day, or off. The page shows the next automatic update. A
  missed update (firewall switched off) runs at the next hour, and after a failed update the next hour tries
  again. Schedule changes take effect at once, without Apply. Defaults keep the earlier rhythm (IP lists hourly,
  DNS lists daily at 03:00).

### Fixed
- The update log of the IP blocklists stayed hidden while an update ran (two elements on the page shared the
  same id).

## 0.12.4 - 2026-11-04

### Added
- **System > Settings > Notifications**: messages from the firewall by **Telegram** (bot) and **e-mail**
  (SMTP with STARTTLS or TLS), each with a test button that uses the values on the page.
  - Events, each can be switched off: software update available, applying the configuration failed, changes
    reverted automatically because they were not kept in time, WAN connection down / up again / new address,
    an address blocked after failed sign-ins, panel certificate expiring, IP or DNS blocklist downloads failing,
    disk almost full and CPU temperature high (adjustable thresholds).
  - Failed applies, automatic rollbacks and blocked sign-ins are reported at once; the rest is checked every 5
    minutes. The same problem is repeated only after a pause.
  - The bot token and the mail password are stored on the firewall only (root-only files) and never shown
    again. Notification settings take effect at once, without Apply.

## 0.12.3 - 2026-11-04

### Added
- **System > Settings > Logging**:
  - Firewall log rotation: file size and number of old files kept; current size of the firewall, system, DHCP/DNS
    and sign-in logs and the free space for logs.
  - **Remote syslog**: up to two servers (for example a NAS), each with its own choice of logs: system, sign-ins
    (panel, SSH, VPN), the firewall log (one readable line per packet, tag `filterlog`) and DHCP/DNS. Sent over
    UDP by the system's syslogd; the local logs stay as they are.
  - **Send test message** checks that a server receives syslog before anything is applied.

### Changed
- Rotation of the firewall and DHCP/DNS logs is generated from the settings (the defaults are unchanged).
- Software updates restart the firewall log and traffic collectors, so they run the new version at once.

## 0.12.2 - 2026-11-03

### Added
- **System > Settings > Firewall & NAT**:
  - Blocked connections dropped silently or rejected; logging of the default block and of broadcast noise.
  - Bogon and private network blocking and ping on the WAN address (until now only in the configuration file).
  - State table size with a suggestion for the installed memory and the current usage, idle-connection timeouts
    (normal, high latency, conservative, aggressive), SYN flood protection.
  - Packet normalisation: random IP ID, clearing the don't-fragment bit.
  - **NAT reflection**: local devices reach a port forward through the public address. The redirected traffic
    is still filtered by the rules of the device's own interface.
  - Static source ports for automatic outbound NAT.
  - The defaults keep the generated pf configuration of earlier versions unchanged.

### Changed
- Settings the panel uses on its own (session timeout, sign-in notice, sign-in protection) no longer show the
  "Apply changes" bar, and Discard keeps them.

## 0.12.1 - 2026-11-03

### Fixed
- Clicking Apply could start the same apply twice: the apply bar's periodic refresh redrew an active Apply
  button while the first apply was still running, and the second one ran again right after Keep, asking to keep
  the same changes a second time. The bar now stays busy until the action has finished, and only one apply,
  confirm or rollback can run at a time (panel, console and rollback timer).
- A WAN port forward on a management port (for example 443) no longer blocks saving any configuration. The
  forwarded port is left out of the WAN management rule (pf sends it to the forwarded host anyway) and Admin
  Access shows a notice.

## 0.12.0 - 2026-11-03

### Added
- **System > Settings** with tabs, replacing System > General. More tabs (Firewall & NAT, Logging,
  Notifications, Networking, Tunables) follow in the next releases.
- **General**: hostname, local domain, time zone, and a sign-in notice shown on the sign-in page (for example a
  legal notice).
- **Admin Access**:
  - Web panel port and the HTTP-to-HTTPS redirect, session timeout.
  - Who may manage the firewall: all internal networks (firewall rules decide) or only selected interfaces;
    anti-lockout rule on LAN.
  - Access from WAN (until now only in the console menu), with a list of allowed source addresses.
  - Sign-in protection with adjustable attempts, period and block time, a list of blocked addresses and an
    Unblock button.
  - SSH: on or off, port, password or key-only sign-in, root's authorised public keys.
  - Saving is refused when the new settings would lock out the address you are connected from. nginx and sshd
    check the new settings before Apply; when the panel moves to another port, the apply bar links to the new
    address.
- Console menu 6) **Management access**: shows the current settings, opens or closes WAN access, and resets
  management access to the defaults.

### Changed
- The anti-lockout and WAN management rules follow the configured panel and SSH ports.
- Existing SSH keys of root are taken over by the panel on the first save after the update.

## 0.11.0 - 2026-11-03

### Added
- **Certificates** (System > Certificates): manage the TLS certificate of the web panel.
  - See the active certificate: names, issuer, expiry date with days left, key type and the SHA-256
    fingerprint to compare with the browser.
  - Install your own certificate (for example from a company CA), with intermediate certificates in the same
    file. It is checked before use: the key must match and have no passphrase, the certificate must be valid
    now, and nginx must accept it.
  - Create a new self-signed certificate for the host names and addresses the panel is opened with.
  - The previous certificate is kept and can be restored from the page or with `stratum-cert restore` on the
    console. A new certificate takes effect at once, without Apply and without dropping open connections.
- Alert for administrators when a CA-issued panel certificate expires within 21 days.
- `stratum-cert` command: `show`, `selfsigned`, `install`, `restore`.

## 0.10.0 - 2026-11-03

### Security
- **IPv6 safety baseline**: IPv6 is not supported yet, and now it is guaranteed to stay off - every IPv6 packet
  is dropped before any pass rule (in and out, not logged), IPv6 stays disabled on all interfaces and is never
  forwarded. An ISP that starts offering IPv6 can no longer open a path around the IPv4 rules.

### Added
- IPv6 design and release plan (`docs/ipv6.md`): WAN IPv6 with DHCPv6 prefix delegation first, then IPv6 for
  internal networks and firewall rules, services, and VPNs.

## 0.9.1 - 2026-11-03

### Changed
- When an Apply fails, the apply bar now says why: each failed check with its message (for example a pf syntax
  error), with a link to the full output under System Logs > Configuration. Failures are also written to the
  system log.
- `stratum-update run` on an up-to-date system reports "nothing to install" instead of an error.

## 0.9.0 - 2026-11-03

### Added
- **IP blocklists** (Firewall > Blocklists > IP): block known-bad addresses with pf.
  - Catalogue of 63 maintained IPv4 feeds derived from pfBlockerNG (PRI1-PRI5, Scanners, TOR, Mail, DoH, VPN,
    Proxy and more); Spamhaus DROP, Abuse.ch Feodo Tracker and Emerging Threats are recommended and preselected.
  - Direction: incoming from the internet, outgoing from local networks, or both. Incoming connections are
    dropped; outgoing ones are rejected so devices fail fast.
  - Own allow and block lists and custom list URLs. An allowed address inside a blocked network stays reachable.
  - Hourly updates without Apply (the pf table is replaced live), live progress bar and update log, blocked packet
    counters, and "Check an address" to see which list contains an IP.
  - Safety: private and reserved ranges and networks larger than /8 are never blocked, whatever a list contains;
    the firewall's DNS, update and package servers are always allowed.
- **Installation media in two variants**: `stratum-fw-v0.9.0-vga.iso` (monitor and keyboard) and
  `stratum-fw-v0.9.0-serial.iso` (serial console, 115200 8N1). Both are hybrid images for CD and USB sticks, and
  the installed system keeps the console of the media it was installed from.

## 0.8.0 - 2026-11-03

### Added
- **WireGuard** (VPN > WireGuard): remote access with WireGuard, built into FreeBSD - no extra packages.
  - Server settings: port, listening WAN, tunnel network, MTU, external address (detected automatically).
  - Choose exactly which LANs and VLANs peers may reach, plus extra networks; optional full tunnel and
    peer-to-peer traffic.
  - Peers (one per device) with key pairs generated on the firewall and preshared keys: the configuration is
    shown as a QR code for the WireGuard app or downloaded as a `.conf` file. Devices with their own keys are
    supported too.
  - Live status per peer: connected, endpoint, last handshake, received and sent data.
  - Adding or removing a peer does not disconnect the others.
- Private keys are kept outside the configuration file (root-only files); peer configurations are shown to
  administrators only.

## 0.7.3 - 2026-11-02

### Added
- **OpenVPN advanced settings**: UDP or TCP, listening WAN, which LANs and VLANs VPN clients may reach (per
  interface) and extra networks, client-to-client traffic, several devices per user, maximum connections, DNS
  servers and domains for clients, data ciphers, authentication digest, minimum TLS version, key renegotiation,
  keepalive, MTU/MSS, log level, and certificate-only login.
- **Fixed VPN address per user** (System > Users).
- The panel tells you when connection settings change and the users' profiles must be downloaded again.

### Changed
- VPN access checkboxes on the OpenVPN page take effect immediately; the Save button sits under the settings.

## 0.7.2 - 2026-11-01

### Changed
- System > Users: OpenVPN access shown in its own VPN column.

## 0.7.1 - 2026-11-01

### Added
- **VPN-only accounts**: users with OpenVPN access but no web panel sign-in, managed on System > Users.
- Users list: last VPN login and failed VPN password attempts; download the `.ovpn` profile from the list.

### Changed
- Removing VPN access, disabling or deleting a user revokes the user's certificate immediately.
- OpenVPN profiles no longer use the deprecated `persist-key` option (OpenVPN 2.7).

## 0.7.0 - 2026-11-01

### Added
- **OpenVPN remote access** (VPN > OpenVPN).
  - Built-in certificate authority (elliptic-curve keys, revocation list, tls-crypt).
  - Login with the user's certificate and password; the certificate must belong to the same user.
  - Per-user `.ovpn` profiles with everything embedded (administrators only), certificate revocation, list of
    connected clients.
  - Firewall and NAT rules and DNS for VPN clients are created automatically.

## 0.6.13 - 0.6.19 - 2026-10-31

### Added
- **Unbound DNS resolver** (Services > DNS): validating resolver with DNSSEC, forwarder or full-recursion mode;
  DHCP client names keep resolving. dnsmasq stays available and the switch between them is safe in both
  directions.
- **DNS blocklists** (Firewall > Blocklists > DNSBL), pfBlockerNG-style: catalogue derived from pfBlockerNG plus
  the HaGeZi lists, recommended defaults, own allow and block lists, custom lists, "Check a domain", nightly
  updates, and an update screen with a percentage bar, current step and live log.
- **Dashboard**: update badge next to the version, live uptime, CPU temperature, PPPoE session address and a
  traffic chart for the last hour.

### Fixed
- DNS blocklists: links in list comments are no longer treated as entries (popular sites such as github.com
  were blocked by some lists); list sources, the update server and shared hosting platforms are never blocked.
- Applying the configuration with DNS blocklists enabled failed on 0.6.15.
- The DNSSEC root trust anchor is created before the Unbound configuration is checked.

## 0.6.6 - 0.6.12 - 2026-10-31

### Added
- **Offline updates**: download a signed update file (`.sfu`) and upload it on System > Update - signature and
  checksum verification with a progress bar, then the same installation steps as an online update.
- The newest 5 boot environments are kept after every update; older ones are removed automatically.

### Fixed
- Booting an earlier boot environment works (installer and updater set the correct ZFS properties; existing
  installations are repaired automatically).
- Fresh installations report their version correctly (package database schema), so updates are offered.
- The online check fails fast without internet, and an interrupted package download can no longer hang the
  update.

## 0.6.1 - 0.6.5 - 2026-10-31

### Added
- Update progress: percentage bar, step checklist with times, in-progress banner, and a "restarting" page while
  the panel restarts.
- System alerts (IP forwarding off, update available) and an own account page with password change.

### Fixed
- IP forwarding always follows the configuration after apply, rollback and service starts.
- The web panel starts again by itself after an update.

## 0.6.0 - 2026-10-31

### Added
- **Users and roles** (System > Users): several accounts, administrator / operator / read-only roles, enable and
  disable, last login and failed attempts; sessions end when a password changes or an account is disabled.
- **General settings** (System > General): hostname, local domain, idle session timeout.
- **Light theme** and follow-the-system mode, chosen per user.
- **Backup and restore** (System > Backup): download the configuration (optionally with users), verified restore
  as pending changes, configuration history with differences.
- **Signed software updates** (System > Update) from update.stratumfw.com: signature-checked repository, a backup
  and a new ZFS boot environment before every update, live progress, rollback to the previous boot environment,
  daily update check.
- Branded boot menu.

## 0.5.0 - 2026-10-30

### Added
- **Firewall Log**: live view with filters and rule names.
- **System Logs**: system, DHCP/DNS, PPPoE, NTP, authentication, panel and configuration logs.
- **Ping, Traceroute and DNS lookup**, and the **pf state table** with the option to kill states.
- **Traffic Graphs** for every interface (last hour, 24 hours, 30 days).

### Changed
- Broadcast and multicast noise is blocked without filling the log (logging can be turned on).

## 0.4.0 - 2026-10-30

### Added
- **DHCP Server**: settings per interface, static mappings, active leases with "make static".
- **DNS Resolver**: local domain, upstream servers, host and domain overrides.
- **NTP**: time servers, time zone, optional time service for internal networks.
- Time zone question in the console setup wizard.

## 0.3.0 - 2026-10-30

### Added
- **Interface assignments**: map ports to WAN, LAN and additional (OPT) interfaces; OPT interfaces can be WAN or
  LAN type.
- Interface settings: static, DHCP or none, gateway, MTU.
- **PPPoE** on every WAN-type interface (the password is never shown again).
- **VLANs** (802.1Q), assignable as WAN or LAN.

### Changed
- An interface's description is shown as its name everywhere, with the role below it.

## 0.2.0 - 2026-10-30

### Added
- **Firewall rules** per interface with system rules shown, hit counters, drag-and-drop order, on/off switch.
- **Aliases** for hosts, networks and ports.
- **NAT**: port forwards (with automatic pass rules and hit counters) and outbound NAT modes with manual rules.
- Anti-lockout rule, bogon and private network blocking on WAN.
- **Safe apply**: every change is applied with an automatic rollback unless it is confirmed in time.

## 0.1.1 - 2026-10-30

### Changed
- Management access from WAN is closed by default (can be opened in the setup wizard or console menu).
- Overlapping interface networks are refused.

### Fixed
- Console selection on UEFI systems; serial console with both UEFI and BIOS.

## 0.1.0 - 2026-10-29

First release.

- FreeBSD-based firewall with a web panel (HTTPS) and a dashboard.
- One central configuration file, applied with automatic rollback.
- Console menu and first-boot setup wizard.
- Installer ISO: GPT for BIOS and UEFI, ZFS, fully offline installation.
