# Recorder Playback: Broadcasting Replayed Tracks as AI Traffic

JoinFS's Recorder can capture a live aircraft's track and play it back later in a session. On
its own, playback only drives your own simulator's traffic list — to make a replayed aircraft
show up for *other* connected pilots as AI traffic, and on their map/websocket feed, the
receiving side needs to explicitly allow it. This page explains why, and how to enable it.

## Why other pilots don't see it by default

A recorded/replayed aircraft isn't a real pilot — internally JoinFS marks it the same way it
marks other non-piloted traffic. When your JoinFS broadcasts a replayed aircraft's position to
the rest of the session, every other connected node checks whether *you* are allowed to send it
non-pilot traffic before creating anything from it. If that permission isn't granted, the
message is silently ignored: the aircraft won't appear in that pilot's Aircraft Dialog, won't be
spawned as AI traffic in their simulator, and won't show up on their map.

This is deliberate — it stops one pilot's local traffic or a large recording from flooding
everyone else's session without their consent.

## What to do: enable "Allow Multiple Objects"

**On the receiving side** (every pilot who should see your replayed aircraft), someone needs to
grant your node permission, either per-node or for everyone:

- **Per-node** (recommended for a one-off session): open the **Session** dialog, right-click the
  row for the pilot who's doing the recording/replay, choose **Permissions...**, and check
  **Allow multiple objects**.
- **For everyone connected** (useful if you're running a shared recording/demo session): in the
  **Session** dialog, right-click any user row and check **Allow Everyone Multiple Objects**.
  This applies to all currently- and future-connected nodes without needing to set it per pilot.

Only the **receiving** pilot needs to do this — there's nothing to configure on the recording/
replaying side beyond starting playback normally (**Recorder** dialog → **Play**).

Once granted, a replayed aircraft is treated like any other non-pilot traffic: it will appear in
the receiving pilot's Aircraft Dialog, get spawned as AI traffic in their simulator (subject to
their normal activity-radius and ignore-list settings), and show up on their map/websocket feed
alongside everyone else's aircraft.

## Summary

| Who | What to do |
|---|---|
| Pilot recording/replaying | Nothing extra — just **Record** then **Play** as usual |
| Every pilot who should see the replayed aircraft | Grant **Allow multiple objects** to the replaying pilot's node (per-node via **Permissions...**, or **Allow Everyone Multiple Objects** for the whole session) |

If a replayed aircraft still isn't showing up for someone after this is set, double-check they
granted the permission to the correct node (their own Session dialog row list reflects who's
currently connected) and that the aircraft isn't excluded by their ignore list or is within
their configured activity radius.
