# Aircraft sinking through, or hovering above, helipads, ship decks, rooftops

If you land on a rooftop helipad, a ship's helideck, or any other platform that sits above the surrounding terrain, other pilots may see your aircraft sink down through the platform to bare ground level instead of resting on it - or, without the fix below, hover above ordinary ground with nothing underneath it. This page explains why, and the settings that control it: `ElevationCorrection` ("Elevation Correction") and the elevated-platform recognition flags.

## Why this happens

Every position update a peer sends includes an on-ground flag (is the sending pilot's sim currently reporting the aircraft as on the ground) and the elevation the sender's own sim measured directly under the aircraft. When your JoinFS instance receives that update, it also has its own local terrain-mesh reading at that same spot (from your sim's `GROUND ALTITUDE`). Two pilots at the same real-world location often have slightly different local scenery/mesh data - different addon airports, different LOD, different sim versions - so without any correction, aircraft can appear to float or sink a little purely from that mismatch.

**"Elevation Correction"** (the `Check_Elevation` checkbox in Settings, `Settings.Default.ElevationCorrection`) exists to fix that: whenever a remote aircraft is within 50 m of what the sender itself thinks is ground level, JoinFS nudges its displayed altitude toward *your* local terrain-mesh reading. That's the right fix for ordinary flat ground - but bare terrain-mesh elevation (`GROUND ALTITUDE`) has no idea a helipad/deck/rooftop sits above it, so on a genuine platform this blend pulls the aircraft back down to bare ground - hence the sinking.

## Elevated platform recognition

JoinFS also has elevated-platform recognition, which specifically handles the platform case, for any aircraft type. Ordinary `GROUND ALTITUDE` mismatch alone can't tell "a receiver whose local scenery actually has this structure" apart from "a receiver whose scenery doesn't" - both look like a large mismatch, because bare-terrain elevation ignores scenery objects on either end. So when a peer reports itself on-ground and the mismatch is large enough to be worth checking, JoinFS tentatively trusts the sender's reported altitude and tells your sim's own placement engine the object is on-ground, then confirms or reverses that decision using your sim's own `PLANE ALT ABOVE GROUND` ("radar altitude") reading for the object - a reading of whatever solid geometry is truly directly below it, structures included, not just bare terrain:

- If your local radar reading comes back near zero at that height, there really is something solid there in your own scenery - trust stays engaged, and your sim's own structure-aware collision physics rests the object on it (the same mechanism your sim already uses correctly for your own aircraft).
- If it doesn't (your scenery has no matching structure there), trust is released within about a second and the aircraft settles back to the ordinary Elevation Correction blend - i.e. your own local ground level - instead of hovering with nothing underneath it.

Separately, JoinFS always forwards on-ground state to your sim's placement engine whenever a peer reports on-ground, for any aircraft type - this isn't part of elevated-platform recognition specifically, it's what stops your sim's own gear/ground-contact physics from fighting an externally-driven position on ordinary ground and showing up as jitter.

This is on by default and, out of the box, should need no configuration - the defaults are meant to just work. It's controlled entirely by command-line flags (no Settings-dialog entry), the same way the [WebSocket/webhook flags](Coms-Webhook) work:

```
JoinFS-FS2024.exe -elevatedplatformrecognition false
```

| Flag | Effect | Default |
|---|---|---|
| `-elevatedplatformrecognition <true\|false>` | Master switch for elevated platform recognition | `true` |
| `-elevatedplatformthreshold <cm>` | Minimum elevation mismatch (in centimeters) required before it engages, and the radar-confirmation tolerance | `50` |

Values accept `true`/`false` or `1`/`0`.

Examples:

```
JoinFS-FS2024.exe -elevatedplatformrecognition false
```
Disables elevated-platform recognition entirely - JoinFS falls back to always blending toward local bare terrain (plain Elevation Correction). On-ground forwarding to your sim's placement engine is unaffected by this flag; it always applies whenever a peer reports on-ground.

```
JoinFS-FS2024.exe -elevatedplatformthreshold 300
```
Requires a bigger mismatch (3 m+) before it engages, rather than the 50 cm default.

### Why the threshold matters, and why there's no "helicopters only" flag any more

The threshold exists because the on-ground flag alone only tells you "resting on something," not "how far above the terrain mesh that something is" - JoinFS only bothers running a radar-confirmation trial once the mismatch is large enough to plausibly be a platform rather than routine cross-client mesh noise.

Earlier versions of this feature also had a `-elevatedplatformhelicoptersonly` flag, restricting trust to helicopters by default, because an unconfirmed mismatch-based trust decision could otherwise get stuck wrong indefinitely (hovering) if a receiver's scenery didn't match. With the sender's altitude now confirmed or reversed against your own local radar-altitude reading, a wrong guess self-corrects within about a second regardless of aircraft type, so restricting by aircraft type no longer serves a purpose and the flag was removed.

## Debugging

If you want to check whether elevated platform recognition engaged for a particular aircraft, enable the **Network** category in JoinFS's Monitor window - it logs a line whenever the decision changes for an aircraft, showing the callsign, the computed mismatch, the configured threshold, the sender's own reported height above their ground, whether elevation/ground trust is engaged, whether a confirmation trial is still pending, and the local radar/bare-terrain readings.
