# tests/test_Utilities.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the object memory estimation and function timing decorator of `celestialvault.tools.Utilities`.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `get_total_size` | `src/celestialvault/tools/Utilities.py` | Recursively computes the memory usage of containers such as lists, tuples, sets, and dictionaries, returning `HumanBytes` |
| `log_time` | `src/celestialvault/tools/Utilities.py` | Decorator that records the execution time of the decorated function |

## Test Focus

### `test_get_total_size`

- Builds a composite object containing lists, tuples, sets, and nested dictionaries at once:

  ```python
  data = {
      "key1": [1, 2, 3],
      "key2": (4, 5),
      "key3": {6, 7, 8},
      "key4": {"nested_key": [9, 10]},
  }
  ```

- Calls `get_total_size(data)`; the expected output given in the log is approximately `1KB 423B`.

### `test_log_time`

- Uses `@log_time` to decorate a function `print_num` that calls `time.sleep(num)` and then prints the number.
- Calls `print_num(5)` to check whether the decorator outputs the elapsed time without changing the original function's behavior.

## Notes

> Both tests only write logs and make no assertions; the result of `get_total_size` depends on the Python version and object layout, so the expected value is for reference only.

## How to Run

```bash
uv run pytest tests/test_Utilities.py -s
```
