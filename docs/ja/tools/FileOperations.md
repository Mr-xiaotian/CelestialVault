# src/celestialvault/tools/FileOperations.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/tools/FileOperations.py](../../src/celestialvault/tools/FileOperations.py)

## モジュール説明

ファイル操作ツールモジュールです。ファイルとフォルダの作成、コピー、削除、圧縮／解凍、ハッシュ計算、重複検出、ディレクトリ比較、一括処理などの機能を提供します。celestialvault ツールチェーン全体の中核モジュールであり、他のモジュールから広く呼び出されます。

## 依存関係

```python
import hashlib
import re
import shutil
import tarfile
import zipfile
from collections import Counter, defaultdict
from collections.abc import Callable
from pathlib import Path
from typing import Any

import py7zr
import rarfile
from celestialflow import PrintObserver, TaskExecutor
from tqdm import tqdm
from wcwidth import wcswidth

from ..constants import IMG_SUFFIXES, VIDEO_SUFFIXES
from ..instances.inst_units import HumanBytes, HumanTimestamp
from .TextTools import format_table
```

## トップレベル関数

### `create_dir`

- シグネチャ: `def create_dir(path: str | Path) -> Path`
- 説明: そのパスがシステム上に存在するかどうかを判定し、存在しなければ作成します（作成に失敗した場合は親ディレクトリへ段階的にフォールバックします）
- 引数:
  - `path` (str | Path): 作成するフォルダのパス
- 戻り値: 作成された、またはすでに存在するフォルダのパス
- 使用例:
  ```python
  from celestialvault.tools.FileOperations import create_dir

  path = create_dir("output/results")
  ```
- 関連: なし

### `handle_item`

- シグネチャ: `def handle_item(source: Path, destination: Path, action: Callable[..., Any], extra: dict[str, Any]) -> Any`
- 説明: ファイルを処理します。宛先ファイルが存在しない場合に指定された操作を実行します
- 引数:
  - `source` (Path): ソースファイルのパス
  - `destination` (Path): 宛先ファイルのパス
  - `action` (Callable): ファイルを処理する関数またはメソッド
  - `extra` (dict[str, Any]): action に渡す追加のキーワード引数
- 戻り値: 宛先ファイルがすでに存在する場合は通知用の文字列。そうでなければ action の結果
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import handle_item
  import shutil

  handle_item(Path("src.txt"), Path("dst.txt"), shutil.copy2, {})
  ```
- 関連: `handle_dir_files`, `handle_subdirs`

### `handle_dir_files`

- シグネチャ: `def handle_dir_files(dir_path: str | Path, rules: dict[str, tuple[Callable[..., Any], Callable[[Path], Path], dict[str, Any]]], execution_mode: str = "serial", name: str = "Processing files", dir_name_suffix: str = "_re") -> dict[tuple[str, str], list[Path]]`
- 説明: 指定したフォルダを走査し、ファイルの拡張子に応じて処理を行い、処理後のファイルを同じ階層の新しい `<ディレクトリ名><dir_name_suffix>` ディレクトリに保存します。指定した拡張子に該当しないファイルはそのままコピーされます。処理後のファイルは元のディレクトリ構造を維持します。内部では `TaskExecutor` によってタスクを並行実行し、`PrintObserver(name)` を接続して進捗を出力します。処理に失敗したファイルはそのまま出力ディレクトリにコピーされ、エラーが記録されます
- 引数:
  - `dir_path` (str | Path): 処理するフォルダのパス
  - `rules` (dict): キーがファイル拡張子、値が (処理関数, リネーム関数, 追加引数) のタプル
  - `execution_mode` (str): 実行モード。'serial'、'thread'、'process' のいずれかで、既定値は 'serial'
  - `name` (str): タスク名。進捗表示に使用します
  - `dir_name_suffix` (str): 新しいディレクトリ名の接尾辞。既定値は "_re"
- 戻り値: エラーにより正しく処理できなかったファイルと、それに対応するエラー情報を含む辞書
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import handle_dir_files

  rules = {".txt": (my_process_func, lambda x: x, {})}
  errors = handle_dir_files(Path("input_dir"), rules, execution_mode="thread")
  ```
- 関連: `handle_item`; `celestialvault.tools.AudioProcessing`、`celestialvault.tools.VideoProcessing`、`celestialvault.tools.DocumentConversion` などのモジュールから呼び出されます

### `handle_subdirs`

- シグネチャ: `def handle_subdirs(dir_path: str | Path, rules: dict[str, tuple[Callable[..., Any], Callable[[Path], Path], dict[str, Any]]], execution_mode: str = "serial", name: str = "Processing dirs", dir_name_suffix: str = "_re") -> dict[tuple[str, str], list[Path]]`
- 説明: 指定したフォルダを走査し、「純粋フォルダ」（ファイルのみを含み、サブディレクトリを含まないフォルダ）単位で一括処理を行います。内部ではまず `find_pure_dirs(dir_path, True)` を呼び出してサブディレクトリを収集し、次に `PrintObserver(name)` で進捗を出力します
- 引数:
  - `dir_path` (str | Path): 処理するフォルダのパス
  - `rules` (dict): キーが "dir"、値が (処理関数, リネーム関数, 追加引数) のタプル
  - `execution_mode` (str): 実行モード。既定値は 'serial'
  - `name` (str): タスク名。進捗表示に使用します
  - `dir_name_suffix` (str): 新しいディレクトリ名の接尾辞。既定値は "_re"
- 戻り値: エラーにより正しく処理できなかったファイルと、それに対応するエラー情報を含む辞書
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import handle_subdirs

  rules = {"dir": (process_dir, lambda x: x, {})}
  errors = handle_subdirs(Path("input_dir"), rules)
  ```
- 関連: `handle_item`, `find_pure_dirs`; `celestialvault.tools.ImageProcessing.combine_imgs_dir` から呼び出されます

### `compress_dir`

- シグネチャ: `def compress_dir(dir_path: str | Path, execution_mode: str = "thread") -> dict[tuple[str, str], list[Path]]`
- 説明: 指定したフォルダを走査し、ファイルの拡張子に応じて圧縮処理を行います。画像と動画の種類に対応します
- 引数:
  - `dir_path` (str | Path): 処理するフォルダのパス
  - `execution_mode` (str): 実行モード。既定値は 'thread'
- 戻り値: エラーにより正しく処理できなかったファイルと、それに対応するエラー情報を含む辞書
- 使用例:
  ```python
  from celestialvault.tools.FileOperations import compress_dir

  errors = compress_dir("media_folder", execution_mode="thread")
  ```
- 関連: `handle_dir_files`, `celestialvault.tools.ImageProcessing.compress_img`, `celestialvault.tools.VideoProcessing.compress_video`

### `unzip_zip_file`

- シグネチャ: `def unzip_zip_file(zip_file: Path, destination: Path) -> None`
- 説明: 指定した zip ファイルを解凍します
- 引数:
  - `zip_file` (Path): 解凍する zip ファイルのパス
  - `destination` (Path): 解凍先のパス
- 戻り値: なし
- 例外: `ValueError`（有効な zip でない場合、ファイルが大きすぎる場合、またはパスワードで保護されている場合）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import unzip_zip_file

  unzip_zip_file(Path("archive.zip"), Path("output/"))
  ```
- 関連: `unzip_dir`

### `unzip_rar_file`

- シグネチャ: `def unzip_rar_file(rar_file: Path, destination: Path) -> None`
- 説明: 指定した rar ファイルを解凍します
- 引数:
  - `rar_file` (Path): 解凍する rar ファイルのパス
  - `destination` (Path): 解凍先のパス
- 戻り値: なし
- 例外: `ValueError`（有効な rar でない場合、ファイルが大きすぎる場合、またはパスワードで保護されている場合）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import unzip_rar_file

  unzip_rar_file(Path("archive.rar"), Path("output/"))
  ```
- 関連: `unzip_dir`

### `unzip_tar_file`

- シグネチャ: `def unzip_tar_file(tar_file: Path, destination: Path) -> None`
- 説明: 指定した tar ファイルを解凍します
- 引数:
  - `tar_file` (Path): 解凍する tar ファイルのパス
  - `destination` (Path): 解凍先のパス
- 戻り値: なし
- 例外: `ValueError`（有効な tar でない場合、または読み取りに失敗した場合）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import unzip_tar_file

  unzip_tar_file(Path("archive.tar.gz"), Path("output/"))
  ```
- 関連: `unzip_dir`

### `unzip_7z_file`

- シグネチャ: `def unzip_7z_file(seven_zip_file: Path, destination: Path) -> None`
- 説明: 指定した 7z ファイルを解凍します
- 引数:
  - `seven_zip_file` (Path): 解凍する 7z ファイルのパス
  - `destination` (Path): 解凍先のパス
- 戻り値: なし
- 例外: `ValueError`（有効な 7z でない場合、ファイルが大きすぎる場合、またはパスワードで保護されている場合）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import unzip_7z_file

  unzip_7z_file(Path("archive.7z"), Path("output/"))
  ```
- 関連: `unzip_dir`

### `unzip_dir`

- シグネチャ: `def unzip_dir(dir_path: str | Path) -> dict[tuple[str, str], list[Path]]`
- 説明: 指定したフォルダを走査し、対応しているすべての圧縮ファイルを解凍します。zip、rar、tar、7z に対応します
- 引数:
  - `dir_path` (str | Path): 処理するフォルダのパス
- 戻り値: 処理結果の辞書
- 使用例:
  ```python
  from celestialvault.tools.FileOperations import unzip_dir

  unzip_dir("compressed_files/")
  ```
- 関連: `unzip_zip_file`, `unzip_rar_file`, `unzip_tar_file`, `unzip_7z_file`, `handle_dir_files`

### `delete_file_or_dir`

- シグネチャ: `def delete_file_or_dir(path: Path) -> None`
- 説明: ファイルまたはフォルダを削除します
- 引数:
  - `path` (Path): ファイルまたはフォルダのパス
- 戻り値: なし
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import delete_file_or_dir

  delete_file_or_dir(Path("temp_folder"))
  ```
- 関連: なし

### `copy_file_or_dir`

- シグネチャ: `def copy_file_or_dir(source: Path, target: Path) -> None`
- 説明: ファイルまたはフォルダをコピーします
- 引数:
  - `source` (Path): ソースのファイルまたはフォルダのパス
  - `target` (Path): 宛先のファイルまたはフォルダのパス
- 戻り値: なし
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import copy_file_or_dir

  copy_file_or_dir(Path("src/"), Path("backup/"))
  ```
- 関連: なし

### `get_file_size`

- シグネチャ: `def get_file_size(file_path: Path) -> HumanBytes`
- 説明: ファイルサイズを取得します
- 引数:
  - `file_path` (Path): ファイルのパス
- 戻り値: ファイルサイズ（HumanBytes）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_file_size

  size = get_file_size(Path("large_file.bin"))
  print(size)  # 例如 "1.5 GB"
  ```
- 関連: `detect_identical_files`, `get_file_info`

### `get_dir_size`

- シグネチャ: `def get_dir_size(dir_path: Path) -> HumanBytes`
- 説明: フォルダのサイズを計算します。すべてのファイルとサブディレクトリを走査して合計サイズを算出します
- 引数:
  - `dir_path` (Path): フォルダのパス
- 戻り値: フォルダの合計サイズ（HumanBytes）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_dir_size

  total = get_dir_size(Path("project/"))
  print(f"文件夹大小: {total}")
  ```
- 関連: `detect_identical_dirs`, `get_dir_info`

### `get_file_hash`

- シグネチャ: `def get_file_hash(file_path: Path, algo: str = "sha256", chunk_size: int = 65536) -> str`
- 説明: ファイルのハッシュ値を計算します
- 引数:
  - `file_path` (Path): ファイルのパス
  - `algo` (str): ハッシュアルゴリズム名（'md5'、'sha1'、'sha256'、'sha512'、'blake2b' など）
  - `chunk_size` (int): 1 回あたりに読み込むファイルブロックのサイズ
- 戻り値: ファイルのハッシュ文字列（16 進数）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_file_hash

  h = get_file_hash(Path("file.bin"), algo="md5")
  print(h)
  ```
- 関連: `detect_identical_files`, `get_dir_hash`, `append_hash_to_filename`, `get_file_info`

### `get_dir_hash`

- シグネチャ: `def get_dir_hash(dir_path: Path, exclude_dirs: set[str] | None = None, exclude_exts: set[str] | None = None, algo: str = "sha256") -> str`
- 説明: フォルダ全体のハッシュ値を計算します（サブファイルを再帰的に含みます）。ディレクトリのハッシュは子ノードのハッシュの組み合わせから生成されます
- 引数:
  - `dir_path` (Path): フォルダのパス
  - `exclude_dirs` (set[str] | None): 除外するディレクトリ名
  - `exclude_exts` (set[str] | None): 除外するファイル拡張子（ドットを含む。例：".tmp"）
  - `algo` (str): ハッシュアルゴリズム名
- 戻り値: フォルダのハッシュ文字列
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_dir_hash

  h = get_dir_hash(Path("project/"), exclude_dirs={"__pycache__"}, exclude_exts={".pyc"})
  ```
- 関連: `get_file_hash`, `detect_identical_dirs`, `get_dir_info`

### `get_file_mtime`

- シグネチャ: `def get_file_mtime(file_path: Path) -> HumanTimestamp`
- 説明: ファイルの最終更新時刻 (mtime) を取得します
- 引数:
  - `file_path` (Path): ファイルのパス
- 戻り値: ファイルの更新タイムスタンプ（HumanTimestamp）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_file_mtime

  mtime = get_file_mtime(Path("file.txt"))
  print(mtime)
  ```
- 関連: `get_dir_mtime`, `get_file_info`

### `get_dir_mtime`

- シグネチャ: `def get_dir_mtime(dir_path: Path) -> HumanTimestamp`
- 説明: ディレクトリ全体とその子項目の最大更新時刻を取得します（再帰的）
- 引数:
  - `dir_path` (Path): ディレクトリのパス
- 戻り値: ディレクトリ内の最新更新タイムスタンプ（HumanTimestamp）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_dir_mtime

  mtime = get_dir_mtime(Path("project/"))
  print(f"最近修改: {mtime}")
  ```
- 関連: `get_file_mtime`, `get_dir_info`

### `get_file_info`

- シグネチャ: `def get_file_info(file_path: Path, include_hash: bool = False) -> dict[str, Any]`
- 説明: ファイルの詳細情報を取得します。サイズ、更新時刻、および任意でハッシュ値を含みます
- 引数:
  - `file_path` (Path): ファイルのパス
  - `include_hash` (bool): ハッシュ値を含めるかどうか
- 戻り値: ファイル情報を含む辞書。キーは "size"、"mtime"、および任意の "hash"
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_file_info

  info = get_file_info(Path("data.csv"), include_hash=True)
  print(info)  # {'size': ..., 'mtime': ..., 'hash': ...}
  ```
- 関連: `get_file_size`, `get_file_hash`, `get_file_mtime`

### `get_dir_info`

- シグネチャ: `def get_dir_info(dir_path: Path, include_hash: bool = False) -> dict[str, Any]`
- 説明: ディレクトリの詳細情報を取得します。サイズ、更新時刻、および任意でハッシュ値を含みます
- 引数:
  - `dir_path` (Path): ディレクトリのパス
  - `include_hash` (bool): ハッシュ値を含めるかどうか
- 戻り値: ディレクトリ情報を含む辞書。キーは "size"、"mtime"、および任意の "hash"
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_dir_info

  info = get_dir_info(Path("project/"), include_hash=True)
  print(info)
  ```
- 関連: `get_dir_size`, `get_dir_hash`, `get_dir_mtime`

### `get_files_info_recursive`

- シグネチャ: `def get_files_info_recursive(dir_path: Path | str) -> dict[Path, dict[str, Any]]`
- 説明: ディレクトリを再帰的に走査し、ディレクトリ配下のすべてのファイルの情報を返します
- 引数:
  - `dir_path` (Path | str): 走査するディレクトリのパス
- 戻り値: パスから情報辞書へのマッピング。情報辞書は size、mtime フィールドを含みます
- 例外: `ValueError`（渡されたパスがディレクトリではなくファイルの場合）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_files_info_recursive

  infos = get_files_info_recursive(Path("project/"))
  for p, info in infos.items():
      print(p, info)
  ```
- 関連: なし

### `detect_identical_files`

- シグネチャ: `def detect_identical_files(dir_list: list[Path], execution_mode: str = "thread") -> dict[tuple[str, int], list[Path]]`
- 説明: フォルダ内に同一内容のファイルが存在するかどうかを検出します。2 段階に分けて処理します：まず並行してファイルサイズを集計してサイズごとにグループ化し、次に「サイズが同じで個数が 1 より多い」ファイルについてハッシュを計算し、最終的にハッシュが同じ複数ファイルのグループのみを残します
- 引数:
  - `dir_list` (list[Path]): フォルダパスのリスト
  - `execution_mode` (str): 実行モード。既定値は "thread"
- 戻り値: 同一ファイルの辞書。キーは (ハッシュ値, ファイルサイズ)、値はファイルパスのリスト
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import detect_identical_files

  duplicates = detect_identical_files([Path("folder1"), Path("folder2")])
  for key, paths in duplicates.items():
      print(f"重复: {key} -> {paths}")
  ```
- 関連: `get_file_size`, `get_file_hash`, `duplicate_report`, `delete_identical`, `move_identical`

### `detect_identical_dirs`

- シグネチャ: `def detect_identical_dirs(dir_list: list[Path], execution_mode: str = "thread") -> dict[tuple[str, HumanBytes], list[Path]]`
- 説明: フォルダ内に同一内容のフォルダが存在するかどうかを検出します。まず `find_pure_dirs` で純粋サブディレクトリを収集し、次にディレクトリサイズでグループ化し、同じサイズのディレクトリについてハッシュを計算し、最終的にハッシュが同じ複数ディレクトリのグループのみを残します
- 引数:
  - `dir_list` (list[Path]): フォルダパスのリスト
  - `execution_mode` (str): 実行モード。既定値は "thread"
- 戻り値: 同一フォルダの辞書。キーは (ハッシュ値, フォルダサイズ)、値はフォルダパスのリスト
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import detect_identical_dirs

  duplicates = detect_identical_dirs([Path("root_folder")])
  ```
- 関連: `get_dir_size`, `get_dir_hash`, `find_pure_dirs`, `duplicate_report`

### `compare_dir_hashes`

- シグネチャ: `def compare_dir_hashes(dir_a: str | Path, dir_b: str | Path, extensions: set[str] | None = None) -> dict[str, Any]`
- 説明: 2 つのディレクトリ内のファイルハッシュを比較し、差分レポートを返します。相対パスをファイルの識別子とし、hash ごとに両側で余分なファイル数を集計します
- 引数:
  - `dir_a` (str | Path): 1 つ目のディレクトリのパス
  - `dir_b` (str | Path): 2 つ目のディレクトリのパス
  - `extensions` (set[str] | None): 比較対象のファイル拡張子の集合（ドットを含む。例：{".jpg"}）。既定値は画像の接尾辞 `IMG_SUFFIXES`
- 戻り値: サマリーと両側の差分ファイルリストを含むレポート辞書：`summary`（`files_total`、`copy_total`、`common_by_hash`、`only_in_files_by_hash`、`only_in_copy_by_hash`、`total_different`）、`only_in_files` と `only_in_copy`（要素が `{"path": 相対パス, "hash": ハッシュ値}` のリスト）
- 例外: `FileNotFoundError`（いずれかのディレクトリが存在しない場合）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import compare_dir_hashes

  report = compare_dir_hashes(Path("dirA"), Path("dirB"))
  print(report["summary"])
  ```
- 関連: `get_file_hash`

### `duplicate_report`

- シグネチャ: `def duplicate_report(identical_dict: dict[tuple[str, HumanBytes], list[Path]]) -> str`
- 説明: 詳細なレポートを生成し、すべての重複ファイル／フォルダとその位置を一覧表示します
- 引数:
  - `identical_dict` (dict): 同一ファイルの辞書。detect_identical_files/detect_identical_dirs が返したものです
- 戻り値: 詳細レポートの文字列
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import detect_identical_files, duplicate_report

  duplicates = detect_identical_files([Path("folder")])
  report = duplicate_report(duplicates)
  print(report)
  ```
- 関連: `detect_identical_files`, `detect_identical_dirs`, `celestialvault.tools.TextTools.format_table`

### `delete_identical`

- シグネチャ: `def delete_identical(identical_dict: dict[tuple[str, HumanBytes], list[Path]]) -> None`
- 説明: フォルダ内の同一内容のファイルを削除します
- 引数:
  - `identical_dict` (dict): 同一ファイルの辞書。detect_identical_files/detect_identical_dirs が返したものです
- 戻り値: なし
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import detect_identical_files, delete_identical

  duplicates = detect_identical_files([Path("folder")])
  delete_identical(duplicates)
  ```
- 関連: `detect_identical_files`

### `move_identical`

- シグネチャ: `def move_identical(identical_dict: dict[tuple[str, HumanBytes], list[Path]], target_dir: str | Path, size_threshold: HumanBytes | None = None) -> dict[str, list[tuple[Path, Path]]]`
- 説明: 同一内容のファイルを指定した宛先フォルダに移動します
- 引数:
  - `identical_dict` (dict): 同一ファイルの辞書
  - `target_dir` (str | Path): 宛先フォルダのパス
  - `size_threshold` (HumanBytes | None): ファイルサイズのしきい値。この値を超えるファイルのみが移動されます。None の場合は制限なし
- 戻り値: 移動したファイルの辞書。キーはハッシュ値、値は (元のパス, 新しいパス) のリスト
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import detect_identical_files, move_identical

  duplicates = detect_identical_files([Path("folder")])
  move_identical(duplicates, "duplicates_backup/")
  ```
- 関連: `detect_identical_files`

### `dir_to_file_path`

- シグネチャ: `def dir_to_file_path(dir_path: Path, file_extension: str, parent_dir: Path | None = None) -> Path`
- 説明: フォルダのパスを、フォルダと同じ名前のファイルパスに変換します。例えば '/home/user/dir1' + 'txt' -> '/home/user/dir1.txt'
- 引数:
  - `dir_path` (Path): フォルダのパス
  - `file_extension` (str): ファイル拡張子
  - `parent_dir` (Path | None): フォルダの親ディレクトリのパス。None の場合はフォルダの親ディレクトリを使用します
- 戻り値: フォルダと同じ名前のファイルパス
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import dir_to_file_path

  file_path = dir_to_file_path(Path("images/album"), "pdf")
  print(file_path)  # images/album.pdf
  ```
- 関連: `celestialvault.tools.ImageProcessing.combine_imgs_to_pdf`、`celestialvault.tools.DocumentConversion.merge_pdfs_in_order` から呼び出されます

### `replace_filenames`

- シグネチャ: `def replace_filenames(dir_path: Path | str, pattern: str, replacement: str) -> None`
- 説明: 正規表現を使用して、フォルダ内のすべてのファイル名の一致部分を置換します
- 引数:
  - `dir_path` (Path | str): フォルダのパス
  - `pattern` (str): ファイル名のマッチングに使用する正規表現
  - `replacement` (str): 置換後の新しい内容
- 戻り値: なし
- 使用例:
  ```python
  from celestialvault.tools.FileOperations import replace_filenames

  replace_filenames("photos/", r"IMG_(\d+)", r"photo_\1")
  ```
- 関連: なし

### `split_text_and_number`

- シグネチャ: `def split_text_and_number(s: str, special_keywords: dict[str, int]) -> tuple[int | float, *tuple[int | str, ...]]`
- 説明: パスの各部分からテキストと数字を交互に抽出し、同時にキーワードに基づいて優先度を設定します。例えば "a1bbb2ccc3" -> (keyword_priority, "a", 1, "bbb", 2, "ccc", 3)
- 引数:
  - `s` (str): 処理する文字列
  - `special_keywords` (dict[str, int]): キーワードとその優先度の辞書
- 戻り値: キーワードの優先度と、テキストおよび数字を交互に含むタプル
- 使用例:
  ```python
  from celestialvault.tools.FileOperations import split_text_and_number

  result = split_text_and_number("chapter3part2", {"附录": 1})
  # (inf, 'chapter', 3, 'part', 2)
  ```
- 関連: `sort_by_number`

### `sort_by_number`

- シグネチャ: `def sort_by_number(file_path: Path, special_keywords: dict[str, int]) -> tuple[Any, ...]`
- 説明: ファイルのソート規則です。パスの各階層ごとにテキストと数字を交互に並べてソートし、同時にキーワードの優先度を考慮します
- 引数:
  - `file_path` (Path): ソート対象のファイルパス
  - `special_keywords` (dict[str, int]): キーワードとその優先度の辞書
- 戻り値: ソートに使用するタプル
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import sort_by_number

  files = [Path("ch1.pdf"), Path("ch10.pdf"), Path("ch2.pdf")]
  sorted_files = sorted(files, key=lambda p: sort_by_number(p, {}))
  ```
- 関連: `split_text_and_number`; `celestialvault.tools.ImageProcessing.combine_imgs_to_pdf`、`celestialvault.tools.DocumentConversion.merge_pdfs_in_order` から呼び出されます

### `move_files_with_keyword`

- シグネチャ: `def move_files_with_keyword(source_dir: Path | str, target_dir: Path | str, keyword: str | None = None) -> None`
- 説明: source_dir 内のファイル名に keyword を含むすべてのファイルを target_dir に移動します
- 引数:
  - `source_dir` (Path | str): ソースフォルダのパス
  - `target_dir` (Path | str): 宛先フォルダのパス
  - `keyword` (str | None): マッチングが必要なキーワード
- 戻り値: なし
- 例外: `ValueError`（ソースパスが存在しない、またはフォルダでない場合）。同名ファイルや自分自身への移動は警告を出力してスキップされます
- 使用例:
  ```python
  from celestialvault.tools.FileOperations import move_files_with_keyword

  move_files_with_keyword("downloads/", "images/", keyword=".jpg")
  ```
- 関連: なし

### `extract_dir_numbers`

- シグネチャ: `def extract_dir_numbers(dir_path: Path | str) -> set[str]`
- 説明: 指定したフォルダの第一階層の項目を走査し、すべてのフォルダ名から `\((\d+)\)`（すなわち `(123)` のような括弧数字）に一致する数字部分を抽出します
- 引数:
  - `dir_path` (Path | str): フォルダのパス
- 戻り値: 括弧内の数字部分を含む集合
- 使用例:
  ```python
  from celestialvault.tools.FileOperations import extract_dir_numbers

  nums = extract_dir_numbers("comics/")
  print(nums)  # {'1', '2', '15'}
  ```
- 関連: `extract_file_numbers`

### `extract_file_numbers`

- シグネチャ: `def extract_file_numbers(dir_path: Path | str, suffix: str) -> set[str]`
- 説明: 指定したフォルダの第一階層の項目を走査し、指定した接尾辞を持つすべてのファイル名から `\((\d+)\)`（すなわち `(123)` のような括弧数字）に一致する数字部分を抽出します
- 引数:
  - `dir_path` (Path | str): フォルダのパス
  - `suffix` (str): ファイルの接尾辞（比較時は大文字小文字を区別しません）
- 戻り値: 括弧内の数字部分を含む集合
- 使用例:
  ```python
  from celestialvault.tools.FileOperations import extract_file_numbers

  nums = extract_file_numbers("books/", ".txt")
  ```
- 関連: `extract_dir_numbers`

### `is_pure_dir`

- シグネチャ: `def is_pure_dir(dir: Path | str, only_nonempty: bool = False) -> bool`
- 説明: あるフォルダが「純粋フォルダ」であるかどうか、すなわちファイルのみを含みサブフォルダを含まないかどうかを判定します
- 引数:
  - `dir` (Path | str): フォルダのパス
  - `only_nonempty` (bool): 少なくとも 1 つのファイルを含む純粋フォルダのみを対象とするかどうか
- 戻り値: True は純粋フォルダであることを示し、False はそうでないことを示します
- 使用例:
  ```python
  from celestialvault.tools.FileOperations import is_pure_dir

  print(is_pure_dir("flat_folder/"))  # True
  ```
- 関連: `find_pure_dirs`

### `find_pure_dirs`

- シグネチャ: `def find_pure_dirs(root: str | Path, only_nonempty: bool = False) -> list[Path]`
- 説明: 指定したパスの下にあるすべての「純粋フォルダ」、すなわちファイルのみを含みサブフォルダを含まないフォルダを検索します。内部では `TaskExecutor(execution_mode="thread")` で並行判定し、`PrintObserver` で進捗を出力します
- 引数:
  - `root` (str | Path): ルートディレクトリのパス
  - `only_nonempty` (bool): 少なくとも 1 つのファイルを含む純粋フォルダのみを対象とするかどうか
- 戻り値: 純粋フォルダの Path リスト
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import find_pure_dirs

  pure = find_pure_dirs(Path("project/"))
  for d in pure:
      print(d)
  ```
- 関連: `is_pure_dir`, `handle_subdirs`, `detect_identical_dirs`

### `align_width`

- シグネチャ: `def align_width(s: str, max_len: int) -> str`
- 説明: 文字列を最大長に左寄せし、必要に応じて空白を追加します（全角文字を考慮します）
- 引数:
  - `s` (str): 入力文字列
  - `max_len` (int): 最大長
- 戻り値: 左寄せ後の文字列
- 使用例:
  ```python
  from celestialvault.tools.FileOperations import align_width

  print(align_width("hello", 10))
  ```
- 関連: なし

### `append_hash_to_filename`

- シグネチャ: `def append_hash_to_filename(file_path: Path) -> Path`
- 説明: ファイル名にハッシュ値の識別子を追加し、元のファイルを直接リネームします
- 引数:
  - `file_path` (Path): ファイルのパス
- 戻り値: 新しいファイルのパス
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import append_hash_to_filename

  new_path = append_hash_to_filename(Path("photo.jpg"))
  # photo(a1b2c3...).jpg
  ```
- 関連: `get_file_hash`
