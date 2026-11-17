# tests/test_logger.py

> 📅 最終更新日: 2026/11/17

## 役割

`loguru` のログ設定方法と、標準ライブラリ `logging` が同一プロセス内で共存したときの挙動を検証します。同時に、コンソールとファイルという 2 種類の sink の書式設定を実演します。

## 対象モジュール

| モジュール | 出所 | 説明 |
|------|------|------|
| `loguru.logger` | サードパーティ依存 `loguru` | 構造化ロガーで、カスタム sink と書式に対応する |
| `logging` | Python 標準ライブラリ | 標準ログ API。loguru と互いに干渉しないことの確認に使用する |

## テストの要点

### `test_log`

- `logger.remove()` を呼び出してデフォルト sink をクリアし、`sys.stderr` を追加してレベルを `INFO` に設定します。
- 3 つのメッセージを順に出力します：
  - `logger.info('"logger success"')`
  - `print("print success")`
  - `logging.info("logging success")`
- loguru と標準ライブラリ logging がテスト環境でいずれも正常に出力できることを確認します（標準ライブラリはこの時点では通常ハンドラがなく、端末には表示されません）。

### `test_logger`

- 2 つの書式を定義します：
  - コンソール書式：`<green>{time}</green> <level>{level}</level> <cyan>{message}</cyan>`。色と時刻付き
  - ファイル書式：`{time} {level} {message}`。プレーンテキスト
- まず `logger.remove()` を実行し、次に 2 つの sink を追加します：
  - コンソール：`lambda msg: print(msg, end="")`。loguru がデフォルトでメッセージに改行を追加するのを避ける
  - ファイル：`thread_manager.log`
- ANSI エスケープシーケンス（`\033[1;31m...\033[0m`）を含むログを 1 件出力し、ハイライト内容がそのまま書き込まれるかを確認します。

## 依存関係と注意事項

> `loguru` はプロジェクトの `dev` オプション依存です（`pyproject.toml` の `[project.optional-dependencies].dev`）。デフォルトのインストールには含まれません。未インストールの場合、このテストモジュールは収集段階で `ModuleNotFoundError: No module named 'loguru'` を報告します。

- `test_logger` はカレント作業ディレクトリに `thread_manager.log` を生成し、複数回実行すると追記されます。
- 2 つのテストはいずれも `logger.remove()` を実行するため、同一プロセス内で後に実行されるテストがグローバルな logger 設定を引き継ぎます。

## 実行方法

```bash
uv sync --extra dev
uv run pytest tests/test_logger.py -s
```
