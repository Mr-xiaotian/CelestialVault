# tests/test_imgcodecs.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.instances.inst_imgcodecs.CODEC_REGISTRY` に登録されたすべてのコーデックを走査し、純粋なテキスト、生のバイト列、テキストファイル、バイナリファイルの 4 種類のデータ形態で「画像へのエンコード → 画像からのデコード」という往復処理が完了できるかを確認します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `CODEC_REGISTRY` | `src/celestialvault/instances/inst_imgcodecs.py` | `mode_name` をキーとするコーデックレジストリで、Grey/RGB/RGBA/1bit、チャネル、冗長、パレットなどの実装を含む |
| `BaseCodec` とそのサブクラス | `src/celestialvault/instances/inst_imgcodecs.py` | `encode_text` / `decode_text` / `encode_bytes` / `decode_bytes` およびファイルレベルのインターフェースを提供する |

## テストの要点

### `test_codecs_text`

- サンプルテキストには中国語、数字、改行、タブ、各種の約物が含まれます。
- 各コーデックに対して `encode_text(sample_text)` を実行し、続いて `decode_text(img)` を実行して、画像サイズとモードを表示します。
- 例外はすべて `exist_error` に収集し、最終的にすべてのコーデックが例外を送出していないことをアサートします。

### `test_codecs_bytes`

- サンプルは `\x00`、`\xff` などの非表示バイトを含む `bytes` です。
- 各コーデックに対して `encode_bytes(sample_data)` を実行し、続いて `decode_bytes(img)` を実行します。
- アサートも「例外がないこと」のみを確認し、デコード結果が元のバイト列と等しいかは比較しません。

### `test_codecs_txt_file`

- 固定パスのテキストファイル `Q:\Project\test\text\text_txt.txt` を使用します。
- `encode_txt_file(sample_text_path, True)` を呼び出してエンコードし、`<stem>(<mode_name>)(<元の拡張子>).png` の規則で保存します。
- 同じ命名規則で画像パスを組み立て、`decode_txt_image_file(image_path)` を呼び出してデコードし、テキストの長さを表示します。
- どのコーデックも例外を送出しないことをアサートします。

### `test_codecs_binary_file`

- 固定パスのバイナリファイル `Q:\Project\test\binary\test_pdf.pdf` を使用します。
- `encode_binary_file(sample_bin_path, True)` を呼び出してエンコードし、`<stem>(<mode_name>)(<元の拡張子>).png` の規則で保存します。
- `pathlib.Path` で出力画像パスを組み立て（`p.stem + (mode_name) + (suffix[1:]) + .png`）、`decode_binary_image_file(image_path)` を呼び出してデコードします。
- どのコーデックも例外を送出しないことをアサートします。

## 現在の状態

> ⚠️ テストで呼び出している `decode_txt_image_file` / `decode_binary_image_file` は、現在の `BaseCodec` には存在せず、対応するインターフェース名はそれぞれ `decode_txt_file` / `decode_binary_file` です。該当する分岐は `except Exception` で捕捉されて `exist_error` に計上されるため、この 2 つのテストのアサートは失敗します。

## 実行方法

```bash
uv run pytest tests/test_imgcodecs.py -s
```

- Pillow と、レジストリ内の各コーデックの依存関係（Reed-Solomon 関連の実装など）に依存します。
- ファイルレベルのテストは `Q:\Project\test\...` 下の固定サンプルファイルに依存し、エンコードした画像を保存するための書き込み権限が必要です。
