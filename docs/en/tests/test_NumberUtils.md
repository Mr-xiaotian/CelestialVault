# tests/test_NumberUtils.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the extraction, locating, combination coverage, and frequency statistics functions in `celestialvault.tools.NumberUtils` that are based on the pi digit string, with the data source being `celestialvault.constants.pi_digit.PI_STR_1E6` (the first 1 million digits of π).

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `get_pi_digits` | `src/celestialvault/tools/NumberUtils.py` | Fetches a single range of digits from π; imported in the test but not called |
| `get_pi_digits_from_ranges` | `src/celestialvault/tools/NumberUtils.py` | Batch-concatenates digits from multiple `(start, end)` ranges |
| `segment_search_in_pi` | `src/celestialvault/tools/NumberUtils.py` | Splits the target string into segments and searches for them in π, returning a dictionary of positions |
| `greedy_search_in_pi` | `src/celestialvault/tools/NumberUtils.py` | Locates the target string in π using a greedy strategy |
| `find_all_combinations_ratio` | `src/celestialvault/tools/NumberUtils.py` | Counts the coverage ratio of all fixed-length digit combinations within the target string |
| `digit_frequency` | `src/celestialvault/tools/NumberUtils.py` | Counts the frequency of each digit |

## Test Focus

### `test_get_pi_digits_from_ranges`

- Prepares 10 `(start, end)` ranges, such as `(13783, 13787)`, `(115786, 115790)`, `(167, 169)`.
- Calls `get_pi_digits_from_ranges(position)` to fetch digits in batch.
- The expected result in the log is `552244442871634579700161695178671319555995250019`.

### `test_segment_search_in_pi`

- The target string is 8 digit segments joined by `-`: `"552244-442871-634579-700161-695178-671319-555995-250019"`.
- Calls `segment_search_in_pi(sequence_1, 5)` to perform a segmented search with a segment length of 5, printing the returned position dictionary.
- `sequence_0` in the same file is only a comparison sample and is unused.

### `test_greedy_search_in_pi`

- Uses the same target string to call `greedy_search_in_pi(sequence_1)`, printing the locating result of the greedy search.

### `test_find_all_combinations_ratio`

- Uses `PI_STR_1E6` as input and a window length of `4`, calling `find_all_combinations_ratio(PI_STR_1E6, 4)`.
- The expected value in the log is approximately `0.9999111111111111`.

### `test_digit_frequency`

- Calls `digit_frequency(PI_STR_1E6)`, printing the occurrence count and frequency distribution of each digit 0–9.

## Notes

> All five tests only print results and have no `assert`; use `-s` on the command line to view the output and manually compare it against the expected values in the logs.

## How to Run

```bash
uv run pytest tests/test_NumberUtils.py -s
```

> Depends on `celestialvault.constants.pi_digit.PI_STR_1E6`; that constant is large, so importing and computing statistics incurs some memory and time overhead.
