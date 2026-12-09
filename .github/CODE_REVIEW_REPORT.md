# Code Review Report: HomeDashboard
Generated: 2026-12-10T00:35:30.017395

I have full context now. Here is my review.

---

# Code Review: `monitor.py` (HomeDashboard)

**Scope:** `monitor.py` (189 lines) — the only Python source file in the repo. Cross-checked against the `dirigera` package API (`hub/hub.py`, `devices/light.py`) and the committed `monitoring_data.json`.

---

_CRITICAL findings withheld from this public PR pending verification against the source code._

## 2. HIGH (should fix)

### H1 — `DATA_FILE` points outside the repository
`monitor.py:16`
```python
DATA_FILE = "/Users/jmaudisio/Projects/HomeDashboard/monitoring_data.json"
```
The script lives in the repo, but writes to an absolute path in a *different* checkout (`~/Projects/HomeDashboard`). The committed `monitoring_data.json` at the repo root is never read or updated by the script, so anything serving that file (the dashboard) shows stale data, and running from a fresh clone writes to a directory that may not exist → `FileNotFoundError` in `save_data`.

**Fix:** resolve relative to the script, and allow an override:
```python
DATA_FILE = os.environ.get(
    "HOME_DASHBOARD_DATA",
    str(Path(__file__).resolve().parent / "monitoring_data.json"),
)
```

### H2 — The `minutes_on` / `total_on_minutes` metrics are never computed
`monitor.py:84-88, 128`
`room_stats["minutes_on"]` is initialized to `0` and never updated anywhere in the file. `total_on_minutes` (`:62`) is likewise never incremented. The entire "usage minutes" feature is dead code — confirmed by the committed data, where every room shows `minutes_on: 0`. `last_state` (`:87`) is also never written and stays `null`.

**Fix:** either compute duration from consecutive events (see H3, which already records them) or remove the fields so the report doesn't advertise zero-valued metrics.

### H3 — `events` grows without bound and is fully rewritten each scan
`monitor.py:80, 99-101, 108`
Every scan appends one event per light — 34 lights in this hub. The 30-day prune keeps them all, so at a 5-minute cadence that's ~34 × 288 = **~9,800 events/day**, ~300k events / ~50 MB file within 30 days. Each scan does a full `json.load` + `json.dump` of that file (`load_data`/`save_data`), so both time and memory grow linearly with history. The current committed file is already 100 KB for 595 events.

**Fix:** record an event only on *state change* (compare with `last_state`), not on every poll; and store events in an append-only file (JSONL) or a SQLite DB rather than rewriting one JSON blob.

### H4 — `switch_count` semantics are wrong and inflated
`monitor.py:92-97`
`switch_count` is incremented when a light transitions to on, but:
- Only the *on* transition is counted; the *off* transition is ignored, so it counts "turn-ons", not "switches".
- `devices_on` is per-day, so the first scan of each day counts every already-on light as a switch.
- The count is stored per **room**, so it aggregates turn-ons from all lights in the room — the report labels it "switches today" without clarifying this.

**Fix:** count both transitions (or rename the field to `turn_on_count`), and seed `devices_on` from the previous day's final state instead of an empty list.

### H5 — No error handling around the hub call or file I/O
`monitor.py:52`, `23-24`, `28-29`
`hub.get_lights()` performs an HTTPS request and raises `requests.HTTPError`/`ConnectionError` on any failure (hub offline, Wi-Fi drop, expired token). The whole scan aborts and the traceback is the only output. Similarly, `json.load` on a truncated/corrupted file raises `JSONDecodeError`, and `save_data` writes in place, so an interruption mid-`json.dump` **destroys the entire dataset**.

**Fix:** wrap the hub call in `try/except` and report a clean message; write to a temp file and `os.replace()` for atomicity:
```python
def save_data(data):
    tmp = DATA_FILE + ".tmp"
    with open(tmp, "w") as f:
        json.dump(data, f, indent=2)
    os.replace(tmp, DATA_FILE)
```
Plus a `try/except json.JSONDecodeError` in `load_data` that falls back to a backup rather than crashing.

---

## 3. MEDIUM (consider fixing)

### M1 — `load_data` doesn't guarantee the expected schema
`monitor.py:21-25`
If the file exists but was written by an older version (or truncated to `{}`), `data["events"]` / `data["daily"]` raise `KeyError` later at `:59`, `:80`, `:83`. Use `data.setdefault("events", [])` / `data.setdefault("daily", {})`.

### M2 — Devices are identified by display name, not stable ID
`monitor.py:68, 92-97`
`custom_name` is user-editable. Two lights with the same name collide in `devices_on`, and renaming a light silently splits its history (and can leave a stale entry that never clears, since the old name is never re-added/removed). Key state by `light.id` and store the name for display.

### M3 — `get_room()` substring heuristics misclassify rooms
`monitor.py:31-47`
- `"Ducha Jose"` and `"Ducha Mary"` → `Otros`, not `Baño`.
- `"Ender"`, `"Vestidor"`, `"Mary 2/3/4"` → `Otros`.
- `'hab'` matches any name containing "hab", and `'desvan'` is checked *after* `'despacho'`; ordering is implicit and undocumented.
Use an explicit mapping table (device name → room) or a prefix/substring table checked in a documented priority order.

### M4 — Inconsistent return shape from `get_stats()`
`monitor.py:111-131`
The `today_only=True` branch returns a raw day dict (`{"rooms": ..., "devices_on": ...}`), while the default branch returns a normalized `{"rooms": ..., "total_on_minutes": ...}`. Callers must special-case it; `today_data.get("rooms", {})` at `:159` shows the smell. Normalize both branches to the same shape.

### M5 — No concurrency protection on the data file
Two overlapping `scan` invocations (e.g. a long scan plus a cron tick) can interleave read-modify-write and lose events or corrupt the file. Use an advisory lock (`fcntl.flock`) around the read-modify-write cycle.

### M6 — `print_report()` reads the file twice
`monitor.py:135` and `:168` (via `get_stats()` → `load_data()`) each perform a full parse of the file. Pass the loaded data into the stats function instead.

---

## 4. MINOR (nice to have)

- **`monitor.py:9, 55, 100, 114, 136` — naive local timestamps.** `datetime.now()` produces naive local times with no timezone, so events are ambiguous across DST changes and across machines. Use `datetime.now(timezone.utc)` (or `ZoneInfo("Europe/Madrid")`).
- **`monitor.py:100-101` — lexical timestamp comparison.** `e["timestamp"] > cutoff` works only because the format is uniform; any event with a different format (or a missing `"timestamp"` key, → `KeyError`) breaks it. Parse with `datetime.fromisoformat()` instead.
- **`monitor.py:104` — inconsistent retention.** Events are kept 30 days but daily aggregates 90 days; the daily dict is the one that actually matters. Make the policy consistent or document it.
- **`monitor.py:62, 159` — `total_on_minutes` is dead.** Never updated (see H2) and never printed.
- **`monitor.py:178` — `import sys` inside `__main__`.** Move to the top of the module for consistency.
- **`monitor.py:78` — `getattr(attrs, "light_level", None)`** on a pydantic model that always defines the field; `attrs.light_level` is clearer. Note `light_level` is `0-100` while `is_on` is separate, so a dimmed-but-off light still reports 100.
- **`monitor.py:161, 171` — bar rendering** truncates at 20 with no indication that the value was clipped; consider showing `20+`.

---

## 5. Noted but out of scope

- The `dirigera` library calls `requests.get(..., verify=False)`, i.e. **TLS certificate validation is disabled** for the hub connection (`hub.py`, `get`/`patch`/`post`). `monitor.py` inherits this. It's a library-level issue, but worth flagging if the token ever traverses an untrusted network path.
- `index.html:785` stores the Dirigera token in `localStorage` — outside the requested scope (`monitor.py` only), but it's the weaker of the two credential-handling approaches in this repo; `monitor.py`'s env-var approach is the better one.

---

**Bottom line:** the file is functional but not production-ready. The two blockers are **C1** (import-time crash without the env var) and **H1** (writes to the wrong filesystem path). **H2/H3** mean the core "usage minutes" metric is permanently zero and the event log will grow unboundedly with a full-file rewrite per scan.