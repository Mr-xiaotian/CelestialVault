# src/celestialvault/tools/FileOperations.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/tools/FileOperations.py](../../src/celestialvault/tools/FileOperations.py)

## Module Description

File operation utility module that provides creation, copying, deletion, compression/decompression, hashing, duplicate detection, directory comparison, and batch processing of files and folders. It is the core module of the entire celestialvault toolchain and is widely called by other modules.

## Imports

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

## Top-level Functions

### `create_dir`

- Signature: `def create_dir(path: str | Path) -> Path`
- Description: Checks whether the path already exists on the system, and creates it if not (if creation fails, it falls back to parent directories level by level)
- Parameters:
  - `path` (str | Path): Path of the folder to create
- Returns: The created or existing folder path
- Usage Example:
  ```python
  from celestialvault.tools.FileOperations import create_dir

  path = create_dir("output/results")
  ```
- Related: None

### `handle_item`

- Signature: `def handle_item(source: Path, destination: Path, action: Callable[..., Any], extra: dict[str, Any]) -> Any`
- Description: Processes a file, performing the specified operation only if the destination file does not exist
- Parameters:
  - `source` (Path): Source file path
  - `destination` (Path): Destination file path
  - `action` (Callable): Function or method that processes the file
  - `extra` (dict[str, Any]): Additional keyword arguments passed to action
- Returns: If the destination file already exists, returns a prompt string; otherwise returns the result of action
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import handle_item
  import shutil

  handle_item(Path("src.txt"), Path("dst.txt"), shutil.copy2, {})
  ```
- Related: `handle_dir_files`, `handle_subdirs`

### `handle_dir_files`

- Signature: `def handle_dir_files(dir_path: str | Path, rules: dict[str, tuple[Callable[..., Any], Callable[[Path], Path], dict[str, Any]]], execution_mode: str = "serial", name: str = "Processing files", dir_name_suffix: str = "_re") -> dict[tuple[str, str], list[Path]]`
- Description: Traverses the specified folder, processes files according to their suffixes, and stores the processed files in a new sibling directory named `<dir_name><dir_name_suffix>`. Files whose suffixes are not specified are copied directly. Processed files preserve their original directory structure. Internally, tasks are executed concurrently through `TaskExecutor`, with a `PrintObserver(name)` attached to report progress; files that fail processing are copied as-is to the output directory and the errors are recorded
- Parameters:
  - `dir_path` (str | Path): Path of the folder to process
  - `rules` (dict): Keys are file suffixes, values are tuples of (processing function, renaming function, extra arguments)
  - `execution_mode` (str): Execution mode, which can be 'serial', 'thread', or 'process'; defaults to 'serial'
  - `name` (str): Task name, used for progress display
  - `dir_name_suffix` (str): Suffix of the new directory name, defaults to "_re"
- Returns: A dictionary containing the files that could not be processed correctly due to errors, along with their corresponding error information
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import handle_dir_files

  rules = {".txt": (my_process_func, lambda x: x, {})}
  errors = handle_dir_files(Path("input_dir"), rules, execution_mode="thread")
  ```
- Related: `handle_item`; called by modules such as `celestialvault.tools.AudioProcessing`, `celestialvault.tools.VideoProcessing`, and `celestialvault.tools.DocumentConversion`

### `handle_subdirs`

- Signature: `def handle_subdirs(dir_path: str | Path, rules: dict[str, tuple[Callable[..., Any], Callable[[Path], Path], dict[str, Any]]], execution_mode: str = "serial", name: str = "Processing dirs", dir_name_suffix: str = "_re") -> dict[tuple[str, str], list[Path]]`
- Description: Traverses the specified folder and performs batch processing on a per-"pure folder" basis (folders that contain only files and no subdirectories); internally it first calls `find_pure_dirs(dir_path, True)` to collect subdirectories, then uses `PrintObserver(name)` to report progress
- Parameters:
  - `dir_path` (str | Path): Path of the folder to process
  - `rules` (dict): The key is "dir", and the value is a tuple of (processing function, renaming function, extra arguments)
  - `execution_mode` (str): Execution mode, defaults to 'serial'
  - `name` (str): Task name, used for progress display
  - `dir_name_suffix` (str): Suffix of the new directory name, defaults to "_re"
- Returns: A dictionary containing the files that could not be processed correctly due to errors, along with their corresponding error information
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import handle_subdirs

  rules = {"dir": (process_dir, lambda x: x, {})}
  errors = handle_subdirs(Path("input_dir"), rules)
  ```
- Related: `handle_item`, `find_pure_dirs`; called by `celestialvault.tools.ImageProcessing.combine_imgs_dir`

### `compress_dir`

- Signature: `def compress_dir(dir_path: str | Path, execution_mode: str = "thread") -> dict[tuple[str, str], list[Path]]`
- Description: Traverses the specified folder and compresses files according to their suffixes. Supports image and video types
- Parameters:
  - `dir_path` (str | Path): Path of the folder to process
  - `execution_mode` (str): Execution mode, defaults to 'thread'
- Returns: A dictionary containing the files that could not be processed correctly due to errors, along with their corresponding error information
- Usage Example:
  ```python
  from celestialvault.tools.FileOperations import compress_dir

  errors = compress_dir("media_folder", execution_mode="thread")
  ```
- Related: `handle_dir_files`, `celestialvault.tools.ImageProcessing.compress_img`, `celestialvault.tools.VideoProcessing.compress_video`

### `unzip_zip_file`

- Signature: `def unzip_zip_file(zip_file: Path, destination: Path) -> None`
- Description: Decompresses the specified zip file
- Parameters:
  - `zip_file` (Path): Path of the zip file to decompress
  - `destination` (Path): Destination path of the decompression
- Returns: None
- Exceptions: `ValueError` (when it is not a valid zip, the file is too large, or it is password-protected)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import unzip_zip_file

  unzip_zip_file(Path("archive.zip"), Path("output/"))
  ```
- Related: `unzip_dir`

### `unzip_rar_file`

- Signature: `def unzip_rar_file(rar_file: Path, destination: Path) -> None`
- Description: Decompresses the specified rar file
- Parameters:
  - `rar_file` (Path): Path of the rar file to decompress
  - `destination` (Path): Destination path of the decompression
- Returns: None
- Exceptions: `ValueError` (when it is not a valid rar, the file is too large, or it is password-protected)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import unzip_rar_file

  unzip_rar_file(Path("archive.rar"), Path("output/"))
  ```
- Related: `unzip_dir`

### `unzip_tar_file`

- Signature: `def unzip_tar_file(tar_file: Path, destination: Path) -> None`
- Description: Decompresses the specified tar file
- Parameters:
  - `tar_file` (Path): Path of the tar file to decompress
  - `destination` (Path): Destination path of the decompression
- Returns: None
- Exceptions: `ValueError` (when it is not a valid tar or reading fails)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import unzip_tar_file

  unzip_tar_file(Path("archive.tar.gz"), Path("output/"))
  ```
- Related: `unzip_dir`

### `unzip_7z_file`

- Signature: `def unzip_7z_file(seven_zip_file: Path, destination: Path) -> None`
- Description: Decompresses the specified 7z file
- Parameters:
  - `seven_zip_file` (Path): Path of the 7z file to decompress
  - `destination` (Path): Destination path of the decompression
- Returns: None
- Exceptions: `ValueError` (when it is not a valid 7z, the file is too large, or it is password-protected)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import unzip_7z_file

  unzip_7z_file(Path("archive.7z"), Path("output/"))
  ```
- Related: `unzip_dir`

### `unzip_dir`

- Signature: `def unzip_dir(dir_path: str | Path) -> dict[tuple[str, str], list[Path]]`
- Description: Traverses the specified folder and decompresses all supported archive files. Supports zip, rar, tar, and 7z
- Parameters:
  - `dir_path` (str | Path): Path of the folder to process
- Returns: Processing result dictionary
- Usage Example:
  ```python
  from celestialvault.tools.FileOperations import unzip_dir

  unzip_dir("compressed_files/")
  ```
- Related: `unzip_zip_file`, `unzip_rar_file`, `unzip_tar_file`, `unzip_7z_file`, `handle_dir_files`

### `delete_file_or_dir`

- Signature: `def delete_file_or_dir(path: Path) -> None`
- Description: Deletes a file or folder
- Parameters:
  - `path` (Path): Path of the file or folder
- Returns: None
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import delete_file_or_dir

  delete_file_or_dir(Path("temp_folder"))
  ```
- Related: None

### `copy_file_or_dir`

- Signature: `def copy_file_or_dir(source: Path, target: Path) -> None`
- Description: Copies a file or folder
- Parameters:
  - `source` (Path): Path of the source file or folder
  - `target` (Path): Path of the destination file or folder
- Returns: None
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import copy_file_or_dir

  copy_file_or_dir(Path("src/"), Path("backup/"))
  ```
- Related: None

### `get_file_size`

- Signature: `def get_file_size(file_path: Path) -> HumanBytes`
- Description: Gets the file size
- Parameters:
  - `file_path` (Path): File path
- Returns: The file size (HumanBytes)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_file_size

  size = get_file_size(Path("large_file.bin"))
  print(size)  # 例如 "1.5 GB"
  ```
- Related: `detect_identical_files`, `get_file_info`

### `get_dir_size`

- Signature: `def get_dir_size(dir_path: Path) -> HumanBytes`
- Description: Calculates the size of a folder by traversing all files and subdirectories and summing their total size
- Parameters:
  - `dir_path` (Path): Path of the folder
- Returns: The total size of the folder (HumanBytes)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_dir_size

  total = get_dir_size(Path("project/"))
  print(f"文件夹大小: {total}")
  ```
- Related: `detect_identical_dirs`, `get_dir_info`

### `get_file_hash`

- Signature: `def get_file_hash(file_path: Path, algo: str = "sha256", chunk_size: int = 65536) -> str`
- Description: Computes the hash value of a file
- Parameters:
  - `file_path` (Path): File path
  - `algo` (str): Hash algorithm name (such as 'md5', 'sha1', 'sha256', 'sha512', 'blake2b', etc.)
  - `chunk_size` (int): Size of each file block read at a time
- Returns: The file hash string (hexadecimal)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_file_hash

  h = get_file_hash(Path("file.bin"), algo="md5")
  print(h)
  ```
- Related: `detect_identical_files`, `get_dir_hash`, `append_hash_to_filename`, `get_file_info`

### `get_dir_hash`

- Signature: `def get_dir_hash(dir_path: Path, exclude_dirs: set[str] | None = None, exclude_exts: set[str] | None = None, algo: str = "sha256") -> str`
- Description: Computes the hash value of an entire folder (recursively including child files); the directory hash is derived from a combination of its child node hashes
- Parameters:
  - `dir_path` (Path): Folder path
  - `exclude_dirs` (set[str] | None): Directory names to exclude
  - `exclude_exts` (set[str] | None): File extensions to exclude (including the dot, e.g. ".tmp")
  - `algo` (str): Hash algorithm name
- Returns: The hash string of the folder
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_dir_hash

  h = get_dir_hash(Path("project/"), exclude_dirs={"__pycache__"}, exclude_exts={".pyc"})
  ```
- Related: `get_file_hash`, `detect_identical_dirs`, `get_dir_info`

### `get_file_mtime`

- Signature: `def get_file_mtime(file_path: Path) -> HumanTimestamp`
- Description: Gets the last modification time (mtime) of a file
- Parameters:
  - `file_path` (Path): File path
- Returns: The modification timestamp of the file (HumanTimestamp)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_file_mtime

  mtime = get_file_mtime(Path("file.txt"))
  print(mtime)
  ```
- Related: `get_dir_mtime`, `get_file_info`

### `get_dir_mtime`

- Signature: `def get_dir_mtime(dir_path: Path) -> HumanTimestamp`
- Description: Gets the maximum modification time of the entire directory and its children (recursive)
- Parameters:
  - `dir_path` (Path): Directory path
- Returns: The most recent modification timestamp within the directory (HumanTimestamp)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_dir_mtime

  mtime = get_dir_mtime(Path("project/"))
  print(f"最近修改: {mtime}")
  ```
- Related: `get_file_mtime`, `get_dir_info`

### `get_file_info`

- Signature: `def get_file_info(file_path: Path, include_hash: bool = False) -> dict[str, Any]`
- Description: Gets detailed information about a file, including size, modification time, and optionally the hash value
- Parameters:
  - `file_path` (Path): File path
  - `include_hash` (bool): Whether to include the hash value
- Returns: A dictionary containing file information, with keys "size", "mtime", and optionally "hash"
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_file_info

  info = get_file_info(Path("data.csv"), include_hash=True)
  print(info)  # {'size': ..., 'mtime': ..., 'hash': ...}
  ```
- Related: `get_file_size`, `get_file_hash`, `get_file_mtime`

### `get_dir_info`

- Signature: `def get_dir_info(dir_path: Path, include_hash: bool = False) -> dict[str, Any]`
- Description: Gets detailed information about a directory, including size, modification time, and optionally the hash value
- Parameters:
  - `dir_path` (Path): Directory path
  - `include_hash` (bool): Whether to include the hash value
- Returns: A dictionary containing directory information, with keys "size", "mtime", and optionally "hash"
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_dir_info

  info = get_dir_info(Path("project/"), include_hash=True)
  print(info)
  ```
- Related: `get_dir_size`, `get_dir_hash`, `get_dir_mtime`

### `get_files_info_recursive`

- Signature: `def get_files_info_recursive(dir_path: Path | str) -> dict[Path, dict[str, Any]]`
- Description: Recursively scans a directory and returns information about all files under it
- Parameters:
  - `dir_path` (Path | str): Path of the directory to scan
- Returns: A mapping from path to information dictionary; the information dictionary contains the size and mtime fields
- Exceptions: `ValueError` (when the given path is a file rather than a directory)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import get_files_info_recursive

  infos = get_files_info_recursive(Path("project/"))
  for p, info in infos.items():
      print(p, info)
  ```
- Related: None

### `detect_identical_files`

- Signature: `def detect_identical_files(dir_list: list[Path], execution_mode: str = "thread") -> dict[tuple[str, int], list[Path]]`
- Description: Detects whether files with identical content exist in the folders. Done in two stages: first concurrently collect file sizes and group by size, then compute hashes for files that "have the same size and whose count is greater than 1", and finally keep only the multi-file groups with identical hashes
- Parameters:
  - `dir_list` (list[Path]): List of folder paths
  - `execution_mode` (str): Execution mode, defaults to "thread"
- Returns: A dictionary of identical files, whose keys are (hash value, file size) and whose values are lists of file paths
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import detect_identical_files

  duplicates = detect_identical_files([Path("folder1"), Path("folder2")])
  for key, paths in duplicates.items():
      print(f"重复: {key} -> {paths}")
  ```
- Related: `get_file_size`, `get_file_hash`, `duplicate_report`, `delete_identical`, `move_identical`

### `detect_identical_dirs`

- Signature: `def detect_identical_dirs(dir_list: list[Path], execution_mode: str = "thread") -> dict[tuple[str, HumanBytes], list[Path]]`
- Description: Detects whether folders with identical content exist in the folders. It first collects pure subdirectories via `find_pure_dirs`, then groups by directory size and computes hashes for directories of the same size, and finally keeps only the multi-directory groups with identical hashes
- Parameters:
  - `dir_list` (list[Path]): List of folder paths
  - `execution_mode` (str): Execution mode, defaults to "thread"
- Returns: A dictionary of identical folders, whose keys are (hash value, folder size) and whose values are lists of folder paths
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import detect_identical_dirs

  duplicates = detect_identical_dirs([Path("root_folder")])
  ```
- Related: `get_dir_size`, `get_dir_hash`, `find_pure_dirs`, `duplicate_report`

### `compare_dir_hashes`

- Signature: `def compare_dir_hashes(dir_a: str | Path, dir_b: str | Path, extensions: set[str] | None = None) -> dict[str, Any]`
- Description: Compares file hashes in two directories and returns a difference report. Relative paths are used as file identifiers, and the extra copies on each side are counted by hash
- Parameters:
  - `dir_a` (str | Path): Path of the first directory
  - `dir_b` (str | Path): Path of the second directory
  - `extensions` (set[str] | None): Set of file extensions to compare (including the dot, such as {".jpg"}); defaults to the image suffixes `IMG_SUFFIXES`
- Returns: A report dictionary containing the summary and the list of differing files on each side: `summary` (`files_total`, `copy_total`, `common_by_hash`, `only_in_files_by_hash`, `only_in_copy_by_hash`, `total_different`), and `only_in_files` and `only_in_copy` (lists whose elements are `{"path": relative path, "hash": hash value}`)
- Exceptions: `FileNotFoundError` (when either directory does not exist)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import compare_dir_hashes

  report = compare_dir_hashes(Path("dirA"), Path("dirB"))
  print(report["summary"])
  ```
- Related: `get_file_hash`

### `duplicate_report`

- Signature: `def duplicate_report(identical_dict: dict[tuple[str, HumanBytes], list[Path]]) -> str`
- Description: Generates a detailed report listing all duplicate files/folders and their locations
- Parameters:
  - `identical_dict` (dict): Dictionary of identical files, returned by detect_identical_files/detect_identical_dirs
- Returns: The detailed report string
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import detect_identical_files, duplicate_report

  duplicates = detect_identical_files([Path("folder")])
  report = duplicate_report(duplicates)
  print(report)
  ```
- Related: `detect_identical_files`, `detect_identical_dirs`, `celestialvault.tools.TextTools.format_table`

### `delete_identical`

- Signature: `def delete_identical(identical_dict: dict[tuple[str, HumanBytes], list[Path]]) -> None`
- Description: Deletes files with identical content in the folders
- Parameters:
  - `identical_dict` (dict): Dictionary of identical files, returned by detect_identical_files/detect_identical_dirs
- Returns: None
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import detect_identical_files, delete_identical

  duplicates = detect_identical_files([Path("folder")])
  delete_identical(duplicates)
  ```
- Related: `detect_identical_files`

### `move_identical`

- Signature: `def move_identical(identical_dict: dict[tuple[str, HumanBytes], list[Path]], target_dir: str | Path, size_threshold: HumanBytes | None = None) -> dict[str, list[tuple[Path, Path]]]`
- Description: Moves files with identical content to the specified target folder
- Parameters:
  - `identical_dict` (dict): Dictionary of identical files
  - `target_dir` (str | Path): Path of the target folder
  - `size_threshold` (HumanBytes | None): File size threshold; only files larger than this threshold are moved. If None, no limit is applied
- Returns: A dictionary of moved files, whose keys are hash values and whose values are lists of (original path, new path)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import detect_identical_files, move_identical

  duplicates = detect_identical_files([Path("folder")])
  move_identical(duplicates, "duplicates_backup/")
  ```
- Related: `detect_identical_files`

### `dir_to_file_path`

- Signature: `def dir_to_file_path(dir_path: Path, file_extension: str, parent_dir: Path | None = None) -> Path`
- Description: Converts a folder path to a file path with the same name as the folder. For example '/home/user/dir1' + 'txt' -> '/home/user/dir1.txt'
- Parameters:
  - `dir_path` (Path): Path of the folder
  - `file_extension` (str): File extension
  - `parent_dir` (Path | None): Parent directory path of the folder; if None, the parent directory of the folder is used
- Returns: A file path with the same name as the folder
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import dir_to_file_path

  file_path = dir_to_file_path(Path("images/album"), "pdf")
  print(file_path)  # images/album.pdf
  ```
- Related: called by `celestialvault.tools.ImageProcessing.combine_imgs_to_pdf`, `celestialvault.tools.DocumentConversion.merge_pdfs_in_order`

### `replace_filenames`

- Signature: `def replace_filenames(dir_path: Path | str, pattern: str, replacement: str) -> None`
- Description: Uses regular expressions to replace the matching portions of all file names in a folder
- Parameters:
  - `dir_path` (Path | str): Path of the folder
  - `pattern` (str): Regular expression used to match file names
  - `replacement` (str): The new content after replacement
- Returns: None
- Usage Example:
  ```python
  from celestialvault.tools.FileOperations import replace_filenames

  replace_filenames("photos/", r"IMG_(\d+)", r"photo_\1")
  ```
- Related: None

### `split_text_and_number`

- Signature: `def split_text_and_number(s: str, special_keywords: dict[str, int]) -> tuple[int | float, *tuple[int | str, ...]]`
- Description: Extracts text and numbers alternately from a path segment while setting priority according to keywords. For example "a1bbb2ccc3" -> (keyword_priority, "a", 1, "bbb", 2, "ccc", 3)
- Parameters:
  - `s` (str): The string to process
  - `special_keywords` (dict[str, int]): Dictionary of keywords and their priorities
- Returns: A tuple of keyword priority, text, and numbers in alternation
- Usage Example:
  ```python
  from celestialvault.tools.FileOperations import split_text_and_number

  result = split_text_and_number("chapter3part2", {"附录": 1})
  # (inf, 'chapter', 3, 'part', 2)
  ```
- Related: `sort_by_number`

### `sort_by_number`

- Signature: `def sort_by_number(file_path: Path, special_keywords: dict[str, int]) -> tuple[Any, ...]`
- Description: File sorting rule that sorts each level of the path by alternating text and numbers while taking keyword priority into account
- Parameters:
  - `file_path` (Path): Path of the file to sort
  - `special_keywords` (dict[str, int]): Dictionary of keywords and their priorities
- Returns: A tuple used for sorting
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import sort_by_number

  files = [Path("ch1.pdf"), Path("ch10.pdf"), Path("ch2.pdf")]
  sorted_files = sorted(files, key=lambda p: sort_by_number(p, {}))
  ```
- Related: `split_text_and_number`; called by `celestialvault.tools.ImageProcessing.combine_imgs_to_pdf`, `celestialvault.tools.DocumentConversion.merge_pdfs_in_order`

### `move_files_with_keyword`

- Signature: `def move_files_with_keyword(source_dir: Path | str, target_dir: Path | str, keyword: str | None = None) -> None`
- Description: Moves all files in source_dir whose names contain keyword to target_dir
- Parameters:
  - `source_dir` (Path | str): Path of the source folder
  - `target_dir` (Path | str): Path of the target folder
  - `keyword` (str | None): The keyword to match
- Returns: None
- Exceptions: `ValueError` (when the source path does not exist or is not a folder); files with the same name and moves of a file onto itself are printed as warnings and skipped
- Usage Example:
  ```python
  from celestialvault.tools.FileOperations import move_files_with_keyword

  move_files_with_keyword("downloads/", "images/", keyword=".jpg")
  ```
- Related: None

### `extract_dir_numbers`

- Signature: `def extract_dir_numbers(dir_path: Path | str) -> set[str]`
- Description: Traverses the first-level children of the given folder and extracts the numeric parts of all folder names that match `\((\d+)\)` (i.e. parenthesized numbers of the form `(123)`)
- Parameters:
  - `dir_path` (Path | str): Folder path
- Returns: A set containing the numeric parts inside the parentheses
- Usage Example:
  ```python
  from celestialvault.tools.FileOperations import extract_dir_numbers

  nums = extract_dir_numbers("comics/")
  print(nums)  # {'1', '2', '15'}
  ```
- Related: `extract_file_numbers`

### `extract_file_numbers`

- Signature: `def extract_file_numbers(dir_path: Path | str, suffix: str) -> set[str]`
- Description: Traverses the first-level children of the given folder and extracts the numeric parts of all file names with the specified suffix that match `\((\d+)\)` (i.e. parenthesized numbers of the form `(123)`)
- Parameters:
  - `dir_path` (Path | str): Folder path
  - `suffix` (str): File suffix (case-insensitive when comparing)
- Returns: A set containing the numeric parts inside the parentheses
- Usage Example:
  ```python
  from celestialvault.tools.FileOperations import extract_file_numbers

  nums = extract_file_numbers("books/", ".txt")
  ```
- Related: `extract_dir_numbers`

### `is_pure_dir`

- Signature: `def is_pure_dir(dir: Path | str, only_nonempty: bool = False) -> bool`
- Description: Determines whether a folder is a "pure folder", i.e. contains only files and no subfolders
- Parameters:
  - `dir` (Path | str): Folder path
  - `only_nonempty` (bool): Whether to return True only for pure folders that contain at least one file
- Returns: True means it is a pure folder, False means it is not
- Usage Example:
  ```python
  from celestialvault.tools.FileOperations import is_pure_dir

  print(is_pure_dir("flat_folder/"))  # True
  ```
- Related: `find_pure_dirs`

### `find_pure_dirs`

- Signature: `def find_pure_dirs(root: str | Path, only_nonempty: bool = False) -> list[Path]`
- Description: Finds all "pure folders" under the specified path, i.e. folders that contain only files and no subfolders; internally uses `TaskExecutor(execution_mode="thread")` to make concurrent determinations and reports progress via `PrintObserver`
- Parameters:
  - `root` (str | Path): Root directory path
  - `only_nonempty` (bool): Whether to return only pure folders that contain at least one file
- Returns: A list of Paths of pure folders
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import find_pure_dirs

  pure = find_pure_dirs(Path("project/"))
  for d in pure:
      print(d)
  ```
- Related: `is_pure_dir`, `handle_subdirs`, `detect_identical_dirs`

### `align_width`

- Signature: `def align_width(s: str, max_len: int) -> str`
- Description: Left-aligns a string to the maximum length, adding spaces if necessary (accounting for wide characters)
- Parameters:
  - `s` (str): Input string
  - `max_len` (int): Maximum length
- Returns: The left-aligned string
- Usage Example:
  ```python
  from celestialvault.tools.FileOperations import align_width

  print(align_width("hello", 10))
  ```
- Related: None

### `append_hash_to_filename`

- Signature: `def append_hash_to_filename(file_path: Path) -> Path`
- Description: Adds a hash identifier to the file name and directly renames the original file
- Parameters:
  - `file_path` (Path): File path
- Returns: The new file path
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.FileOperations import append_hash_to_filename

  new_path = append_hash_to_filename(Path("photo.jpg"))
  # photo(a1b2c3...).jpg
  ```
- Related: `get_file_hash`
