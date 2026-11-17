# tests/test_file.py

> 📅 最終更新日: 2026/11/17

## 役割

`FileTree` が構築したディレクトリツリーのルートハッシュが、独立した関数 `get_dir_hash` が計算するハッシュと一致することを検証すると同時に、ディレクトリツリーの構築と表示の流れを実演します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `FileTree` | `src/celestialvault/instances/inst_file/file_tree.py` | ローカルパスからディレクトリツリーを構築し、`instances/inst_file/__init__.py` からエクスポートされる |
| `get_dir_hash` | `src/celestialvault/tools/FileOperations.py` | ディレクトリ内容のハッシュを再帰的に計算する |

## テストの要点

### `test_print_tree`

- カレント作業ディレクトリ `r"."` を入力とし、固定ルールでフィルタリングします：
  - 除外ディレクトリ：`.git`、`.pytest_cache`、`.vscode`、`__pycache__`、`logs`、`fallback`、`old_logs`
  - 除外拡張子：`.txt`、`.prof`、`.json`、`.ipynb`
- `FileTree.build_from_path(r".", exclude_dirs=..., exclude_exts=..., max_depth=99)` を呼び出してディレクトリツリーを構築し、`file_tree.print_tree()` を実行します。
- `file_tree.root.hash` が `get_dir_hash(r".", exclude_dirs=..., exclude_exts=...)` の戻り値と等しいことをアサートし、2 つのディレクトリダイジェスト実装の結果が一致することを確認します。

## 現在の状態

> ⚠️ このテストは現在の `FileTree.build_from_path` のシグネチャと一致していません。現行のシグネチャは `build_from_path(root_path, exclude_names=None, exclude_exts=None)` であり、`exclude_dirs` と `max_depth` を受け付けないため、このテストは現在、構築段階で `TypeError: ... unexpected keyword argument 'exclude_dirs'` を送出します。`get_dir_hash` は依然として `exclude_dirs` / `exclude_exts` を受け付けます。

## 実行方法

```bash
uv run pytest tests/test_file.py -s
```

> 入力がカレントディレクトリであるため、結果はリポジトリのファイル変化に伴って変わります。テストの判定点は 2 つのダイジェスト手法の結果が一致することであり、固定のハッシュ値ではありません。
