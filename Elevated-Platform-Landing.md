# Helicopters (and other aircraft) sinking through helipads, ship decks, rooftops

If you land a helicopter on a rooftop helipad, a ship's helideck, or any other platform that sits above the surrounding terrain, other pilots may see your aircraft sink down through the platform to bare ground level instead of resting on it. This page explains why, and the two settings that control it: `ElevationCorrection` ("Elevation Correction") and the newer elevated-platform recognition flags.

## Why this happens

Every position update a peer sends includes an on-ground flag (is the sending pilot's sim currently reporting the aircraft as on the ground) and the elevation the sender's own sim measured directly under the aircraft. When your JoinFS instance receives that update, it also has its own local terrain-mesh reading at that same spot (from your sim's `GROUND ALTITUDE`). Two pilots at the same real-world location often have slightly different local scenery/mesh data - different addon airports, different LOD, different sim versions - so without any correction, aircraft can appear to float or sink a little purely from that mismatch.

**"Elevation Correction"** (the `Check_Elevation` checkbox in Settings, `Settings.Default.ElevationCorrection`) exists to fix that: whenever a remote aircraft is within 50 m of what the sender itself thinks is ground level, JoinFS nudges its displayed altitude toward *your* local terrain-mesh reading. That's the right fix for ordinary flat ground - but it has no way to tell "1 m of normal cross-client mesh noise" apart from "15 m because there's a rooftop helipad here," because it never looks at the transmitted on-ground flag at all. On a genuine platform, this blend pulls the aircraft down toward your bare terrain-mesh reading, which has no idea a helipad/deck/rooftop sits above it - hence the sinking.

## Elevated platform recognition

JoinFS also has elevated-platform recognition, which specifically handles the platform case: when a peer reports itself on-ground and the mismatch between what they measured and what your local terrain mesh says is large enough to indicate a genuine platform (not just ordinary mesh noise), JoinFS trusts the sender's reported altitude directly instead of blending it toward your local mesh, and (on MSFS/SimConnect builds) also tells your sim's own placement engine that the object is on-ground - letting your sim's own structure-aware collision physics rest it on the real helipad/deck/rooftop geometry, the same mechanism your sim already uses correctly for your own aircraft.

This is on by default and, out of the box, should need no configuration - the defaults are meant to just work. It's controlled entirely by command-line flags (no Settings-dialog entry), the same way the [WebSocket/webhook flags](Coms-Webhook) work:

```
JoinFS-FS2024.exe -elevatedplatformrecognition false
```

| Flag | Effect | Default |
|---|---|---|
| `-elevatedplatformrecognition <true\|false>` | Master switch for elevated platform recognition | `true` |
| `-elevatedplatformhelicoptersonly <true\|false>` | `true` restricts it to helicopters; `false` also applies it to fixed-wing aircraft | `true` |
| `-elevatedplatformthreshold <cm>` | Minimum elevation mismatch (in centimeters) required before it engages | `50` |

Values accept `true`/`false` or `1`/`0`.

Examples:

```
JoinFS-FS2024.exe -elevatedplatformrecognition false
```
Disables it entirely - JoinFS behaves exactly as it did before this feature existed.

```
JoinFS-FS2024.exe -elevatedplatformhelicoptersonly false
```
Also stops fixed-wing aircraft from sinking through elevated platforms (e.g. carrier deck operations), not just helicopters.

```
JoinFS-FS2024.exe -elevatedplatformthreshold 300
```
Requires a bigger mismatch (3 m+) before it engages, rather than the 50 cm default.

### Why the "only helicopters" default, and why the threshold matters

Helicopters are the aircraft most likely to actually rest on a small, isolated elevated platform, so that's the default and lowest-risk scope. Fixed-wing aircraft essentially always rest on runway/apron surfaces that are themselves part of the terrain mesh, so the existing Elevation Correction blend is already correct for them; widening the scope with `-elevatedplatformhelicoptersonly false` is available for edge cases (carrier ops, elevated pads) but touches much higher-volume traffic.

The threshold exists because the on-ground flag alone only tells you "resting on something," not "how far above the terrain mesh that something is." Trusting the sender's altitude unconditionally for every on-ground aircraft would bring back the exact floating/sinking problem Elevation Correction was built to fix, even for ordinary flat ground. So JoinFS only switches to "trust the sender" mode once the mismatch is large enough to plausibly be a platform rather than routine cross-client mesh noise.

## Debugging

If you want to check whether elevated platform recognition engaged for a particular aircraft, enable the **Network** category in JoinFS's Monitor window - it logs a line whenever the decision changes for an aircraft, showing the callsign, the computed mismatch, the configured threshold, and whether platform-trust engaged.
