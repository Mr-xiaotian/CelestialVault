# src/celestialvault/instances/inst_units.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_units.py`

## Module Description

Provides three human-readable unit types: `HumanBytes` (byte size), `HumanTime` (time duration), and `HumanTimestamp` (timestamp). All inherit from Python's built-in numeric types, with arithmetic behavior consistent with the underlying type, and are automatically formatted into human-readable form when printed.

## Imports

- `from __future__ import annotations`
- `re` - regular expressions (parsing strings)
- `datetime.datetime` - date and time
- `zoneinfo.ZoneInfo` - time zone information

## Classes

### `HumanBytes`

- Inherits: `int`
- Description: An `int`-based byte size class that automatically displays in a human-readable format (e.g. `"1GB 512MB"`). Supports initialization from a string or a number.

- Constructor: `__new__(cls, value)`
  - Parameters:
    - `value` (`int | str`): The number of bytes or a readable string (e.g. `"1GB 512MB"`, `"1.5GB"`). The string consists of one or more "number + unit" segments; the unit must be immediately adjacent to the number (`"1.5 GB"` with a space in between fails to parse).
  - Raises: `ValueError` - raised when no "number + unit" segment can be found in the string, or when an unknown unit appears (e.g. `"1XB"`).

- Class Attributes:
  - `_units` (`list[str]`): `["B", "KB", "MB", "GB", "TB"]`
  - `_unit_map` (`dict`): Mapping from units to byte counts (1KB=1024, 1MB=1024^2, ...).

- Methods:
  - `_parse_human(cls, text: str) -> int` (class method): Parses a human-readable string into a byte count. Supports combined formats such as `"1GB 512MB"`.
  - `_to_human(self) -> str`: Converts to a human-readable string; returns `"0B"` when the value is `<= 0`.
  - `_wrap(self, result)`: Wraps an arithmetic result back into `HumanBytes`.
  - `__str__`, `__repr__`: Human-readable display (`__repr__` has the form `HumanBytes(1610612736 -> 1GB 512MB)`).
  - `__add__`, `__sub__`, `__mul__`, `__floordiv__`, `__truediv__`, `__mod__`: Keeps the `HumanBytes` type after arithmetic (note that `__truediv__` truncates the result with `int()`).

- Usage Example:

```python
from celestialvault.instances.inst_units import HumanBytes

size = HumanBytes(1073741824)
print(size)  # "1GB"

size = HumanBytes("1GB 512MB")
print(int(size))  # 1610612736

total = HumanBytes(1024) + HumanBytes(2048)
print(total)  # "3KB"

print(HumanBytes(0))  # "0B"
```

- Related: Widely used by `inst_file.file_node`, `inst_file.file_tree`, and `inst_file.file_diff` to represent file sizes.

---

### `HumanTime`

- Inherits: `float`
- Description: Represents a readable time duration, in seconds. When printed, it is automatically formatted into the form `"1d 2h 3m 4s 0.50s"` (the whole-seconds part and the fractional-seconds part are displayed separately). Supports initialization from a string.

- Constructor: `__new__(cls, value: str | float | int)`
  - Parameters:
    - `value` (`str | float | int`): Number of seconds or a readable string (e.g. `"1d 2h 3m 4s"`).

- Class Attributes:
  - `_units` (`list[tuple[str, int]]`): `[("d", 86400), ("h", 3600), ("m", 60), ("s", 1)]`

- Methods:
  - `_parse_human(cls, text: str) -> float` (class method): Parses a human-readable string into seconds.
  - `_to_human(self, precision=2, show_zero=False) -> str`: Formats into a readable string.
    - Parameters:
      - `precision` (`int`): Precision of the fractional seconds, defaults to `2`.
      - `show_zero` (`bool`): Whether to display zero-valued units, defaults to `False`.
  - `__str__`, `__repr__`: Human-readable display.
  - `__add__`, `__sub__`, `__mul__`, `__truediv__`, `__floordiv__`, `__radd__`, `__rsub__`, `__rmul__`: Keeps the `HumanTime` type after arithmetic.

- Usage Example:

```python
from celestialvault.instances.inst_units import HumanTime

t = HumanTime(3661.5)
print(t)  # "1h 1m 1s 0.50s"

t = HumanTime("2h 30m")
print(float(t))  # 9000.0

total = HumanTime(60) + HumanTime(120)
print(total)  # "3m"
```

- Related: Returned by `HumanTimestamp.__sub__` as the time difference; used by the `inst_file` modules to represent time intervals.

---

### `HumanTimestamp`

- Inherits: `float`
- Description: A `float`-based UNIX timestamp (unit: seconds, supports fractions). Displayed as human-readable local time (including the time zone offset), with the default time zone `Asia/Shanghai`. Supports time zone switching, datetime conversion, and ISO 8601 output.

- Constructor: `__new__(cls, value: float | int | str | datetime, tz=None)`
  - Parameters:
    - `value` (`float | int | str | datetime`): A timestamp numeric value, an ISO string (e.g. `"2025-01-01 00:00:00"`), or a `datetime` object. Strings support pure digits (treated as a timestamp) and ISO format.
    - `tz` (`ZoneInfo | None`): Display time zone, defaults to `Asia/Shanghai`.
  - Raises: `ValueError` - raised when the string cannot be parsed; `TypeError` - raised when the initialization type is not supported.

- Class Attributes:
  - `DEFAULT_TZ`: `ZoneInfo("Asia/Shanghai")`

- Methods:

  #### `tz` (property)
  - Returns the current display time zone.

  #### `with_tz(self, tz)`
  - Signature: `with_tz(self, tz) -> HumanTimestamp`
  - Description: Returns a new object that only changes the display time zone (the epoch seconds are unchanged).

  #### `to_datetime(self, tz=None)`
  - Signature: `to_datetime(self, tz=None) -> datetime`
  - Description: Converts to a `datetime` object.

  #### `to_iso(self, tz=None, timespec='milliseconds')`
  - Signature: `to_iso(self, tz=None, timespec: str = 'milliseconds') -> str`
  - Description: Returns an ISO 8601 string (including the offset).

  #### `now(cls, tz=None)` (class method)
  - Signature: `now(cls, tz=None) -> HumanTimestamp`
  - Description: Returns a HumanTimestamp of the current time.

  #### Arithmetic Semantics
  The following is the measured behavior (`HumanTimestamp` inherits from `float`, so the order of some `isinstance` branches in the source affects the results):
  - `timestamp + seconds/HumanTime -> HumanTimestamp`
  - `timestamp + timestamp -> HumanTimestamp`: The two are added directly by their seconds (the branch in the source that "raises `TypeError` when adding a timestamp to a timestamp" is actually unreachable because `HumanTimestamp` itself is a `float`)
  - `timestamp - seconds/HumanTime/timestamp -> HumanTime` (time difference; subtracting a timestamp yields the number of seconds between the two, which may be negative)
  - `seconds - timestamp -> float` (`__rsub__` returns a plain `float`, not a `HumanTime`)
  - `timestamp * number -> HumanTimestamp`
  - `timestamp / number -> HumanTimestamp`; `timestamp / timestamp -> HumanTimestamp` (likewise because the `float` branch is hit first, returning the ratio wrapped as a timestamp rather than a `float`)
  - `timestamp // number -> HumanTimestamp`; `timestamp // timestamp -> HumanTimestamp`

- Usage Example:

```python
from celestialvault.instances.inst_units import HumanTimestamp, HumanTime
from zoneinfo import ZoneInfo

# 当前时间
now = HumanTimestamp.now()
print(now)  # "2025-03-25T12:49:22.104+08:00 (CST)"

# 从字符串创建
ts = HumanTimestamp("2025-01-01 00:00:00")
print(ts.to_iso())

# 时区切换
ts_tokyo = ts.with_tz(ZoneInfo("Asia/Tokyo"))
print(ts_tokyo)

# 时间差
diff = HumanTimestamp.now() - ts
print(diff)  # 如 "83d 12h 49m 22s 0.10s"（HumanTime 类型）

# 加秒数
future = now + HumanTime("1h 30m")
print(future)
```

- Related: Widely used by `inst_file.file_node`, `inst_file.file_tree`, and `inst_file.file_diff` to represent file modification times. `HumanTime` is used as the return type for time differences.
