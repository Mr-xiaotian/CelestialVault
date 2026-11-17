# src/celestialvault/instances/inst_save.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_save.py`

## Module Description

Provides file saving and downloading functionality, including the core `Saver` class and two wrapper functions used by `celestialflow.TaskStage`. `Saver` supports saving and downloading in a variety of formats, including text, binary, image, DataFrame, JSON, and Pickle. Except for the batch download methods (`download_urls`, `download_urls_async`), all save/download operations return the final written `Path` and the file size (in bytes); the size is `None` when skipped due to the overwrite policy.

## Imports

- `io` - string streams
- `json` - JSON serialization
- `pickle` - object serialization
- `subprocess` - external command execution (ffmpeg)
- `collections.abc.Callable` - downloader type annotations
- `pathlib.Path` - path operations
- `typing.Any`, `typing.cast` - type annotations and assertions
- `pandas` - DataFrame operations
- `requests` - default downloader (`requests.get(url).content`)
- `celestialflow.TaskChain` - task chain
- `celestialflow.TaskStage` - task stage
- `celestialvault.instances.inst_error.FFmpegError` - FFmpeg errors
- `celestialvault.tools.ImageProcessing.binary_to_img` - binary to image
- `celestialvault.tools.ImageProcessing.convert_img_format` - image format conversion

## Top-Level Functions

### `meta_get_content(fetcher: Callable[[str], bytes])`

- Signature: `meta_get_content(fetcher: Callable[[str], bytes]) -> Callable`
- Description: Accepts a callable of the form "URL → content" (not a `Fetcher` instance itself) and returns a closure usable by `TaskStage`. The closure receives a `(url, file_name, file_suffix)` task tuple, calls `fetcher(url)` to get the content, and returns the content together with the file name and suffix.
- Returns: A closure function `get_content(task: tuple[str, str, str]) -> tuple[bytes, str, str]`.
- Related: Used by `Saver.download_urls` as the `TaskStage` handler; the default passed in is `Saver.fetcher` (initially `lambda url: requests.get(url).content`), and it can be replaced with methods such as `Fetcher.getContent` via `Saver.set_fetcher`.

### `_save_content_for_task_stage(task: tuple[bytes, str, str | None]) -> Path`

- Signature: `_save_content_for_task_stage(task: tuple[bytes, str, str | None]) -> Path`
- Description: A wrapper function used by `TaskStage` that saves `(content, file name, suffix)` to disk and returns the save path.
- Related: Used by `Saver.download_urls` as the `TaskStage` handler.

## Classes

### `Saver`

- Inherits: `object`
- Description: File saver supporting saving and downloading in a variety of formats, including text, binary, image, DataFrame, JSON, and Pickle. Supports overwrite protection and automatic path creation. All write-type methods return `(Path, int)`; if writing is prohibited by the overwrite policy, they return `(Path, None)`.

- Constructor: `__init__(self, base_path: str | Path = '.', overwrite: bool = False)`
  - Parameters:
    - `base_path` (`str | Path`): The base path for file saving, defaults to `'.'`.
    - `overwrite` (`bool`): Whether to allow overwriting existing files, defaults to `False`.
  - Initialization behavior: Sets `base_path`, `add_path=""`, and sets the downloader `fetcher` to the default `lambda url: requests.get(url).content`.

- Methods:

  #### `set_base_path(self, base_path)`
  - Signature: `set_base_path(self, base_path: str | Path) -> None`
  - Description: Sets the base path for file saving.

  #### `set_add_path(self, add_path)`
  - Signature: `set_add_path(self, add_path: str | Path) -> None`
  - Description: Sets the additional sub-path, which is joined with the base path to form the final save directory.

  #### `set_fetcher(self, fetcher)`
  - Signature: `set_fetcher(self, fetcher: Callable[[str], bytes | str]) -> None`
  - Description: Replaces the downloader. Download-type methods uniformly obtain data via `self.fetcher(url)`; text-type methods expect a `str` return, while binary/image/table-type methods expect a `bytes` return. You can pass `Fetcher.getText`, `Fetcher.getContent`, or a custom function.

  #### `get_path(self, file_name, file_suffix)`
  - Signature: `get_path(self, file_name: str, file_suffix: str | None) -> Path`
  - Description: Generates the complete file path from the base path, additional path, file name, and suffix, and ensures the directory exists.
  - Parameters:
    - `file_name`: File name.
    - `file_suffix`: File suffix (e.g. `'.txt'`); if `None`, no suffix is added.
  - Returns: The complete file path.

  #### `_get_writable_path(self, file_name, file_suffix)`
  - Signature: `_get_writable_path(self, file_name: str, file_suffix: str | None) -> tuple[Path, bool]`
  - Description: Checks whether writing to the specified path is allowed.
  - Returns: A `(path, whether writable)` tuple. If overwriting is prohibited and the file already exists, returns `(path, False)`.

  #### Core Methods (do not perform overwrite checks)

  | Method | Signature | Description |
  |------|------|------|
  | `_text_core` | `_text_core(self, text, file_name, encoding='utf-8', file_suffix=None) -> tuple[Path, int]` | Writes text to a file |
  | `_content_core` | `_content_core(self, content, file_name, file_suffix=None) -> tuple[Path, int]` | Writes binary content to a file |
  | `_image_core` | `_image_core(self, image, file_name, file_suffix=None) -> tuple[Path, int]` | Saves an image to a file (with automatic format conversion) |
  | `_dataframe_core` | `_dataframe_core(self, dataframe: pd.DataFrame, file_name: str, file_suffix=None) -> tuple[Path, int]` | Writes a DataFrame to CSV |
  | `_pickle_core` | `_pickle_core(self, obj, file_name, file_suffix=None) -> tuple[Path, int]` | Serializes an object to a file |
  | `_json_core` | `_json_core(self, data, file_name, file_suffix=None, encoding=None) -> tuple[Path, int]` | Writes data to a JSON file |

  #### Save Methods (with overwrite checks)

  | Method | Signature | Description |
  |------|------|------|
  | `save_text` | `save_text(self, text, file_name, encoding='utf-8', file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Saves text content to a file |
  | `add_text` | `add_text(self, text, file_name, encoding='utf-8', file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Appends text content to the end of a file |
  | `save_content` | `save_content(self, content, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Saves binary content to a file |
  | `save_image` | `save_image(self, image, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Saves an image as a file |
  | `save_dataframe` | `save_dataframe(self, dataframe, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Saves a DataFrame as a CSV file |
  | `save_pickle` | `save_pickle(self, obj, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Serializes a Python object to a pickle file |
  | `save_json` | `save_json(self, data, file_name, file_suffix=None, encoding=None) -> tuple[Path, int] \| tuple[Path, None]` | Saves data as a formatted JSON file |

  #### `delete_file(self, file_name, file_suffix=None)`
  - Signature: `delete_file(self, file_name: str, file_suffix: str | None = None) -> tuple[Path, bool]`
  - Description: Deletes the specified file.
  - Returns: A `(file path, whether deletion succeeded)` tuple.

  #### Download Methods

  | Method | Signature | Description |
  |------|------|------|
  | `download_text` | `download_text(self, url, file_name, encoding='utf-8', file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Downloads text from a URL and saves it |
  | `download_content` | `download_content(self, url, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Downloads content from a URL and saves it |
  | `download_image` | `download_image(self, url, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Downloads an image from a URL and saves it |
  | `download_dataframe` | `download_dataframe(self, url, file_name, file_suffix=None, read_kwargs=None) -> tuple[Path, int] \| tuple[Path, None]` | Downloads a table from a URL, parses it into a DataFrame, and saves it |
  | `download_pickle` | `download_pickle(self, url, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Downloads a pickle from a URL, deserializes it, and saves it |
  | `download_json` | `download_json(self, url, file_name, file_suffix=None, encoding=None) -> tuple[Path, int] \| tuple[Path, None]` | Downloads JSON from a URL and saves it |

  #### `download_urls(self, task_list, stage_mode='serial')`
  - Signature: `download_urls(self, task_list: list[tuple[str, str, str]], stage_mode: str = 'serial') -> None`
  - Description: Batch downloads a list of URLs. Uses `TaskChain` to chain two `TaskStage` instances: the first stage fetches in parallel via `meta_get_content(fetcher)` in `thread` mode, and the second stage saves sequentially via `_save_content_for_task_stage` in `serial` mode.
  - Parameters:
    - `task_list`: Each tuple contains `(URL, file name, file suffix)`.
    - `stage_mode` (`str`): Execution mode of the task chain stages, `'serial'` or `'process'`.

  #### `download_urls_async(self, task_list)`
  - Signature: `async download_urls_async(self, task_list: list[tuple[str, str, str]]) -> None`
  - Description: Asynchronously batch downloads a list of URLs (not yet implemented).

  #### `download_m3u8(self, m3u8_url, file_name, file_suffix=None, timeout=3600)`
  - Signature: `download_m3u8(self, m3u8_url: str, file_name: str, file_suffix: str | None = None, timeout: int = 3600) -> tuple[Path, int] \| tuple[Path, None]`
  - Description: Uses ffmpeg to download an m3u8 streaming media file and save it as a file. Supports overwrite checks.
  - Parameters:
    - `m3u8_url` (`str`): The URL of the m3u8 streaming media.
    - `file_name` (`str`): The file name to save as.
    - `file_suffix` (`str | None`): File suffix.
    - `timeout` (`int`): Download timeout (seconds), defaults to `3600`.
  - Returns: A `(path, file size)` tuple; the size is `None` when it is not writable.
  - Raises: `TimeoutError` - download timeout; `FFmpegError` - ffmpeg execution failure.

- Usage Example:

```python
from celestialvault.instances.inst_save import Saver
from celestialvault.instances.inst_fetch import Fetcher

saver = Saver(base_path="./output", overwrite=False)

# 保存文本
path, size = saver.save_text("Hello, World!", "hello", file_suffix=".txt")
print(path, size)

# 保存 JSON
path, size = saver.save_json({"key": "value"}, "config", file_suffix=".json")

# 从 URL 下载图片
path, size = saver.download_image("https://example.com/img.png", "example_img", file_suffix=".png")

# 批量下载
tasks = [
    ("https://example.com/a.jpg", "img_a", ".jpg"),
    ("https://example.com/b.jpg", "img_b", ".jpg"),
]
saver.download_urls(tasks, stage_mode="serial")

# 改用 Fetcher 作为下载器（支持重试与代理）
saver.set_fetcher(Fetcher().getContent)

# 下载 m3u8 视频
path, size = saver.download_m3u8("https://example.com/stream.m3u8", "video", file_suffix=".mp4")

# 使用附加路径
saver.set_add_path("images/2025")
path, size = saver.save_content(b"\x89PNG...", "photo", file_suffix=".png")
```

- Related: Uses `requests` as the default downloader, and can connect to `inst_fetch.Fetcher` via `set_fetcher`; uses `inst_error.FFmpegError` to handle ffmpeg errors; uses `celestialflow.TaskChain` and `TaskStage` to manage batch downloads; uses `celestialvault.tools.ImageProcessing` for image conversion.
