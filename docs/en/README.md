# CelestialVault

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version 1.0.1](https://img.shields.io/badge/version-1.0.1-green.svg)](https://github.com/Mr-xiaotian/CelestialVault)

A comprehensive Python utility library: file/image/video/audio/document processing, constants and data structures, an HTTP request wrapper, image steganography encoding/decoding, neural network building blocks, and an interactive quiz framework.

- **`tools/`**: Functional toolset, 10 modules, covering files, images, video, audio, PDF, text, numbers, and test data generation.
- **`instances/`**: Object-oriented components, including file tree and directory diff sync, file saving and batch downloading, an HTTP client, and the image codec family.
- **`constants/`**: Built-in data tables, including 349 Chinese city coordinates, 1,000,000 digits of π, 26 precompiled regexes, 17 palette parameter sets, and 136 file icon mappings.
- **`docs/`**: Chinese API documentation; every source file has a matching `.md` document.

## Installation

Requires **Python >= 3.12**.

```bash
# 开发模式（可编辑安装）
pip install -e .

# 常规安装
pip install .

# 含测试依赖（pytest、loguru）
pip install -e ".[dev]"
```

When using [uv](https://docs.astral.sh/uv/):

```bash
uv sync --extra dev
```

> This project depends on `celestialflow` (task chains/executors) by the same author. The current `pyproject.toml` references it via `[tool.uv.sources]` using a local path; after cloning, adjust that entry to match your own directory structure.

### External Dependencies (Optional)

The following features depend on system-level executables. When they are not installed, the corresponding modules still import normally, but the related functions fail:

| Dependency | Affected Features |
|------|---------|
| `ffmpeg` / `ffprobe` | Video compression, GIF to video, video rotation, MP3 to WAV |
| `pandoc` + XeLaTeX | `DocumentConversion.md_to_pdf` |
| `unrar` (rarfile backend) | `FileOperations.unzip_rar_file` |

## Project Structure

```
CelestialVault/
├── src/celestialvault/
│   ├── constants/    # 静态常量与数据表
│   ├── instances/    # 面向对象的组件
│   └── tools/        # 函数式工具集
├── tests/            # pytest 用例
├── bench/            # 基准脚本
├── examples/         # 可运行示例
├── docs/             # 中文 API 文档（路径与源码镜像）
└── pyproject.toml
```

## Module Overview

### 1. `constants` — Common Constants

| Module | Contents |
|------|------|
| `constant` | `user_agent_list`, `zh_headers_test`, named color constants and `COLOR_LIST`, `city_coordinate` / `new_city_coordinate` (349 city coordinates), `KangxiRadicalsDict` / `CJKRadicalsSupplementDict` (radical dictionaries) |
| `image_format` | `IMAGE_SUFFIX_TO_FORMAT` (40 image extensions → Pillow format names) |
| `pi_digit` | `PI_STR_1E6` (the first 1,000,000 decimal digits of π) |
| `regex_patterns` | 26 precompiled regexes (Chinese, double-byte, whitespace, email, URL, mobile number, QQ, postal code, ID card, date/time, numbers, IP/MAC, bank card, etc.) plus the grouped dictionary `REGEX_PATTERNS` |
| `style_parameters` | `style_params` (HSV parameters for 17 artistic palettes), `image_mode_params` (`grey` / `rgb` / `rgba`) |
| `suffix` | `IMG_SUFFIXES`(9), `VIDEO_SUFFIXES`(27), `AUDIO_SUFFIXES`(10), `ZIP_SUFFIXES`(9), `TEXT_SUFFIXES`(14), and `FILE_ICONS`(136) |

### 2. `instances` — Core Class Library

| Module | Description |
|------|------|
| `inst_fetch.Fetcher` | HTTP client based on `httpx`: GET/POST for text and binary, automatic retry, optional Clash proxy switching |
| `inst_save.Saver` | Unified file saver: text/binary/image/DataFrame/JSON/Pickle, dispatched by suffix, supporting batch and asynchronous downloads; `meta_get_content` builds the content extractor for the download stage |
| `inst_error` | Exception types `DownloadError`, `FFmpegError` |
| `inst_file.FileTree` | Multithreaded file tree building, JSON caching and loading, incremental updates, formatted printing |
| `inst_file.FileDiff` | Directory diff comparison and bidirectional sync (`compare_trees`, `sync_dirs(mode="->" \| "<-" \| "<->")`) |
| `inst_file.file_node` | File tree nodes: `BaseNode`, `FileNode`, `DirNode`, `ExcludedFilesNode`, `ExcludedDirsNode` |
| `inst_file.file_util` | File tree stringification `to_string` |
| `inst_imgcodecs` | Image steganography codec family: channel/LSB, palette, Reed-Solomon error correction, redundant storage; `CODEC_REGISTRY` registers 44 codecs |
| `inst_network` | Feedforward neural network building blocks: `NeuralNetwork`, `Layer`, `DenseLayer`, `ActivationLayer`, `SequentialNetwork`, `MSE` (supports mini-batch SGD) |
| `inst_quiz` | Interactive quiz framework based on `ipywidgets`: `QuizBase`, `MultiplicationQuiz`, `DictationQuiz` |
| `inst_symmetric.SymmetricMap` | Generic bidirectional one-to-one mapping (`a <-> b`) |
| `inst_units` | Human-readable value wrappers: `HumanBytes`, `HumanTime`, `HumanTimestamp` |
| `inst_findiff.Findiffer` | LCS-based text/dictionary diff highlighting tool |
| `inst_parse.HTMLContentParser` | BeautifulSoup tree traversal, extracting text, image, and video information |
| `inst_sub.Suber` | Regex tool for cleaning Chinese novel text and sanitizing file names |

### 3. `tools` — Functional Toolset

| Module | Core Features |
|------|---------|
| `FileOperations` | Batch directory processing, compression/decompression (zip/rar/tar/7z), duplicate file/directory detection, hash and size statistics, directory-only scanning, batch file name reordering |
| `ImageProcessing` | Image compression and format conversion, multi-image PDF composition, palette generation, SSIM comparison, PNG tEXt text chunk read/write, steganography extension and corruption simulation |
| `VideoProcessing` | Video compression (H.264), GIF to video, rotation, concatenation with annotation, codec detection, DAR correction |
| `AudioProcessing` | MP3 → WAV single-file and batch directory conversion |
| `DocumentConversion` | PDF merging (with bookmarks), compression, page width unification, PDF to image, Markdown to PDF |
| `TextTools` | CRC32 / length header / Base64 / zlib / Reed-Solomon encoding and decoding, text merging and encoding detection, LCS and similarity, character frequency, table formatting |
| `NumberUtils` | π digit lookup and segment search, magic square validation and generation, Miller-Rabin primality test, square container computation, hierarchical coordinates |
| `ListDictTools` | Batch list removal/replacement, type checking, dictionary key mixing, square matrix conversion and formatting |
| `Utilities` | Time formatting, function bytecode comparison, recursive memory statistics, timing decorator |
| `SampleGenerate` | Test data factory (image trees, multi-size PDFs, directory pair fixtures, random matrices and increasing sequences, etc.) |

## Quick Examples

### File Tree and Diff Sync

```python
from celestialvault.instances.inst_file.file_diff import compare_trees
from celestialvault.instances.inst_file.file_tree import FileTree

tree1 = FileTree.build_from_path("./dir1", exclude_names={".git"}, exclude_exts={".pyc"})
tree2 = FileTree.build_from_path("./dir2")

diff = compare_trees(tree1, tree2, compare_hash=True)
diff.print_diff_tree()
diff.sync_dirs(mode="->")   # 以 dir1 为准同步到 dir2；支持 "<-" 与 "<->"
```

### Image Steganography Encoding/Decoding

```python
from celestialvault.instances.inst_imgcodecs import CODEC_REGISTRY

codec = CODEC_REGISTRY["rgba_ori"]
img = codec.encode_text("Hello, World!")
img.save("encoded.png")

text = codec.decode_text(img)
print(text)  # Hello, World!
```

### HTTP Requests (Automatic Retry and Proxy Switching)

```python
from celestialvault.instances.inst_fetch import Fetcher

fetcher = Fetcher(use_proxy=True, wait_time=10, max_repeat=3)
text = fetcher.getText("https://example.com/api")
```

### File Saving and Batch Downloading

```python
from celestialvault.instances.inst_save import Saver

saver = Saver(base_path="./output", overwrite=False)
path, size = saver.save_json({"key": "value"}, "config", file_suffix=".json")

# 批量下载：(url, 文件名, 后缀)
tasks = [
    ("https://example.com/a.jpg", "img_a", ".jpg"),
    ("https://example.com/b.jpg", "img_b", ".jpg"),
]
saver.download_urls(tasks, stage_mode="serial")  # stage_mode 亦可为 "process"
```

### Text Encoding/Decoding

```python
from celestialvault.tools.TextTools import (
    crc_decode_text,
    crc_encode_text,
    encode_bytes_to_base64,
    decode_bytes_from_base64,
)

packed = crc_encode_text("需要校验的内容")
assert crc_decode_text(packed) == "需要校验的内容"

blob = encode_bytes_to_base64(b"hello")
assert decode_bytes_from_base64(blob) == b"hello"
```

## Documentation

Every source file has a same-named `.md` document under `docs/`, with the directory structure mirroring the source subpackage hierarchy (`src/celestialvault/<subpackage>/` → `docs/<subpackage>/`, `tests/` → `docs/tests/`, `bench/` → `docs/bench/`):

- [`docs/constants/`](./docs/constants/) — Constant module documentation
- [`docs/instances/`](./docs/instances/) — Class library documentation
- [`docs/tools/`](./docs/tools/) — Utility function documentation
- [`docs/tests/`](./docs/tests/) — Test case documentation
- [`docs/bench/`](./docs/bench/) — Benchmark script documentation

## Testing

```bash
pytest
```

`pyproject.toml` already configures `-s`, `log_cli` (INFO level by default), and ignoring `DeprecationWarning`; some cases depend on local file paths or external executables and may need adjustment as required.

## License

This project is released under the [MIT](https://opensource.org/licenses/MIT) license.
