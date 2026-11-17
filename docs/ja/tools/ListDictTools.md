# src/celestialvault/tools/ListDictTools.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/tools/ListDictTools.py](../../src/celestialvault/tools/ListDictTools.py)

## モジュール説明

リストと辞書のツールモジュールです。リスト要素の削除、型チェック、要素の置換、辞書キーの混合、バッチジェネレータ、正方行列への変換などの実用的な関数を提供します。

## 依存関係

```python
from functools import reduce
from itertools import islice
from collections.abc import Callable, Iterable
from typing import Any
```

## トップレベル関数

### `list_removes`

- シグネチャ: `def list_removes(lists: list, _remove) -> list`
- 説明: リスト内の指定された要素をすべて削除し、新しいリストを返します。元のリストは変更しません
- 引数:
  - `lists` (list): 削除操作の対象となるリスト
  - `_remove`: 削除する要素
- 戻り値: 指定した要素を削除した後の新しいリスト
- 使用例:
  ```python
  from celestialvault.tools.ListDictTools import list_removes

  result = list_removes([1, 2, 3, 2, 4], 2)
  print(result)  # [1, 3, 4]
  ```
- 関連: なし

### `all_elements_are_type`

- シグネチャ: `def all_elements_are_type(elements: list[Any], element_type: type) -> bool`
- 説明: リスト内のすべての要素が指定した型であるかどうかを検査します
- 引数:
  - `elements` (list[Any]): 検査対象の要素リスト
  - `element_type` (type): 検査する型
- 戻り値: すべての要素が指定した型であれば True、そうでなければ False
- 使用例:
  ```python
  from celestialvault.tools.ListDictTools import all_elements_are_type

  print(all_elements_are_type([1, 2, 3], int))  # True
  print(all_elements_are_type([1, "2", 3], int))  # False
  ```
- 関連: `all_elements_same_type`

### `all_elements_same_type`

- シグネチャ: `def all_elements_same_type(elements: list[Any]) -> bool`
- 説明: リスト内のすべての要素が同じ型であるかどうかを検査します
- 引数:
  - `elements` (list[Any]): 検査対象の要素リスト
- 戻り値: すべての要素の型が同じであれば True、そうでなければ False
- 使用例:
  ```python
  from celestialvault.tools.ListDictTools import all_elements_same_type

  print(all_elements_same_type([1, 2, 3]))  # True
  print(all_elements_same_type([1, "2"]))   # False
  print(all_elements_same_type([]))          # True
  ```
- 関連: `all_elements_are_type`, `list_replace`

### `list_replace`

- シグネチャ: `def list_replace(lists: list[Any], replace_rules: list[tuple[Any, Any]]) -> list[Any]`
- 説明: リスト内の要素を置換します。値の置換、文字列の部分文字列置換、関数による置換に対応します
- 引数:
  - `lists` (list[Any]): 置換操作の対象となるリスト
  - `replace_rules` (list[tuple[Any, Any]]): 置換ルールのリスト。各ルールは (置換対象の要素, 置換後の要素) のタプルです
- 戻り値: 置換後のリスト
- 使用例:
  ```python
  from celestialvault.tools.ListDictTools import list_replace

  result = list_replace(["hello world", "foo"], [("world", "python")])
  print(result)  # ["hello python", "foo"]
  ```
- 関連: `all_elements_same_type`, `celestialvault.tools.Utilities.functions_are_equal`

### `dictkey_mix`

- シグネチャ: `def dictkey_mix(dict_a: dict, dict_b: dict) -> tuple[list[Any], list[Any], list[Any], list[Any]]`
- 説明: 2 つの辞書のキーを混合し、和集合、積集合、およびそれぞれの差集合を返します
- 引数:
  - `dict_a` (dict): 1 つ目の辞書
  - `dict_b` (dict): 2 つ目の辞書
- 戻り値: (キーの和集合, キーの積集合, A のみに存在するキー, B のみに存在するキー)
- 使用例:
  ```python
  from celestialvault.tools.ListDictTools import dictkey_mix

  a = {"x": 1, "y": 2}
  b = {"y": 3, "z": 4}
  key_max, key_min, dif_a, dif_b = dictkey_mix(a, b)
  # key_min = ['y'], dif_a = ['x'], dif_b = ['z']
  ```
- 関連: なし

### `batch_generator`

- シグネチャ: `def batch_generator(generator: Iterable, batch_size: int)`
- 説明: バッチジェネレータ：元のジェネレータから毎回 batch_size 個の要素を取得します
- 引数:
  - `generator` (Iterable): 元のジェネレータまたはイテラブルオブジェクト
  - `batch_size` (int): 1 バッチあたりの要素数
- 戻り値: バッチジェネレータ。毎回 batch_size 個の要素を含むリストを生成します
- 使用例:
  ```python
  from celestialvault.tools.ListDictTools import batch_generator

  for batch in batch_generator(range(10), 3):
      print(batch)
  # [0, 1, 2]
  # [3, 4, 5]
  # [6, 7, 8]
  # [9]
  ```
- 関連: なし

### `list_to_square_matrix`

- シグネチャ: `def list_to_square_matrix(lst: list)`
- 説明: 長さが n^2 のリストを n x n の正方行列に変換します
- 引数:
  - `lst` (list): 長さが n^2 のリスト
- 戻り値: n x n の正方行列（二次元リスト）
- 使用例:
  ```python
  from celestialvault.tools.ListDictTools import list_to_square_matrix

  matrix = list_to_square_matrix([1, 2, 3, 4, 5, 6, 7, 8, 9])
  # [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
  ```
- 関連: `format_simple_matrix`, `celestialvault.tools.NumberUtils.generate_magic_squares_by_random`

### `format_simple_matrix`

- シグネチャ: `def format_simple_matrix(matrix: list)`
- 説明: 単純な行列を整列された文字列表現にフォーマットします
- 引数:
  - `matrix` (list): 二次元リスト（行列）
- 戻り値: フォーマット後の文字列
- 使用例:
  ```python
  from celestialvault.tools.ListDictTools import format_simple_matrix

  matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
  print(format_simple_matrix(matrix))
  ```
- 関連: `list_to_square_matrix`
