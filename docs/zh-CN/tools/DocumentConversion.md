# src/celestialvault/tools/DocumentConversion.py

> 📅 最后更新日期: 2026/11/17

## 源文件

[src/celestialvault/tools/DocumentConversion.py](../../src/celestialvault/tools/DocumentConversion.py)

## 模块说明

文档转换工具模块，提供 Markdown 转 PDF、PDF 转图片、PDF 压缩、PDF 合并、PDF 页面宽度统一等功能。

## 导入依赖

```python
import shutil
import subprocess
from pathlib import Path

import fitz
import PyPDF2
from PIL import Image
from tqdm import tqdm
```

> 外部二进制依赖：
> - `md_to_pdf` 通过 `subprocess` 调用 **pandoc**，并指定 `--pdf-engine=xelatex`，因此需要同时安装 pandoc 与 XeLaTeX；`check=True` 会在命令非零退出时抛出 `subprocess.CalledProcessError`。
> - 其余 PDF 操作依赖 PyMuPDF（`fitz`）、`PyPDF2`、Pillow，无需额外二进制。

## 顶层函数

### `md_to_pdf`

- 签名: `def md_to_pdf(md_file_path: str | Path, pdf_file_path: str | Path)`
- 说明: 使用 pandoc 将指定的 Markdown 文件转换为 PDF 文件（固定参数 `--pdf-engine=xelatex`）
- 参数:
  - `md_file_path` (str | Path): 输入的 Markdown 文件路径
  - `pdf_file_path` (str | Path): 输出的 PDF 文件路径
- 返回值: 无
- 异常: `subprocess.CalledProcessError`（pandoc 执行失败时）
- 用法示例:
  ```python
  from celestialvault.tools.DocumentConversion import md_to_pdf

  md_to_pdf("docs/readme.md", "output/readme.pdf")
  ```
- 关联: 无

### `transfer_pdf_to_img`

- 签名: `def transfer_pdf_to_img(pdf_path: str | Path, img_path: str | Path, dpi: int = 150, quality: int = 85)`
- 说明: 将 PDF 的每一页渲染为 jpg 图片，保存为 `img_path/1.jpg`、`img_path/2.jpg`…（页码从 1 开始），输出目录不存在时自动创建
- 参数:
  - `pdf_path` (str | Path): PDF 文件路径
  - `img_path` (str | Path): 图片输出目录路径
  - `dpi` (int): 渲染分辨率（常用 72/150/300），内部按 `dpi / 72` 缩放
  - `quality` (int): jpg 保存质量（常用 75/85/95）
- 返回值: 无
- 用法示例:
  ```python
  from celestialvault.tools.DocumentConversion import transfer_pdf_to_img

  transfer_pdf_to_img("document.pdf", "images/", dpi=300, quality=95)
  ```
- 关联: `compress_pdf`

### `compress_pdf`

- 签名: `def compress_pdf(old_pdf_path: str | Path, new_pdf_path: str | Path)`
- 说明: 压缩 PDF，即将 PDF 转换为 jpg 图片，再将图片合并为 PDF；中间目录为原 PDF 同级的 `temp`，完成后删除
- 参数:
  - `old_pdf_path` (str | Path): 原 PDF 路径
  - `new_pdf_path` (str | Path): 新 PDF 路径
- 返回值: 无
- 用法示例:
  ```python
  from celestialvault.tools.DocumentConversion import compress_pdf

  compress_pdf("large_doc.pdf", "compressed_doc.pdf")
  ```
- 关联: `transfer_pdf_to_img`, `celestialvault.tools.ImageProcessing.combine_imgs_to_pdf`

### `merge_pdfs_in_order`

- 签名: `def merge_pdfs_in_order(dir_path: str | Path, special_keywords: dict = None) -> tuple[list[Path], dict[str, int]]`
- 说明: 先将目录内所有 PDF 统一宽度（调用 `resize_pdfs`，生成同级的 `<目录名>_resized` 临时目录），再按路径层级与文件名数字排序合并为一个 PDF，并用目录层级构建书签；合并完成后删除临时目录，输出文件为 `<目录名>.pdf`
- 参数:
  - `dir_path` (str | Path): 文件夹路径
  - `special_keywords` (dict): 用于排序的特殊关键字字典，默认 `{}`
- 返回值: 实际返回 `bookmark_dict`（`dict[str, int]`），键为相对路径（以 `/` 连接）去掉后缀后的书签名，值为书签对应页码（从 1 开始）
- 用法示例:
  ```python
  from pathlib import Path
  from celestialvault.tools.DocumentConversion import merge_pdfs_in_order

  bookmarks = merge_pdfs_in_order(Path("pdfs/chapters"), special_keywords={"附录": 1})
  print(bookmarks)
  ```
- 关联: `resize_pdfs`, `celestialvault.tools.FileOperations.dir_to_file_path`, `celestialvault.tools.FileOperations.sort_by_number`

> 注意：该函数的类型标注为 `tuple[list[Path], dict[str, int]]`，但函数体只返回 `bookmark_dict`，调用方应按单个字典处理返回值。

### `resize_pdf_to_max_width`

- 签名: `def resize_pdf_to_max_width(pdf_path: str | Path, output_path: str | Path, max_width: int = None)`
- 说明: 将 PDF 文件中的每一页的宽度调整为最大宽度，保持纵横比不变（通过 `show_pdf_page` 重绘页面）
- 参数:
  - `pdf_path` (str | Path): 输入 PDF 文件路径
  - `output_path` (str | Path): 输出 PDF 文件路径
  - `max_width` (int): 目标最大宽度，默认为文件中所有页面的最大宽度
- 返回值: 实际使用的最大宽度值
- 异常: `FileExistsError`（`output_path` 已存在时，避免意外覆盖）
- 用法示例:
  ```python
  from celestialvault.tools.DocumentConversion import resize_pdf_to_max_width

  actual_width = resize_pdf_to_max_width("input.pdf", "output.pdf", max_width=800)
  ```
- 关联: `resize_pdfs`, `get_max_pdf_width`

### `get_max_pdf_width`

- 签名: `def get_max_pdf_width(dir_path: str | Path) -> float`
- 说明: 递归检测指定文件夹中所有 PDF 文件的每一页，返回全局最大宽度；单个文件处理出错时打印警告并跳过
- 参数:
  - `dir_path` (str | Path): 输入的文件夹路径
- 返回值: 所有 PDF 文件中每一页的最大宽度，无 PDF 时为 `0.0`
- 异常: `NotADirectoryError`（路径不是有效文件夹时）
- 用法示例:
  ```python
  from celestialvault.tools.DocumentConversion import get_max_pdf_width

  max_w = get_max_pdf_width("pdfs/")
  print(f"最大宽度: {max_w}")
  ```
- 关联: `resize_pdfs`, `resize_pdf_to_max_width`

### `resize_pdfs`

- 签名: `def resize_pdfs(dir_path: Path, execution_mode: str = "serial")`
- 说明: 将文件夹（含子目录）中所有 PDF 文件的页面宽度统一调整为该批次的最大宽度，处理结果输出到同级 `<目录名>_resized` 目录
- 参数:
  - `dir_path` (Path): 包含 PDF 文件的文件夹路径
  - `execution_mode` (str): 执行模式，默认 `"serial"`
- 返回值: `handle_dir_files` 返回的错误字典，键为 `(异常类型名, 异常信息)`，值为出错文件路径列表
- 用法示例:
  ```python
  from pathlib import Path
  from celestialvault.tools.DocumentConversion import resize_pdfs

  resize_pdfs(Path("pdfs/mixed_sizes"))
  ```
- 关联: `resize_pdf_to_max_width`, `get_max_pdf_width`, `merge_pdfs_in_order`, `celestialvault.tools.FileOperations.handle_dir_files`
