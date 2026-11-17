# src/celestialvault/tools/ImageProcessing.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/tools/ImageProcessing.py](../../src/celestialvault/tools/ImageProcessing.py)

## Module Description

Image processing utility module that provides image compression, format conversion, Base64 encoding/decoding, palette generation, image expansion/restoration, pixel extraction as GIF, SSIM similarity comparison, image validity detection, PNG text chunk reading/writing, image damage simulation, capacity auto-adjustment, pixel difference analysis, WebP/PNG to JPG conversion, and other features.

## Imports

```python
import base64
import io
import math
import random
from collections.abc import Callable
from colorsys import hsv_to_rgb
from itertools import product
from pathlib import Path
from typing import Any, cast

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from celestialflow import TaskExecutor
from PIL import Image, ImageFile, PngImagePlugin
from pillow_heif import register_heif_opener
from tqdm import tqdm

from ..constants import IMAGE_SUFFIX_TO_FORMAT
```

> Module-level side effect: importing the module sets `ImageFile.LOAD_TRUNCATED_IMAGES = True`, allowing Pillow to load truncated images.
>
> Optional dependencies: `compare_ssim_by_path` / `compare_images_by_ssim` lazily import **scikit-image** (`skimage.metrics.structural_similarity`) inside the function; HEIF support is provided by `pillow_heif`.

## Top-level Functions

### `compress_img`

- Signature: `def compress_img(old_img_path: str | Path, new_img_path: str | Path)`
- Description: Compresses an image using optimize and quality=75 for lossy compression
- Parameters:
  - `old_img_path` (str | Path): Path of the original image file
  - `new_img_path` (str | Path): Path of the compressed image file
- Returns: None
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import compress_img

  compress_img("photo.jpg", "photo_compressed.jpg")
  ```
- Related: `celestialvault.tools.FileOperations.compress_dir`

### `safe_open_image`

- Signature: `def safe_open_image(path: Path) -> tuple[Image.Image | None, bool]`
- Description: Safely opens an image and returns an Image object, validating it before loading it into memory
- Parameters:
  - `path` (Path): Path of the image file
- Returns: A tuple (Image object or None, whether it succeeded)
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.ImageProcessing import safe_open_image

  img, ok = safe_open_image(Path("photo.jpg"))
  if ok:
      print(img.size)
  ```
- Related: `combine_imgs_to_pdf`

### `combine_imgs_to_pdf`

- Signature: `def combine_imgs_to_pdf(root_path: str | Path, pdf_path: str | Path | None = None, special_keywords: dict[str, Any] | None = None)`
- Description: Combines the images in the specified folder into a single PDF file
- Parameters:
  - `root_path` (str | Path): Path of the folder containing the images
  - `pdf_path` (str | Path | None): Path of the output PDF file; by default a PDF with the same name as the folder is used
  - `special_keywords` (dict[str, Any] | None): Special keywords used for sorting. For example `{'extra': 1, 'special': 1, 'artwork': 2}`
- Returns: None
- Exceptions: `ValueError` (when `root_path` is not a directory, there are no valid images that can be opened, or corrupted images exist; corrupted images are raised after the PDF has already been generated)
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import combine_imgs_to_pdf

  combine_imgs_to_pdf("manga/chapter1/", special_keywords={"番外": 1})
  ```
- Related: `safe_open_image`, `celestialvault.tools.FileOperations.dir_to_file_path`, `celestialvault.tools.FileOperations.sort_by_number`, `celestialvault.tools.DocumentConversion.compress_pdf`

### `combine_imgs_dir`

- Signature: `def combine_imgs_dir(dir_path: Path, special_keywords: dict[str, Any] | None = None)`
- Description: Batch-combines images in multiple subfolders into separate PDF files, with the output directory being a sibling `<dir_name>_img2pdf`; calls `handle_subdirs` in `"serial"` mode
- Parameters:
  - `dir_path` (Path): Path containing the image subfolders
  - `special_keywords` (dict[str, Any] | None): Special keywords used for sorting
- Returns: Processing result dictionary
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.ImageProcessing import combine_imgs_dir

  combine_imgs_dir(Path("manga/"), special_keywords={"番外": 1})
  ```
- Related: `combine_imgs_to_pdf`, `celestialvault.tools.FileOperations.handle_subdirs`, `celestialvault.tools.FileOperations.dir_to_file_path`

### `img_to_binary`

- Signature: `def img_to_binary(img: Image.Image) -> bytes`
- Description: Converts an Image object to PNG-format binary data
- Parameters:
  - `img` (Image.Image): PIL Image object
- Returns: PNG-format binary data
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import img_to_binary

  img = Image.new("RGB", (100, 100), "red")
  data = img_to_binary(img)
  ```
- Related: `binary_to_img`, `img_to_base64`

### `binary_to_img`

- Signature: `def binary_to_img(binary_img: bytes) -> Image.Image`
- Description: Converts binary data to an Image object
- Parameters:
  - `binary_img` (bytes): The image's binary data
- Returns: PIL Image object
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import binary_to_img

  img = binary_to_img(png_bytes)
  img.show()
  ```
- Related: `img_to_binary`, `base64_to_img`

### `convert_img_format`

- Signature: `def convert_img_format(img: Image.Image, img_format: str) -> Image.Image`
- Description: Converts an Image object to the specified format and returns the converted Image object
- Parameters:
  - `img` (Image.Image): PIL Image object
  - `img_format` (str): Target image format or suffix, such as PNG, JPEG, WEBP, .jpg
- Returns: The Image object after format conversion
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import convert_img_format

  img = Image.open("photo.png")
  jpeg_img = convert_img_format(img, "JPEG")
  ```
- Related: None

### `base64_to_img`

- Signature: `def base64_to_img(base64_str: str) -> Image.Image`
- Description: Decodes a Base64-encoded string and converts it to a PIL Image object
- Parameters:
  - `base64_str` (str): Base64-encoded image string
- Returns: The decoded PIL Image object
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import base64_to_img

  img = base64_to_img(encoded_str)
  img.show()
  ```
- Related: `binary_to_img`, `img_to_base64`

### `img_to_base64`

- Signature: `def img_to_base64(img: Image.Image) -> str`
- Description: Converts a PIL Image object to a Base64-encoded string
- Parameters:
  - `img` (Image.Image): PIL Image object
- Returns: Base64-encoded string
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import img_to_base64

  img = Image.open("photo.png")
  encoded = img_to_base64(img)
  ```
- Related: `img_to_binary`, `base64_to_img`

### `convert_webp_to_png`

- Signature: `def convert_webp_to_png(img_path: str | Path) -> str`
- Description: Converts a webp-format image to png format, and deletes the original image after verifying that the conversion result is valid
- Parameters:
  - `img_path` (str | Path): Path of the webp image
- Returns: Path of the converted png image
- Exceptions: `ValueError` (when the input is not in webp format or the conversion result fails validation); the original webp file is deleted after a successful conversion
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import convert_webp_to_png

  png_path = convert_webp_to_png("image.webp")
  ```
- Related: `is_image_valid`

### `convert_webp_to_jpg`

- Signature: `def convert_webp_to_jpg(img_path: str | Path) -> str`
- Description: Converts a webp-format image to jpg format, and deletes the original image after verifying that the conversion result is valid
- Parameters:
  - `img_path` (str | Path): Path of the webp image
- Returns: Path of the converted jpg image
- Exceptions: `ValueError` (when the input is not in webp format or the conversion result fails validation); the original webp file is deleted after a successful conversion
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import convert_webp_to_jpg

  jpg_path = convert_webp_to_jpg("image.webp")
  ```
- Related: `is_image_valid`

### `convert_png_to_jpg`

- Signature: `def convert_png_to_jpg(img_path: str | Path) -> str`
- Description: Converts a png-format image to jpg format, and deletes the original image after verifying that the conversion result is valid
- Parameters:
  - `img_path` (str | Path): Path of the png image
- Returns: Path of the converted jpg image
- Exceptions: `ValueError` (when the input is not in png format or the conversion result fails validation); the original png file is deleted after a successful conversion
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import convert_png_to_jpg

  jpg_path = convert_png_to_jpg("image.png")
  ```
- Related: `is_image_valid`

### `generate_palette`

- Signature: `def generate_palette(color_num: int = 256, style: str = "morandi", mode: str = "random", random_seed: int = 0) -> list[int]`
- Description: Generates a palette, supporting random, uniform, and spiral modes, and ensuring that colors are unique or regularly distributed
- Parameters:
  - `color_num` (int): Number of colors to generate
  - `style` (str): Palette style; options include 'morandi', 'grey', 'hawaiian', 'deepsea', 'twilight', 'sunrise', 'cyberpunk', 'autumn', etc.
  - `mode` (str): Color generation mode; options include 'random', 'uniform', 'spiral'
  - `random_seed` (int): Random seed, used to generate reproducible random colors
- Returns: Returns the generated flat color list [r, g, b, r, g, b, ...]
- Exceptions: `ValueError` (unsupported `style` or `mode`); `TypeError` (when the color gamut configuration corresponding to `style` is not a list)
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import generate_palette, palette_to_image

  palette = generate_palette(64, style="cyberpunk", mode="spiral")
  img = palette_to_image(palette)
  img.show()
  ```
- Related: `palette_to_image`

### `palette_to_image`

- Signature: `def palette_to_image(palette: list[int], block_size: int = 50) -> Image.Image`
- Description: Generates a palette image from a list of colors
- Parameters:
  - `palette` (list[int]): A flat list containing RGB colors, for example [r, g, b, r, g, b, ...]
  - `block_size` (int): Pixel size of each color block, defaults to 50
- Returns: The generated palette image
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import generate_palette, palette_to_image

  palette = generate_palette(256)
  img = palette_to_image(palette, block_size=30)
  img.save("palette.png")
  ```
- Related: `generate_palette`, `expand_image`

### `expand_image`

- Signature: `def expand_image(image: Image.Image, expand_factor: int = 50) -> Image.Image`
- Description: Expands each pixel in the image into an n x n block
- Parameters:
  - `image` (Image.Image): The image to process
  - `expand_factor` (int): Expansion factor, defaults to 50
- Returns: The expanded image
- Exceptions: `ValueError` (when `expand_factor <= 0`)
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import expand_image

  small = Image.new("RGB", (4, 4), "blue")
  big = expand_image(small, 100)
  big.save("expanded.png")
  ```
- Related: `restore_expanded_image`, `palette_to_image`

### `restore_expanded_image`

- Signature: `def restore_expanded_image(expanded_image: Image.Image, expand_factor: int = 50) -> Image.Image`
- Description: Restores an expanded image to its original size
- Parameters:
  - `expanded_image` (Image.Image): The expanded image to restore
  - `expand_factor` (int): Expansion factor, defaults to 50
- Returns: The restored image at its original size
- Exceptions: `ValueError` (when `expand_factor <= 0`, or when the dimensions of the expanded image are not divisible by `expand_factor`)
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import expand_image, restore_expanded_image

  restored = restore_expanded_image(expanded_img, 50)
  ```
- Related: `expand_image`

### `extract_pixels_as_gif`

- Signature: `def extract_pixels_as_gif(image: Image.Image, frame_size: int = 200, duration: int = 100, loop: int = 0) -> io.BytesIO`
- Description: Extracts each pixel as a frame in a GIF
- Parameters:
  - `image` (Image.Image): The image to process
  - `frame_size` (int): Size of each frame image
  - `duration` (int): Display duration of each frame (milliseconds)
  - `loop` (int): Number of GIF loops; 0 means infinite loop
- Returns: A BytesIO object containing the GIF data
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import extract_pixels_as_gif

  small_img = Image.new("RGB", (4, 4), "red")
  gif_io = extract_pixels_as_gif(small_img, frame_size=100, duration=200)
  with open("pixels.gif", "wb") as f:
      f.write(gif_io.read())
  ```
- Related: None

### `compare_ssim_by_path`

- Signature: `def compare_ssim_by_path(path1: Path | str, path2: Path | str) -> float`
- Description: Compares the structural similarity index (SSIM) of two images
- Parameters:
  - `path1` (Path | str): Path of the first image
  - `path2` (Path | str): Path of the second image
- Returns: The SSIM value of the two images, ranging from -1 to 1; the larger the value, the more similar they are
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import compare_ssim_by_path

  ssim = compare_ssim_by_path("img1.jpg", "img2.jpg")
  print(f"SSIM: {ssim:.4f}")
  ```
- Related: `compare_images_by_ssim`

### `compare_images_by_ssim`

- Signature: `def compare_images_by_ssim(dir1: Path | str, dir2: Path | str) -> pd.DataFrame`
- Description: Compares images with the same name in two folders and computes their SSIM values; it scans only `.jpg`/`.jpeg`/`.png` under `dir1` and computes concurrently with an 8-thread `TaskExecutor`
- Parameters:
  - `dir1` (Path | str): Path of the first folder
  - `dir2` (Path | str): Path of the second folder
- Returns: A DataFrame containing file names and SSIM values
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import compare_images_by_ssim

  df = compare_images_by_ssim("original/", "compressed/")
  print(df)
  ```
- Related: `compare_ssim_by_path`, `TaskExecutor`

### `is_image_valid`

- Signature: `def is_image_valid(data: str | Path | io.BytesIO) -> bool`
- Description: Detects whether an image is valid
- Parameters:
  - `data` (str | Path | io.BytesIO): Image path, file object, or binary data
- Returns: True means normal, False means corrupted or format mismatch
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import is_image_valid

  print(is_image_valid("photo.jpg"))  # True or False
  ```
- Related: `is_image_bytes_valid`, `convert_webp_to_png`, `convert_webp_to_jpg`, `convert_png_to_jpg`

### `is_image_bytes_valid`

- Signature: `def is_image_bytes_valid(byte_data: bytes) -> bool`
- Description: Detects whether binary image data is valid
- Parameters:
  - `byte_data` (bytes): The binary content of the image
- Returns: True means normal, False means corrupted or format mismatch
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import is_image_bytes_valid

  with open("photo.jpg", "rb") as f:
      print(is_image_bytes_valid(f.read()))
  ```
- Related: `is_image_valid`

### `create_image_with_text_chunk`

- Signature: `def create_image_with_text_chunk(img: Image.Image, output_path: str, messages: dict[str, str])`
- Description: Writes a text dictionary into the tEXt chunk of a PNG file
- Parameters:
  - `img` (Image.Image): PIL.Image object
  - `output_path` (str): Output file path
  - `messages` (dict[str, str]): Text information in key-value form
- Returns: None
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import create_image_with_text_chunk

  img = Image.new("RGB", (100, 100), "white")
  create_image_with_text_chunk(img, "output.png", {"author": "Alice", "title": "Test"})
  ```
- Related: `read_text_chunks`

### `read_text_chunks`

- Signature: `def read_text_chunks(img_path: str) -> dict[str, str]`
- Description: Reads all tEXt chunk information from a PNG file
- Parameters:
  - `img_path` (str): PNG file path
- Returns: A dictionary containing all text chunks
- Usage Example:
  ```python
  from celestialvault.tools.ImageProcessing import read_text_chunks

  chunks = read_text_chunks("output.png")
  print(chunks)  # {'author': 'Alice', 'title': 'Test'}
  ```
- Related: `create_image_with_text_chunk`

### `simulate_rectangle_damage`

- Signature: `def simulate_rectangle_damage(img: Image.Image, x0: int, y0: int, w: int, h: int) -> Image.Image`
- Description: Generates a w x h damaged rectangle (zeroed out) at the specified position on the image
- Parameters:
  - `img` (Image.Image): The original image
  - `x0` (int): x-coordinate of the rectangle's top-left corner
  - `y0` (int): y-coordinate of the rectangle's top-left corner
  - `w` (int): Width of the rectangle
  - `h` (int): Height of the rectangle
- Returns: The damaged image
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import simulate_rectangle_damage

  img = Image.open("photo.png")
  damaged = simulate_rectangle_damage(img, 50, 50, 100, 100)
  damaged.save("damaged.png")
  ```
- Related: `simulate_random_damage`

### `simulate_random_damage`

- Signature: `def simulate_random_damage(img: Image.Image, damage_ratio: float) -> Image.Image`
- Description: Randomly damages a portion of the image's pixels (zeroing them out)
- Parameters:
  - `img` (Image.Image): The original image
  - `damage_ratio` (float): Damage ratio (0~1), representing the proportion of pixels to damage out of the total pixels
- Returns: The damaged image
- Exceptions: `ValueError` (when the image mode is not one of RGBA/RGB/L/P)
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import simulate_random_damage

  img = Image.open("photo.png")
  damaged = simulate_random_damage(img, 0.1)
  ```
- Related: `simulate_rectangle_damage`

### `ensure_capacity`

- Signature: `def ensure_capacity(ref_img: Image.Image, required_bytes: int, *, min_able: bool = True, min_size: int = 1) -> Image.Image`
- Description: Automatically adjusts the image size so that its capacity just matches the storage requirement. It enlarges when capacity is insufficient and shrinks when capacity is excessive
- Parameters:
  - `ref_img` (Image.Image): Reference image
  - `required_bytes` (int): Number of bytes that need to be stored
  - `min_able` (bool): Whether shrinking the image is allowed, defaults to True
  - `min_size` (int): Minimum width/height limit of the image
- Returns: The adjusted image
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import ensure_capacity

  ref = Image.new("RGBA", (100, 100))
  resized = ensure_capacity(ref, 50000)
  print(resized.size)
  ```
- Related: `compare_random_pixels`, `show_diff_heatmap`

### `compare_random_pixels`

- Signature: `def compare_random_pixels(ref_img: Image.Image, enc_img: Image.Image, sample_num: int = 20)`
- Description: Compares the pixel differences between two images at random points, printing the RGB(A) value difference at each point and the overall average difference
- Parameters:
  - `ref_img` (Image.Image): Reference original image
  - `enc_img` (Image.Image): Encoded image
  - `sample_num` (int): Number of randomly sampled pixels, defaults to 20
- Returns: None
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import compare_random_pixels

  ref = Image.open("original.png")
  enc = Image.open("encoded.png")
  compare_random_pixels(ref, enc, sample_num=10)
  ```
- Related: `ensure_capacity`, `celestialvault.tools.TextTools.format_table`

### `show_diff_heatmap`

- Signature: `def show_diff_heatmap(ref_img: Image.Image, enc_img: Image.Image, save_path: str | None = None, show: bool = True)`
- Description: Generates a heatmap of the pixel differences between two images
- Parameters:
  - `ref_img` (Image.Image): Original image
  - `enc_img` (Image.Image): Encoded image
  - `save_path` (str | None): Save path (optional)
  - `show` (bool): Whether to display the result
- Returns: The difference intensity matrix, i.e. the average channel difference value per pixel
- Usage Example:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import show_diff_heatmap

  ref = Image.open("original.png")
  enc = Image.open("encoded.png")
  diff = show_diff_heatmap(ref, enc, save_path="heatmap.png", show=False)
  ```
- Related: `ensure_capacity`
