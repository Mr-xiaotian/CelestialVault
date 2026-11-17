# src/celestialvault/tools/VideoProcessing.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/tools/VideoProcessing.py](../../src/celestialvault/tools/VideoProcessing.py)

## Module Description

Video processing utility module that provides video compression, video concatenation and labeling, GIF to video conversion, video rotation, video codec detection, video information retrieval, container aspect ratio correction, and other features.

## Imports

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

> External dependencies:
> - `compress_video`, `transfer_gif_to_video`, `rotate_video`, and `set_container_ratio_to_resolution` invoke **ffmpeg** via `subprocess`; `get_video_info` invokes **ffprobe**. Both must be available in the system `PATH`; command failures raise `subprocess.CalledProcessError`.
> - `join_and_label_videos` imports **moviepy** (`moviepy.editor`) inside the function and uses `TextClip`, which usually also requires ImageMagick for text rendering.

## Top-level Functions

### `compress_video`

- Signature: `def compress_video(old_video_path: Path | str, new_video_path: Path | str)`
- Description: Compresses a video using ffmpeg (libx264 encoding, CRF 22, AAC audio)
- Parameters:
  - `old_video_path` (Path | str): Path of the original video file
  - `new_video_path` (Path | str): Path of the compressed video file
- Returns: None
- Usage Example:
  ```python
  from celestialvault.tools.VideoProcessing import compress_video

  compress_video("input.mp4", "output_compressed.mp4")
  ```
- Related: `celestialvault.tools.FileOperations.compress_dir`

### `join_and_label_videos`

- Signature: `def join_and_label_videos(video_path1: Path | str, video_path2: Path | str, output_path: str, duration: int = 10, label1: str = None, label2: str = None)`
- Description: Concatenates two videos side by side into a single video and adds text labels in their respective top-left corners; both are trimmed to `min(duration of both videos, duration)`, unified in height, and their widths scaled proportionally, output with libx264/medium
- Parameters:
  - `video_path1` (Path | str): Path of the first video file
  - `video_path2` (Path | str): Path of the second video file
  - `output_path` (str): Path of the output video file (the parent directory is created automatically)
  - `duration` (int): Maximum retained duration (seconds), defaults to 10
  - `label1` (str | None): Label of the first video, defaults to the file name (stem)
  - `label2` (str | None): Label of the second video, defaults to the file name (stem)
- Returns: None
- Exceptions: `FileNotFoundError` (when either input video does not exist)
- Usage Example:
  ```python
  from celestialvault.tools.VideoProcessing import join_and_label_videos

  join_and_label_videos(
      "original.mp4", "compressed.mp4", "comparison.mp4",
      duration=15, label1="Original", label2="Compressed"
  )
  ```
- Related: None

### `transfer_gif_to_video`

- Signature: `def transfer_gif_to_video(gif_path: str | Path, output_path: str | Path) -> None`
- Description: Converts a GIF file to an MP4 video file
- Parameters:
  - `gif_path` (str | Path): GIF file path
  - `output_path` (str | Path): Output MP4 file path
- Returns: None
- Usage Example:
  ```python
  from celestialvault.tools.VideoProcessing import transfer_gif_to_video

  transfer_gif_to_video("animation.gif", "animation.mp4")
  ```
- Related: `transfer_gif_dir`

### `transfer_gif_dir`

- Signature: `def transfer_gif_dir(dir_path: str | Path) -> list[tuple[Path, Exception]]`
- Description: Converts all GIF files in the folder to MP4 video files, output to the sibling `<dir_name>_re` directory, with the naming rule `<original_name>_compressed.mp4`
- Parameters:
  - `dir_path` (str | Path): Folder path
- Returns: Actually returns the error dictionary from `handle_dir_files` (keys are `(exception type name, exception message)`, values are lists of paths of the files that failed); the type annotation is `list[tuple[Path, Exception]]`, which is inconsistent with the implementation
- Usage Example:
  ```python
  from celestialvault.tools.VideoProcessing import transfer_gif_dir

  errors = transfer_gif_dir("gifs/")
  ```
- Related: `transfer_gif_to_video`, `celestialvault.tools.FileOperations.handle_dir_files`

### `rotate_video`

- Signature: `def rotate_video(video_path: str | Path, output_path: str | Path, angle: int) -> Path`
- Description: Rotates a video file
- Parameters:
  - `video_path` (str | Path): Video path
  - `output_path` (str | Path): Output file path
  - `angle` (int): Rotation angle (only 0, 90, 180, 270 are supported)
- Returns: The output file path (returns the passed-in `output_path` as-is, so passing a str yields a str rather than the annotated Path)
- Exceptions: `ValueError` (when the angle is not 0/90/180/270); re-raises `subprocess.CalledProcessError` when ffmpeg fails
- Usage Example:
  ```python
  from celestialvault.tools.VideoProcessing import rotate_video

  rotate_video("portrait.mp4", "landscape.mp4", 90)
  ```
- Related: `rotate_video_dir`

### `rotate_video_dir`

- Signature: `def rotate_video_dir(dir_path: str | Path, angle: int) -> list[tuple[Path, Exception]]`
- Description: Rotates all `.mp4` files in the folder (including subdirectories), calling `handle_dir_files` in `"thread"` mode, with output to the sibling `<dir_name>_re` directory and the naming rule `<original_name>_rotated(<angle>).mp4`
- Parameters:
  - `dir_path` (str | Path): Folder path
  - `angle` (int): Rotation angle (only 90, 180, 270 are supported)
- Returns: Actually returns the error dictionary from `handle_dir_files` (keys are `(exception type name, exception message)`, values are lists of paths of the files that failed); the type annotation is `list[tuple[Path, Exception]]`, which is inconsistent with the implementation
- Exceptions: `ValueError` (when the angle is not 90/180/270)
- Usage Example:
  ```python
  from celestialvault.tools.VideoProcessing import rotate_video_dir

  errors = rotate_video_dir("videos/", 90)
  ```
- Related: `rotate_video`, `celestialvault.tools.FileOperations.handle_dir_files`

### `get_video_codec`

- Signature: `def get_video_codec(video_path: Path) -> str`
- Description: Gets the codec format of a video file
- Parameters:
  - `video_path` (Path): Video file path
- Returns: Codec format string
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.VideoProcessing import get_video_codec

  codec = get_video_codec(Path("video.mp4"))
  print(codec)  # "h264"
  ```
- Related: `get_videos_codec`

### `get_videos_codec`

- Signature: `def get_videos_codec(dir_path: Path, exclude_codecs: list[str] | None = None) -> dict[str, list[Path]]`
- Description: Gets the codec format of all `.mp4` files in the folder (recursive), probing concurrently via `TaskExecutor(execution_mode="thread")`
- Parameters:
  - `dir_path` (Path): Folder path
  - `exclude_codecs` (list[str] | None): List of codec formats to exclude, defaults to `["h264"]`
- Returns: A codec format dictionary, whose keys are codec names and whose values are lists of file paths
- Exceptions: `ValueError` (when `dir_path` is not a valid folder)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.VideoProcessing import get_videos_codec

  codecs = get_videos_codec(Path("videos/"), exclude_codecs=["h264"])
  for codec, files in codecs.items():
      print(f"{codec}: {len(files)} 个文件")
  ```
- Related: `get_video_codec`, `TaskExecutor`

### `get_video_info`

- Signature: `def get_video_info(video_path: str | Path) -> dict[str, int | str | None]`
- Description: Gets the resolution and display aspect ratio (container aspect ratio) of a video
- Parameters:
  - `video_path` (str | Path): Path of the video file
- Returns: A dictionary containing the resolution (width, height) and the display aspect ratio (DAR)
- Usage Example:
  ```python
  from celestialvault.tools.VideoProcessing import get_video_info

  info = get_video_info("video.mp4")
  print(info)  # {'width': 1920, 'height': 1080, 'display_aspect_ratio': '16:9'}
  ```
- Related: `is_container_ratio_matching_resolution`, `set_container_ratio_to_resolution`

### `is_container_ratio_matching_resolution`

- Signature: `def is_container_ratio_matching_resolution(video_path: str | Path) -> bool`
- Description: Checks whether the aspect ratio of the video container matches the ratio of the resolution
- Parameters:
  - `video_path` (str | Path): Video file path
- Returns: A boolean indicating whether they match; returns False when the aspect ratio cannot be parsed or the DAR is `N/A`
- Usage Example:
  ```python
  from celestialvault.tools.VideoProcessing import is_container_ratio_matching_resolution

  matches = is_container_ratio_matching_resolution("video.mp4")
  print(f"宽高比匹配: {matches}")
  ```
- Related: `get_video_info`, `set_container_ratio_to_resolution`

### `set_container_ratio_to_resolution`

- Signature: `def set_container_ratio_to_resolution(video_path: str | Path, output_path: str | Path) -> None`
- Description: Modifies the video container aspect ratio so that it matches the ratio of the resolution
- Parameters:
  - `video_path` (str | Path): Path of the input video file
  - `output_path` (str | Path): Path of the output video file
- Returns: None
- Exceptions: `ValueError` (when the video resolution cannot be obtained); raises `subprocess.CalledProcessError` when ffmpeg fails
- Usage Example:
  ```python
  from celestialvault.tools.VideoProcessing import set_container_ratio_to_resolution

  set_container_ratio_to_resolution("input.mp4", "fixed.mp4")
  ```
- Related: `get_video_info`, `is_container_ratio_matching_resolution`

