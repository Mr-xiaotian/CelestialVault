# src/celestialvault/instances/inst_error.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_error.py`

## Module Description

Defines the custom exception classes used in the project, primarily for download and FFmpeg-related error handling.

## Imports

No external dependencies; only the built-in Python `Exception` is used.

## Classes

### `DownloadError`

- Inherits: `Exception`
- Description: Exception raised when the download process fails.
- Constructor: Uses the default `Exception.__init__`.

- Usage Example:

```python
from celestialvault.instances.inst_error import DownloadError

try:
    raise DownloadError("文件下载失败: 404 Not Found")
except DownloadError as e:
    print(f"下载错误: {e}")
```

- Related: Used only as the base class of `FFmpegError`; no location in the source raises `DownloadError` directly.

---

### `FFmpegError`

- Inherits: `DownloadError`
- Description: Exception raised when FFmpeg execution fails, carrying the stderr information.

- Constructor: `__init__(self, message, stderr=None)`
  - Parameters:
    - `message` (`str`): Error message.
    - `stderr` (`str | None`): FFmpeg's standard error output, defaults to `None`.
  - Attributes:
    - `self.stderr`: Stores FFmpeg's stderr output.

- Usage Example:

```python
from celestialvault.instances.inst_error import FFmpegError

try:
    raise FFmpegError("FFmpeg 转码失败", stderr="Error: invalid codec")
except FFmpegError as e:
    print(f"错误: {e}, stderr: {e.stderr}")
```

- Related: Used by `inst_save.Saver.download_m3u8`; raised when the FFmpeg command execution fails.
