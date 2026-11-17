# tests/test_TextTools.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the string cleaning, dictionary parsing, text validity statistics, table formatting, and Reed-Solomon encoding/decoding of `celestialvault.tools.TextTools`, as well as the matching container size computation in `NumberUtils`.

## Modules Under Test

| Symbol | File | Description |
|------|------|------|
| `pro_slash` | `src/celestialvault/tools/TextTools.py` | Collapses redundant backslash escapes and restores `\/` to `/` |
| `str_to_dict` | `src/celestialvault/tools/TextTools.py` | Parses a string into a dictionary by line delimiter and key-value delimiter |
| `calculate_valid_chinese_text` | `src/celestialvault/tools/TextTools.py` | Computes the proportion of Chinese characters in the whole text |
| `calculate_valid_text` | `src/celestialvault/tools/TextTools.py` | Computes the proportion of valid characters in the whole text |
| `format_table` | `src/celestialvault/tools/TextTools.py` | Renders two-dimensional data into a text table with column names and row numbers |
| `string_split` | `src/celestialvault/tools/TextTools.py` | Splits by delimiter and discards empty fragments |
| `rs_encode` / `rs_decode` | `src/celestialvault/tools/TextTools.py` | Reed-Solomon encoding and error-correcting decoding |
| `pad_bytes` / `unpad_bytes` | `src/celestialvault/tools/TextTools.py` | Pads to a target length and removes padding via the length header |
| `choose_square_container` / `redundancy_from_container` | `src/celestialvault/tools/NumberUtils.py` | Computes the square container side length, effective payload, and redundancy length based on payload length and threshold |

## Test Focus

### `test_pro_slash`

- Three input groups cover, respectively:
  - Mixed slashes and single backslashes: `"(W//R\S/H\\U)"`, which should remain unchanged
  - Escaped-slash URL: `https:\/\/...`, which should be restored to `https://...`
  - Repeated backslashes: `r"this\\is\a\\test\\\\string"`, where paired backslashes collapse into a single one
- Both expected and actual values are written to the log; no assertions.

### `test_str_to_dict`

- Default delimiters: input `"key1:value1\nkey2:value2\n\n:key3:value3"`, parsed by newline and colon; empty lines and leading extra colons are skipped.
- Custom delimiters: `line_delimiter=";"`, `key_value_delimiter="="`, preserving empty values such as `key3=`.

### `_test_language_fingerprint`

- A disabled test whose name starts with an underscore, not collected by pytest. The function body reads a local novel file and then calls `language_fingerprint`, a function that has been removed from `TextTools`.

### `test_calculate_valid_text`

- Uses the long recommendation text from the novel *Night Diver* as input.
- Calls `calculate_valid_chinese_text(text)` and `calculate_valid_text(text)` separately, printing both ratios.

### `test_format_table`

- Inputs 4 rows of unequal-length data (including Chinese text and rows missing columns), column names `["Name", "Age", "Job", "City"]`, and 3 row names.
- Calls `format_table` with `index_header=r"Row\Attribute"` (the row-number/attribute label) and `align="center"`; missing columns are filled by the default `fill_value="N/A"`.
- Only prints the generated table text.

### `test_string_split`

- Splits `"dfg4354df6g..."` using `"3"` as the delimiter and prints the result list (empty fragments are discarded).

### `test_rs_encode_decode`

- Generates 1KB of random bytes with `nsym=600`, deliberately making the redundancy large enough to trigger the chunking logic.
- Asserts `len(encoded) == len(data) + nsym`.
- After randomly corrupting 100 bytes, calls `rs_decode` and asserts that the decoded result is byte-for-byte equal to the original data. This is the only normal test in this file with strong assertions.

### `test_rs_workflow`

- End-to-end chaining of the containerized RS workflow:
  1. `choose_square_container(len(raw), 0.7)` yields `(side_length, max_payload, nsym)`
  2. `pad_bytes(raw, max_payload)` pads
  3. `rs_encode(padded, nsym)` encodes
  4. `redundancy_from_container(side_length ** 2, 0.7)` recomputes the redundancy length, then `rs_decode`
  5. `unpad_bytes(decoded)` removes padding
- Compares `unpadded == raw` via logging: `logging.info` when equal, `logging.error` when not; no `assert`.

## Current Status

> 🔴 The imports at the top of the test module still include `language_fingerprint`, but that function is no longer in `TextTools`, causing the entire file to report `ImportError: cannot import name 'language_fingerprint'` at the collection stage, so none of the tests in this file can run. Remove that import (and the disabled `_test_language_fingerprint`) before the remaining cases can be executed.

## How to Run

```bash
uv run pytest tests/test_TextTools.py -s
```

> Except for `test_rs_encode_decode`, the other cases rely mainly on manual comparison of log output; `_test_language_fingerprint` depends on a local novel path and is a disabled case.
