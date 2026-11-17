# tests/test_units.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.instances.inst_units` にある 3 つの「人間が読みやすい」数値型 `HumanBytes`、`HumanTime`、`HumanTimestamp` の構築、演算、整形、タイムゾーン切り替えを検証します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `HumanBytes` | `src/celestialvault/instances/inst_units.py` | `int` を継承し、`"1GB 512MB"` のような文字列解析と、人間が読みやすい `__str__` / `__repr__` に対応する |
| `HumanTime` | `src/celestialvault/instances/inst_units.py` | `float` を継承し、`"2h 15m 30s"` の解析、負の時間長、算術演算に対応する |
| `HumanTimestamp` | `src/celestialvault/instances/inst_units.py` | タイムスタンプのラッパーで、`now()`、`with_tz()`、`to_iso()` と時間差演算に対応する |

## テストの要点

### `test_human_types`

- **HumanBytes**
  - 整数 `123456789` から構築
  - 文字列 `"1GB 512MB"` から解析（複数セグメントの数値を合算）
  - `b1 + b2`、`b1 * 2` の演算結果の型と表示をテスト
  - `repr(b1)` を表示
- **HumanTime**
  - 浮動小数点の秒数 `5400.0` から構築
  - 文字列 `"2h 15m 30s"` から解析
  - `t1 + t2`、`t1 * 3` をテスト
  - 負の時間長 `HumanTime(-3700)` の表示を確認
- **HumanTimestamp**
  - 浮動小数点のタイムスタンプ `1742978962.1039817` から構築
  - `HumanTimestamp.now()` を呼び出して現在時刻を取得
  - `ts2 - ts1` は `HumanTime` を返すはず
  - `ts1 + 60`、`repr(ts1)` をテスト
  - `ts1.to_iso()` で ISO 形式を出力
  - `ts1.with_tz(ZoneInfo("UTC"))` でタイムゾーンを切り替え

## 注意事項

> このテストにはアサートがなく、すべての結果は `print` で出力され、3 つの型の文字列表現と演算の戻り値型を観察するために使用します。実行時には必ず `-s` を付けてください。

## 実行方法

```bash
uv run pytest tests/test_units.py -s
```
