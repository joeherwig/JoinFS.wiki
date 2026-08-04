# Banned Models

`bannedModels.txt` is a per-simulator, plain-text list of model titles/variations that JoinFS excludes entirely from your installed-model set - they never appear in the Substitute dialog, can never be picked as a "Model Matching" default, and can never be what a friend's or AI aircraft gets substituted to.

There are two quite different reasons you'd want to ban a model, covered below: it's genuinely **not flyable** (a scenery prop, not a real aircraft), or it's a real, flyable aircraft you simply don't want JoinFS *using as a substitute for other people's traffic* - most commonly because it's a heavy, complex payware aircraft you'd rather not have rendered dozens of times over for AI/multiplayer traffic.

> **Important: banning a model only affects what JoinFS picks to represent *other* aircraft (AI or friends) in your sim - it never touches what you yourself can select and fly.** A banned aircraft is completely unaffected in the simulator's own aircraft selection menu; you can still fly it exactly as before. The ban list lives entirely inside JoinFS's own installed-model bookkeeping, not the simulator's.

## Why this exists

### Non-flyable scenery/mission props

Some aircraft add-ons - especially on MSFS - bundle extra `SimObjects` alongside the real, flyable aircraft: scenery props, mission-style objects, and static display liveries placed there so mission/scenery designers can spawn them. These are deliberately packaged as regular `AIRCRAFT`-type SimObjects, so JoinFS's normal model scan can't tell them apart from a real aircraft just by object type - and some even share the exact same `[GENERAL]` section (so the same `icao_type_designator`/class code/WTC) as the genuine aircraft they ship with, so those signals can't separate them either.

Real examples that prompted this: `Airbus H145 Firetruck`, `Mercedes A45 Wrecked Front Right`, `TGV Train Full Orange`, `Forklift1`, `Crawler Crane 1`, plus several more `Airbus H145 <accessory>` props (construction barrier, camping/military tent, shipping container, injured human, fire static) and MSFS's own `..._STATIC_...` display-model convention (e.g. a real `747-8i` title paired with a `PASSENGER_STATIC_01` variation that's a non-flyable parked display copy).

Without this list, a scan could add these as real candidate models - at best cluttering the Substitute dialog, at worst getting picked as a typerole default purely by scan order (`Firetruck` becoming the "default Rotorcraft", for instance).

### Heavy/complex payware, for performance

The second reason has nothing to do with whether a model is flyable - it's a real, high-quality aircraft you'd happily fly yourself, but its own complexity (custom systems, high-detail textures/models, heavy scripting) makes it expensive to render, and that cost multiplies with every AI/multiplayer aircraft using it at once. Study-level payware like **FSLabs**, **ToLiss**, or **Fenix** airliners are common examples: excellent to fly yourself, but not something you necessarily want standing in for a dozen AI/multiplayer contacts in a busy session.

Banning these from being *used as a substitute* doesn't remove or disable them - it just tells JoinFS's matching algorithm never to pick them as a candidate for someone else's aircraft. **When the "ideal" match is banned, JoinFS doesn't leave the aircraft unrendered - the normal [Model Matching](Model-Matching) fallback chain kicks in exactly as it would if that model simply wasn't installed at all**, moving on to the next-best scoring candidate, then your configured typerole/class-code default, then the first installed model as a last resort. In practice, if you ban your installed Fenix A320 to keep it out of AI/multiplayer substitution, a friend flying a Fenix A320 will most likely end up rendered using a lighter installed alternative instead - for many MSFS users that's an installed [FSLTL](https://fslivetraffic.com/) generic livery, if you have that traffic pack installed, since it's specifically designed to be a lightweight, high-volume-friendly AI/multiplayer substitute.

This is a purely personal performance/preference choice - there's nothing in the bundled, community-maintained ban list about this (payware titles vary too much to bundle safely), so any entries for this purpose are yours to add locally, as described below.

## Where it lives

JoinFS keeps one copy per simulator (not per build variant otherwise) under your local app-data folder, independent of your Windows username:

```text
%LocalAppData%\JoinFS-<build>\bannedModels - <Simulator Name>.txt
```

- `<build>` is the JoinFS variant folder name, e.g. `JoinFS-FS2024`, `JoinFS-FS2020`, `JoinFS-FSX`, `JoinFS-P3D`, `JoinFS-XPLANE`, `JoinFS-CONSOLE` - debug builds use a `-Debug` suffix (`JoinFS-FS2024-Debug`, etc.).
- `<Simulator Name>` is whatever the simulator itself reports to JoinFS on connect, e.g. `Microsoft Flight Simulator 2024`, `Microsoft Flight Simulator 2020`, `Microsoft Flight Simulator X`, or `Prepar3D v5` (varies with the installed Prepar3D version); X-Plane/CONSOLE builds always use `X-Plane`.

So on a typical MSFS2024 install it's:

```text
%LocalAppData%\JoinFS-FS2024\bannedModels - Microsoft Flight Simulator 2024.txt
```

Each simulator you use with JoinFS gets its own file and its own list, since the same title text can mean different things (or not exist at all) across builds.

**You don't need to know what `%LocalAppData%` means to get there.** It's just a shortcut Windows understands - type or paste `%LocalAppData%\JoinFS-FS2024` (swap in your own build name) directly into:

- Windows File Explorer's address bar, or
- the "File name" box of any Open/Save dialog (including the one you'll use to open `bannedModels - ....txt` itself),

then press Enter, and it takes you straight to that folder - no need to hunt through `C:\Users\<your name>\AppData\...` by hand or figure out what your Windows username is.

## Where it comes from

The first time JoinFS starts up for a given simulator and that file doesn't exist yet, it's downloaded automatically from the bundled, community-maintained master copy in the JoinFS repository ([`JoinFS/util/bannedModels.txt`](https://github.com/tuduce/JoinFS/blob/main/JoinFS/util/bannedModels.txt) on `main`). After that first download, JoinFS never overwrites it again - it's your local, freely-editable copy from then on. If you want to pick up upstream additions later, delete your local file and restart JoinFS to re-download the current version (this discards any of your own additions, so back it up first if you've customized it).

## Format

Plain text, one entry per line:

- Blank lines are ignored.
- Lines starting with `#` are comments.
- Everything else is a ban entry - a piece of text to match against a model's title/variation.

```text
# non-flyable scenery/mission props and static display liveries - matched with word-boundary
# checking against title AND variation, so these are safe even though some are short/generic
Wrecked
TGV Train
Forklift
Crawler Crane
Camping Tent
Military Tent
Construction barrier
Shipping Container
Injured Human
Firetruck
Static
```

## How matching works

An entry bans a model if it appears as a **whole word/token** in either the model's title or its variation name - not a raw substring match. This is what makes it safe to list short, generic-looking words like `Static` or `Firetruck`: a raw substring match on `"Fire"` would also wrongly ban the real default Bomber model `CL415 Firefighting`, and a raw substring match on `"Crane"` would wrongly ban a real, fictional-airline livery named something like `...Virtual-Crane-Airways...`. Word-boundary matching means the entry has to be its own token, not glued to unrelated letters on either side, so entries can stay short without becoming overly broad.

Checking both title *and* variation is what lets JoinFS catch MSFS's `_STATIC_` display-model convention - the base title (e.g. `747-8i`) is a legitimate flyable aircraft, and only the variation (`PASSENGER_STATIC_01`) marks that specific copy as a non-flyable static display.

## When it's applied

**`bannedModels.txt` itself is only ever read once - when JoinFS starts up and connects to the simulator. It is *not* re-read when you run Scan For Models, or at any other point during a session.** If you add, remove, or edit an entry, that change has no effect until you close and restart JoinFS.

Once loaded for the session, the (now-fixed) ban list is checked whenever a model is added to your installed-model set:

- During a folder/SimConnect scan (**File ▸ Scan For Models ▸ Scan**, or automatically at connect if enabled) - banned models are skipped entirely and never become `Model` entries. Running a scan again in the same session re-applies the same in-memory list; it does not pick up file edits.
- When JoinFS loads its cached `models - <Simulator Name>.txt` file at startup, right after the ban list itself is loaded - so a model already excluded by an edit you made before this restart is filtered out of the cache too, not just new scan results.

A skipped model is logged as:

```text
Model banned, excluded from scan: '<title>' / '<variation>'
```

The [Explain Match](Model-Matching) dialog's model-source footer also reports how many models were excluded by the ban list during the last scan, so the effect is visible without digging through the log.

## Finding the exact text to ban

You don't have to guess at spelling or hunt through the sim's own file browser to find a model's exact title - JoinFS already wrote it down for you, in the same `%LocalAppData%\JoinFS-<build>\` folder, in a file named:

```text
models - <Simulator Name>.txt
```

This is the full list of everything your last scan found, one model per line. Each line is a set of fields separated by `[+]`; the very first field, from the start of the line up to (but not including) the first `[+]`, is the model's **title** - exactly as JoinFS matches it. Open the file in any text editor, find the line for the model you want to exclude, and copy just that first field into `bannedModels - <Simulator Name>.txt`.

For example, a line like this:

```text
Airbus H145 Firetruck[+]Airbus[+]H145[+]Firetruck[+]0[+]Rotorcraft[+]0[+]...
```

means `Airbus H145 Firetruck` is the exact text to add as a ban entry - and per "How matching works" above, you don't even need the whole thing verbatim; a shorter distinctive word/phrase from it (e.g. `Firetruck`) is enough, as long as it won't also appear inside an unrelated real aircraft's title or variation.

## Customizing it

Since it's a plain local text file, you can freely add your own entries - a non-flyable prop that isn't in the bundled list yet, or a heavy payware aircraft you'd rather keep out of AI/multiplayer substitution (see above) - or remove ones you disagree with. **Restart JoinFS for the change to take effect** (see "When it's applied" above - a rescan alone isn't enough). If you find a genuinely non-flyable model that should be banned upstream for everyone, consider contributing it to [`JoinFS/util/bannedModels.txt`](https://github.com/tuduce/JoinFS/blob/main/JoinFS/util/bannedModels.txt) on GitHub - but keep purely personal/performance-motivated entries (payware exclusions, etc.) local, since those aren't a good fit for the shared list.

If you believe a real, flyable aircraft is being wrongly excluded, check the log for the `Model banned, excluded from scan` line to see exactly which ban entry matched, then remove or narrow that entry in your local file.
