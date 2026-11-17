# src/celestialvault/tools/Utilities.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/tools/Utilities.py](../../src/celestialvault/tools/Utilities.py)

## Module Description

General utility module that provides practical features such as time formatting, function equality comparison, object memory size calculation, and function execution time logging.

## Imports

```python
import sys
import time
from collections.abc import Callable, Container, Mapping
from functools import wraps
from time import localtime, strftime
from types import FunctionType

from ..instances.inst_units import HumanBytes
```

## Top-level Functions

### `get_format_time`

- Signature: `def get_format_time(now_time=None) -> str`
- Description: Gets a formatted time string
- Parameters:
  - `now_time`: Timestamp, defaults to the current time
- Returns: A formatted time string, such as "2024-01-01 12:00:00"
- Usage Example:
  ```python
  from celestialvault.tools.Utilities import get_format_time

  print(get_format_time())  # "2024-01-01 12:00:00"

  import time
  print(get_format_time(time.time() - 3600))  # 一小时前
  ```
- Related: `log_time`

### `functions_are_equal`

- Signature: `def functions_are_equal(func1: Callable, func2: Callable) -> bool`
- Description: Determines whether two functions are equal by comparing attributes such as bytecode, constants, and variable names
- Parameters:
  - `func1` (Callable): The first function
  - `func2` (Callable): The second function
- Returns: Returns True if the two functions are equal, otherwise returns False
- Usage Example:
  ```python
  from celestialvault.tools.Utilities import functions_are_equal

  def add(a, b): return a + b
  def add2(a, b): return a + b

  print(functions_are_equal(add, add2))  # True
  ```
- Related: `celestialvault.tools.ListDictTools.list_replace`

### `get_total_size`

- Signature: `def get_total_size(obj, seen=None) -> HumanBytes`
- Description: Recursively calculates the total memory size of an object and its internal elements
- Parameters:
  - `obj`: Any Python object
  - `seen`: Used to record objects that have already been visited, to avoid double counting
- Returns: The total memory size occupied by the object (HumanBytes)
- Usage Example:
  ```python
  from celestialvault.tools.Utilities import get_total_size

  data = {"key": [1, 2, 3], "nested": {"a": "hello"}}
  size = get_total_size(data)
  print(f"Total size: {size}")
  ```
- Related: None

### `log_time`

- Signature: `def log_time(func: Callable) -> Callable`
- Description: A decorator that records the execution time of a function
- Parameters:
  - `func` (Callable): The function to decorate
- Returns: The decorated function
- Usage Example:
  ```python
  from celestialvault.tools.Utilities import log_time

  @log_time
  def heavy_task():
      import time
      time.sleep(1)
      return "done"

  result = heavy_task()
  # [heavy_task] 开始执行: 2024-01-01 12:00:00
  # [heavy_task] 结束执行: 2024-01-01 12:00:01
  # [heavy_task] 总耗时: 1.0012 秒
  ```
- Related: `get_format_time`
