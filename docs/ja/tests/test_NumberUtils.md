# tests/test_NumberUtils.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.tools.NumberUtils` のうち、円周率の数字列に基づく抽出・位置特定・組み合わせ網羅率・頻度統計の関数を検証します。データソースは `celestialvault.constants.pi_digit.PI_STR_1E6`（π の最初の 100 万桁）です。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `get_pi_digits` | `src/celestialvault/tools/NumberUtils.py` | π の単一区間の数字を取得する。テストではインポート済みだが呼び出されていない |
| `get_pi_digits_from_ranges` | `src/celestialvault/tools/NumberUtils.py` | 複数の `(start, end)` 区間の数字を一括で連結する |
| `segment_search_in_pi` | `src/celestialvault/tools/NumberUtils.py` | 対象文字列をセグメントに分割して π 内を検索し、位置辞書を返す |
| `greedy_search_in_pi` | `src/celestialvault/tools/NumberUtils.py` | 貪欲法で π 内の対象文字列を特定する |
| `find_all_combinations_ratio` | `src/celestialvault/tools/NumberUtils.py` | すべての固定長数字の組み合わせが対象文字列中で占める網羅割合を集計する |
| `digit_frequency` | `src/celestialvault/tools/NumberUtils.py` | 各数字の出現頻度を集計する |

## テストの要点

### `test_get_pi_digits_from_ranges`

- 10 組の `(start, end)` 区間を用意します。例：`(13783, 13787)`、`(115786, 115790)`、`(167, 169)`。
- `get_pi_digits_from_ranges(position)` を呼び出して一括取得します。
- ログに示される期待結果は `552244442871634579700161695178671319555995250019` です。

### `test_segment_search_in_pi`

- 対象文字列は `-` で連結された 8 セグメントの数字です：`"552244-442871-634579-700161-695178-671319-555995-250019"`。
- `segment_search_in_pi(sequence_1, 5)` を呼び出し、5 をセグメント長として分割検索を行い、返された位置辞書を表示します。
- 同一ファイル内の `sequence_0` は対照サンプルにすぎず、使用されません。

### `test_greedy_search_in_pi`

- 同じ対象文字列で `greedy_search_in_pi(sequence_1)` を呼び出し、貪欲探索による位置特定の結果を表示します。

### `test_find_all_combinations_ratio`

- `PI_STR_1E6` を入力、ウィンドウ長を `4` として、`find_all_combinations_ratio(PI_STR_1E6, 4)` を呼び出します。
- ログに示される期待値は約 `0.9999111111111111` です。

### `test_digit_frequency`

- `digit_frequency(PI_STR_1E6)` を呼び出し、0〜9 の各数字の出現回数と頻度分布を表示します。

## 注意事項

> 5 つのテストはいずれも結果を表示するだけで `assert` はなく、コマンドラインで `-s` を付けて出力を確認し、ログの期待値と目視で照合する必要があります。

## 実行方法

```bash
uv run pytest tests/test_NumberUtils.py -s
```

> `celestialvault.constants.pi_digit.PI_STR_1E6` に依存します。この定数は規模が大きいため、インポートと統計に一定のメモリと時間のオーバーヘッドが生じます。
