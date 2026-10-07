# Model Matching - Smart Matching (default)

Newer JoinFS versions use a **smart matcher** by default. It keeps everything from [Model Matching](Model-Matching) (your substitutions, exact titles, ICAO type, airline, class code, wake category, typerole) and adds what a pilot would check by eye: **size, weight, speed, engines and manufacturer**. An A388 is never shown as a Cessna any more, a missing 747-8 becomes a 747-400 rather than a 737, and when nothing plausible is installed JoinFS says so instead of showing nonsense.

The old behaviour is still available: start JoinFS with the command line parameter **`--classicmatching`**. There is deliberately no setting and no switch in the user interface. [Explain Match](Model-Matching) states at the top which matcher decided.

## The order of decisions

1. **Substitute** - your own title → model rule, on the request exactly as it was received. A hit ends the match.
2. **Original** - an installed model with exactly the requested title (and livery), again on the request as received. A hit ends the match.
3. **Correct the request** - only now are wrong tags repaired: a wrong but common type tag (see "Type tags and aliases"), the airline (resolved from the callsign or title), and the typerole (taken from the class code when the sender's typerole disagrees with it). Substitute and Original never see these corrections, so your explicit choices are never second-guessed.
4. **Score every installed model** - identity points as before, plus related types, a physical similarity score (weight, span, length, cruise speed, engine count and type, wing position, landing gear) and a bonus for the same manufacturer within a similar size.
5. **Plausibility gate** - a helicopter is never a substitute for an aeroplane, and a model more than about eight times lighter or heavier than the requested aircraft is not accepted.
6. **Default / last resort** - your configured default for the typerole; the last resort refuses an implausible model.

Where the numbers come from, in this order: what your simulator measures from the installed aircraft (`aircraft.cfg`, `flight_model.cfg`, SimConnect) → the bundled reference table `aircraft-specs.json` → a coarse guess from the class code. X-Plane: the final choice of the CSL model is still made by the X-Plane plugin (XPMP2); JoinFS now passes the ICAO type and airline of your CSL models to the matching.

## Type tags and aliases

Official ICAO type designators (ICAO Doc 8643) **always rule**. A tag that is an official designator is never replaced. Only tags that are *not* official designators are repaired through an alias, for example:

| Tag received | Used for matching | Why |
|---|---|---|
| `500E` | `H500` | MD 500, not an official designator |
| `KODI` | `K100` | obsolete Kodiak code |
| `B747` | `B744` | family name, the most common variant |
| `B777` | `B77W` | family name, the most common variant |
| `B787` | `B788` | family name |
| `A330` / `A340` / `A350` | `A333` / `A343` / `A359` | family names |
| `B767` / `B757` / `B727` | `B763` / `B752` / `B722` | family names |

Designators and aliases are unique in the data; automated tests check this.

## Your own aircraft: `aircraft-specs.user.json`

You can add aircraft or correct the bundled data without waiting for a new JoinFS version and **without rebuilding or reinstalling**. Create the optional file

```
%LOCALAPPDATA%\JoinFS-<Simulator>\aircraft-specs.user.json
```

(the same folder as `models - <Simulator>.txt`). It uses **exactly the same format as the bundled `aircraft-specs.json`**, so you can copy a row, change it and keep it:

```json
{
  "aircraft": [
    {
      "icao": "B744",
      "aliases": ["B747", "B74X"],
      "name": "Boeing 747-400",
      "manufacturer": "Boeing",
      "titleHints": ["747-400", "Boeing 747-400"],
      "wing": "low",
      "spanM": 64.44, "lengthM": 70.67, "mtowKg": 396890,
      "engines": 4, "engineType": "jet", "cruiseKt": 490, "gear": "tricycle"
    }
  ]
}
```

Fields: `icao` (type designator), `name`, `manufacturer`, `aliases` (tags that should be treated as this type), `titleHints` (words in an aircraft's title that identify it when it carries no ICAO tag), `wing` (`high`/`mid`/`low`/`biplane`/`rotor`), `spanM` (wing span, rotor diameter for helicopters), `lengthM` (overall length), `mtowKg`, `engines`, `engineType` (`piston`/`turboprop`/`jet`/`turboshaft`/`electric`/`none`), `cruiseKt`, `gear` (`tricycle`/`taildragger`/`skids`/`floats`/`skis`), `rotor: true` for helicopters. Missing values are fine; the matcher then works with what is there. Aircraft without an ICAO designator use a made-up key starting with `X-` and `"nonIcao": true`.

**Rules when the file is merged over the bundled data:**

- A **type designator found in both takes your row only** - your row replaces the bundled row completely (including its aliases and title hints).
- A new designator is simply added.
- An alias of yours wins over the same alias on a bundled row (the alias stays unique).
- Official designators still rule: an alias that is an **official ICAO designator**, or that is the designator of any row, is ignored.
- Two rows with the same designator in your file: the first one is used.
- Mistakes never stop JoinFS. A broken row (or an unreadable file) is skipped, the bundled data stays as it is, and JoinFS shows a short message naming the problem (for example `aircraft-specs.user.json: B744: alias B737 is an official ICAO designator and cannot be an alias`).

The file is read when JoinFS starts matching, so **restart JoinFS after editing it**. It is used by the smart matcher only; `--classicmatching` ignores it.

Found a wrong or missing aircraft in the bundled data? Please open an issue with your row - corrections that help everyone go into the next release.

## Which data is verified?

Rows in the bundled table that were checked against a manufacturer or specification page carry `"verified": true` and a `source` link; all other rows are compiled values that still have to be checked. The page for each simulator ([MSFS2024](Model-Matching-MSFS2024), [MSFS2020](Model-Matching-MSFS2020), [FSX](Model-Matching-FSX), [Prepar3D](Model-Matching-Prepar3D), [X-Plane](Model-Matching-XPlane)) explains what that simulator can measure itself; the quality is highest where the simulator exposes the aircraft's flight model (MSFS 2024/2020) and lowest on X-Plane, where only the reference table is available.
