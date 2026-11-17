# tests/test_save.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.instances.inst_save.Saver` の一括 URL ダウンロード処理を検証します。シリアル段階モードでダウンロードのタスクチェーンを実行し、所要時間と戻り値を観察します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `Saver` | `src/celestialvault/instances/inst_save.py` | リソース保存器。内部で `TaskStage` + `TaskChain` を使って「取得 → 保存」の 2 段階タスクを構成する |

## テストの要点

### `test_saver`

- 3 つのタスクを用意します：Bing の画像 URL 2 件と、無効な文字列 `"dfgdfgdfgdfg"` 1 件。
- タスクを `(url, index, ".jpg")` の三つ組リストに整理します。これは `download_urls` の `task_list` 構造の約束に適合します。
- `Saver(r"../test")` を初期化し、さらに `set_add_path("test_jpg")` を呼び出してサブディレクトリを設定し、最終的に `../test/test_jpg` に保存します。
- ローカル変数 `chain_mode = "serial"` を 2 番目の位置引数として `download_urls(task_list, chain_mode)` に渡します。この仮引数の実際の名前は `stage_mode` で、`"serial"` / `"process"` を指定できます。
- 所要時間を記録し、`pprint` で戻り値を表示します。

## 注意事項

- `download_urls` の戻り値アノテーションは `None` で、実装にも `return` がないため、テストが表示する「結果辞書」は実際には `None` です。実際のタスク結果は、オブザーバーまたは `TaskChain` のその他のインターフェースを通じて取得する必要があります。
- テストは実際のネットワークリクエストを発行し、ローカルディレクトリに書き込みます。実行前にネットワーク接続と `../test/test_jpg` への書き込み可否を確認してください。無効な URL のタスクは失敗に終わります。
- 現在の `inst_save.py` は `celestialflow.TaskStage` に依存していますが、現在の celestialflow のエクスポートには `TaskStage` がありません。テストモジュールはインポート段階で `ImportError` を報告します。実行前に依存バージョンの整合性を確認してください。
- コメントには `saver.fetch_threader.set_execution_mode('async')` / `start(task_list)` の旧用法が残されていますが、有効化されておらず、現在の `Saver` の実装とも対応していません。

## 実行方法

```bash
uv run pytest tests/test_save.py -s
```
