# tests/test_findiff.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.instances.inst_findiff.Findiffer` の差分比較機能を検証し、純粋な文字列の差分とキー・値ペア（辞書）の差分という 2 種類のシナリオをカバーします。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `Findiffer` | `src/celestialvault/instances/inst_findiff.py` | 区切り文字で分割し、差分部分をハイライト出力する |
| `str_to_dict` | `src/celestialvault/tools/TextTools.py` | Cookie 形式の文字列を辞書に解析し、`fd_dict` で使用する |

## テストの要点

### `test_fd_str`

- `Findiffer("[", "]", "[]")` インスタンスを生成し、`norm_end`、`diff_end`、`split_part_str` の 3 つのマーカー引数で出力を制御します。
- 6 組の文字列を順に比較し、以下をカバーします：
  - 純粋な数値の局所差分：`"1657"` vs `"1626"`
  - 数字に文字が混在：`"1234dtyjdtyjdtyj6789"` vs `"123456789"`
  - 桁数の異なる数字：`"1239945"` vs `"2923476"`
  - キー・値ペア形式の文字列：`"WBtopGlobal_register_version=..."` vs `"wb_view_log=..."`（`=` と `\*` を含む）
  - 単一文字の差分：`"GGT"` vs `"GTT"`
  - 共通文字なし：`"132"` vs `"456"`
- `fd_str` は差分と類似度を直接コンソールに出力し、テストはアサートを行いません。

### `test_fd_dict`

- `str_to_dict(str_0, line_delimiter=";", key_value_delimiter="=")` で 2 つのブラウザ Cookie 文字列を辞書に解析します。
- `findiffer.fd_dict(dict_a, dict_b)` を呼び出し、追加・削除・変更されたキー・値ペアを出力します。
- 同様に結果を表示するだけで、アサートは行いません。

## 実行方法

```bash
uv run pytest tests/test_findiff.py -s
```

> `-s` を必ず付けてください。そうしないと `Findiffer` のハイライト出力が見えません。テストの価値は、差分マーカーが期待どおりかを目視で確認することにあります。
