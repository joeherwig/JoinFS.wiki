# Public Hub List Troubleshooting

If JoinFS installed and starts fine but the **hub list is always empty** (the *Hubs* window shows
nothing, or only hubs you added by hand), this page finds the blockage. Most steps can be checked
**without JoinFS**, using only a browser and Windows built-in tools.

See [System Requirements](System-Requirements) first for the runtime and the list of endpoints
JoinFS contacts.

## How the hub list is built

JoinFS is peer-to-peer; there is no central hub server.

1. **At startup** JoinFS downloads a **seed list** over HTTPS — a short plain-text list of hub IP
   addresses. It is fetched through the **jsDelivr CDN** (`cdn.jsdelivr.net`), trying the main
   repository first and then the `joeherwig/JoinFS` fork, with a Google Drive copy as a last resort:
   - <https://cdn.jsdelivr.net/gh/tuduce/JoinFS@main/JoinFS/util/seedhubs.txt>
   - <https://cdn.jsdelivr.net/gh/joeherwig/JoinFS@main/JoinFS/util/seedhubs.txt>
   - `https://drive.google.com/uc?export=download&id=0Byn9605PQfMecnhwdUtITi1yYlk`

   If all of them fail, JoinFS starts with no seeds.
2. It opens a **UDP socket on port 6112** (default) and sends a status request to each seed hub.
3. Each hub replies over UDP with its details (name, users, aircraft, event, VOIP…), and
   periodically also sends a **list of other hubs it knows about**. The list grows from there by
   gossip.
4. Results appear in the *Hubs* window and are cached to `hubs.dat` in `%LocalAppData%\JoinFS`. A
   hub silent for 5 minutes is shown offline; unseen for 7 days it is dropped from the cache.

So an empty list means one of:

- the seed download failed **and** there is no usable cache, or
- seeds were loaded but no UDP replies come back (outbound UDP blocked, or the seeds are down), or
- HTTPS/TLS is failing (clock skew or interception), or
- a proxy / VPN / ISP / firewall is filtering the traffic, or
- JoinFS cannot bind its local UDP port.

## Step-by-step diagnosis

Do the steps **in order**. Each says what a *pass* looks like — stop at the first failure, apply its
fix, then re-test JoinFS. Open **PowerShell** (Start → type *PowerShell* → Enter) for the commands;
none of them change anything.

### Step 0 — Collect the basics

1. `winver` — note the Windows version.
2. Which JoinFS build you installed (FS2024 / FS2020 / FSX / P3D / XPLANE).
3. Are you on a VPN, corporate network, hotel/public Wi-Fi, or mobile hotspot? Note it.
4. In JoinFS open **View → Monitor** and leave it open while testing — it shows in real time what
   JoinFS is doing.

### Step 1 — .NET Desktop Runtime

```powershell
dotnet --list-runtimes
```

**Pass:** a line `Microsoft.WindowsDesktop.App 8.0.x ...`. Otherwise install the **.NET Desktop
Runtime 8.0** from <https://dotnet.microsoft.com/en-us/download/dotnet/8.0> and restart.

### Step 2 — System clock

HTTPS fails silently if the clock is off by more than a few minutes.

```powershell
Get-Date
w32tm /resync
```

**Pass:** date, time **and time zone** correct. Fix via *Settings → Time & language → Date & time →
Sync now*.

### Step 3 — DNS resolution (independent of JoinFS)

```powershell
Resolve-DnsName cdn.jsdelivr.net
Resolve-DnsName checkip.amazonaws.com
```

**Pass:** each returns one or more IP addresses.

If it **fails**, test against a public resolver:

```powershell
Resolve-DnsName cdn.jsdelivr.net -Server 1.1.1.1
```

- Works with `-Server 1.1.1.1` but not without → your router/ISP DNS is the problem. Set your
  adapter's DNS servers to `1.1.1.1` and `8.8.8.8` (*Settings → Network & internet → your adapter →
  DNS server assignment → Manual*).
- Fails even with `-Server 1.1.1.1` → outbound **UDP 53 is blocked** on this network (see Step 6/7,
  or Step 9).
- Also check `C:\Windows\System32\drivers\etc\hosts` for stale `jsdelivr` / `github` lines and
  remove them.

### Step 4 — HTTPS to the seed-list host (independent of JoinFS)

**4a. Browser** — open (mind the `.txt` extension):

```text
https://cdn.jsdelivr.net/gh/tuduce/JoinFS@main/JoinFS/util/seedhubs.txt
```

**Pass:** a short list of IP addresses, one per line. (A 404 almost always means a typo in the URL —
e.g. `.tx` instead of `.txt`.)

**4b. PowerShell** — this uses the same HTTP stack and system-proxy behaviour as JoinFS:

```powershell
Invoke-RestMethod https://cdn.jsdelivr.net/gh/tuduce/JoinFS@main/JoinFS/util/seedhubs.txt
Invoke-RestMethod https://cdn.jsdelivr.net/gh/joeherwig/JoinFS@main/JoinFS/util/seedhubs.txt
Invoke-RestMethod https://checkip.amazonaws.com/
```

**Pass:** the first two print the IP list; the third prints your public IPv4 address.

Interpretation:

- **Browser works, PowerShell fails** → JoinFS will fail too. Usually a proxy only the browser knows
  about, or a per-app firewall block. Reveal the proxy JoinFS will use:

  ```powershell
  [System.Net.WebRequest]::GetSystemWebProxy().GetProxy('https://cdn.jsdelivr.net')
  netsh winhttp show proxy
  ```

  If a proxy is required, import the system one (PowerShell as Administrator):
  `netsh winhttp import proxy source=ie`.
- **Both fail with a certificate / TLS error** (run
  `curl.exe -v https://cdn.jsdelivr.net/gh/tuduce/JoinFS@main/JoinFS/util/seedhubs.txt`
  to see it) → HTTPS interception by a corporate proxy or security suite, or clock skew (Step 2).
- **Both time out** → the host or TCP 443 is blocked here (Step 6/7, or Step 9).

### Step 5 — Reach the seed hubs (independent of JoinFS)

Take the current seed IPs from the URL in Step 4a (they change over time; roughly seven at any
time). The examples below use `203.0.113.10` as a placeholder — substitute a real seed IP.

**5a. Route / reachability**

```powershell
Test-NetConnection 203.0.113.10 -InformationLevel Detailed
tracert -d -h 20 203.0.113.10
```

`Test-NetConnection` here only proves ICMP/route (it can't test UDP); some hubs don't answer ping,
so a failed ping alone isn't conclusive. `tracert` shows how far packets get.

**5b. Outbound UDP — the key test**

First prove outbound UDP works at all (DNS over UDP 53):

```powershell
Resolve-DnsName example.com -Server 8.8.8.8
```

**Pass:** returns addresses → outbound UDP (port 53 at least) is allowed.

*Optional, needs a tool:* to test port 6112 specifically, install **Nmap** (includes `ncat`) from
<https://nmap.org/download.html>, then:

```powershell
ncat -u -v -w 3 203.0.113.10 6112
nmap -sU -p 6112 203.0.113.10
```

- `nmap` showing `open|filtered` for one seed but a response for another usually just means the
  first seed is offline.
- **All** seeds `filtered` with no response while Step 5b passed → outbound UDP to high ports is
  blocked on this network (firewall / router / ISP). This is the classic cause of an empty hub
  list on corporate/hotel/mobile networks.

**5c. No-install definitive check:** in JoinFS, open the *Hubs* window (or the **Join** box on the
main window) and enter a seed IP directly, e.g. `203.0.113.10`. If you **can** join it, your UDP
path is fine and the problem was only the seed download or discovery timing (Steps 8/10). If you
**cannot**, UDP 6112 is blocked somewhere (Steps 6/7/9).

### Step 6 — Windows Defender Firewall

```powershell
Get-NetFirewallProfile | Select-Object Name,Enabled,DefaultInboundAction,DefaultOutboundAction
Get-NetFirewallRule -DisplayName "*JoinFS*" | Select-Object DisplayName,Direction,Action,Enabled,Profile
Get-NetConnectionProfile
```

**Pass:** `DefaultOutboundAction` is `Allow` or `NotConfigured`, **no** JoinFS rule has
`Action = Block`, and the active network profile is the one your allow-rules target.

Fixes:

- **Delete any Block rule** for JoinFS: *Windows Security → Firewall & network protection → Advanced
  settings → Inbound/Outbound Rules*, remove `JoinFS*` Block entries. Then *Firewall & network
  protection → Allow an app through firewall* and tick JoinFS for **Private** and **Public**.
- **If outbound is blocked by default**, add rules (PowerShell as Administrator; fix the exe path):

  ```powershell
  $exe = "C:\Program Files\JoinFS\JoinFS-FS2024.exe"
  New-NetFirewallRule -DisplayName "JoinFS UDP Out" -Direction Outbound -Program $exe -Protocol UDP -Action Allow
  New-NetFirewallRule -DisplayName "JoinFS UDP In"  -Direction Inbound  -Program $exe -Protocol UDP -Action Allow
  ```

### Step 7 — Security software, VPN, router

- **Security suite:** in its firewall / application-control panel, set `JoinFS*.exe` to *Allow* /
  *Trusted*. Temporarily disabling the suite is a valid test — if the list fills up, add the
  exception and re-enable it.
- **VPN:** disconnect it and restart JoinFS. Many VPNs block P2P UDP or LAN discovery.
- **Router:** look for *SPI firewall* strict mode, *DoS protection*, *parental controls*,
  *"block P2P / gaming"*, or a guest SSID — relax or move off it.
- Make sure you are not on a **captive-portal** network that never fully authenticated.

### Step 8 — Rule out a stale cache

```powershell
explorer "$env:LOCALAPPDATA\JoinFS"
```

1. Close JoinFS.
2. Rename or delete **`hubs.dat`** in that folder.
3. Start JoinFS and watch **View → Monitor**. Within ~30 s you want:
   - `Downloaded JoinFS/util/seedhubs.txt from https://cdn.jsdelivr.net/...`
   - then `Saved N hub(s)` with `N > 0` as hubs answer.

   `Could not download JoinFS/util/seedhubs.txt from any source` → back to Step 3/4.
   `Invalid hub list version. Recreating the hub list.` is harmless.

### Step 9 — Test on a different network

Connect the PC to a **phone hotspot** (or any unrelated network) and restart JoinFS.

- **List fills up** → your normal network / ISP is filtering (UDP 6112, the HTTPS host, or DNS).
  Take the Step 3/6/7 fixes back to that network, or contact its administrator.
- **Still empty** → the problem is local to the PC (Steps 1, 2, 5c, 6, 7).

### Step 10 — Read the log

```powershell
notepad "$env:LOCALAPPDATA\JoinFS\log-6112.txt"
```

(Use your port number if not 6112; `log-6112-previous.txt` is the previous run.)

| Log text | Meaning |
|---|---|
| `Downloaded JoinFS/util/seedhubs.txt from https://cdn.jsdelivr.net/…` | HTTPS + DNS to the CDN work and the seed list was retrieved. The URL shows which source answered (main repo, fork, or Google Drive). |
| `Could not download JoinFS/util/seedhubs.txt from any source:` followed by one line per URL with the error | Every mirror **and** the Google Drive fallback failed — the reasons (name resolution, timeout, TLS, proxy 407) are listed. Go to Step 3/4. |
| `Error downloading IP address …` | The public-IP lookup (`checkip.amazonaws.com`) failed; often appears alongside a genuine connectivity problem. |
| `Loaded N hub(s)` | Hubs read from the `hubs.dat` cache at startup. |
| `Saved N hub(s)` | Hubs currently known and written back — `N > 0` means discovery works. |
| `… port=6112` next to a socket error | JoinFS couldn't bind UDP 6112 (another program has it, or a VPN/driver holds it). Change **Settings → Local Port** to e.g. 6113 and restart. |

### Step 11 — What to report if still stuck

Post on the JoinFS support channel with:

- output of `dotnet --list-runtimes`
- result of Step 4b (both `Invoke-RestMethod` lines)
- result of Step 5c (could you join a seed IP by hand?)
- whether Step 9 (hotspot) worked
- the `log-6112.txt` file
- your network type (home / corporate / hotel / mobile / VPN)

## Quick reference — firewall / network allow-list

| Direction | Protocol | Port | Remote | For |
|---|---|---|---|---|
| Outbound | TCP | 443 | `cdn.jsdelivr.net`, `drive.google.com`, `checkip.amazonaws.com`, `ipinfo.io` | seed list, ban list, model/add-on data, public-IP lookup |
| Outbound | UDP | 6112 | any | hub discovery + all session traffic |
| Inbound | UDP | 6112 (local) | any | hub gossip replies; hosting a session |
| Outbound | UDP | 53 | your DNS server | name resolution |

Application to allow in every firewall / security product: **`JoinFS-<SIM>.exe`** (e.g.
`JoinFS-FS2024.exe`) in your JoinFS install folder.
