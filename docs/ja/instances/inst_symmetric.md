# src/celestialvault/instances/inst_symmetric.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_symmetric.py`

## モジュール説明

1 対 1 の双方向マップクラス `SymmetricMap` を提供し、ジェネリクスをサポートします。要素がマップに現れると、唯一のパートナーと結び付けられます。反復と `keys()` は代表キーのみを走査し（各ペアは 1 回だけ現れる）、`x in m` は x がどちらか一方の側に現れるかどうかを判定します。

## 依存関係

- `random` - ペアのランダム選択
- `collections.abc.Iterator`, `collections.abc.Iterable` - 型プロトコル
- `typing.Generic`, `typing.TypeVar` - ジェネリクスのサポート
- `T = TypeVar("T")` - ジェネリック型変数

## クラス

### `SymmetricMap`

- 継承: `Generic[T]`
- 説明: 1 対 1 の双方向マップで、`pairs`（順方向）と `reverse`（逆方向）の 2 つの内部辞書によって双方向の関係を維持します。代入時に要素が既にペアを持っていれば、まず自動的に解除されます。

- `__slots__`: `('_allow_self', 'pairs', 'reverse')`

- コンストラクタ: `__init__(self, allow_self: bool = False)`
  - 引数:
    - `allow_self` (`bool`): 自身とのペア（`a == b`）を許可するかどうか。既定値は `False`。
  - 属性:
    - `self.pairs` (`dict[T, T]`): 順方向マップ（代表キー -> 代表値）。
    - `self.reverse` (`dict[T, T]`): 逆方向マップ（代表値 -> 代表キー）。

- メソッド:

  #### `__setitem__(self, a, b)`
  - シグネチャ: `__setitem__(self, a: T, b: T) -> None`
  - 説明: ペア関係 `a <-> b` を設定します。`a == b` かつ自身とのペアが許可されていない場合は `ValueError` を送出します。`a` または `b` が既にペアを持っている場合は先に解除します。同じペアが既に存在する場合は冪等に戻ります。

  #### `__getitem__(self, x)`
  - シグネチャ: `__getitem__(self, x: T) -> T`
  - 説明: x のパートナーを取得します。pairs と reverse の中で検索します。
  - 例外: `KeyError` - x が見つからない場合。

  #### `__delitem__(self, x)`
  - シグネチャ: `__delitem__(self, x: T) -> None`
  - 説明: x が属するペアを削除します（順方向と逆方向の参照を同時に消去）。
  - 例外: `KeyError` - x が見つからない場合。

  #### `__contains__(self, x)`
  - シグネチャ: `__contains__(self, x: T) -> bool`
  - 説明: x がどちらか一方の側に現れるかどうかを判定します。

  #### `__len__(self)`
  - シグネチャ: `__len__(self) -> int`
  - 説明: ペアの数を返します。

  #### `__eq__(self, other)`
  - シグネチャ: `__eq__(self, other: object) -> bool`
  - 説明: 2 つの SymmetricMap が等価かどうかを比較します（順方向または逆方向の辞書が等しいか）。

  #### `__iter__(self)`
  - シグネチャ: `__iter__(self) -> Iterator[T]`
  - 説明: すべての代表キーを反復します（dict のセマンティクスと一致）。

  #### `pop(self, x)`
  - シグネチャ: `pop(self, x: T) -> T`
  - 説明: x と結び付いているパートナーを削除して返します。
  - 例外: `KeyError` - x が見つからない場合。

  #### `get(self, x, default=None)`
  - シグネチャ: `get(self, x: T, default: T | None = None) -> T | None`
  - 説明: x と結び付いているパートナーを取得し、存在しない場合は default を返します。

  #### `keys(self)`
  - シグネチャ: `keys(self) -> Iterable[T]`
  - 説明: すべての代表キーを返します（各ペアは 1 回だけ現れる）。

  #### `values(self)`
  - シグネチャ: `values(self) -> Iterable[T]`
  - 説明: すべての代表値を返します（代表キーに対応するパートナー）。

  #### `items(self)`
  - シグネチャ: `items(self) -> Iterable[tuple[T, T]]`
  - 説明: すべてのペアの (キー, 値) タプルを返します。各ペアは 1 回だけ現れます。

  #### `clear(self)`
  - シグネチャ: `clear(self) -> None`
  - 説明: すべてのペア関係を消去します。

  #### `random_pair(self, mode='any')`
  - シグネチャ: `random_pair(self, mode: str = 'any') -> tuple[T, T]`
  - 説明: ランダムに 1 組のペアを返します。
  - 引数:
    - `mode` (`str`): 選択モード:
      - `'forward'`: pairs からランダムに選ぶ。
      - `'backward'`: reverse からランダムに選ぶ。
      - `'any'`: すべての要素からランダムに 1 つ選び、そのペアを返す。
  - 戻り値: ランダムに選ばれたペアのタプル `(要素, パートナー)`。
  - 例外: `IndexError` - マップが空のときに送出。`ValueError` - mode が無効なときに送出。

  #### `__repr__(self)`
  - 説明: 安定した読みやすい出力で、キー順に並べてすべてのペアを表示します。

  #### `__str__(self)`
  - 説明: 人間にやさしい出力版で、`{a <-> b, c <-> d}` のようになります。

  #### `from_dict(cls, d, allow_self=False)`（クラスメソッド）
  - シグネチャ: `from_dict(cls, d: dict[T, T], allow_self: bool = False) -> SymmetricMap[T]`
  - 説明: 通常の辞書から SymmetricMap を構築します。

  #### `from_pairs(cls, iterable, allow_self=False)`（クラスメソッド）
  - シグネチャ: `from_pairs(cls, iterable: Iterable[tuple[T, T]], allow_self: bool = False) -> SymmetricMap[T]`
  - 説明: イテラブルから SymmetricMap を構築します。

  #### `_check_invariants(self)`
  - 説明: デバッグ用ツールで、pairs と reverse の長さが一致し、相互に逆写像になっているかを検証します。

- 使用例:

```python
from celestialvault.instances.inst_symmetric import SymmetricMap

# 从字典构建
m = SymmetricMap.from_dict({"apple": "苹果", "cat": "猫"})

# 双向查找
print(m["apple"])   # "苹果"
print(m["苹果"])    # "apple"

# 设置和删除
m["dog"] = "狗"
del m["cat"]

# 检查存在性
print("dog" in m)   # True
print("狗" in m)    # True

# 随机配对
pair = m.random_pair(mode="any")
print(pair)  # 如 ("apple", "苹果")

# 遍历
for key in m:
    print(f"{key} <-> {m[key]}")

# 从配对列表构建
m2 = SymmetricMap.from_pairs([("a", "1"), ("b", "2")])
print(m2)  # {a <-> 1, b <-> 2}
```

- 関連: `inst_quiz.DictationQuiz` で単語のマッピングテーブルとして使用されます。
