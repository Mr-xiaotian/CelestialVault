# tests/test_Utilities.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.tools.Utilities` のオブジェクトメモリ推定と、関数のタイミングデコレータを検証します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `get_total_size` | `src/celestialvault/tools/Utilities.py` | リスト、タプル、集合、辞書などのコンテナのメモリ使用量を再帰的に集計し、`HumanBytes` を返す |
| `log_time` | `src/celestialvault/tools/Utilities.py` | デコレータ。デコレートされた関数の実行所要時間を記録する |

## テストの要点

### `test_get_total_size`

- リスト、タプル、集合、ネストした辞書を同時に含む複合オブジェクトを構築します：

  ```python
  data = {
      "key1": [1, 2, 3],
      "key2": (4, 5),
      "key3": {6, 7, 8},
      "key4": {"nested_key": [9, 10]},
  }
  ```

- `get_total_size(data)` を呼び出します。ログに示される期待出力は約 `1KB 423B` です。

### `test_log_time`

- `time.sleep(num)` の後に数値を表示する関数 `print_num` を `@log_time` でデコレートします。
- `print_num(5)` を呼び出し、デコレータが実行所要時間を出力しつつ、元の関数の挙動を変えないかを確認します。

## 注意事項

> 2 つのテストはいずれもログを書くだけでアサートは行いません。`get_total_size` の結果は Python のバージョンとオブジェクトのレイアウトに依存するため、期待値は参考値にすぎません。

## 実行方法

```bash
uv run pytest tests/test_Utilities.py -s
```
