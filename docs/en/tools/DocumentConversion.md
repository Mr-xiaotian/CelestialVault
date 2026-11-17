# src/celestialvault/tools/DocumentConversion.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/tools/DocumentConversion.py](../../src/celestialvault/tools/DocumentConversion.py)

## Module Description

Document conversion utility module that provides Markdown to PDF, PDF to image, PDF compression, PDF merging, PDF page width unification, and other features.

## Imports

```python
import shutil
import subprocess
from pathlib import Path

import fitz
import PyPDF2
from PIL import Image
from tqdm import tqdm
```

> External binary dependencies:
> - `md_to_pdf` invokes **pandoc** via `subprocess` and specifies `--pdf-engine=xelatex`, so both pandoc and XeLaTeX must be installed; `check=True` will raise `subprocess.CalledProcessError` when the command exits with a non-zero status.
> - The remaining PDF operations depend on PyMuPDF (`fitz`), `PyPDF2`, and Pillow; no extra binaries are required.

## Top-level Functions

### `md_to_pdf`

- Signature: `def md_to_pdf(md_file_path: str | Path, pdf_file_path: str | Path)`
- Description: Uses pandoc to convert the specified Markdown file to a PDF file (fixed parameter `--pdf-engine=xelatex`)
- Parameters:
  - `md_file_path` (str | Path): Path of the input Markdown file
  - `pdf_file_path` (str | Path): Path of the output PDF file
- Returns: None
- Exceptions: `subprocess.CalledProcessError` (when pandoc execution fails)
- Usage Example:
  ```python
  from celestialvault.tools.DocumentConversion import md_to_pdf

  md_to_pdf("docs/readme.md", "output/readme.pdf")
  ```
- Related: None

### `transfer_pdf_to_img`

- Signature: `def transfer_pdf_to_img(pdf_path: str | Path, img_path: str | Path, dpi: int = 150, quality: int = 85)`
- Description: Renders each page of the PDF as a jpg image, saved as `img_path/1.jpg`, `img_path/2.jpg`… (page numbers start from 1); the output directory is created automatically if it does not exist
- Parameters:
  - `pdf_path` (str | Path): Path of the PDF file
  - `img_path` (str | Path): Path of the image output directory
  - `dpi` (int): Rendering resolution (commonly 72/150/300), scaled internally by `dpi / 72`
  - `quality` (int): jpg save quality (commonly 75/85/95)
- Returns: None
- Usage Example:
  ```python
  from celestialvault.tools.DocumentConversion import transfer_pdf_to_img

  transfer_pdf_to_img("document.pdf", "images/", dpi=300, quality=95)
  ```
- Related: `compress_pdf`

### `compress_pdf`

- Signature: `def compress_pdf(old_pdf_path: str | Path, new_pdf_path: str | Path)`
- Description: Compresses a PDF by converting it to jpg images and then merging the images back into a PDF; the intermediate directory is `temp` at the same level as the original PDF and is deleted after completion
- Parameters:
  - `old_pdf_path` (str | Path): Path of the original PDF
  - `new_pdf_path` (str | Path): Path of the new PDF
- Returns: None
- Usage Example:
  ```python
  from celestialvault.tools.DocumentConversion import compress_pdf

  compress_pdf("large_doc.pdf", "compressed_doc.pdf")
  ```
- Related: `transfer_pdf_to_img`, `celestialvault.tools.ImageProcessing.combine_imgs_to_pdf`

### `merge_pdfs_in_order`

- Signature: `def merge_pdfs_in_order(dir_path: str | Path, special_keywords: dict = None) -> tuple[list[Path], dict[str, int]]`
- Description: First unifies the width of all PDFs in the directory (calls `resize_pdfs`, generating a sibling `<dir_name>_resized` temporary directory), then merges them into a single PDF sorted by path hierarchy and the numbers in file names, and builds bookmarks from the directory hierarchy; the temporary directory is deleted after merging, and the output file is `<dir_name>.pdf`
- Parameters:
  - `dir_path` (str | Path): Folder path
  - `special_keywords` (dict): Dictionary of special keywords used for sorting, defaults to `{}`
- Returns: Actually returns `bookmark_dict` (`dict[str, int]`), whose keys are bookmark names (the relative path joined with `/` with the suffix removed) and whose values are the page numbers corresponding to the bookmarks (starting from 1)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.DocumentConversion import merge_pdfs_in_order

  bookmarks = merge_pdfs_in_order(Path("pdfs/chapters"), special_keywords={"附录": 1})
  print(bookmarks)
  ```
- Related: `resize_pdfs`, `celestialvault.tools.FileOperations.dir_to_file_path`, `celestialvault.tools.FileOperations.sort_by_number`

> Note: The function's type annotation is `tuple[list[Path], dict[str, int]]`, but the function body only returns `bookmark_dict`; callers should treat the return value as a single dictionary.

### `resize_pdf_to_max_width`

- Signature: `def resize_pdf_to_max_width(pdf_path: str | Path, output_path: str | Path, max_width: int = None)`
- Description: Adjusts the width of each page in the PDF file to the maximum width while preserving the aspect ratio (redrawing pages via `show_pdf_page`)
- Parameters:
  - `pdf_path` (str | Path): Path of the input PDF file
  - `output_path` (str | Path): Path of the output PDF file
  - `max_width` (int): Target maximum width, defaults to the maximum width among all pages in the file
- Returns: The maximum width value actually used
- Exceptions: `FileExistsError` (when `output_path` already exists, to avoid accidental overwriting)
- Usage Example:
  ```python
  from celestialvault.tools.DocumentConversion import resize_pdf_to_max_width

  actual_width = resize_pdf_to_max_width("input.pdf", "output.pdf", max_width=800)
  ```
- Related: `resize_pdfs`, `get_max_pdf_width`

### `get_max_pdf_width`

- Signature: `def get_max_pdf_width(dir_path: str | Path) -> float`
- Description: Recursively inspects every page of all PDF files in the specified folder and returns the global maximum width; when processing a single file fails, a warning is printed and that file is skipped
- Parameters:
  - `dir_path` (str | Path): Path of the input folder
- Returns: The maximum width among all pages of all PDF files; `0.0` when there are no PDFs
- Exceptions: `NotADirectoryError` (when the path is not a valid folder)
- Usage Example:
  ```python
  from celestialvault.tools.DocumentConversion import get_max_pdf_width

  max_w = get_max_pdf_width("pdfs/")
  print(f"最大宽度: {max_w}")
  ```
- Related: `resize_pdfs`, `resize_pdf_to_max_width`

### `resize_pdfs`

- Signature: `def resize_pdfs(dir_path: Path, execution_mode: str = "serial")`
- Description: Uniformly adjusts the page width of all PDF files in the folder (including subdirectories) to the maximum width of that batch, with results output to a sibling `<dir_name>_resized` directory
- Parameters:
  - `dir_path` (Path): Path of the folder containing PDF files
  - `execution_mode` (str): Execution mode, defaults to `"serial"`
- Returns: The error dictionary returned by `handle_dir_files`, whose keys are `(exception type name, exception message)` and whose values are lists of paths of the files that failed
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.DocumentConversion import resize_pdfs

  resize_pdfs(Path("pdfs/mixed_sizes"))
  ```
- Related: `resize_pdf_to_max_width`, `get_max_pdf_width`, `merge_pdfs_in_order`, `celestialvault.tools.FileOperations.handle_dir_files`
