# System Requirements

## Software

| Requirement | Detail |
|---|---|
| Operating system | Windows 10 or Windows 11. The `FSX` and `P3D` builds are 32-bit (x86); `FS2024`, `FS2020`, `XPLANE` and `CONSOLE` are 64-bit (x64). |
| .NET runtime | **.NET Desktop Runtime 8.0** (x64, or x86 for the FSX/P3D build). It is **not** bundled with JoinFS. Download it from <https://dotnet.microsoft.com/en-us/download/dotnet/8.0> and choose **".NET Desktop Runtime"** — *not* the ASP.NET Core or the plain ".NET Runtime" package. |
| SimConnect | For FSX / Prepar3D only: the SimConnect SDK for your simulator version must be installed. |
| Correct build | Install the package that matches your simulator: `JoinFS-FS2024`, `JoinFS-FS2020`, `JoinFS-FSX`, `JoinFS-P3D`, or `JoinFS-XPLANE`. |
| Permissions | JoinFS does **not** need to run as Administrator. It does need to be allowed through your firewall (see below). |

To confirm the runtime is present, open PowerShell and run:

```powershell
dotnet --list-runtimes
```

You should see a line beginning `Microsoft.WindowsDesktop.App 8.0.` — if not, install the Desktop
Runtime above.

Hardware needs are minimal: any PC that runs your simulator vastly exceeds what JoinFS itself needs.

## Network

JoinFS is peer-to-peer. There is **no central server** that owns the public hub list — JoinFS
downloads a small built-in **seed list** over HTTPS and then discovers the rest of the hubs by
querying them over UDP.

All of the data files JoinFS keeps up to date from its GitHub repository (seed hubs, ban list,
model/type classifiers, add-on lists, banned-model list) are fetched through the **jsDelivr CDN**
(`cdn.jsdelivr.net`) — first from the main repository, then from the `joeherwig/JoinFS` fork, and
for the seed hub list and ban list a Google Drive copy as a last resort.

### Outbound connections JoinFS needs

| Purpose | Protocol / port | Destination |
|---|---|---|
| Seed hub list, ban list, model/add-on data files | TCP 443 (HTTPS) | `cdn.jsdelivr.net` |
| Seed hub list / ban list last-resort fallback | TCP 443 (HTTPS) | `drive.google.com` / `*.googleusercontent.com` |
| Public-IP lookup | TCP 443 (HTTPS) | `checkip.amazonaws.com`, fallback `ipinfo.io` |
| **Hub discovery and all session traffic** | **UDP 6112** outbound, to arbitrary internet hosts | the seed hubs and every hub/peer they report |
| SimBrief import (optional) | TCP 443 (HTTPS) | `www.simbrief.com` |
| Update / manual download (optional) | TCP 443 (HTTPS) | `github.com`, `joinfs.net` |
| DNS | UDP 53 | your configured DNS server |

The **UDP 6112** flow is what fills the hub list. JoinFS sends a status request to each seed hub and
the hub replies on that same flow, so **you do not need to forward or open any inbound port on your
router just to see the hub list.** (Forwarding UDP 6112 to your PC only helps when you *host* a
session behind a strict NAT.)

The local UDP port defaults to **6112**; change it in **Settings → Local Port** if it clashes with
something else. The log file name tells you which port is in use (`log-6112.txt`).

### DNS and proxy

JoinFS resolves names with the **operating-system resolver** and uses the **system (Windows) proxy**
settings — *not* your browser's own proxy or "Secure DNS / DNS-over-HTTPS" setting. A browser can
therefore succeed while JoinFS fails if the browser has its own DoH or proxy configured.

### Firewall

- **Windows Defender Firewall** allows all outbound traffic by default, so a default install works.
  What breaks it: a leftover **Block** rule for `JoinFS*.exe` (created if you clicked *Cancel* on the
  first-run firewall prompt), or a hardened policy where outbound is blocked by default
  (managed/corporate machines).
- An **inbound Allow** rule for `JoinFS*.exe` (UDP, any local port) is recommended — later hub
  "here are other hubs" packets can arrive from hosts you did not directly contact.
- **Third-party security suites** (ESET, Norton, Bitdefender, Kaspersky, Avast, Comodo, GlassWire,
  …) have their own application firewall that must also allow `JoinFS*.exe`.

### Router / ISP

- Home routers normally place no restriction on outbound UDP. Interference comes from strict
  "SPI firewall / gaming mode", parental-control or "block peer-to-peer" features, and guest
  networks.
- **CGNAT / Double-NAT** (common on mobile/4G/5G, Starlink, some fibre) does **not** stop you
  seeing or joining hubs; it only limits hosting.
- **Corporate / hotel / campus / captive-portal Wi-Fi** frequently blocks arbitrary outbound UDP
  or forces an HTTPS proxy — the most common real cause of an empty hub list.

---

If your installation is fine but the hub list stays empty, work through
[Public Hub List Troubleshooting](Public-Hub-List-Troubleshooting).
