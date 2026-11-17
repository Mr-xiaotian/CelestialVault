# src/celestialvault/tools/SampleGenerate.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/tools/SampleGenerate.py](../../src/celestialvault/tools/SampleGenerate.py)

## Module Description

Sample generation utility module that provides test file structure generation (image directory trees, multi-size PDFs, comparison folder pairs) and test data generation (random values, increasing sequences, random matrices, fixed-length sequences, gapped tuples).

## Imports

```python
import random
import shutil
import string
from pathlib import Path
from typing import Any

import fitz  # PyMuPDF
from PIL import Image, ImageDraw, ImageFont
```

## Top-level Functions

### `make_image_tree`

- Signature: `def make_image_tree(root_dir: str | Path, num_dirs: int = 3, images_per_dir: int = 5)`
- Description: Generates multiple subfolders under the specified path, each containing several test images with random sizes and different colors
- Parameters:
  - `root_dir` (str | Path): Root directory path, under which subfolders and images will be created
  - `num_dirs` (int): Number of subfolders
  - `images_per_dir` (int): Number of images generated in each subfolder
- Returns: None
- Usage Example:
  ```python
  from celestialvault.tools.SampleGenerate import make_image_tree

  make_image_tree("test_images/", num_dirs=5, images_per_dir=10)
  ```
- Related: `celestialvault.tools.ImageProcessing.combine_imgs_dir`

### `make_multisize_pdf`

- Signature: `def make_multisize_pdf(file_path: str | Path)`
- Description: Creates a sample PDF file containing pages of different sizes (A5, A4, A3)
- Parameters:
  - `file_path` (str | Path): Path of the output PDF file
- Returns: None
- Usage Example:
  ```python
  from celestialvault.tools.SampleGenerate import make_multisize_pdf

  make_multisize_pdf("test_multisize.pdf")
  ```
- Related: `celestialvault.tools.DocumentConversion.resize_pdf_to_max_width`

### `make_dirpair_fixture`

- Signature: `def make_dirpair_fixture(base_path: str | Path)`
- Description: Generates two folders, dirA and dirB, under base_path, used for testing the folder comparison feature. Covers four cases: different name/size/content, same name but different size/content, same name and size but different content, and completely identical
- Parameters:
  - `base_path` (str | Path): Base path
- Returns: A tuple of (dirA, dirB) paths
- Usage Example:
  ```python
  from celestialvault.tools.SampleGenerate import make_dirpair_fixture

  dirA, dirB = make_dirpair_fixture("test_fixture/")
  ```
- Related: `celestialvault.tools.FileOperations.detect_identical_files`, `celestialvault.tools.FileOperations.detect_identical_dirs`

### `random_values`

- Signature: `def random_values(length: int, data_types: str | list[str] | None = None) -> list[Any]`
- Description: Generates test data, supporting multiple data types
- Parameters:
  - `length` (int): Number of data items
  - `data_types` (str | list[str]): Data types, which can be a string or a list. Supports 'str', 'int', 'float', 'bool', 'none', 'list', 'dict', 'bytes', 'choice'. If None, all types are selected by default
- Returns: A list of random data
- Usage Example:
  ```python
  from celestialvault.tools.SampleGenerate import random_values

  data = random_values(10, data_types=["int", "str"])
  print(data)

  mixed = random_values(5)  # 所有类型混合
  ```
- Related: None

### `rand_strict_increasing_ints`

- Signature: `def rand_strict_increasing_ints(length: int, start: int = 0, max_step: int = 10) -> list[int]`
- Description: Generates a random strictly increasing integer sequence
- Parameters:
  - `length` (int): Sequence length
  - `start` (int): Starting value
  - `max_step` (int): Maximum step size for each increment (at least 1)
- Returns: A list of random increasing integers
- Usage Example:
  ```python
  from celestialvault.tools.SampleGenerate import rand_strict_increasing_ints

  seq = rand_strict_increasing_ints(5, start=0, max_step=5)
  print(seq)  # 例如 [0, 3, 7, 8, 12]
  ```
- Related: `gapped_range_tuples`

### `rand_int_matrix`

- Signature: `def rand_int_matrix(size: int, min_val: int = 1, max_val: int = 9) -> list[list[int]]`
- Description: Generates a square two-dimensional array (matrix) whose elements are random positive integers
- Parameters:
  - `size` (int): Matrix size (rows = columns)
  - `min_val` (int): Minimum element value
  - `max_val` (int): Maximum element value
- Returns: Two-dimensional array
- Usage Example:
  ```python
  from celestialvault.tools.SampleGenerate import rand_int_matrix

  matrix = rand_int_matrix(3, 1, 99)
  for row in matrix:
      print(row)
  ```
- Related: None

### `fixed_length_series`

- Signature: `def fixed_length_series(n: int, digits: str = "0123456789") -> str`
- Description: Generates a "length-counting" sequence
- Parameters:
  - `n` (int): Target length (1 <= n < 100), the total length of the output string
  - `digits` (str): Character sequence used for padding, defaults to "0123456789"
- Returns: A string whose length is exactly n
- Usage Example:
  ```python
  from celestialvault.tools.SampleGenerate import fixed_length_series

  s = fixed_length_series(20)
  print(s, len(s))  # 长度恰好为 20
  ```
- Related: None

### `gapped_range_tuples`

- Signature: `def gapped_range_tuples(length: int, tuple_size: int)`
- Description: Generates a list of increasing number sequence tuples with the specified count and tuple length
- Parameters:
  - `length` (int): Number of tuples
  - `tuple_size` (int): Length of each tuple
- Returns: A list of increasing number sequence tuples
- Usage Example:
  ```python
  from celestialvault.tools.SampleGenerate import gapped_range_tuples

  result = gapped_range_tuples(3, 2)
  print(result)  # 例如 [(0, 5), (3, 9), (6, 14)]
  ```
- Related: `rand_strict_increasing_ints`
