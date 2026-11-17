# tests/test_ImageProcessing.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.tools.ImageProcessing` による PNG tEXt テキストチャンクの書き込みと読み取りを検証します。辞書を画像メタデータに書き込み、ディスクから読み戻します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `create_image_with_text_chunk` | `src/celestialvault/tools/ImageProcessing.py` | `PngImagePlugin.PngInfo` を使って辞書を PNG の tEXt チャンクに書き込む |
| `read_text_chunks` | `src/celestialvault/tools/ImageProcessing.py` | PNG 内のすべての tEXt チャンクを読み取り、`dict[str, str]` を返す |

## テストの要点

### `test_create_image_with_text_chunk`

- Pillow で `100x100` の白い `RGB` 画像を生成します。
- メタデータ辞書 `{"Author": "Vault", "Comment": "Hello from CelestialVault!"}` を用意します。
- `create_image_with_text_chunk(img, r"Q:\Project\test\test_meta.png", messages)` を呼び出して画像を書き込み、ディスクに保存します。
- `read_text_chunks(r"Q:\Project\test\test_meta.png")` を呼び出してメタデータを読み戻し、表示します。
- テストにはアサートがなく、読み戻したキー・値が書き込み時と一致するかを目視で確認する必要があります。

## 注意事項

- 書き込みパスはハードコードされた絶対パス `Q:\Project\test\test_meta.png` です。実行前にこのディレクトリが存在し、書き込み権限があることを確認してください。そうでない場合はファイルシステム例外が発生します。
- `create_image_with_text_chunk` は常に `PNG` 形式で保存するため、`.png` 以外の拡張子を渡してもエンコード形式は変わりません。

## 実行方法

```bash
uv run pytest tests/test_ImageProcessing.py -s
```
