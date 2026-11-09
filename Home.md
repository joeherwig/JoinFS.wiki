Welcome to the JoinFS wiki!

## Getting Started

The initial configuration process:

1. Download the JoinFS build that matches your simulator (`FS2024`, `FS2020`, `FSX`, `P3D`, or `X-Plane`) from the [Releases](https://github.com/tuduce/JoinFS/releases) page, and run the installer.
2. Start JoinFS. On first launch, it automatically tries to detect your simulator's aircraft/content folder on its own (MSFS's `UserCfg.opt`, the FSX/Prepar3D registry, or X-Plane's install-location file) — in most cases you won't need to point it at anything yourself.
3. A one-time setup dialog appears:
   - Fill in your **Nickname** — this identifies you as the pilot on the public map and in EuroScope, for instance.
   - If you like, add your **SimBrief username** so your flight plan is loaded automatically every time you start JoinFS (see [Flight Plan & SimBrief Import](Flight-Plan-and-SimBrief) for details).
   - If JoinFS couldn't auto-detect your simulator folder, a folder picker also appears here — browse to it manually.
4. Click **OK**.
5. In the hub list, double click the public hub you want to join - or select (click to highlight) it, when selected, right-click it, and choose **Join**. If you want to run a peer-to-peer session you can just close that dialog and proceed with the p2p connection. If the hub list stays empty, see [Troubleshooting - Public Hub List](Troubleshooting-Public-Hub-List).

## Pages

- [Smart Model Matching](Model-Matching-Smart) — the default matcher of newer versions: order of decisions, how wrong type tags and family names (B747, B787 ...) are repaired, why official ICAO designators always rule, `--classicmatching`, and how to add or correct aircraft yourself with `aircraft-specs.user.json` (no rebuild).
- [Model Matching](Model-Matching) — how JoinFS matches remote/recorded aircraft to installed models, what matching can and can't know about self-reported aircraft data, the attributes used and the Explain Match dialog, and a known pitfall with duplicate model-scan folders (e.g. MSFS Addon Linker) that can cause an installed aircraft to fail to render. Per-simulator details: [MSFS2024](Model-Matching-MSFS2024), [MSFS2020](Model-Matching-MSFS2020), [FSX](Model-Matching-FSX), [Prepar3D](Model-Matching-Prepar3D), [X-Plane](Model-Matching-XPlane). See also: [Banned Models](Banned-Models) — how `bannedModels.txt` excludes non-flyable scenery props/static liveries from your model set, where it's stored, and how to customize it.
- [Aircraft List: Why Is an Aircraft Red (or Orange) and Not Rendered?](Aircraft-List-Colours) — what the green/orange/red Distance cell means, why the simulator can refuse to create an aircraft (menu/loading, stale model cache, duplicate scan folders), the automatic retry, and what to check.
- [Coms Webhook & WebSocket Feed](Coms-Webhook) — broadcasting live aircraft telemetry over WebSocket and notifying a webhook on COM1/COM2 changes (e.g. for TeamSpeak/Discord channel switching), the command-line flags that enable it, and the JSON payload shapes.
- [Helicopters/Aircraft Sinking Through Elevated Platforms](Elevated-Platform-Landing) — why aircraft on rooftop helipads, ship decks, or other elevated platforms can appear to sink through them for other pilots, what "Elevation Correction" does, and the elevated-platform recognition flags that fix it.
- [Flight Plan & SimBrief Import](Flight-Plan-and-SimBrief) — the main-screen flight-plan/SimBrief buttons, saving your SimBrief username once and getting an automatic fetch on every startup, editing/clearing a flight plan by hand, and how it feeds EuroScope and the map popup.
- [Recorder](Recorder) — the Recorder buttons, how recordings are saved (including the automatic save when you start a new recording), and the [Hotkeys](Hotkeys) that control it without leaving the simulator.
- [Hotkeys](Hotkeys) — the global keyboard shortcuts, how to enable and change them (File → Shortcuts), and how the Record and Overdub hotkeys restart a running recording.
- [Recorder Playback: Broadcasting Replayed Tracks as AI Traffic](Recorder-Broadcast-and-AI-Visibility) — why a replayed Recorder track doesn't automatically show up for other pilots as AI traffic or on their map, and how to grant "Allow Multiple Objects" so it does.
- [System Requirements](System-Requirements) — supported Windows versions, the required .NET 8 Desktop Runtime, per-simulator build and SimConnect notes, and the full list of network endpoints, ports and DNS names JoinFS needs (including UDP 6112 for hub discovery).
- [Troubleshooting - Public Hub List](Troubleshooting-Public-Hub-List) — why the hub list can come up empty and a step-by-step diagnosis (DNS, HTTPS, outbound UDP, Windows Firewall, security suites, VPN/router, proxy, stale cache), with checks you can run independently of JoinFS.
