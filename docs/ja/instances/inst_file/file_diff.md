# src/celestialvault/instances/inst_file/file_diff.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_file/file_diff.py`

## モジュール説明

ディレクトリ差分比較機能を提供し、差分結果のデータクラス `FileDiff` とディレクトリツリー比較関数 `compare_trees` を含みます。`FileDiff.sync_dirs` は内部で `celestialflow.TaskExecutor` を使用して削除/コピーのタスクを並列実行します。

## 依存関係

- `pathlib.Path` - パス操作
- `dataclasses.dataclass`, `dataclasses.field` - データクラス
- `celestialflow.TaskExecutor` - タスク実行（`sync_dirs` で削除/コピーを並行実行）
- `wcwidth.wcswidth` - 全角文字の幅計算
- `celestialvault.instances.inst_units.HumanBytes` - 人間が読みやすいバイトサイズ
- `celestialvault.instances.inst_units.HumanTimestamp` - 人間が読みやすいタイムスタンプ
- `celestialvault.tools.FileOperations.delete_file_or_dir` - ファイル/ディレクトリの削除
- `celestialvault.tools.FileOperations.copy_file_or_dir` - ファイル/ディレクトリのコピー
- `celestialvault.tools.FileOperations.append_hash_to_filename` - ファイル名へのハッシュ付加
- `celestialvault.tools.TextTools.format_table` - テーブルのフォーマット
- `celestialvault.instances.inst_file.file_node.BaseNode` - 基本ノード
- `celestialvault.instances.inst_file.file_node.DirNode` - ディレクトリノード
- `celestialvault.instances.inst_file.file_node.ExcludedFilesNode` - 除外ファイルの集約ノード
- `celestialvault.instances.inst_file.file_node.ExcludedDirsNode` - 除外ディレクトリの集約ノード
- `celestialvault.instances.inst_file.file_tree.FileTree` - ファイルツリー

## クラス

### `FileDiff`

- 継承: なし（`@dataclass`）
- 説明: 2 つのディレクトリの差分比較結果で、片側にのみ存在するファイルと内容が異なるファイルのリストを含みます。

- フィールド:
  - `left_path` (`Path`): 左側ディレクトリのパス。
  - `right_path` (`Path`): 右側ディレクトリのパス。
  - `only_in_left` (`list[Path]`): 左側にのみ存在するファイルの相対パスリスト。
  - `only_in_right` (`list[Path]`): 右側にのみ存在するファイルの相対パスリスト。
  - `different_files` (`list[Path]`): 両側に存在するが内容が異なるファイルの相対パスリスト。
  - `compare_hash` (`bool`): ファイル内容をハッシュ値で比較するかどうか。
  - `diff_size_left` (`HumanBytes`): 左側の差分ファイルの合計サイズ。既定値は `HumanBytes(0)`。
  - `diff_size_right` (`HumanBytes`): 右側の差分ファイルの合計サイズ。既定値は `HumanBytes(0)`。
  - `diff_tree` (`FileTree | None`): 差分ファイルツリー。既定値は `None`。

- メソッド:

  #### `is_identical(self)`
  - シグネチャ: `is_identical(self) -> bool`
  - 説明: 2 つのディレクトリが完全に同一かどうか（差分ファイルがないか）を判定します。

  #### `print_diff_tree(self)`
  - シグネチャ: `print_diff_tree(self) -> None`
  - 説明: 差分ファイルをツリー構造で出力し、両側ディレクトリの差分サイズの集計表を表示します。差分がなければ "No different files found." と出力します。

  #### `sync_dirs(self, mode='->')`
  - シグネチャ: `sync_dirs(self, mode: str = '->') -> None`
  - 説明: 差分結果に基づいて 2 つのフォルダを同期します。
  - 引数:
    - `mode` (`str`): 同期モード:
      - `'->'`: 左側を主とし、右側にのみあるファイルを削除し、左側にのみあるファイルと差分ファイルを右側へコピーします。
      - `'<-'`: 右側を主とし、逆方向の操作を行います。
      - `'<->'`: 双方向同期。差分ファイルはファイル名にハッシュを付加したうえでそれぞれコピーします。
  - 例外: `ValueError` - 無効なモード。

  #### `to_dict(self)`
  - シグネチャ: `to_dict(self) -> dict`
  - 説明: 差分結果をシリアライズ可能な辞書に変換します。

- 使用例:

```python
from celestialvault.instances.inst_file.file_diff import compare_trees
from celestialvault.instances.inst_file.file_tree import FileTree

tree1 = FileTree.build_from_path("/path/to/dir1")
tree2 = FileTree.build_from_path("/path/to/dir2")

diff = compare_trees(tree1, tree2, compare_hash=True)

if not diff.is_identical():
    diff.print_diff_tree()
    # 以 dir1 为主同步到 dir2
    diff.sync_dirs(mode="->")
```

- 関連: `file_node.BaseNode`/`DirNode`/`ExcludedFilesNode`/`ExcludedDirsNode` を使用して差分ツリーを構築し、`file_tree.FileTree` を使用して差分ツリーを保持し、`inst_units.HumanBytes`/`HumanTimestamp` を使用してサイズと時刻を表現します。

## トップレベル関数

### `compare_trees(tree1, tree2, compare_hash=False)`
- シグネチャ: `compare_trees(tree1: FileTree, tree2: FileTree, compare_hash: bool = False) -> FileDiff`
- 説明: 2 つのファイルツリーを比較し、差分情報を含む `FileDiff` オブジェクトを返します。2 つのツリーのノードを再帰的に比較します:
  - 左側にのみあるノードは `only_in_left` に追加
  - 右側にのみあるノードは `only_in_right` に追加
  - 双方がファイルでサイズまたはハッシュが異なる場合は `different_files` に追加
  - 双方がディレクトリの場合は再帰的に比較
  - 一方がファイルで他方がディレクトリの場合はそれぞれの固有リストに追加
- 引数:
  - `tree1` (`FileTree`): 1 つ目のファイルツリー。
  - `tree2` (`FileTree`): 2 つ目のファイルツリー。
  - `compare_hash` (`bool`): ファイル内容をハッシュ値で比較するかどうか。既定値は `False`（サイズのみ比較）。
- 戻り値: 2 つのツリーの差分情報を含む `FileDiff` オブジェクト。
