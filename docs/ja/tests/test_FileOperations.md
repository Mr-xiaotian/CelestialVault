# tests/test_FileOperations.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.tools.FileOperations` のファイル重複検出チェーンを検証します。まず内容が同一のファイルを検出し、次に読みやすい重複ファイルレポートを生成します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `detect_identical_files` | `src/celestialvault/tools/FileOperations.py` | まずファイルサイズで一次選別し、次に内容ハッシュで重複ファイルを確定する |
| `duplicate_report` | `src/celestialvault/tools/FileOperations.py` | 重複結果をテキストレポートに整形して出力する |

## テストの要点

### `test_detect_identical_files`

- `"."` を `detect_identical_files` の入力として、カレントディレクトリ下の通常ファイルを走査します。
- 返された重複ファイル辞書を `duplicate_report` に渡し、後者がグループ化されたレポートを出力します。
- テストにはアサートがなく、2 つの関数が正常に戻り値を返せば合格とみなします。重複ファイルの数は出力を目視で確認する必要があります。

### `_test_compress_dir`

- アンダースコアで始まるプレースホルダ関数で、関数本体は `pass` のみです。コメントには外部ディレクトリパスの例が残されています。pytest はこれを収集しません。

## 注意事項

> `detect_identical_files` の仮引数は `dir_list: list[Path]` ですが、テストは文字列 `"."` をそのまま渡しています。文字列は文字単位でイテレートされ、ちょうど `"."` という 1 項目になるため実行できますが、このインターフェースの想定型とは一致していません。後で複数ディレクトリの走査に拡張する際は、パスリストに変更すべきです。

## 実行方法

```bash
uv run pytest tests/test_FileOperations.py -s
```

> 結果はリポジトリの内容に応じて変わります。主な用途はインターフェースが正常に動作するかの確認です。
