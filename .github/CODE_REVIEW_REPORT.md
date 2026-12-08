# Code Review Report: HomeDashboard
Generated: 2026-12-09T00:28:20.428918

I read all 5 source files (the repo has only `monitor.py`, `index.html`, `index_new.html`, `SPEC.md`, `monitoring_data.json`). Report focused on `monitor.py` as instructed.

# Code Review: monitor.py

_CRITICAL findings withheld from this public PR pending verification against the source code._

## HIGH

**4. `monitor.py:92-94` — phantom switch counts at the start of each day**
`devices_on` is initialized empty for a new day (line 63), so the first scan of the day counts every light that was *already on* at midnight as a switch. A light left on overnight is credited with a switch every day it stays on.
**Fix:** seed the day's `devices_on` from the previous day's final event state, or only count a switch when the previous scan for that device had a different state.

**5. `monitor.py:80` — an event is appended for every light on every scan, regardless of state change**
35 lights × every scan = unbounded event growth for zero information. The file already holds 595 events (100 KB) and grows with every run; the 30-day prune (line 101) only trims by time.
**Fix:** record an event only on a state transition, or store one snapshot per scan (a list of states) rather than one event per device.

**6. `monitor.py:21-29` — no error handling around file I/O; `save_data` is non-atomic**
`json.load` raises `JSONDecodeError` on a truncated/corrupt file (very plausible, see #7), and `json.dump` writes in place, so a crash mid-write destroys the whole history. There is no backup or recovery.
**Fix:** write to a temp file and `os.replace` atomically, keep a `.bak`, and catch `JSONDecodeError` in `load_data` (fall back to the backup, or start fresh with a warning).

**7. `monitor.py:52` — hub/network failures abort the entire scan with no recovery**
`hub.get_lights()` has no timeout, no retry, and no `try/except`; a Wi-Fi blip or hub restart raises out of `scan_and_record()` and nothing is recorded — and because `save_data` is at the end, the whole run is lost.
**Fix:** wrap the call, retry with backoff (as the SPEC's error-handling section requires), and still persist whatever partial data was gathered.

**8. `monitor.py:80,59` — `KeyError` on non-standard JSON payloads**
`load_data()` returns the parsed dict as-is; if the file lacks `"events"` or `"daily"` (older/partial schema), line 80 and line 59 raise `KeyError`.
**Fix:** normalize in `load_data`: `data.setdefault("events", []); data.setdefault("daily", {})`.

## MEDIUM

**9. `monitor.py:100-101` — event pruning relies on lexicographic string comparison of ISO timestamps**
`e["timestamp"] > cutoff` works only because both happen to be naive local `isoformat()` strings. It breaks with mixed precision (`isoformat()` omits microseconds when `microsecond == 0`, giving a 19-char vs 26-char prefix) and with any timezone-aware timestamp.
**Fix:** parse with `datetime.fromisoformat(e["timestamp"]) > cutoff_dt`, and use `datetime.now().astimezone()` for timezone-aware stamps.

**10. `monitor.py:116-118` — `get_stats(today_only=True)` returns a different shape than the 7-day branch**
The `today` branch returns the raw daily record (keys `rooms`/`total_on_minutes`/`devices_on`, rooms containing `last_state`); the other returns `{"rooms", "total_on_minutes"}` with room dicts of `{minutes_on, switch_count}`. Callers cannot treat the two consistently, and the empty case returns `{}` — `stats["rooms"]` then raises `KeyError`.
**Fix:** always return the same normalized shape; return `{"rooms": {}, "total_on_minutes": 0}` when the day is absent.

**11. `monitor.py:14` — hub IP hardcoded and inconsistent with the frontend**
`HUB_IP = "192.168.1.226"` here, while `index.html:786` uses `http://192.168.1.172:9876/api`. Two different hosts for one hub.
**Fix:** read from the environment (`DIRIGERA_IP`) and use the same value in both.

**12. `monitor.py:31-47` — room detection by fragile substring matching**
`get_room` relies on `in` over the lowercased name with hardcoded accented/unaccented variants. It misclassifies on any name outside the list (`Escalera`, `Vestidor`, `Ender`, `Café` → `"Otros"`) and can misfire on words containing the token (`'hab'` matching any word starting with "hab"). Ordering bugs are latent too — `'despacho'` is tested before `'desvan'`, and `'hab'` before `'baño'`.
**Fix:** use an explicit ordered list of (substring, room) pairs — ideally fetched from the hub's own room metadata — and normalize accents with `unicodedata.normalize("NFKD", name)` so `'salón'`/`'desvan'` variants are not maintained by hand.

**13. `monitor.py:122-129` — 7-day window double-counts nothing but the daily stats are already 30+ days stale**
Not a bug per se, but `range(7)` includes today while the `daily` map is only ever written by `scan_and_record`, so if the scan cron has not run, the "LAST 7 DAYS" section silently shows zeros rather than indicating staleness.
**Fix:** surface the age of the newest event in the report and flag it when older than a threshold.

**14. `monitoring_data.json` (tracked) contains household device names and usage patterns**
Device names like `Baño Jose 1`, `Mary 4`, `Ender` and room occupancy patterns are committed to the public repo. `.gitignore` only excludes `.env`.
**Fix:** untrack the data file, add it to `.gitignore`, and ship a small empty template instead.

## MINOR

- **`monitor.py:11` — third-party dependency has no pinned requirement.** No `requirements.txt` / `pyproject.toml` exists; `dirigera` is imported unguarded at module top, so the module can't even be imported for offline `stats` work without the package installed. Add a `requirements.txt` and move the import into `get_hub()`.
- **`monitor.py:178` — `import sys` inside `__main__`.** Move to the top with the other imports.
- **`monitor.py:29` — `json.dump(..., indent=2)` without `ensure_ascii=False`.** Room names like `Salón` are stored escaped as `\u00f3`. Add `ensure_ascii=False` for readable files, and use `encoding="utf-8"` explicitly on both read and write.
- **`monitor.py:141,147,152` — emoji in CLI output.** Prints `🏠`, `📊`, `💡` etc.; breaks on non-UTF-8 terminals and is awkward for log parsing.
- **`monitor.py:161,171` — `"█" * min(switches, 20)`** silently caps the bar, so 5 and 25 switches look identical apart from the number. Fine, but a scale marker would be clearer.
- **`monitor.py:97` — `list.remove(name)` inside the per-light loop** is O(n²) over devices. Negligible at 35 devices; use a set if the count grows.
- **`monitor.py:11` vs `index.html:786`** — the frontend stores the token in `localStorage` and prompts for it; `monitor.py` uses an env var. The env-var approach is better; the HTML path remains XSS-exposed and should be noted as follow-up (out of scope here).

---

**Summary:** the file is not clean — 3 critical issues (import-time `KeyError`, wrong hardcoded data path making the tracked JSON stale, and the entirely non-functional `minutes_on` counter), plus 5 high issues around error handling, atomicity, day-boundary counting, and event-volume growth. The core data-collection loop works, but the analytics it feeds (`minutes_on`, `total_on_minutes`, `last_state`) are all stubs, so the reported usage statistics are currently zeros.