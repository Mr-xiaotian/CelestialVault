# tests/test_findiff.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the diff comparison capability of `celestialvault.instances.inst_findiff.Findiffer`, covering both plain string diffs and key-value pair (dictionary) diffs.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `Findiffer` | `src/celestialvault/instances/inst_findiff.py` | Splits by delimiters and highlights differing fragments in the output |
| `str_to_dict` | `src/celestialvault/tools/TextTools.py` | Parses Cookie-style strings into dictionaries, used by `fd_dict` |

## Test Focus

### `test_fd_str`

- Creates a `Findiffer("[", "]", "[]")` instance, controlling output with the three marker parameters `norm_end`, `diff_end`, and `split_part_str`.
- Compares 6 string pairs in sequence, covering:
  - Local difference in pure digits: `"1657"` vs `"1626"`
  - Digits with letters mixed in: `"1234dtyjdtyjdtyj6789"` vs `"123456789"`
  - Numbers with different digit counts: `"1239945"` vs `"2923476"`
  - Strings in key-value form: `"WBtopGlobal_register_version=..."` vs `"wb_view_log=..."` (including `=` and `\*`)
  - Single-character difference: `"GGT"` vs `"GTT"`
  - No characters in common: `"132"` vs `"456"`
- `fd_str` writes the diff and similarity directly to the console; the test makes no assertions.

### `test_fd_dict`

- Uses `str_to_dict(str_0, line_delimiter=";", key_value_delimiter="=")` to parse two browser Cookie strings into dictionaries.
- Calls `findiffer.fd_dict(dict_a, dict_b)` to output added, removed, and modified key-value pairs.
- Again only prints results without assertions.

## How to Run

```bash
uv run pytest tests/test_findiff.py -s
```

> The `-s` flag is required, otherwise the highlighted output of `Findiffer` is not visible; the test's value lies in manually checking whether the diff markers match expectations.
