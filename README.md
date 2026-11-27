# CelestialVault

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version 1.0.1](https://img.shields.io/badge/version-1.0.1-green.svg)](https://github.com/Mr-xiaotian/CelestialVault)

一个综合性的 Python 工具库：文件/图像/视频/音频/文档处理、常量与数据结构、HTTP 请求封装、图像隐写编解码、神经网络构建块以及交互式测验框架。

- **`tools/`**：函数式工具集，10 个模块，覆盖文件、图像、视频、音频、PDF、文本、数值与测试数据生成。
- **`instances/`**：面向对象组件，包括文件树与目录差异同步、文件保存与批量下载、HTTP 客户端、图像编解码器家族。
- **`constants/`**：内置数据表，含 349 条中国城市坐标、100 万位 π、26 组预编译正则、17 套调色板参数与 136 条文件图标映射。
- **`docs/`**：中文 API 文档，每个源码文件都有同名 `.md` 文档。

## 安装

需要 **Python >= 3.12**。

```bash
# 开发模式（可编辑安装）
pip install -e .

# 常规安装
pip install .

# 含测试依赖（pytest、loguru）
pip install -e ".[dev]"
```

使用 [uv](https://docs.astral.sh/uv/) 时：

```bash
uv sync --extra dev
```

> 本项目依赖同作者的 `celestialflow`（任务链/执行器）。当前 `pyproject.toml` 通过 `[tool.uv.sources]` 以本地路径引用，克隆后请按自己的目录结构调整该条目。

### 外部依赖（可选）

以下功能依赖系统级可执行文件，未安装时对应模块可正常导入，但相关函数会失败：

| 依赖 | 涉及功能 |
|------|---------|
| `ffmpeg` / `ffprobe` | 视频压缩、GIF 转视频、视频旋转、MP3 转 WAV |
| `pandoc` + XeLaTeX | `DocumentConversion.md_to_pdf` |
| `unrar`（rarfile 后端） | `FileOperations.unzip_rar_file` |

## 项目结构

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

## 模块总览

### 1. `constants` — 常用常量

| 模块 | 内容 |
|------|------|
| `constant` | `user_agent_list`、`zh_headers_test`、命名颜色常量与 `COLOR_LIST`、`city_coordinate` / `new_city_coordinate`（349 条城市坐标）、`KangxiRadicalsDict` / `CJKRadicalsSupplementDict`（部首字典） |
| `image_format` | `IMAGE_SUFFIX_TO_FORMAT`（40 种图像扩展名 → Pillow 格式名） |
| `pi_digit` | `PI_STR_1E6`（π 的前 1,000,000 位小数） |
| `regex_patterns` | 26 个预编译正则（中文、双字节、空白、邮箱、URL、手机号、QQ、邮编、身份证、日期时间、数字、IP/MAC、银行卡等）及分组字典 `REGEX_PATTERNS` |
| `style_parameters` | `style_params`（17 套艺术调色板的 HSV 参数）、`image_mode_params`（`grey` / `rgb` / `rgba`） |
| `suffix` | `IMG_SUFFIXES`(9)、`VIDEO_SUFFIXES`(27)、`AUDIO_SUFFIXES`(10)、`ZIP_SUFFIXES`(9)、`TEXT_SUFFIXES`(14) 与 `FILE_ICONS`(136) |

### 2. `instances` — 核心类库

| 模块 | 说明 |
|------|------|
| `inst_fetch.Fetcher` | 基于 `httpx` 的 HTTP 客户端：GET/POST 文本与二进制、自动重试、可选 Clash 代理切换 |
| `inst_save.Saver` | 统一文件保存器：文本/二进制/图像/DataFrame/JSON/Pickle，按后缀分派，支持批量与异步下载；`meta_get_content` 生成下载阶段的内容提取器 |
| `inst_error` | 异常类型 `DownloadError`、`FFmpegError` |
| `inst_file.FileTree` | 多线程文件树构建、JSON 缓存与加载、增量更新、格式化打印 |
| `inst_file.FileDiff` | 目录差异比较与双向同步（`compare_trees`、`sync_dirs(mode="->" \| "<-" \| "<->")`） |
| `inst_file.file_node` | 文件树节点：`BaseNode`、`FileNode`、`DirNode`、`ExcludedFilesNode`、`ExcludedDirsNode` |
| `inst_file.file_util` | 文件树字符串化 `to_string` |
| `inst_imgcodecs` | 图像隐写编解码器家族：通道/LSB、调色板、Reed-Solomon 纠错、冗余存储；`CODEC_REGISTRY` 注册 44 个编解码器 |
| `inst_network` | 前馈神经网络构建块：`NeuralNetwork`、`Layer`、`DenseLayer`、`ActivationLayer`、`SequentialNetwork`、`MSE`（支持小批量 SGD） |
| `inst_quiz` | 基于 `ipywidgets` 的交互式测验框架：`QuizBase`、`MultiplicationQuiz`、`DictationQuiz` |
| `inst_symmetric.SymmetricMap` | 泛型双向一对一映射（`a <-> b`） |
| `inst_units` | 人类可读数值包装器：`HumanBytes`、`HumanTime`、`HumanTimestamp` |
| `inst_findiff.Findiffer` | 基于 LCS 的文本/字典差异高亮工具 |
| `inst_parse.HTMLContentParser` | BeautifulSoup 树遍历，提取文本、图片、视频信息 |
| `inst_sub.Suber` | 中文小说文本清洗与文件名净化正则工具 |

### 3. `tools` — 函数式工具集

| 模块 | 核心功能 |
|------|---------|
| `FileOperations` | 目录批量处理、压缩/解压缩（zip/rar/tar/7z）、重复文件/目录检测、哈希与大小统计、纯目录扫描、文件名批量重排 |
| `ImageProcessing` | 图像压缩与格式转换、多图合成 PDF、调色板生成、SSIM 比较、PNG tEXt 文本块读写、隐写扩展与损坏模拟 |
| `VideoProcessing` | 视频压缩（H.264）、GIF 转视频、旋转、拼接并标注、编码检测、DAR 校正 |
| `AudioProcessing` | MP3 → WAV 单文件与目录批量转换 |
| `DocumentConversion` | PDF 合并（含书签）、压缩、页面宽度统一、PDF 转图片、Markdown 转 PDF |
| `TextTools` | CRC32 / 长度头 / Base64 / zlib / Reed-Solomon 编解码、文本合并与编码检测、LCS 与相似度、字符频率、表格格式化 |
| `NumberUtils` | π 位数查询与片段搜索、幻方校验与生成、Miller-Rabin 素数检测、平方容器计算、分层坐标 |
| `ListDictTools` | 列表批量删除/替换、类型检查、字典键混合、方阵转换与格式化 |
| `Utilities` | 时间格式化、函数字节码比较、递归内存统计、计时装饰器 |
| `SampleGenerate` | 测试数据工厂（图像树、多尺寸 PDF、目录对夹具、随机矩阵与递增序列等） |

## 快速示例

### 文件树与差异同步

```python
from celestialvault.instances.inst_file.file_diff import compare_trees
from celestialvault.instances.inst_file.file_tree import FileTree

tree1 = FileTree.build_from_path("./dir1", exclude_names={".git"}, exclude_exts={".pyc"})
tree2 = FileTree.build_from_path("./dir2")

diff = compare_trees(tree1, tree2, compare_hash=True)
diff.print_diff_tree()
diff.sync_dirs(mode="->")   # 以 dir1 为准同步到 dir2；支持 "<-" 与 "<->"
```

### 图像隐写编解码

```python
from celestialvault.instances.inst_imgcodecs import CODEC_REGISTRY

codec = CODEC_REGISTRY["rgba_ori"]
img = codec.encode_text("Hello, World!")
img.save("encoded.png")

text = codec.decode_text(img)
print(text)  # Hello, World!
```

### HTTP 请求（自动重试与代理切换）

```python
from celestialvault.instances.inst_fetch import Fetcher

fetcher = Fetcher(use_proxy=True, wait_time=10, max_repeat=3)
text = fetcher.getText("https://example.com/api")
```

### 文件保存与批量下载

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

### 文本编解码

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

## 文档

每个源码文件在 `docs/` 下都有同名 `.md` 文档，目录结构对应源码的子包层级（`src/celestialvault/<子包>/` → `docs/<子包>/`，`tests/` → `docs/tests/`，`bench/` → `docs/bench/`）：

- [`docs/constants/`](./docs/constants/) — 常量模块文档
- [`docs/instances/`](./docs/instances/) — 类库文档
- [`docs/tools/`](./docs/tools/) — 工具函数文档
- [`docs/tests/`](./docs/tests/) — 测试用例文档
- [`docs/bench/`](./docs/bench/) — 基准脚本文档

## 测试

```bash
pytest
```

`pyproject.toml` 中已配置 `-s`、`log_cli`（默认 INFO 级别）与 `DeprecationWarning` 忽略；部分用例依赖本地文件路径或外部可执行文件，可能需要按需调整。

## 许可证

本项目基于 [MIT](https://opensource.org/licenses/MIT) 许可证发布。
