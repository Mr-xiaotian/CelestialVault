# tests/test_units.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the construction, arithmetic, formatting, and time zone switching of the three "human-readable" numeric types `HumanBytes`, `HumanTime`, and `HumanTimestamp` in `celestialvault.instances.inst_units`.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `HumanBytes` | `src/celestialvault/instances/inst_units.py` | Subclasses `int`, supports parsing strings such as `"1GB 512MB"` and human-readable `__str__` / `__repr__` |
| `HumanTime` | `src/celestialvault/instances/inst_units.py` | Subclasses `float`, supports parsing `"2h 15m 30s"`, negative durations, and arithmetic |
| `HumanTimestamp` | `src/celestialvault/instances/inst_units.py` | Timestamp wrapper supporting `now()`, `with_tz()`, `to_iso()`, and time difference arithmetic |

## Test Focus

### `test_human_types`

- **HumanBytes**
  - Constructed from the integer `123456789`
  - Parsed from the string `"1GB 512MB"` (multiple numeric segments summed)
  - Tests the result types and display of `b1 + b2` and `b1 * 2`
  - Prints `repr(b1)`
- **HumanTime**
  - Constructed from the float seconds value `5400.0`
  - Parsed from the string `"2h 15m 30s"`
  - Tests `t1 + t2` and `t1 * 3`
  - Prints the display of the negative duration `HumanTime(-3700)`
- **HumanTimestamp**
  - Constructed from the float timestamp `1742978962.1039817`
  - Calls `HumanTimestamp.now()` to obtain the current time
  - `ts2 - ts1` should return `HumanTime`
  - Tests `ts1 + 60` and `repr(ts1)`
  - `ts1.to_iso()` outputs an ISO format
  - `ts1.with_tz(ZoneInfo("UTC"))` switches the time zone

## Notes

> This test has no assertions; all results are output via `print`, used to observe the string representations and arithmetic return types of the three types; `-s` must be added when running.

## How to Run

```bash
uv run pytest tests/test_units.py -s
```
