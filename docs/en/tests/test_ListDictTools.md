# tests/test_ListDictTools.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the four basic utilities of `celestialvault.tools.ListDictTools`: removing list elements, rule-based batch replacement, dictionary key set operations, and batching an iterator.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `list_removes` | `src/celestialvault/tools/ListDictTools.py` | Removes all specified values from a list and returns a new list |
| `list_replace` | `src/celestialvault/tools/ListDictTools.py` | Batch-replaces list elements according to `(old value, new value)` rules |
| `dictkey_mix` | `src/celestialvault/tools/ListDictTools.py` | Returns the union, intersection, and individual differences of two dictionaries' keys |
| `batch_generator` | `src/celestialvault/tools/ListDictTools.py` | Splits an iterable into batches of a fixed size |

## Test Focus

### `test_list_removes`

- Input `[1, 2, 3, 2, 4, 2]`, removing all `2`.
- The expected output given in the log is `[1, 3, 4]`.

### `test_list_replace`

- The input list mixes integers, strings, lambdas, nested lists, and other types: `[1, 2, "123456", "dfg3", [51, "a"], lambda x: x]`.
- The replacement rules cover exact value replacement `(2, 5)`, substring replacement `("123", "321")`, string to number `("dfg3", 6)`, replacement by function object `(lambda x: x, "def")`, and whole-list replacement `([51, "a"], [15, "b"])`.
- The expected output in the log is `[1, 5, '321456', 6, [15, 'b'], 'def']`.

### `test_dictkey_mix`

- Inputs `dict_a = {"a": 1, "b": 2, "c": 3}` and `dict_b = {"b": 2, "c": 4, "d": 5}`.
- Verifies the returned four-tuple:
  - `key_max`: key union `['a', 'b', 'c', 'd']`
  - `key_min`: key intersection `['b', 'c']`
  - `dif_key_a`: keys unique to A `['a']`
  - `dif_key_b`: keys unique to B `['d']`

### `test_batch_generator`

- Input `iter(range(1, 11))` with batch size `3`.
- Expected splitting into `[[1, 2, 3], [4, 5, 6], [7, 8, 9], [10]]`, where the last batch holds the remainder that does not fill a batch.

## Notes

> All four tests only print "input / expected / actual" through `logging.info` and have no `assert`. pytest only flags runtime exceptions, so correctness must be confirmed manually against the logs; add `-s` when running and configure the log level to see the output.

## How to Run

```bash
uv run pytest tests/test_ListDictTools.py -s
```
