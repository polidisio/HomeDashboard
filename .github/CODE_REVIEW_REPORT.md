# Code Review Report: HomeDashboard
Generated: 2026-12-11T00:14:03.031804

## Review: `monitor.py` (HomeDashboard)

Scope: `monitor.py` (189 lines). Supporting context read: `SPEC.md`, `index.html`, `monitoring_data.json`, and the `dirigera` 1.2.7 package installed locally.

---

_CRITICAL findings withheld from this public PR pending verification against the source code._

### 2. HIGH issues (should fix)

**H1 — `scan_and_record` overwrites the entire (growing) data file on every single scan (lines 54, 108)**
- Each run: `json.load` of the whole file → filter → `json.dump` with `indent=2`. Today that is **100,520 events / 16.5 MB**, rewritten in full. Every scan re-parses and re-serializes megabytes to append ~35 rows.
- Fix: (a) stop writing unchanged states (see H2); (b) store events as newline-delimited JSON or SQLite so appends are O(new rows); (c) at minimum drop `indent=2` and write compactly.

**H2 — Every scan appends an event for every light regardless of state change (lines 73-80)**
- The event log therefore records ~3,360 rows/day of mostly-identical snapshots, while the fields that matter (`switch_count`) are computed from the separate `devices_on` list. The events array is written but never read for statistics — it is pure bloat.
- Fix: append an event only on a state transition (`is_on` differs from the last known state), and derive the daily stats from that transition log.

**H3 — `switch_count` is inflated at every day boundary (lines 92-94)**
- `data["daily"][today]["devices_on"]` starts empty each new day, so the first scan of the day adds every device that is *already on* and increments `switch_count` — devices that were never switched that day.
- Confirmed in the real data: on `2026-07-05` the first scan (`00:01:22`) found 5 `Habitaciones` lights already on, and the recorded `Habitaciones.switch_count` is exactly **5** with no actual switch having occurred.
- Fix: persist last-known device states at a top level (e.g. `data["state"][name] = is_on`) outside the per-day bucket, and count a switch only on a real `off → on` transition.

**H4 — `minutes_on`, `total_on_minutes`, and `last_state` are dead metrics (lines 62, 85-87)**
- They are initialized to `0`/`None` and never written again. `get_stats` (line 128) sums `minutes_on` across 7 days — always `0`. The report prints usage figures that are structurally incapable of being non-zero.
- Fix: compute on-duration from the transition log (`on`→`off` intervals) and write `minutes_on`/`total_on_minutes` from those intervals; set `last_state` while scanning.

**H5 — No error handling around the hub call (lines 51-52)**
- `hub.get_lights()` performs a network call with `timeout=10`; any `requests` exception (hub offline, Wi-Fi flap, TLS error) produces a raw traceback and a non-zero exit, and no data is recorded for that interval.
- Fix: wrap in `try/except requests.RequestException`, retry with exponential backoff, and exit with a clear message instead of a stack trace.

**H6 — TLS verification is disabled on a LAN request that carries the bearer token (library dependency of lines 11, 18-19)**
- `dirigera` 1.2.7 issues every request with `verify=False` and calls `urllib3.disable_warnings(InsecureRequestWarning)` (see `hub/hub.py`). The token therefore travels over a connection whose certificate is not validated, and the warning that would normally reveal this is suppressed.
- Fix: pin the hub's self-signed CA and verify against it (or run the hub call over a trusted path), and at minimum stop globally suppressing `InsecureRequestWarning`.

**H7 — `os.environ["DIRIGERA_TOKEN"]` at import time (line 15)**
- A missing env var raises a bare `KeyError: 'DIRIGERA_TOKEN'` with no guidance, and it makes `import monitor` impossible in any context that doesn't have the variable set (tests, linting, other tooling).
- Fix: `TOKEN = os.environ.get("DIRIGERA_TOKEN")` and raise a clear `SystemExit("Set DIRIGERA_TOKEN ...")` only when a hub call is actually made. Do the same for `HUB_IP` (line 14) and `DATA_FILE` (line 16), which are hardcoded to one machine and one absolute path (`/Users/jmaudisio/Projects/HomeDashboard/...` — note this is *not* the repo path, which is why the repo copy is stale).

---

### 3. MEDIUM issues (consider fixing)

**M1 — `get_room` (lines 31-47) hand-rolls room assignment that the API already provides**
- The `dirigera` models expose `Device.room: Optional[Room]` with a `name` field, populated straight from the hub's `/devices` payload. The substring heuristics instead misclassify real devices: `Ducha Jose`/`Ducha Mary` → `Otros` (should be `Baño`), and `Ender`, `Escalera`, `Vestidor`, `Mary 2..4` → `Otros`. The `elif` chain is also order-fragile (`'hab'` before `'baño'`, `'despacho'` before `'desvan'`).
- Fix: `room = light.room.name if light.room else "Otros"`, and keep the heuristic only as a fallback.

**M2 — `get_stats` returns two incompatible shapes (lines 116-131)**
- `today_only=True` returns the raw daily bucket (`rooms`, `total_on_minutes`, `devices_on`), while the 7-day branch returns `{"rooms", "total_on_minutes"}` with no `devices_on`. Any caller branching on the flag breaks.
- Fix: normalize both branches to the same dict.

**M3 — `get_stats` assumes a well-formed `daily` entry (line 125)**
- `data["daily"][day]["rooms"]` raises `KeyError` on any day entry missing `rooms` (hand-edited file, partial write from C3, older schema). Use `.get(day, {}).get("rooms", {})`.

**M4 — No locking around read-modify-write**
- A cron-driven scan overlapping a manual run silently loses one of the two updates (last writer wins on the whole file). Two concurrent `scan` invocations also both count the same switch.
- Fix: `fcntl.flock` on a lock file, or move to SQLite with a transaction.

**M5 — Transitions between scans are invisible**
- State is sampled at poll granularity, so a light toggled off and on between two scans is recorded as never switched, and one left on all night is credited to the next day (see H3). Switch counts are therefore a lower bound with a day-boundary bias.
- Fix: subscribe to the hub's websocket event feed (`Hub.create_event_listener` exists in the library) instead of polling, or document the sampling limitation in the report output.

**M6 — `open()` without explicit encoding (lines 23, 28)**
- Device names contain non-ASCII (`Salón`, `Baño`, `Desván`). Under a non-UTF-8 locale, `json.dump` raises `UnicodeEncodeError` mid-write — which, given C3, destroys the file.
- Fix: `open(..., encoding="utf-8")` on both read and write.

**M7 — Only lights are monitored (lines 52)**
- `hub.get_lights()` filters `type == "light"`. The spec lists 2 blinds and motion sensors, which are never scanned or recorded.
- Fix: use `hub.get_blinds()` / `hub.get_motion_sensors()` and generalize the event schema.

**M8 — Event pruning compares ISO-8601 strings (line 101)**
- `e["timestamp"] > cutoff` is a lexicographic comparison of timestamps that also mixes precision (`%f` present vs. absent). It works only because every row is written by this same code path; any imported or older-format row will prune incorrectly.
- Fix: parse with `datetime.fromisoformat()` and compare datetimes.

**M9 — `devices_on` is a list used as a set (lines 92-97)**
- `name not in devices_on` and `.remove(name)` are O(n) per light per scan, and duplicate names across rooms would collide.
- Fix: use a `set` (or a dict keyed by device id) for membership.

---

### 4. MINOR suggestions (nice to have)

- **m1** `monitor.py:178` — `import sys` inside the `__main__` block; use `argparse` for `scan`/`stats` instead of manual `sys.argv` indexing (also gives `--help` and validates typos like `scn`).
- **m2** `monitor.py:109` — `scan_and_record()` returns `data` but no caller uses the return value; return `None` or the summary you actually want.
- **m3** `monitor.py:161,171` — the bar is silently capped at 20 (`min(switches, 20)`) with no overflow marker; print `20+` or scale the bar so the report doesn't understate usage.
- **m4** `monitor.py:34-45` — inconsistent accent handling in room labels (`'Salón'`/`'Baño'`/`'Desván'` accented vs. `'Habitaciones'`/`'Entrada'`/`'Despacho'` not). Normalize with `unicodedata` so comparisons and grouping are stable.
- **m5** `monitor.py:16` — `DATA_FILE` points outside the repo; make it relative to the script (`Path(__file__).parent`) so the repo and the runtime agree on one file.
- **m6** `monitor.py:112` — `get_stats` re-reads the whole 16 MB file via `load_data()`; `print_report` (line 135) then reads it again. Pass the loaded data in.
- **m7** `monitor.py:104-106` — daily retention is 90 days while event retention is 30; the two windows are unrelated and unexplained. Align them or name the constants.

---

### Summary

The file is functional but has four serious problems that need attention before it is used again: **(1)** a still-valid hub token is in the public repo's git history, **(2)** a generated file containing private occupancy data is published on the public repo, **(3)** the data file can be destroyed irrecoverably by a non-atomic write, and **(4)** every statistic the script reports is either wrong at day boundaries (`switch_count`) or structurally always zero (`minutes_on`, `total_on_minutes`). Beyond those, the O(file-size) rewrite per scan, the absent error handling around the hub call, and the `verify=False` TLS handling of the token are the main robustness and security gaps. The event log is written but never used for statistics and should be replaced with a transition-based, append-only store.