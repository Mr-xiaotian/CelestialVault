# tests/test_TextTools.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.tools.TextTools` の文字列クリーニング、辞書解析、テキスト有効性の統計、テーブル整形、Reed-Solomon エンコード／デコード、および `NumberUtils` にある対応するコンテナサイズ計算を検証します。

## 対象モジュール

| シンボル | ファイル | 説明 |
|------|------|------|
| `pro_slash` | `src/celestialvault/tools/TextTools.py` | 余分なバックスラッシュエスケープを畳み込み、`\/` を `/` に復元する |
| `str_to_dict` | `src/celestialvault/tools/TextTools.py` | 行区切りとキー・値区切りで文字列を辞書に解析する |
| `calculate_valid_chinese_text` | `src/celestialvault/tools/TextTools.py` | 全文に占める中国語文字の割合を計算する |
| `calculate_valid_text` | `src/celestialvault/tools/TextTools.py` | 全文に占める有効文字の割合を計算する |
| `format_table` | `src/celestialvault/tools/TextTools.py` | 2 次元データを列名・行番号付きのテキストテーブルに描画する |
| `string_split` | `src/celestialvault/tools/TextTools.py` | 区切り文字で分割し、空の断片を破棄する |
| `rs_encode` / `rs_decode` | `src/celestialvault/tools/TextTools.py` | Reed-Solomon エンコードと誤り訂正デコード |
| `pad_bytes` / `unpad_bytes` | `src/celestialvault/tools/TextTools.py` | 目標長に合わせたパディング、長さヘッダーに基づくパディング除去 |
| `choose_square_container` / `redundancy_from_container` | `src/celestialvault/tools/NumberUtils.py` | ペイロード長と閾値に基づいて正方形コンテナの辺長、有効ペイロード、冗長長を計算する |

## テストの要点

### `test_pro_slash`

- 3 組の入力でそれぞれ以下をカバーします：
  - スラッシュと単一バックスラッシュの混在：`"(W//R\S/H\\U)"`。変化しないはず
  - エスケープされたスラッシュを含む URL：`https:\/\/...`。`https://...` に復元されるはず
  - 重複するバックスラッシュ：`r"this\\is\a\\test\\\\string"`。対になったバックスラッシュは 1 つに畳み込まれる
- 期待値と実際値の両方をログに書き込み、アサートは行いません。

### `test_str_to_dict`

- デフォルト区切り：`"key1:value1\nkey2:value2\n\n:key3:value3"` を入力とし、改行とコロンで解析します。空行と行頭の余分なコロンはスキップされます。
- カスタム区切り：`line_delimiter=";"`、`key_value_delimiter="="` を使用し、`key3=` のような空値は保持します。

### `_test_language_fingerprint`

- アンダースコアで始まる無効化されたテストで、pytest は収集しません。関数本体はローカルの小説ファイルを読み込んでから `language_fingerprint` を呼び出しますが、この関数はすでに `TextTools` から削除されています。

### `test_calculate_valid_text`

- 『夜晚的潜水艇』（『夜の潜水艦』）の推薦文の長文テキストを入力とします。
- `calculate_valid_chinese_text(text)` と `calculate_valid_text(text)` をそれぞれ呼び出し、2 つの割合を表示します。

### `test_format_table`

- 長さの異なる 4 行のデータ（中国語と欠損列の行を含む）、列名 `["Name", "Age", "Job", "City"]`、行名 3 項目を入力とします。
- `index_header=r"行数\属性"`、`align="center"` で `format_table` を呼び出し、欠損列はデフォルトの `fill_value="N/A"` で補完されます。
- 生成されたテーブルテキストのみを表示します。

### `test_string_split`

- `"dfg4354df6g..."` を `"3"` を区切り文字として分割し、結果のリストを表示します（空の断片は破棄されます）。

### `test_rs_encode_decode`

- 1KB のランダムバイトを生成し、`nsym=600` として、冗長量が意図的に大きくなりブロック分割ロジックが発動するようにします。
- `len(encoded) == len(data) + nsym` をアサートします。
- 100 バイトをランダムに破壊した後で `rs_decode` を呼び出し、デコード結果が元データとバイト単位で等しいことをアサートします。これは本ファイルで唯一、強いアサートを持つ正常なテストです。

### `test_rs_workflow`

- コンテナ化された RS フローをエンドツーエンドで連結します：
  1. `choose_square_container(len(raw), 0.7)` で `(side_length, max_payload, nsym)` を取得
  2. `pad_bytes(raw, max_payload)` でパディング
  3. `rs_encode(padded, nsym)` でエンコード
  4. `redundancy_from_container(side_length ** 2, 0.7)` で冗長長を再計算し、その後 `rs_decode`
  5. `unpad_bytes(decoded)` でパディングを除去
- ログで `unpadded == raw` を比較します：一致すれば `logging.info`、一致しなければ `logging.error` を出力し、`assert` はありません。

## 現在の状態

> 🔴 テストモジュール冒頭のインポートには依然として `language_fingerprint` が含まれていますが、この関数はすでに `TextTools` に存在しないため、ファイル全体が収集段階で `ImportError: cannot import name 'language_fingerprint'` を報告し、本ファイル内のすべてのテストが実行できません。このインポート（および無効化済みの `_test_language_fingerprint`）を削除してから、残りのテストケースを実行する必要があります。

## 実行方法

```bash
uv run pytest tests/test_TextTools.py -s
```

> `test_rs_encode_decode` を除き、他のテストケースはログ出力を目視で照合するのが中心です。`_test_language_fingerprint` はローカルの小説パスに依存しており、無効化されたテストケースです。
