# src/celestialvault/instances/inst_findiff.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_findiff.py`

## Module Description

Provides the string and dictionary difference comparison utility class `Findiffer`, which highlights the differences between two pieces of text or dictionaries based on the longest common subsequence (LCS).

## Imports

- `celestialvault.tools.ListDictTools.dictkey_mix` - dictionary key set operations
- `celestialvault.tools.TextTools.calculate_similarity` - compute text similarity
- `celestialvault.tools.TextTools.get_lcs` - get the longest common subsequence
- `celestialvault.tools.TextTools.string_split` - string splitting

## Classes

### `Findiffer`

- Inherits: None
- Description: String and dictionary difference comparison utility, highlighting the differing parts between two pieces of text.

- Constructor: `__init__(self, norm_end: str = '[', diff_end: str = ']', split_part_str: str = '[]') -> None`
  - Parameters:
    - `norm_end` (`str`): End marker for normal text; can use `'\033[0m'`, `'_'`, `'['`, etc., defaults to `'['`.
    - `diff_end` (`str`): End marker for differing text; can use `'\033[1m'`, `'_'`, `']'`, etc., defaults to `']'`.
    - `split_part_str` (`str`): String used to indicate sections when displaying in parts; can use `'-'`, `'_'`, `'[]'`, etc., defaults to `'[]'`.

- Methods:

  #### `fd_str(self, string_a, string_b, split_str=None)`
  - Signature: `fd_str(self, string_a: str, string_b: str, split_str: str = None) -> None`
  - Description: Compares the differences between two strings, splitting by the delimiter and then highlighting the differing parts section by section, and outputs the similarity.
  - Parameters:
    - `string_a` (`str`): The first string.
    - `string_b` (`str`): The second string.
    - `split_str` (`str | None`): Delimiter used to split the strings for section-by-section comparison; when `None`, no splitting is performed.

  #### `fd_dict(self, dict_a, dict_b)`
  - Signature: `fd_dict(self, dict_a: dict, dict_b: dict) -> None`
  - Description: Compares two dictionaries, performing a difference comparison on the values of shared keys, and lists the keys unique to each.
  - Parameters:
    - `dict_a` (`dict`): The first dictionary.
    - `dict_b` (`dict`): The second dictionary.

  #### `compare_strings(self, str1, str2, lcs_part=None)`
  - Signature: `compare_strings(self, str1: str, str2: str, lcs_part: list[str] = None) -> None`
  - Description: Highlights and prints the differing parts of two strings based on the longest common subsequence.
  - Parameters:
    - `str1` (`str`): The first string.
    - `str2` (`str`): The second string.
    - `lcs_part` (`list[str] | None`): Precomputed list of longest-common-subsequence parts; computed automatically when `None`.

  #### `get_diff_ranges(self, origin_str, lcs_part)`
  - Signature: `get_diff_ranges(self, origin_str: str, lcs_part: list[str]) -> list[list[int]]`
  - Description: Computes the positional ranges of the differing regions in the string based on the similar parts returned by the LCS.
  - Parameters:
    - `origin_str` (`str`): The original string.
    - `lcs_part` (`list[str]`): The list of similar parts.
  - Returns: The list of positions of the differing regions, `[[start, end], ...]`.

  #### `print_diffs(self, input_str, diff_ranges)`
  - Signature: `print_diffs(self, input_str: str, diff_ranges: list) -> None`
  - Description: Prints the string with highlight markers based on the difference ranges.
  - Parameters:
    - `input_str` (`str`): The input string.
    - `diff_ranges` (`list`): The list of ranges of the differing regions.

- Usage Example:

```python
from celestialvault.instances.inst_findiff import Findiffer

fd = Findiffer(norm_end='\033[0m', diff_end='\033[1m')

# 比较两个字符串
fd.fd_str("Hello World", "Hello Python")

# 按换行符分段比较
fd.fd_str("第一行\n第二行", "第一行\n修改行", split_str="\n")

# 比较两个字典
dict_a = {"title": "原始标题", "content": "原始内容", "extra": "仅a有"}
dict_b = {"title": "修改标题", "content": "原始内容", "new_key": "仅b有"}
fd.fd_dict(dict_a, dict_b)
```

- Related: Relies on the LCS and similarity computation functions in `celestialvault.tools.TextTools`; relies on the dictionary key operations in `celestialvault.tools.ListDictTools`.
