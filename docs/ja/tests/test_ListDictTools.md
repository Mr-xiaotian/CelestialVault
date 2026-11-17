# tests/test_ListDictTools.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.tools.ListDictTools` の 4 つの基本ツール、すなわちリストの要素削除、規則に基づく一括置換、辞書キー集合の演算、イテレータのバッチ分割を検証します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `list_removes` | `src/celestialvault/tools/ListDictTools.py` | リスト内の指定値すべてを削除し、新しいリストを返す |
| `list_replace` | `src/celestialvault/tools/ListDictTools.py` | `(旧値, 新値)` の規則でリスト要素を一括置換する |
| `dictkey_mix` | `src/celestialvault/tools/ListDictTools.py` | 2 つの辞書のキーの和集合・積集合・各自の差集合を返す |
| `batch_generator` | `src/celestialvault/tools/ListDictTools.py` | イテラブルを固定サイズでバッチに分割する |

## テストの要点

### `test_list_removes`

- `[1, 2, 3, 2, 4, 2]` を入力とし、すべての `2` を削除します。
- ログに示される期待出力は `[1, 3, 4]` です。

### `test_list_replace`

- 入力リストには整数、文字列、lambda、ネストしたリストなどの型が混在しています：`[1, 2, "123456", "dfg3", [51, "a"], lambda x: x]`。
- 置換規則は、完全一致の置換 `(2, 5)`、部分文字列の置換 `("123", "321")`、文字列から数値への置換 `("dfg3", 6)`、関数オブジェクトによる置換 `(lambda x: x, "def")`、リスト全体の置換 `([51, "a"], [15, "b"])` をカバーします。
- ログに示される期待出力は `[1, 5, '321456', 6, [15, 'b'], 'def']` です。

### `test_dictkey_mix`

- `dict_a = {"a": 1, "b": 2, "c": 3}` と `dict_b = {"b": 2, "c": 4, "d": 5}` を入力とします。
- 返される四元タプルを検証します：
  - `key_max`：キーの和集合 `['a', 'b', 'c', 'd']`
  - `key_min`：キーの積集合 `['b', 'c']`
  - `dif_key_a`：A 固有のキー `['a']`
  - `dif_key_b`：B 固有のキー `['d']`

### `test_batch_generator`

- `iter(range(1, 11))` を入力とし、バッチサイズを `3` とします。
- `[[1, 2, 3], [4, 5, 6], [7, 8, 9], [10]]` に分割されることを期待し、最後の行は 1 バッチに満たない余りです。

## 注意事項

> 4 つのテストはいずれも `logging.info` で「入力／期待／実際」を表示するだけで、`assert` はありません。pytest は実行時の例外のみを検出するため、正しさはログと照合して目視で確認する必要があります。実行時に `-s` を付けてログレベルを設定しないと、出力は見えません。

## 実行方法

```bash
uv run pytest tests/test_ListDictTools.py -s
```
