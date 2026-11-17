# src/celestialvault/instances/inst_units.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_units.py`

## モジュール説明

3 種類の人間が読みやすい単位型を提供します。`HumanBytes`（バイトサイズ）、`HumanTime`（時間の長さ）、`HumanTimestamp`（タイムスタンプ）で、いずれも Python 組み込みの数値型を継承しており、演算の振る舞いは基底の型と一致し、出力時には人間が読みやすい形式へ自動的に整形されます。

## 依存関係

- `from __future__ import annotations`
- `re` - 正規表現（文字列の解析）
- `datetime.datetime` - 日付時刻
- `zoneinfo.ZoneInfo` - タイムゾーン情報

## クラス

### `HumanBytes`

- 継承: `int`
- 説明: `int` を基にしたバイトサイズクラスで、人間が読みやすい形式（`"1GB 512MB"` など）で自動的に表示します。文字列または数値から初期化できます。

- コンストラクタ: `__new__(cls, value)`
  - 引数:
    - `value` (`int | str`): バイト数、または可読文字列（`"1GB 512MB"`、`"1.5GB"` など）。文字列は 1 つ以上の「数値 + 単位」の断片で構成されます。単位は数値に密着している必要があります（`"1.5 GB"` のように間にスペースがあると解析に失敗します）。
  - 例外: `ValueError` - 文字列中に「数値 + 単位」の断片が見つからない場合、または未知の単位（`"1XB"` など）が現れた場合に送出されます。

- クラス属性:
  - `_units` (`list[str]`): `["B", "KB", "MB", "GB", "TB"]`
  - `_unit_map` (`dict`): 単位からバイト数へのマッピング（1KB=1024, 1MB=1024^2, ...）。

- メソッド:
  - `_parse_human(cls, text: str) -> int`（クラスメソッド）: 人間が読みやすい文字列をバイト数に解析します。`"1GB 512MB"` のような組み合わせ形式をサポートします。
  - `_to_human(self) -> str`: 人間が読みやすい文字列に変換します。値が `<= 0` のときは `"0B"` を返します。
  - `_wrap(self, result)`: 演算結果を `HumanBytes` に包み直します。
  - `__str__`, `__repr__`: 人間が読みやすい表示（`__repr__` は `HumanBytes(1610612736 -> 1GB 512MB)` の形式）。
  - `__add__`, `__sub__`, `__mul__`, `__floordiv__`, `__truediv__`, `__mod__`: 演算後も `HumanBytes` 型を維持します（`__truediv__` は結果を `int()` で切り捨てる点に注意）。

- 使用例:

```python
from celestialvault.instances.inst_units import HumanBytes

size = HumanBytes(1073741824)
print(size)  # "1GB"

size = HumanBytes("1GB 512MB")
print(int(size))  # 1610612736

total = HumanBytes(1024) + HumanBytes(2048)
print(total)  # "3KB"

print(HumanBytes(0))  # "0B"
```

- 関連: `inst_file.file_node`、`inst_file.file_tree`、`inst_file.file_diff` でファイルサイズを表すために広く使用されます。

---

### `HumanTime`

- 継承: `float`
- 説明: 人間が読みやすい時間の長さ（duration）を表し、単位は秒です。出力時には自動的に `"1d 2h 3m 4s 0.50s"` の形式へ整形されます（整数秒の部分と小数秒の部分は分けて表示されます）。文字列からの初期化をサポートします。

- コンストラクタ: `__new__(cls, value: str | float | int)`
  - 引数:
    - `value` (`str | float | int`): 秒数、または可読文字列（`"1d 2h 3m 4s"` など）。

- クラス属性:
  - `_units` (`list[tuple[str, int]]`): `[("d", 86400), ("h", 3600), ("m", 60), ("s", 1)]`

- メソッド:
  - `_parse_human(cls, text: str) -> float`（クラスメソッド）: 人間が読みやすい文字列を秒数に解析します。
  - `_to_human(self, precision=2, show_zero=False) -> str`: 可読文字列へ整形します。
    - 引数:
      - `precision` (`int`): 小数秒の精度。既定値は `2`。
      - `show_zero` (`bool`): ゼロ値の単位を表示するかどうか。既定値は `False`。
  - `__str__`, `__repr__`: 人間が読みやすい表示。
  - `__add__`, `__sub__`, `__mul__`, `__truediv__`, `__floordiv__`, `__radd__`, `__rsub__`, `__rmul__`: 演算後も `HumanTime` 型を維持します。

- 使用例:

```python
from celestialvault.instances.inst_units import HumanTime

t = HumanTime(3661.5)
print(t)  # "1h 1m 1s 0.50s"

t = HumanTime("2h 30m")
print(float(t))  # 9000.0

total = HumanTime(60) + HumanTime(120)
print(total)  # "3m"
```

- 関連: `HumanTimestamp.__sub__` の戻り値として時間差を表し、`inst_file` モジュールで時間間隔を表すために使用されます。

---

### `HumanTimestamp`

- 継承: `float`
- 説明: `float` を基にした UNIX タイムスタンプ（単位は秒、小数をサポート）。人間が読みやすいローカル時刻（タイムゾーンオフセットを含む）として表示され、既定のタイムゾーンは `Asia/Shanghai` です。タイムゾーンの切り替え、datetime への変換、ISO 8601 出力をサポートします。

- コンストラクタ: `__new__(cls, value: float | int | str | datetime, tz=None)`
  - 引数:
    - `value` (`float | int | str | datetime`): タイムスタンプの数値、ISO 文字列（`"2025-01-01 00:00:00"` など）、または `datetime` オブジェクト。文字列は純粋な数値（タイムスタンプとして扱う）と ISO 形式をサポートします。
    - `tz` (`ZoneInfo | None`): 表示するタイムゾーン。既定値は `Asia/Shanghai`。
  - 例外: `ValueError` - 文字列を解析できないときに送出。`TypeError` - サポートされない初期化型のときに送出。

- クラス属性:
  - `DEFAULT_TZ`: `ZoneInfo("Asia/Shanghai")`

- メソッド:

  #### `tz`（プロパティ）
  - 現在の表示タイムゾーンを返します。

  #### `with_tz(self, tz)`
  - シグネチャ: `with_tz(self, tz) -> HumanTimestamp`
  - 説明: 表示タイムゾーンだけを変更した新しいオブジェクトを返します（エポック秒は変わりません）。

  #### `to_datetime(self, tz=None)`
  - シグネチャ: `to_datetime(self, tz=None) -> datetime`
  - 説明: `datetime` オブジェクトに変換します。

  #### `to_iso(self, tz=None, timespec='milliseconds')`
  - シグネチャ: `to_iso(self, tz=None, timespec: str = 'milliseconds') -> str`
  - 説明: ISO 8601 文字列（オフセットを含む）を返します。

  #### `now(cls, tz=None)`（クラスメソッド）
  - シグネチャ: `now(cls, tz=None) -> HumanTimestamp`
  - 説明: 現在時刻の HumanTimestamp を返します。

  #### 演算のセマンティクス
  以下は実測した動作です（`HumanTimestamp` は `float` を継承しているため、ソース中の一部の `isinstance` 分岐の順序が結果に影響します）:
  - `タイムスタンプ + 秒数/HumanTime -> HumanTimestamp`
  - `タイムスタンプ + タイムスタンプ -> HumanTimestamp`：両者はそのまま秒数として加算されます（ソース中の「タイムスタンプとタイムスタンプの加算で `TypeError` を送出する」分岐は、`HumanTimestamp` 自身が `float` であるため実際には到達しません）
  - `タイムスタンプ - 秒数/HumanTime/タイムスタンプ -> HumanTime`（時間差。タイムスタンプを減算した場合は両者の隔たりの秒数になり、負になることもあります）
  - `秒数 - タイムスタンプ -> float`（`__rsub__` が返すのは通常の `float` であり、`HumanTime` ではありません）
  - `タイムスタンプ * 数値 -> HumanTimestamp`
  - `タイムスタンプ / 数値 -> HumanTimestamp`；`タイムスタンプ / タイムスタンプ -> HumanTimestamp`（これも `float` の分岐が先に一致するため、比率を包んだタイムスタンプを返し、`float` にはなりません）
  - `タイムスタンプ // 数値 -> HumanTimestamp`；`タイムスタンプ // タイムスタンプ -> HumanTimestamp`

- 使用例:

```python
from celestialvault.instances.inst_units import HumanTimestamp, HumanTime
from zoneinfo import ZoneInfo

# 当前时间
now = HumanTimestamp.now()
print(now)  # "2025-03-25T12:49:22.104+08:00 (CST)"

# 从字符串创建
ts = HumanTimestamp("2025-01-01 00:00:00")
print(ts.to_iso())

# 时区切换
ts_tokyo = ts.with_tz(ZoneInfo("Asia/Tokyo"))
print(ts_tokyo)

# 时间差
diff = HumanTimestamp.now() - ts
print(diff)  # 如 "83d 12h 49m 22s 0.10s"（HumanTime 类型）

# 加秒数
future = now + HumanTime("1h 30m")
print(future)
```

- 関連: `inst_file.file_node`、`inst_file.file_tree`、`inst_file.file_diff` でファイルの更新時刻を表すために広く使用されます。`HumanTime` は時間差の戻り値の型として使用されます。
