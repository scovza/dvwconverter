# dvwconverter

A minimal, dependency-free Python tool that converts DataVolley `.dvw` scouting files to SQLite and back.

> **v0.5.0** — Home/visiting and score order corrected, skill codes read at fixed positions, UTF-8 files, byte-identical round trip.

## Requirements

Python 3.11+. No third-party libraries.

## Installation

```bash
pip install .
# or without installing:
python -m dvwconverter <command> ...
```

## Quick Start

```bash
dvwconverter dvw2db match.dvw                        # import one match
dvwconverter dvw2db *.dvw -o season.db               # import a full season
dvwconverter dvw2db match.dvw --rt                   # import + round-trip check
dvwconverter info output/season.db                   # list matches
dvwconverter db2dvw output/season.db --id 1          # export one match to .dvw
dvwconverter db2dvw output/season.db --id 1 --rt     # export + round-trip check
```

## Output Layout

```
output/
  matches.db               ← database (dvw2db)
  dvw/
    match_A.dvw/
      match_A.dvw          ← reconstructed file (db2dvw)
    match_B.dvw/
      match_B.dvw
  roundtrip/
    rt_match_A.dvw         ← round-trip reconstruction (--rt)
```

## CLI Reference

### `dvw2db` — Import `.dvw` into SQLite

```
dvwconverter dvw2db FILE.dvw [FILE.dvw ...] [-o NAME.db] [--output-dir DIR] [--rt] [--verbose]
```

Multiple files go into the same database. Each becomes one match identified by `file_header_id`.

```
  importing  match_01.dvw ... ok  id=1  Home vs Away  events=1154  accuracy=94.3
  importing  match_02.dvw ... ok  id=2  Home vs Away  events=1172  accuracy=91.8

Database : output/matches.db
```

With `--rt`, a round-trip check runs after each import and the result is appended to the status line:

```
  importing  match_01.dvw ... ok  id=1  Home vs Away  events=1154  accuracy=94.3  roundtrip score=97.4  loss=0.31%  scout=100%

Database : output/matches.db
Roundtrip: output/roundtrip/
```

Add `--verbose` for a full per-section diff report after each file. `--verbose` automatically enables `--rt`, so there is no need to pass both flags.

### `db2dvw` — Export SQLite back to `.dvw`

```
dvwconverter db2dvw DB.db [--id ID] [-o DIR] [--rt] [--verbose]
```

Each match is written as `<name>.dvw/<name>.dvw` inside `<output_dir>/dvw/`.

```
  written: output/dvw/match_01.dvw/

Output: output/dvw/
```

With `--rt`:

```
  written: output/dvw/match_01.dvw/
    [rt] roundtrip score=97.4  loss=0.31%  scout=100%

Output: output/dvw/
```

### `info` — List matches

```
dvwconverter info DB.db
```

## Python API

```python
from dvwconverter import (
    parse_dvw, dvw_to_db, db_to_dvw,
    compute_accuracy, roundtrip_accuracy, roundtrip_from_recon,
)

dvw  = parse_dvw("match.dvw")
acc  = compute_accuracy(dvw)
fhid = dvw_to_db(dvw, "season.db")

# optional round-trip check (dvw2db side)
rt = roundtrip_accuracy("match.dvw", "season.db", fhid, "./output/roundtrip/")
print(rt.format_summary())

# export
written = db_to_dvw("season.db", output_dir="./output/dvw/", file_header_id=1)

# optional round-trip check (db2dvw side)
rt2 = roundtrip_from_recon(written[0], "season.db", fhid=1)
if rt2:
    print(rt2.format_summary())
```

**Key classes:** `DvwFile`, `FileHeader`, `MatchInfo`, `Team`, `MoreInfo`, `SetScore`, `Player`,
`AttackCombination`, `SetterCall`, `VideoFile`, `ScoutEvent`, `AccuracyReport`, `RoundTripReport`, `SectionDiff`.

## Accuracy Index

```
Score = 100 × (0.50 × C_skill + 0.20 × C_header + 0.20 × C_score + 0.10 × C_volume)
```

| Component  | Weight | Definition |
|------------|--------|------------|
| `C_skill`  | 0.50   | Fraction of skill events with team, player number, and skill letter decoded |
| `C_header` | 0.20   | `(has_teams + has_players + has_sets) / 3` |
| `C_score`  | 0.20   | Fraction of point events with a decoded running score |
| `C_volume` | 0.10   | `min(total_events / 50, 1.0)` — penalises near-empty files |

| Range  | Meaning |
|--------|---------|
| 90–100 | High confidence — all sections present, nearly all events parsed |
| 70–89  | Good — minor gaps |
| 50–69  | Moderate — notable event parsing gaps |
| < 50   | Low — likely incomplete or non-standard file |

## Round-Trip Score

```
RTS = 100 × (0.55 × line_match_ratio + 0.25 × section_coverage + 0.20 × scout_match_ratio)
```

Scout lines are always 100% matched (stored and replayed verbatim from `raw`). Use `--verbose` to see changed lines (round-trip check is implied automatically).

## DVW File Format

Plain-text, Windows-1252, CRLF line endings. Targets DataVolley 4.x format `2.0`.

| Section                | Contents |
|------------------------|----------|
| `[3DATAVOLLEYSCOUT]`   | Generator metadata, timestamps |
| `[3MATCH]`             | Date, league, season, scout ID |
| `[3TEAMS]`             | Team names, coaches, colours |
| `[3MORE]`              | Venue, city, referee |
| `[3COMMENTS]`          | Free-text or per-set comments |
| `[3SET]`               | Per-set scores (home-first order) |
| `[3PLAYERS-H/V]`       | Player rosters |
| `[3ATTACKCOMBINATION]` | Attack play-code definitions |
| `[3SETTERCALL]`        | Setter call definitions |
| `[3WINNINGSYMBOLS]`    | Winning/losing evaluations per skill |
| `[3VIDEO]`             | Linked video file path |
| `[3SCOUT]`             | Play-by-play events |

### `[3SCOUT]` event format

```
[team][nn][skill][type][eval][code 2][target][start zone][end zone][subzone][subtype][players][special][custom][;tail;fields...]
```

Fixed positions; `~` fills an empty one. DataVolley 4 writes the first 15 characters in full.

| Part    | Description |
|---------|-------------|
| team    | `*`=**home**, `a`=visiting |
| nn      | Jersey number (two digits, `$$`=unknown) |
| skill   | S/R/E/A/B/D/F |
| type    | H/M/Q/T/U/N/O |
| eval    | #/+/!/-///= |
| code    | Attack code (attacks) or setter call (sets) |
| target  | Sets: F/B/C/P/S |
| zones   | Start and end zone 1–9, subzone A–D |

**Tail fields** (semicolon-separated): 1=`point_phase` (`s` side-out / `p` break-point point), 2=attack phase,
4–6=start/mid/end coordinate, 7=`video_time`, 8=`set_number`, 9/10=home/visiting setter position,
11=video file number, 12=video time in seconds, 14–19=home lineup, 20–25=visiting lineup.

> Tail positions 9 and 10 are **setter positions (1–6)**, not scores. The running score is in `*p`/`ap` point lines.

**Special lines:**

| Line          | Format      | Decoded fields |
|---------------|-------------|----------------|
| Point         | `*p15:12`   | `point_home_score`, `point_visiting_score` (body is home:visiting) |
| Setter position | `*z3`     | `rotation_new_pos` |
| Substitution  | `*c12:17`   | `sub_out_jersey`, `sub_in_jersey` |
| Setter        | `*P18>LUp`, `*P1` | `setter_jersey` (`>LUp` = starting lineup) |
| Timeout       | `*T`        | `is_timeout` |
| Green code    | `a$$&H#`    | `evaluation`: `#` that team won the point, `=` it lost |

> Score ordering: `[3SET]` and point lines are **home-first**, like `[3TEAMS]`.

## SQLite Schema

All tables carry a `file_header_id` FK. Key tables:

- **`match`** — date, season, league, phase, match_number, home_indicator, competition_code, home_away, opponent_home_away, federation_match_id, category_code, scout_license_id
- **`team`** — team_index (0=home, 1=visiting), team_id, team_name, sets_won, coach, assistant_coach, team_color
- **`set_score`** — set_number, played, score_8/16/21, final_score, duration (all scores home-first)
- **`player`** — number, role (1=Libero…5=Setter), special_role (L/C/""), starting_position_s1–s5, foreign_player
- **`scout_event`** — full decoded event with `raw` column for lossless reconstruction; includes every code position (zones, subzone, subtype, players, special and custom code), coordinates, `point_phase`, all special-event fields, and 12 rotation jersey columns

## Known Limitations

- No official specification — format reverse-engineered from real files.
- Targets DataVolley 4.x format `2.0` only; lite edition files have shorter `[3MATCH]` lines.
- UTF-8 files (DataVolley 4) and Windows-1252 files (older versions) are read and written back in their own encoding.
- Scout lines are always lossless; DataVolley 4 files come back identical byte for byte.

## Undecoded Fields

- `[3MATCH]` `field9` (constant `"1"`) and `field11` (constant `"0"`) — meaning unknown.
- `[3MORE]` `duration1`/`duration2` — suspected warm-up or break timing; semantics unresolved.

## Release Notes

### v0.5.0 — 2026-12-08

- **Fixed:** `*` is the home team and `a` the visiting team (`team` H/V was swapped).
- **Fixed:** point lines and `[3SET]` are home-first (`point_home_score`/`point_visiting_score` were swapped).
- **Fixed:** skill codes are read at fixed positions; zones, subzone and skill type `N` were misread.
- **Fixed:** `*P` is the setter (`setter_jersey`); player start position `*` = entered as a substitute.
- **Fixed:** empty header keys (`GENERATOR-IDP:`) are kept; the round trip of DataVolley 4 files is byte-identical.
- New columns: `target_attack`, `skill_subtype`, `num_players`, `special_code`, `custom_code`, coordinates, `setter_jersey`, `file_header.encoding`.
- UTF-8 files read and written as UTF-8. `[3WINNINGSYMBOLS]` decoded (see README_verbose).

Existing databases are upgraded in place; re-import matches to fill the new fields.


### v0.4.0 — 2026-06-03

- `Player.field6`/`field7` renamed to `starting_position_s4`/`starting_position_s5`.
- `AttackCombination.field9` renamed to `is_back_row_attack: bool`.
- `ScoutEvent.custom1` renamed to `point_phase` (`"p"`=won the point, `"s"`=in-rally).
- `ScoutEvent.custom2` renamed to `attack_cone` (`"r"`=cross, `"s"`=line, `"p"`=pipe).
- End-subzone regex widened to `([A-Z]{0,3})` — correctly captures RC, RS, NRC, NRS, IRS, etc.
- Rally consequence parsing extended to `$$D` (block/dig) and `$$F` (freeball).
- Round-trip check made optional (`--rt`); reconstructed files named `rt_<name>.dvw`.
- `db2dvw` output written as `<name>.dvw/<name>.dvw` (each match in its own directory).

Databases from v0.3.x are **not compatible** and must be re-imported.

### v0.3.0 — 2026-06-01

- Rotation tail fields expanded to 12 individual columns.
- `match.venue_code` renamed to `match.competition_code`.
- New decoded fields: `home_indicator`, `federation_match_id`, `category_code`, `opponent_home_away`, `scout_license_id`, `more_info.venue`, `more_info.internal_ids`, `player.special_role`, `player.encoded_short`.
- Special-event lines fully decoded into typed fields.
- `[3SET]` visiting-first score ordering documented; `DvwFile.set_comments` added.

Databases from v0.2.x are **not compatible** and must be re-imported.

### v0.2.0 — 2026-05-30

- Round-trip accuracy introduced.
- `db2dvw` output to `output/dvw/`.
- `roundtrip.py` added to public API.
