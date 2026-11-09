# Aircraft List: Why Is an Aircraft Red (or Orange) and Not Rendered?

The **Distance** cell of every aircraft in the Aircraft dialog is a traffic light for one question: *has the simulator created this aircraft yet?*

| Colour | Meaning |
|---|---|
| Green | The aircraft exists in your simulator. |
| Orange | Waiting. JoinFS knows the aircraft but has not asked the simulator to create it yet (or the request is still being processed). Aircraft outside your activity circle, ignored users and banned names stay orange, too. |
| Red | The simulator **refused** to create the aircraft. |

**Red is not a matching problem.** JoinFS did pick a model (see the *Sub Model* column and [Model Matching](Model-Matching)), but the simulator said no when JoinFS asked it to create that model.

## What happens technically

JoinFS asks the simulator (SimConnect) to create one aircraft at a time. If SimConnect answers with `SIMCONNECT_EXCEPTION_CREATE_OBJECT_FAILED`, the Monitor shows

```
ERROR - Failed to inject aircraft '<callsign>' - User '<id>' - ID '<id>' - Sub '<model title>'
```

and the aircraft turns red. The `Sub` part tells you which model the simulator refused.

## Common causes

1. **The simulator is still on the main menu or loading a flight.** This is the most common cause and it is temporary. See *Automatic retry* below; usually the aircraft turns green by itself a few seconds after the flight has loaded.
2. **The model is in JoinFS's model list but not (or no longer) usable in the simulator.** Typical case: you deleted or updated a livery/aircraft package and did not re-scan, so JoinFS still matches to the stale entry from its cache. Run *Scan For Models* again.
3. **The same aircraft is registered from two folders**, for example when an additional scan folder points at the storage folder of an add-on manager (MSFS Addon Linker) that is already reachable through `Community`. Details and fix: [Model Matching - duplicate scan folders](Model-Matching#known-pitfall-redundantduplicate-scan-folders-eg-msfs-addon-linker).
4. **The substituted model itself is broken** (corrupt package, missing base aircraft of a livery, a payware aircraft that is not loadable in this context).

## Automatic retry

A red aircraft is not given up on immediately:

- JoinFS retries it after **10 seconds** (command-line option `--injectionretryseconds <s>`), up to **30 attempts** per aircraft. The Monitor shows `Retrying injection (attempt n) ...`.
- When the simulator connection is (re)opened or a flight starts (*SimStart*), all red aircraft are reset and retried right away (`Re-armed n failed injection(s)` in the Monitor).
- After 30 failed attempts the aircraft stays red until the next reset above, i.e. a reconnect or a new flight.

So: if an aircraft is red only while you are in the menu or loading, ignore it. If it is still red a minute after the flight has started, it is one of causes 2-4.

## What to do

1. Open the Monitor and look for `ERROR - Failed to inject aircraft`. Note the `Sub` model.
2. Right-click the aircraft, choose **Explain Match...**, and check which model was chosen and why.
3. Is that model really installed and loadable? Try to spawn it manually in the simulator.
4. Re-run **Scan For Models** (removes deleted models from the cache) and check the additional scan folders for duplicates.
5. Still red? Change your default model for that type in the Model Matching dialog, or ban the broken model (see [Banned Models](Banned-Models)).

## Simulator notes

- **MSFS 2020/2024, FSX, Prepar3D (SimConnect):** red is shown as described above.
- **X-Plane:** JoinFS does not set the failure flag in the X-Plane variant, so aircraft are only green or orange there.
