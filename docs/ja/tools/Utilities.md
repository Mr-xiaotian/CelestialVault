# src/celestialvault/tools/Utilities.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/tools/Utilities.py](../../src/celestialvault/tools/Utilities.py)

## モジュール説明

汎用ユーティリティモジュールです。時刻のフォーマット、関数の等価性比較、オブジェクトのメモリサイズ計算、関数の実行時間記録などの実用的な機能を提供します。

## 依存関係

```python
import sys
import time
from collections.abc import Callable, Container, Mapping
from functools import wraps
from time import localtime, strftime
from types import FunctionType

from ..instances.inst_units import HumanBytes
```

## トップレベル関数

### `get_format_time`

- シグネチャ: `def get_format_time(now_time=None) -> str`
- 説明: フォーマット済みの時刻文字列を取得します
- 引数:
  - `now_time`: タイムスタンプ。既定値は現在時刻です
- 戻り値: フォーマット済みの時刻文字列。例："2024-01-01 12:00:00"
- 使用例:
  ```python
  from celestialvault.tools.Utilities import get_format_time

  print(get_format_time())  # "2024-01-01 12:00:00"

  import time
  print(get_format_time(time.time() - 3600))  # 一小时前
  ```
- 関連: `log_time`

### `functions_are_equal`

- シグネチャ: `def functions_are_equal(func1: Callable, func2: Callable) -> bool`
- 説明: 2 つの関数が等しいかどうかを判定します。バイトコード、定数、変数名などの属性を比較します
- 引数:
  - `func1` (Callable): 1 つ目の関数
  - `func2` (Callable): 2 つ目の関数
- 戻り値: 2 つの関数が等しければ True、そうでなければ False
- 使用例:
  ```python
  from celestialvault.tools.Utilities import functions_are_equal

  def add(a, b): return a + b
  def add2(a, b): return a + b

  print(functions_are_equal(add, add2))  # True
  ```
- 関連: `celestialvault.tools.ListDictTools.list_replace`

### `get_total_size`

- シグネチャ: `def get_total_size(obj, seen=None) -> HumanBytes`
- 説明: オブジェクトとその内部要素のメモリサイズの合計を再帰的に計算します
- 引数:
  - `obj`: 任意の Python オブジェクト
  - `seen`: すでに訪問したオブジェクトを記録し、二重計算を避けるために使用します
- 戻り値: オブジェクトが占有するメモリサイズの合計（HumanBytes）
- 使用例:
  ```python
  from celestialvault.tools.Utilities import get_total_size

  data = {"key": [1, 2, 3], "nested": {"a": "hello"}}
  size = get_total_size(data)
  print(f"Total size: {size}")
  ```
- 関連: なし

### `log_time`

- シグネチャ: `def log_time(func: Callable) -> Callable`
- 説明: 関数の実行時間を記録するデコレータです
- 引数:
  - `func` (Callable): デコレートする関数
- 戻り値: デコレート後の関数
- 使用例:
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
- 関連: `get_format_time`
