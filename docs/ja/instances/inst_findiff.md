# src/celestialvault/instances/inst_findiff.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_findiff.py`

## モジュール説明

文字列と辞書の差分比較ツールクラス `Findiffer` を提供し、最長共通部分列（LCS）に基づいて 2 つのテキストや辞書の異なる部分をハイライト表示します。

## 依存関係

- `celestialvault.tools.ListDictTools.dictkey_mix` - 辞書キー集合の操作
- `celestialvault.tools.TextTools.calculate_similarity` - テキスト類似度の計算
- `celestialvault.tools.TextTools.get_lcs` - 最長共通部分列の取得
- `celestialvault.tools.TextTools.string_split` - 文字列の分割

## クラス

### `Findiffer`

- 継承: なし
- 説明: 文字列と辞書の差分比較ツールで、2 つのテキストの異なる部分をハイライト表示します。

- コンストラクタ: `__init__(self, norm_end: str = '[', diff_end: str = ']', split_part_str: str = '[]') -> None`
  - 引数:
    - `norm_end` (`str`): 通常テキストの終端マーカー。`'\033[0m'`、`'_'`、`'['` などを使用でき、既定値は `'['`。
    - `diff_end` (`str`): 差分テキストの終端マーカー。`'\033[1m'`、`'_'`、`']'` などを使用でき、既定値は `']'`。
    - `split_part_str` (`str`): 分割表示用の文字列。`'-'`、`'_'`、`'[]'` などを使用でき、既定値は `'[]'`。

- メソッド:

  #### `fd_str(self, string_a, string_b, split_str=None)`
  - シグネチャ: `fd_str(self, string_a: str, string_b: str, split_str: str = None) -> None`
  - 説明: 2 つの文字列の差分を比較し、区切り文字で分割したうえで部分的に異なる箇所をハイライトし、類似度を出力します。
  - 引数:
    - `string_a` (`str`): 1 つ目の文字列。
    - `string_b` (`str`): 2 つ目の文字列。
    - `split_str` (`str | None`): 区切り文字。文字列を分割して比較するために使用し、`None` のときは分割しません。

  #### `fd_dict(self, dict_a, dict_b)`
  - シグネチャ: `fd_dict(self, dict_a: dict, dict_b: dict) -> None`
  - 説明: 2 つの辞書を比較し、共通キーの値について差分を比較するとともに、それぞれ固有のキーを列挙します。
  - 引数:
    - `dict_a` (`dict`): 1 つ目の辞書。
    - `dict_b` (`dict`): 2 つ目の辞書。

  #### `compare_strings(self, str1, str2, lcs_part=None)`
  - シグネチャ: `compare_strings(self, str1: str, str2: str, lcs_part: list[str] = None) -> None`
  - 説明: 最長共通部分列に基づいて、2 つの文字列の差分箇所をハイライト付きで出力します。
  - 引数:
    - `str1` (`str`): 1 つ目の文字列。
    - `str2` (`str`): 2 つ目の文字列。
    - `lcs_part` (`list[str] | None`): 事前に計算した最長共通部分列の部分リスト。`None` のときは自動計算します。

  #### `get_diff_ranges(self, origin_str, lcs_part)`
  - シグネチャ: `get_diff_ranges(self, origin_str: str, lcs_part: list[str]) -> list[list[int]]`
  - 説明: LCS が返す類似部分に基づいて、文字列中で異なる領域の位置範囲を計算します。
  - 引数:
    - `origin_str` (`str`): 元の文字列。
    - `lcs_part` (`list[str]`): 類似部分のリスト。
  - 戻り値: 異なる領域の位置リスト `[[start, end], ...]`。

  #### `print_diffs(self, input_str, diff_ranges)`
  - シグネチャ: `print_diffs(self, input_str: str, diff_ranges: list) -> None`
  - 説明: 差分範囲に基づいてハイライトマーカー付きの文字列を出力します。
  - 引数:
    - `input_str` (`str`): 入力文字列。
    - `diff_ranges` (`list`): 差分領域の範囲リスト。

- 使用例:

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

- 関連: `celestialvault.tools.TextTools` の LCS と類似度計算関数に依存し、`celestialvault.tools.ListDictTools` の辞書キー操作に依存します。
