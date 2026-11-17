# src/celestialvault/tools/VideoProcessing.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/tools/VideoProcessing.py](../../src/celestialvault/tools/VideoProcessing.py)

## モジュール説明

動画処理ツールモジュールです。動画の圧縮、動画の結合とラベル付け、GIF から動画への変換、動画の回転、動画のエンコード形式の検出、動画情報の取得、コンテナのアスペクト比の補正などの機能を提供します。

## 依存関係

```python
import re
import subprocess
from collections import defaultdict
from collections.abc import Callable
from pathlib import Path
from typing import Any

import ffmpeg
from celestialflow import TaskExecutor
```

> 外部依存：
> - `compress_video`、`transfer_gif_to_video`、`rotate_video`、`set_container_ratio_to_resolution` は `subprocess` 経由で **ffmpeg** を呼び出します。`get_video_info` は **ffprobe** を呼び出します。これらのコマンドはシステムの `PATH` から利用できる必要があり、コマンドが失敗すると `subprocess.CalledProcessError` が送出されます。
> - `join_and_label_videos` は関数内部で **moviepy**（`moviepy.editor`）をインポートし、`TextClip` を使用します。通常、文字のレンダリングには ImageMagick も必要です。

## トップレベル関数

### `compress_video`

- シグネチャ: `def compress_video(old_video_path: Path | str, new_video_path: Path | str)`
- 説明: ffmpeg を使用して動画を圧縮します（libx264 エンコード、CRF 22、AAC 音声）
- 引数:
  - `old_video_path` (Path | str): 元の動画ファイルのパス
  - `new_video_path` (Path | str): 圧縮後の動画ファイルのパス
- 戻り値: なし
- 使用例:
  ```python
  from celestialvault.tools.VideoProcessing import compress_video

  compress_video("input.mp4", "output_compressed.mp4")
  ```
- 関連: `celestialvault.tools.FileOperations.compress_dir`

### `join_and_label_videos`

- シグネチャ: `def join_and_label_videos(video_path1: Path | str, video_path2: Path | str, output_path: str, duration: int = 10, label1: str = None, label2: str = None)`
- 説明: 2 つの動画を左右に並べて 1 つの動画に結合し、それぞれの左上にテキストラベルを追加します。いずれも `min(2 つの動画の長さ, duration)` に切り詰め、高さを統一したうえで幅を比率に応じてスケーリングし、libx264/medium で出力します
- 引数:
  - `video_path1` (Path | str): 1 つ目の動画ファイルのパス
  - `video_path2` (Path | str): 2 つ目の動画ファイルのパス
  - `output_path` (str): 出力動画ファイルのパス（親ディレクトリは自動的に作成されます）
  - `duration` (int): 保持する最大の長さ（秒）。既定値は 10
  - `label1` (str | None): 1 つ目の動画のラベル。既定値はファイル名（stem）
  - `label2` (str | None): 2 つ目の動画のラベル。既定値はファイル名（stem）
- 戻り値: なし
- 例外: `FileNotFoundError`（いずれかの入力動画が存在しない場合）
- 使用例:
  ```python
  from celestialvault.tools.VideoProcessing import join_and_label_videos

  join_and_label_videos(
      "original.mp4", "compressed.mp4", "comparison.mp4",
      duration=15, label1="Original", label2="Compressed"
  )
  ```
- 関連: なし

### `transfer_gif_to_video`

- シグネチャ: `def transfer_gif_to_video(gif_path: str | Path, output_path: str | Path) -> None`
- 説明: GIF ファイルを MP4 動画ファイルに変換します
- 引数:
  - `gif_path` (str | Path): GIF ファイルのパス
  - `output_path` (str | Path): 出力する MP4 ファイルのパス
- 戻り値: なし
- 使用例:
  ```python
  from celestialvault.tools.VideoProcessing import transfer_gif_to_video

  transfer_gif_to_video("animation.gif", "animation.mp4")
  ```
- 関連: `transfer_gif_dir`

### `transfer_gif_dir`

- シグネチャ: `def transfer_gif_dir(dir_path: str | Path) -> list[tuple[Path, Exception]]`
- 説明: フォルダ内のすべての GIF ファイルを MP4 動画ファイルに変換し、同じ階層の `<ディレクトリ名>_re` ディレクトリに出力します。命名規則は `<元の名前>_compressed.mp4` です
- 引数:
  - `dir_path` (str | Path): フォルダのパス
- 戻り値: 実際には `handle_dir_files` のエラー辞書（キーは `(例外の型名, 例外メッセージ)`、値はエラーが発生したファイルパスのリスト）を返します。型注釈は `list[tuple[Path, Exception]]` であり、実装と一致していません
- 使用例:
  ```python
  from celestialvault.tools.VideoProcessing import transfer_gif_dir

  errors = transfer_gif_dir("gifs/")
  ```
- 関連: `transfer_gif_to_video`, `celestialvault.tools.FileOperations.handle_dir_files`

### `rotate_video`

- シグネチャ: `def rotate_video(video_path: str | Path, output_path: str | Path, angle: int) -> Path`
- 説明: 動画ファイルを回転します
- 引数:
  - `video_path` (str | Path): 動画のパス
  - `output_path` (str | Path): 出力ファイルのパス
  - `angle` (int): 回転角度（0, 90, 180, 270 のみ対応）
- 戻り値: 出力ファイルのパス（渡された `output_path` をそのまま返すため、str を渡した場合は注釈上の Path ではなく str が返ります）
- 例外: `ValueError`（角度が 0/90/180/270 でない場合）。ffmpeg が失敗した場合は `subprocess.CalledProcessError` を再送出します
- 使用例:
  ```python
  from celestialvault.tools.VideoProcessing import rotate_video

  rotate_video("portrait.mp4", "landscape.mp4", 90)
  ```
- 関連: `rotate_video_dir`

### `rotate_video_dir`

- シグネチャ: `def rotate_video_dir(dir_path: str | Path, angle: int) -> list[tuple[Path, Exception]]`
- 説明: フォルダ（サブディレクトリを含む）内のすべての `.mp4` ファイルを回転します。`"thread"` モードで `handle_dir_files` を呼び出し、同じ階層の `<ディレクトリ名>_re` ディレクトリに出力します。命名規則は `<元の名前>_rotated(<angle>).mp4` です
- 引数:
  - `dir_path` (str | Path): フォルダのパス
  - `angle` (int): 回転角度（90, 180, 270 のみ対応）
- 戻り値: 実際には `handle_dir_files` のエラー辞書（キーは `(例外の型名, 例外メッセージ)`、値はエラーが発生したファイルパスのリスト）を返します。型注釈は `list[tuple[Path, Exception]]` であり、実装と一致していません
- 例外: `ValueError`（角度が 90/180/270 でない場合）
- 使用例:
  ```python
  from celestialvault.tools.VideoProcessing import rotate_video_dir

  errors = rotate_video_dir("videos/", 90)
  ```
- 関連: `rotate_video`, `celestialvault.tools.FileOperations.handle_dir_files`

### `get_video_codec`

- シグネチャ: `def get_video_codec(video_path: Path) -> str`
- 説明: 動画ファイルのエンコード形式を取得します
- 引数:
  - `video_path` (Path): 動画ファイルのパス
- 戻り値: エンコード形式の文字列
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.VideoProcessing import get_video_codec

  codec = get_video_codec(Path("video.mp4"))
  print(codec)  # "h264"
  ```
- 関連: `get_videos_codec`

### `get_videos_codec`

- シグネチャ: `def get_videos_codec(dir_path: Path, exclude_codecs: list[str] | None = None) -> dict[str, list[Path]]`
- 説明: フォルダ（再帰的）内のすべての `.mp4` ファイルのエンコード形式を取得します。`TaskExecutor(execution_mode="thread")` で並行して検出します
- 引数:
  - `dir_path` (Path): フォルダのパス
  - `exclude_codecs` (list[str] | None): 除外するエンコード形式のリスト。既定値は `["h264"]`
- 戻り値: エンコード形式の辞書。キーはエンコード名、値はファイルパスのリスト
- 例外: `ValueError`（`dir_path` が有効なフォルダでない場合）
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.VideoProcessing import get_videos_codec

  codecs = get_videos_codec(Path("videos/"), exclude_codecs=["h264"])
  for codec, files in codecs.items():
      print(f"{codec}: {len(files)} 个文件")
  ```
- 関連: `get_video_codec`, `TaskExecutor`

### `get_video_info`

- シグネチャ: `def get_video_info(video_path: str | Path) -> dict[str, int | str | None]`
- 説明: 動画の解像度と表示アスペクト比（コンテナのアスペクト比）を取得します
- 引数:
  - `video_path` (str | Path): 動画ファイルのパス
- 戻り値: 解像度（width, height）と表示アスペクト比（DAR）を含む辞書
- 使用例:
  ```python
  from celestialvault.tools.VideoProcessing import get_video_info

  info = get_video_info("video.mp4")
  print(info)  # {'width': 1920, 'height': 1080, 'display_aspect_ratio': '16:9'}
  ```
- 関連: `is_container_ratio_matching_resolution`, `set_container_ratio_to_resolution`

### `is_container_ratio_matching_resolution`

- シグネチャ: `def is_container_ratio_matching_resolution(video_path: str | Path) -> bool`
- 説明: 動画コンテナのアスペクト比が解像度の比率と一致しているかどうかを検査します
- 引数:
  - `video_path` (str | Path): 動画ファイルのパス
- 戻り値: 一致しているかどうかを示すブール値。アスペクト比を解析できない場合、または DAR が `N/A` の場合は False
- 使用例:
  ```python
  from celestialvault.tools.VideoProcessing import is_container_ratio_matching_resolution

  matches = is_container_ratio_matching_resolution("video.mp4")
  print(f"宽高比匹配: {matches}")
  ```
- 関連: `get_video_info`, `set_container_ratio_to_resolution`

### `set_container_ratio_to_resolution`

- シグネチャ: `def set_container_ratio_to_resolution(video_path: str | Path, output_path: str | Path) -> None`
- 説明: 動画コンテナのアスペクト比を変更し、解像度の比率と一致させます
- 引数:
  - `video_path` (str | Path): 入力動画ファイルのパス
  - `output_path` (str | Path): 出力動画ファイルのパス
- 戻り値: なし
- 例外: `ValueError`（動画の解像度を取得できない場合）。ffmpeg が失敗した場合は `subprocess.CalledProcessError` が送出されます
- 使用例:
  ```python
  from celestialvault.tools.VideoProcessing import set_container_ratio_to_resolution

  set_container_ratio_to_resolution("input.mp4", "fixed.mp4")
  ```
- 関連: `get_video_info`, `is_container_ratio_matching_resolution`

