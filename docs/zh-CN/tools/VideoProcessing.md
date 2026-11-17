# src/celestialvault/tools/VideoProcessing.py

> 📅 最后更新日期: 2026/11/17

## 源文件

[src/celestialvault/tools/VideoProcessing.py](../../src/celestialvault/tools/VideoProcessing.py)

## 模块说明

视频处理工具模块，提供视频压缩、视频拼接标注、GIF 转视频、视频旋转、视频编码格式检测、视频信息获取、容器宽高比校正等功能。

## 导入依赖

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

> 外部依赖：
> - `compress_video`、`transfer_gif_to_video`、`rotate_video`、`set_container_ratio_to_resolution` 通过 `subprocess` 调用 **ffmpeg**；`get_video_info` 调用 **ffprobe**。二者需在系统 `PATH` 中可用，命令失败会抛出 `subprocess.CalledProcessError`。
> - `join_and_label_videos` 在函数内部导入 **moviepy**（`moviepy.editor`），并使用 `TextClip`，通常还需要 ImageMagick 提供文字渲染能力。

## 顶层函数

### `compress_video`

- 签名: `def compress_video(old_video_path: Path | str, new_video_path: Path | str)`
- 说明: 使用 ffmpeg 压缩视频（libx264 编码，CRF 22，AAC 音频）
- 参数:
  - `old_video_path` (Path | str): 原始视频文件路径
  - `new_video_path` (Path | str): 压缩后视频文件路径
- 返回值: 无
- 用法示例:
  ```python
  from celestialvault.tools.VideoProcessing import compress_video

  compress_video("input.mp4", "output_compressed.mp4")
  ```
- 关联: `celestialvault.tools.FileOperations.compress_dir`

### `join_and_label_videos`

- 签名: `def join_and_label_videos(video_path1: Path | str, video_path2: Path | str, output_path: str, duration: int = 10, label1: str = None, label2: str = None)`
- 说明: 将两个视频左右并排拼接为单个视频，并在各自左上角添加文本标签；均裁剪到 `min(两视频时长, duration)`，并统一高度后按比例缩放宽度，以 libx264/medium 输出
- 参数:
  - `video_path1` (Path | str): 第一个视频文件路径
  - `video_path2` (Path | str): 第二个视频文件路径
  - `output_path` (str): 输出视频文件路径（父目录会自动创建）
  - `duration` (int): 最大保留时长（秒），默认 10
  - `label1` (str | None): 第一个视频的标签，默认使用文件名（stem）
  - `label2` (str | None): 第二个视频的标签，默认使用文件名（stem）
- 返回值: 无
- 异常: `FileNotFoundError`（任一输入视频不存在时）
- 用法示例:
  ```python
  from celestialvault.tools.VideoProcessing import join_and_label_videos

  join_and_label_videos(
      "original.mp4", "compressed.mp4", "comparison.mp4",
      duration=15, label1="Original", label2="Compressed"
  )
  ```
- 关联: 无

### `transfer_gif_to_video`

- 签名: `def transfer_gif_to_video(gif_path: str | Path, output_path: str | Path) -> None`
- 说明: 将 GIF 文件转换为 MP4 视频文件
- 参数:
  - `gif_path` (str | Path): GIF 文件路径
  - `output_path` (str | Path): 输出 MP4 文件路径
- 返回值: 无
- 用法示例:
  ```python
  from celestialvault.tools.VideoProcessing import transfer_gif_to_video

  transfer_gif_to_video("animation.gif", "animation.mp4")
  ```
- 关联: `transfer_gif_dir`

### `transfer_gif_dir`

- 签名: `def transfer_gif_dir(dir_path: str | Path) -> list[tuple[Path, Exception]]`
- 说明: 将文件夹中的所有 GIF 文件转换为 MP4 视频文件，输出到同级 `<目录名>_re` 目录，命名规则为 `<原名>_compressed.mp4`
- 参数:
  - `dir_path` (str | Path): 文件夹路径
- 返回值: 实际返回 `handle_dir_files` 的错误字典（键为 `(异常类型名, 异常信息)`，值为出错文件路径列表）；类型标注为 `list[tuple[Path, Exception]]`，与实现不一致
- 用法示例:
  ```python
  from celestialvault.tools.VideoProcessing import transfer_gif_dir

  errors = transfer_gif_dir("gifs/")
  ```
- 关联: `transfer_gif_to_video`, `celestialvault.tools.FileOperations.handle_dir_files`

### `rotate_video`

- 签名: `def rotate_video(video_path: str | Path, output_path: str | Path, angle: int) -> Path`
- 说明: 旋转视频文件
- 参数:
  - `video_path` (str | Path): 视频路径
  - `output_path` (str | Path): 输出文件路径
  - `angle` (int): 旋转角度（仅支持 0, 90, 180, 270）
- 返回值: 输出文件路径（原样返回传入的 `output_path`，因此传入 str 时得到 str，而不是标注的 Path）
- 异常: `ValueError`（角度不在 0/90/180/270 时）；ffmpeg 失败时重新抛出 `subprocess.CalledProcessError`
- 用法示例:
  ```python
  from celestialvault.tools.VideoProcessing import rotate_video

  rotate_video("portrait.mp4", "landscape.mp4", 90)
  ```
- 关联: `rotate_video_dir`

### `rotate_video_dir`

- 签名: `def rotate_video_dir(dir_path: str | Path, angle: int) -> list[tuple[Path, Exception]]`
- 说明: 旋转文件夹（含子目录）中的所有 `.mp4` 文件，以 `"thread"` 模式调用 `handle_dir_files`，输出到同级 `<目录名>_re` 目录，命名规则为 `<原名>_rotated(<angle>).mp4`
- 参数:
  - `dir_path` (str | Path): 文件夹路径
  - `angle` (int): 旋转角度（仅支持 90, 180, 270）
- 返回值: 实际返回 `handle_dir_files` 的错误字典（键为 `(异常类型名, 异常信息)`，值为出错文件路径列表）；类型标注为 `list[tuple[Path, Exception]]`，与实现不一致
- 异常: `ValueError`（角度不是 90/180/270 时）
- 用法示例:
  ```python
  from celestialvault.tools.VideoProcessing import rotate_video_dir

  errors = rotate_video_dir("videos/", 90)
  ```
- 关联: `rotate_video`, `celestialvault.tools.FileOperations.handle_dir_files`

### `get_video_codec`

- 签名: `def get_video_codec(video_path: Path) -> str`
- 说明: 获取视频文件的编码格式
- 参数:
  - `video_path` (Path): 视频文件路径
- 返回值: 编码格式字符串
- 用法示例:
  ```python
  from pathlib import Path
  from celestialvault.tools.VideoProcessing import get_video_codec

  codec = get_video_codec(Path("video.mp4"))
  print(codec)  # "h264"
  ```
- 关联: `get_videos_codec`

### `get_videos_codec`

- 签名: `def get_videos_codec(dir_path: Path, exclude_codecs: list[str] | None = None) -> dict[str, list[Path]]`
- 说明: 获取文件夹（递归）中所有 `.mp4` 文件的编码格式，通过 `TaskExecutor(execution_mode="thread")` 并发探测
- 参数:
  - `dir_path` (Path): 文件夹路径
  - `exclude_codecs` (list[str] | None): 需要排除的编码格式列表，默认为 `["h264"]`
- 返回值: 编码格式字典，键为编码名，值为文件路径列表
- 异常: `ValueError`（`dir_path` 不是有效文件夹时）
- 用法示例:
  ```python
  from pathlib import Path
  from celestialvault.tools.VideoProcessing import get_videos_codec

  codecs = get_videos_codec(Path("videos/"), exclude_codecs=["h264"])
  for codec, files in codecs.items():
      print(f"{codec}: {len(files)} 个文件")
  ```
- 关联: `get_video_codec`, `TaskExecutor`

### `get_video_info`

- 签名: `def get_video_info(video_path: str | Path) -> dict[str, int | str | None]`
- 说明: 获取视频的分辨率和显示宽高比（容器宽高比）
- 参数:
  - `video_path` (str | Path): 视频文件的路径
- 返回值: 一个字典，包含分辨率（width, height）和显示宽高比（DAR）
- 用法示例:
  ```python
  from celestialvault.tools.VideoProcessing import get_video_info

  info = get_video_info("video.mp4")
  print(info)  # {'width': 1920, 'height': 1080, 'display_aspect_ratio': '16:9'}
  ```
- 关联: `is_container_ratio_matching_resolution`, `set_container_ratio_to_resolution`

### `is_container_ratio_matching_resolution`

- 签名: `def is_container_ratio_matching_resolution(video_path: str | Path) -> bool`
- 说明: 检查视频容器的宽高比是否与分辨率比例一致
- 参数:
  - `video_path` (str | Path): 视频文件路径
- 返回值: 布尔值，表示是否一致；无法解析宽高比或 DAR 为 `N/A` 时返回 False
- 用法示例:
  ```python
  from celestialvault.tools.VideoProcessing import is_container_ratio_matching_resolution

  matches = is_container_ratio_matching_resolution("video.mp4")
  print(f"宽高比匹配: {matches}")
  ```
- 关联: `get_video_info`, `set_container_ratio_to_resolution`

### `set_container_ratio_to_resolution`

- 签名: `def set_container_ratio_to_resolution(video_path: str | Path, output_path: str | Path) -> None`
- 说明: 修改视频容器宽高比，使其与分辨率比例一致
- 参数:
  - `video_path` (str | Path): 输入视频文件路径
  - `output_path` (str | Path): 输出视频文件路径
- 返回值: 无
- 异常: `ValueError`（无法获取视频分辨率时）；ffmpeg 失败时抛出 `subprocess.CalledProcessError`
- 用法示例:
  ```python
  from celestialvault.tools.VideoProcessing import set_container_ratio_to_resolution

  set_container_ratio_to_resolution("input.mp4", "fixed.mp4")
  ```
- 关联: `get_video_info`, `is_container_ratio_matching_resolution`

