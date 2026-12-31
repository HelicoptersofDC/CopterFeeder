# FCS adaptive poll and report interval

**Status:** Planning (2026-12-31) — implement after review.
**Issue:** [HelicoptersofDC/CopterFeeder#59](https://github.com/HelicoptersofDC/CopterFeeder/issues/59)
**Related:** [#54](https://github.com/HelicoptersofDC/CopterFeeder/issues/54) (stale heading / groundspeed),
[circular-bot#16](https://github.com/HelicoptersofDC/circular-bot/issues/16) (missed tight orbits).
**Repo:** `fcs.py` v26.3.1, Compose/kube command `-i 15`.

This plan answers #59: report some helicopters more often than every 15 seconds when they
are low or turning, keep cruise traffic at 15 seconds, and say whether that needs a second
loop or hits a Mongo write limit.

---

## 1. Why 15 seconds is too slow

On 2026-11-12, N22PP (`a1dffb`) flew about 48 laps near Logan Circle. Each lap had a
radius of about 300 m and took about 61 seconds. Feeder readings were a median of 18
seconds apart and often 30–60 seconds apart. The aircraft often turned more than 180°
between stored points, so the track looked jagged and turns appeared to go the wrong way.
circular-bot never reached its 840° window (#16).

`aircraft.json` itself is not the bottleneck. On adsb.im feeders, readsb rewrites it about
once per second (`receiver.json` `refresh: 1000`). CopterFeeder simply samples that file
too slowly, then writes every accepted helicopter on every sample.

| Source | Cadence today |
| ------ | ------------- |
| readsb `aircraft.json` | ~1 s |
| FCS Compose / kube `-i 15` | poll **and** report every 15 s |
| FCS CLI default `-i` | 60 s |
| circular-bot check | about once a minute |

A 61-second lap sampled every 15 seconds yields about four points per orbit (~90° apart).
Sampled every 5 seconds it yields about twelve points (~30° apart). Sampled every 2
seconds it yields about thirty points (~12° apart).

### 1.1 Altitude and single-feeder coverage

Altitude and feeder coverage also set how complete a stored track is. ADS-B reception is
line-of-sight, so a lower helicopter has a shorter radio horizon and is often heard by
only one nearby feeder. A higher cruise may be seen by several feeders at once; those
overlapping reports fill holes when one station misses a cycle.

When only one feeder sees the aircraft, that feeder’s report cadence **is** the network
cadence. A 15-second poll, a `seen_pos` skip, or a brief fade at that one station becomes
a gap in CopterSpotter and in circular-bot, with no second feeder to fill it. Low
helicopters therefore need the faster report path both because they maneuver more and
because they are the tracks most likely to depend on a single feeder.

Faster reporting cannot invent coverage the receiver never had. If the only feeder that
hears a low helicopter loses it for 20–30 seconds, the stored track still has a hole.
The 5-second path reduces gaps caused by sampling; it does not replace a second feeder
or a better antenna view.

---

## 2. What `fcs.py` does now

```mermaid
flowchart LR
  JSON["aircraft.json\n~1 s updates"]
  LOOP["run_loop\nsleep -i"]
  FILTER["heli filter\nseen_pos vs -i"]
  MONGO["insert every\naccepted heli"]

  JSON --> LOOP --> FILTER --> MONGO
  LOOP -->|"sleep 15 s"| LOOP
```

`-i` / `--interval` does two jobs:

1. `run_loop()` calls `fcs_update_helidb(interval)`, then `sleep(interval)`.
2. `fcs_update_helidb()` skips a helicopter when `seen_pos > interval`.

Every remaining helicopter with lat/lon is inserted. There is no per-ICAO last-report
clock, and `track` / `gs` / `baro_rate` are copied into the document without being used
to decide cadence.

Cycle time is **work + interval**, because the sleep runs after the fetch and inserts.
The HTTP fetch uses `timeout=15` and parses `data.json()` twice. Those details matter
once the poll is faster than 15 seconds.

Live `aircraft.json` on stage2 (2026-12-31, no helicopters up): `track` and `gs` on
70/81 aircraft, `baro_rate` on 60/81, `nav_heading` on 39/81, `roll` on 0/81. Maneuver
detection therefore has to work from track, speed, altitude, and vertical-rate history.
Use `roll` only when the field is present.

---

## 3. Answers to the issue questions

### 3.1 Main loop, or a separate faster loop?

**One faster main loop is enough.** Do not add a second thread just for flagged aircraft.

- Poll `aircraft.json` on a short clock (1–2 s), matching the file’s own update rate.
- Keep a small in-memory history per ICAO hex.
- On each poll, decide per helicopter whether this snapshot should be written.
- Cruise helicopters still write every 15 s. Flagged helicopters write every 5 s
  (configurable down to 2 s).

A separate loop would fetch the same JSON twice, share the Mongo client across threads,
and duplicate the heli filter. The current process is single-threaded; keep it that way.

Polling must be faster than the fast report interval. If FCS still polls only every 15 s,
it cannot notice a 30° heading change in time to start 5-second reporting during the turn.

### 3.2 Does the API or Mongo limit how often one aircraft can be written?

**CopterFeeder itself has no per-aircraft write throttle.** Each accepted snapshot is one
`insert_one` (MongoClient) or one HTTPS POST (legacy API-key path).

Practical limits in this repo:

| Path | Limit that matters |
| ---- | ------------------ |
| MongoClient | Pool `maxPoolSize=2`, `waitQueueTimeoutMS=1000`, sequential inserts in the main loop |
| HTTPS API | `timeout=7.5` per POST, also sequential |
| Atlas | No documented per-document rate limit in this repo |

The real constraints are insert latency and storage growth. If a poll’s inserts take
longer than the poll interval, skip or defer remaining writes rather than overlapping
cycles. Keep the HTTPS path on the same per-ICAO report gate so a 2 s poll cannot POST
every helicopter every cycle.

Storage estimate for one feeder, one helicopter:

| Cadence | Records per hour |
| ------- | ---------------- |
| 15 s (today) | 240 |
| 5 s | 720 |
| 2 s | 1,800 |

Only flagged helicopters should move to the faster rate. Cruise traffic stays at 240/hour.

---

## 4. Proposed behavior

Split **poll** from **report**.

| Clock | Default | Role |
| ----- | ------- | ---- |
| Poll | 2 s | Read `aircraft.json`; update per-ICAO history |
| Cruise report | 15 s | Straight-and-level, higher cruise; same as today’s `-i 15` |
| Fast report | 5 s | Issue #59 default for low or turning helicopters |
| Optional tighter fast report | 2 s | Use if 5 s still chords a ~60 s / 300 m orbit |
| Position freshness | `seen_pos` ≤ 5 s | Independent of the 15 s cruise interval |

Keep `-i 15` as the cruise report interval so current Compose and kube commands stay
valid. Add:

- `--poll-interval` (default `2`)
- `--fast-interval` (default `5`)
- `--fast-altitude-ft` (default `1500`)
- `--fast-track-delta-deg` (default `30`)

### 4.1 When to use the fast interval

Flag a helicopter for the fast interval when **any** of these is true, matching #59 and
the orbit case:

1. **Low:** baro or geo altitude under about 1,500 ft.
2. **Turning quickly:** track/heading change greater than about 30° over the recent
   history window (about 5–10 s of 2 s polls), after unwrapping 0/360.
3. **Climb or descent:** `|baro_rate|` above about 500 ft/min, when the field is present.
4. **Hover / air taxi:** groundspeed under about 20–25 kt with a live position. Track is
   noisy in a hover, so speed is the better signal.

Issue #59 names (1) and (2). (3) and (4) catch maneuvers that heading alone misses.

**Altitude and coverage:** treat low altitude as both a maneuver cue and a coverage
risk. A helicopter under about 1,500 ft may appear in only one feeder’s `aircraft.json`.
Issue #59 therefore keeps every low helicopter on the 5 s path, including a steady
heading: that sole feeder’s cadence is the stored track. Many DC helicopters cruise
below 1,500 ft, so this rule can triple writes for those aircraft. Measure Atlas volume
for a day after rollout. A tighter option is low **and** (turning, slowing, climbing,
descending, or currently seen by only this feeder), if product later wants to spare
low transits that several feeders already cover.

### 4.2 Straight and level stays at 15 seconds

Treat a helicopter as cruise only when **all** of these hold:

- Track change under about 8–10° over the history window.
- `|baro_rate|` under about 300–500 ft/min, when present.
- Groundspeed steady and above the hover threshold.
- Altitude at or above the low-altitude threshold. Low helicopters stay on the fast
  path because they may be in single-feeder coverage.

### 4.3 Report gate

Per ICAO hex:

- Always write the first sighting.
- Cruise: write when 15 s have passed since the last insert.
- Fast: write when 5 s (or 2 s) have passed.
- On cruise → fast, write immediately so the start of the turn or descent is stored.
- Skip a poll when `seen_pos` has not produced a newer position than the last insert.
- Hold fast mode for 10–15 s after the last flagged sample so the reporter does not flap
  on noisy ADS-B track.

```mermaid
flowchart TD
  POLL["Poll aircraft.json every 2 s"]
  HELI{"Rotorcraft with\nfresh position?"}
  HIST["Update ICAO history"]
  FLAG{"Low, turning,\nclimb/descent, or hover?"}
  FAST{"5 s since last write?"}
  CRUISE{"15 s since last write?"}
  WRITE["Insert Mongo record"]
  SKIP["Skip write"]

  POLL --> HELI
  HELI -->|no| POLL
  HELI -->|yes| HIST --> FLAG
  FLAG -->|yes| FAST
  FLAG -->|no| CRUISE
  FAST -->|yes| WRITE
  FAST -->|no| SKIP
  CRUISE -->|yes| WRITE
  CRUISE -->|no| SKIP
  WRITE --> POLL
  SKIP --> POLL
```

### 4.4 Stale velocity (#54)

Faster reporting does not fix stale `heading` / `groundspeed`. A repeated velocity will
simply be stored more often during a turn, which is when circular-bot is most sensitive
to it. Implementation of this plan should leave #54’s `velocity_unchanged_s` (or a
readsb velocity age, if one exists) as a separate change, and should not treat a repeated
heading as proof that the aircraft is still straight and level.

When classifying a turn, prefer position-derived course between successive lat/lon points
if the stored `track` has not changed while the aircraft has moved.

---

## 5. Implementation sketch

Keep the change inside `fcs.py` unless the classifier grows enough to deserve its own
module. Suggested pieces:

1. **`run_loop`:** sleep on `--poll-interval`; pass cruise and fast intervals into the
   update function. Drive the hourly `dump_recents` counter from wall clock, not from
   poll count (`dump_clock >= 3600 / interval` would fire far too often at 2 s).
2. **`fcs_update_helidb`:** fetch JSON once; parse once; apply `seen_pos` against the
   freshness limit, not against the cruise interval.
3. **Per-ICAO state:** last ~20 s of `(t, lat, lon, track, gs, alt, baro_rate)`, last
   report time, last position time, fast-mode hold-down expiry.
4. **Classifier:** pure function over that history so it can be unit-tested without Mongo.
5. **Insert path:** unchanged GeoJSON shape; optional fields later (`report_mode`,
   `poll_interval`) only if consumers need them.
6. **Logging:** keep per-write info logs; move per-poll “is rotorcraft” lines to debug
   so a 2 s poll does not flood the journal.
7. **HTTP:** lower the aircraft.json timeout to a few seconds; on failure, skip the poll
   rather than `sleep(30)` inside the update function.
8. **Deploy defaults:** Compose and kube keep `-i 15`; add the new flags only when the
   feature is ready to roll out.

Out of scope for the first implementation: circular-bot’s position-based turn signal
(#16), the #54 velocity-age field, and the FastAPI query service in the October roadmap.

---

## 6. Test plan

- Unit-test the classifier with frozen histories:
  - straight-and-level cruise → 15 s gate
  - 30°+ track change → fast gate
  - altitude under 1,500 ft, with the chosen low-altitude rule
  - hover at low `gs` with wandering track
  - 0/360 wrap (350° → 10°)
- Replay an N22PP-like 61 s / 300 m orbit sampled from 1 Hz `aircraft.json` and confirm
  stored points stay well under 180° apart.
- Confirm a cruise helicopter still writes about every 15 s.
- Confirm `-o` / `--once` still writes one snapshot and exits.
- Measure insert duration with several helicopters on the fast path; the poll loop must
  not overlap itself.
- After deploy, compare Atlas insert counts for one feeder before and after, split by
  cruise vs fast writes.
- Replay or observe a low helicopter seen by only one feeder and confirm the stored
  track uses the fast interval, so a single-feeder fade is not stretched by the 15 s
  cruise gate.

---

## 7. Rollout

1. Land the code behind the new flags, defaulting poll to 2 s and fast report to 5 s.
2. Run one feeder (for example the brauhaus picm3 / stage2 path) and watch Mongo insert
   rate, loop duration, and a live orbit if one occurs.
3. If 5 s still chords tight orbits, set `--fast-interval 2` on that feeder only.
4. Update README CLI help and Compose/kube comments in the implementation PR.

---

## 8. Implementation log

| Date | Change |
| ---- | ------ |
| 2026-12-31 | Planning doc for #59: faster poll, adaptive 15 s / 5 s reporting, answers on loop design and Mongo write limits. |
| 2026-12-31 | Note that low altitude and single-feeder coverage cause reporting gaps when only one station hears the helicopter. |

_Add rows when the implementation PR lands._

---

## 9. References

- `fcs.py`: `run_loop()`, `fcs_update_helidb()`, `-i` / `--interval`
- `docker-compose.yml`, `kube/dev/fcs-deployment-dev.yaml`, `kube/prod/fcs-deployment-prod.yaml`
- readsb JSON notes: `seen_pos`, `track`, `gs`, `baro_rate`
- [CopterFeeder#59](https://github.com/HelicoptersofDC/CopterFeeder/issues/59)
- [CopterFeeder#54](https://github.com/HelicoptersofDC/CopterFeeder/issues/54)
- [circular-bot#16](https://github.com/HelicoptersofDC/circular-bot/issues/16)
- [FCS-HELI-AUDIO-AND-API-ROADMAP-20261023.md](./FCS-HELI-AUDIO-AND-API-ROADMAP-20261023.md)
