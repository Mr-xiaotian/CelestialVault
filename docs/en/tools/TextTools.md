# src/celestialvault/tools/TextTools.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/tools/TextTools.py](../../src/celestialvault/tools/TextTools.py)

## Module Description

Text processing utility module that provides string escape handling, dictionary conversion, string replacement/removal/splitting, language fingerprint analysis, Chinese/valid text detection, CRC32 encoding/decoding, length header encoding/decoding, Base64 encoding/decoding, text compression/decompression, Reed-Solomon error-correcting encoding/decoding, byte padding, automatic file encoding detection, text file merging, character frequency statistics, longest common subsequence, similarity calculation, table formatting, and other features.

## Imports

```python
import base64
import math
import re
import string
import struct
import zlib
from itertools import zip_longest
from pathlib import Path
from pprint import pprint

import charset_normalizer
import reedsolo
from tqdm import tqdm
from wcwidth import wcswidth
```

## Top-level Functions

### `pro_slash`

- Signature: `def pro_slash(input_str: str) -> str`
- Description: Removes redundant escape characters from a string
- Parameters:
  - `input_str` (str): The string to process
- Returns: The string with redundant escape characters removed
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import pro_slash

  result = pro_slash("C:\\\\Users\\\\test")
  print(result)  # "C:\\Users\\test"
  ```
- Related: None

### `str_to_dict`

- Signature: `def str_to_dict(string: str, line_delimiter: str = "\n", key_value_delimiter: str = ":") -> dict[str, str]`
- Description: Converts a string into a dictionary, where each line has the form `key:value`
- Parameters:
  - `string` (str): The string containing key-value pairs, one per line
  - `line_delimiter` (str): The string used to separate lines, defaults to the newline character
  - `key_value_delimiter` (str): The character used to separate keys and values, defaults to the colon
- Returns: The converted dictionary
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import str_to_dict

  text = "name:Alice\nage:30\ncity:Beijing"
  d = str_to_dict(text)
  print(d)  # {'name': 'Alice', 'age': '30', 'city': 'Beijing'}
  ```
- Related: None

### `str_removes`

- Signature: `def str_removes(strs: str, _remove: str) -> str`
- Description: Removes the specified substring from a string
- Parameters:
  - `strs` (str): The original string
  - `_remove` (str): The substring to remove
- Returns: A new string after removing the specified substring
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import str_removes

  print(str_removes("hello world", " world"))  # "hello"
  ```
- Related: `str_replaces`

### `str_replaces`

- Signature: `def str_replaces(strs: str, replace_list: list[tuple[str, str]]) -> str`
- Description: Sequentially replaces the specified substrings in a string
- Parameters:
  - `strs` (str): The original string
  - `replace_list` (list[tuple[str, str]]): List of substrings to replace
- Returns: A new string after replacing the specified substrings
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import str_replaces

  result = str_replaces("hello world", [("hello", "hi"), ("world", "python")])
  print(result)  # "hi python"
  ```
- Related: `str_removes`

### `iprint`

- Signature: `def iprint(obj: list | dict, start="", end="")`
- Description: Chooses how to print based on the size of the object. If the length is less than 16, the entire object is printed; otherwise only the first 10 and last 5 elements are printed
- Parameters:
  - `obj` (list | dict): The object to print
  - `start` (str): Print prefix
  - `end` (str): Print suffix
- Returns: None
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import iprint

  iprint(list(range(100)))
  ```
- Related: None

### `string_split`

- Signature: `def string_split(string: str, split_str: str = "\n") -> list[str]`
- Description: Splits a string by the specified delimiter and returns a list of non-empty substrings
- Parameters:
  - `string` (str): The string to split
  - `split_str` (str): The delimiter, defaults to the newline character
- Returns: The list of non-empty substrings after splitting
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import string_split

  parts = string_split("a\n\nb\nc")
  print(parts)  # ['a', 'b', 'c']
  ```
- Related: None

### `calculate_valid_chinese_text`

- Signature: `def calculate_valid_chinese_text(text: str) -> float`
- Description: Calculates the proportion of Chinese characters (including Chinese punctuation and digits/letters) in the text
- Parameters:
  - `text` (str): The text to analyze
- Returns: The proportion of Chinese characters out of the total character count
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import calculate_valid_chinese_text

  ratio = calculate_valid_chinese_text("你好，世界 hello")
  print(f"{ratio:.2%}")
  ```
- Related: `is_valid_chinese_text`

### `calculate_valid_text`

- Signature: `def calculate_valid_text(text: str) -> float`
- Description: Calculates the proportion of valid characters (Chinese, English, digits, and common punctuation) in the text
- Parameters:
  - `text` (str): The text to analyze
- Returns: The proportion of valid characters out of the total character count
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import calculate_valid_text

  ratio = calculate_valid_text("Hello, World! 你好世界")
  ```
- Related: `is_valid_text`, `safe_open_txt`

### `is_valid_chinese_text`

- Signature: `def is_valid_chinese_text(text: str, threshold: float = 0.8) -> bool`
- Description: Determines whether the text is valid Chinese text, i.e. whether the proportion of Chinese characters exceeds the threshold
- Parameters:
  - `text` (str): The text to evaluate
  - `threshold` (float): Threshold for the proportion of valid characters, defaults to 0.8
- Returns: Returns True if the proportion of Chinese characters exceeds the threshold
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import is_valid_chinese_text

  print(is_valid_chinese_text("这是一段纯中文文本"))  # True
  ```
- Related: `calculate_valid_chinese_text`

### `is_valid_text`

- Signature: `def is_valid_text(text: str, threshold: float = 0.8) -> bool`
- Description: Determines whether the text is valid text, i.e. whether the proportion of valid characters exceeds the threshold
- Parameters:
  - `text` (str): The text to evaluate
  - `threshold` (float): Threshold for the proportion of valid characters, defaults to 0.8
- Returns: Returns True if the proportion of valid characters exceeds the threshold
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import is_valid_text

  print(is_valid_text("Hello World"))  # True
  ```
- Related: `calculate_valid_text`, `safe_open_txt`

### `crc_encode_text`

- Signature: `def crc_encode_text(actual_text: str) -> str`
- Description: Prepends a 4-byte CRC32 checksum to the text
- Parameters:
  - `actual_text` (str): The original text
- Returns: The text with the CRC32 checksum prepended
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import crc_encode_text, crc_decode_text

  encoded = crc_encode_text("Hello")
  original = crc_decode_text(encoded)
  ```
- Related: `crc_decode_text`

### `crc_decode_text`

- Signature: `def crc_decode_text(crc_text: str) -> str`
- Description: Extracts and verifies the CRC32 checksum from the text, returning the original text
- Parameters:
  - `crc_text` (str): Text with a CRC32 checksum prefix
- Returns: The original text after successful verification
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import crc_decode_text

  original = crc_decode_text(encoded_text)
  ```
- Related: `crc_encode_text`

### `crc_encode_bytes`

- Signature: `def crc_encode_bytes(data: bytes) -> bytes`
- Description: Appends a 4-byte big-endian CRC32 to the byte string
- Parameters:
  - `data` (bytes): The original byte string
- Returns: The byte string with the CRC32 checksum prepended
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import crc_encode_bytes, crc_decode_bytes

  encoded = crc_encode_bytes(b"hello")
  original = crc_decode_bytes(encoded)
  ```
- Related: `crc_decode_bytes`

### `crc_decode_bytes`

- Signature: `def crc_decode_bytes(crc_data: bytes) -> bytes`
- Description: Separates and verifies the leading CRC32, returning the original bytes
- Parameters:
  - `crc_data` (bytes): The byte string with the CRC32 prefix
- Returns: The original byte string after successful verification
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import crc_decode_bytes

  original = crc_decode_bytes(encoded_bytes)
  ```
- Related: `crc_encode_bytes`

### `add_length_header_to_text`

- Signature: `def add_length_header_to_text(text: str) -> str`
- Description: Prepends a 4-byte length header (UTF-8 byte length) to the text; the header is decoded with latin1 to ensure lossless preservation of binary data
- Parameters:
  - `text` (str): The original text
- Returns: The text with the 4-byte length header
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import add_length_header_to_text, restore_text_from_length_header

  with_header = add_length_header_to_text("Hello")
  original = restore_text_from_length_header(with_header)
  ```
- Related: `restore_text_from_length_header`

### `restore_text_from_length_header`

- Signature: `def restore_text_from_length_header(data: str) -> str`
- Description: Restores the original UTF-8 text from text with a length header
- Parameters:
  - `data` (str): The text with the 4-byte length header
- Returns: The restored original UTF-8 text
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import restore_text_from_length_header

  original = restore_text_from_length_header(data_with_header)
  ```
- Related: `add_length_header_to_text`

### `add_length_header_to_bytes`

- Signature: `def add_length_header_to_bytes(raw: bytes) -> bytes`
- Description: Adds a 4-byte length header (big-endian) to the bytes
- Parameters:
  - `raw` (bytes): The original byte string
- Returns: The byte string with the 4-byte length header
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import add_length_header_to_bytes, restore_bytes_from_length_header

  with_header = add_length_header_to_bytes(b"hello")
  original = restore_bytes_from_length_header(with_header)
  ```
- Related: `restore_bytes_from_length_header`

### `restore_bytes_from_length_header`

- Signature: `def restore_bytes_from_length_header(data: bytes) -> bytes`
- Description: Restores the original bytes from a byte string with a length header
- Parameters:
  - `data` (bytes): The byte string with the 4-byte length header
- Returns: The restored original byte string
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import restore_bytes_from_length_header

  original = restore_bytes_from_length_header(data_with_header)
  ```
- Related: `add_length_header_to_bytes`

### `encode_bytes_to_base64`

- Signature: `def encode_bytes_to_base64(data: bytes) -> str`
- Description: Encodes a byte string into Base64 text and prepends a 4-byte length header (the real binary length)
- Parameters:
  - `data` (bytes): The original byte string
- Returns: The Base64-encoded UTF-8 text
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import encode_bytes_to_base64, decode_bytes_from_base64

  encoded = encode_bytes_to_base64(b"hello world")
  original = decode_bytes_from_base64(encoded)
  ```
- Related: `decode_bytes_from_base64`

### `decode_bytes_from_base64`

- Signature: `def decode_bytes_from_base64(text: str) -> bytes`
- Description: Decodes Base64 text into a byte string, parses the first 4-byte length header, and extracts the real data
- Parameters:
  - `text` (str): The Base64-encoded text
- Returns: The decoded original byte string
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import decode_bytes_from_base64

  original = decode_bytes_from_base64(encoded_text)
  ```
- Related: `encode_bytes_to_base64`

### `compress_text_to_bytes`

- Signature: `def compress_text_to_bytes(text: str) -> bytes`
- Description: Compresses text and returns a byte stream, with the first 4 bytes storing the real compressed length
- Parameters:
  - `text` (str): The text to compress
- Returns: The compressed byte stream with a 4-byte length header
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import compress_text_to_bytes, decompress_text_from_bytes

  compressed = compress_text_to_bytes("Hello " * 1000)
  original = decompress_text_from_bytes(compressed)
  ```
- Related: `decompress_text_from_bytes`, `compress_to_base64`

### `decompress_text_from_bytes`

- Signature: `def decompress_text_from_bytes(compressed_data: bytes) -> str`
- Description: Decompresses text from a byte stream, using the first 4-byte length header to extract the real compressed data
- Parameters:
  - `compressed_data` (bytes): The compressed byte stream with a 4-byte length header
- Returns: The decompressed original text
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import decompress_text_from_bytes

  text = decompress_text_from_bytes(compressed_data)
  ```
- Related: `compress_text_to_bytes`, `decode_from_base64`

### `rs_encode`

- Signature: `def rs_encode(data: bytes, nsym: int) -> bytes`
- Description: Performs Reed-Solomon encoding on the data, automatically chunking it to satisfy the GF(256) length limit
- Parameters:
  - `data` (bytes): The original byte data
  - `nsym` (int): Total number of redundancy bytes (must be >= 1)
- Returns: The encoded byte string
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import rs_encode, rs_decode

  encoded = rs_encode(b"important data", nsym=10)
  decoded = rs_decode(encoded, nsym=10)
  ```
- Related: `rs_decode`

### `rs_decode`

- Signature: `def rs_decode(encoded: bytes, nsym: int) -> bytes`
- Description: Decodes Reed-Solomon encoded data generated by rs_encode, restoring the original data
- Parameters:
  - `encoded` (bytes): The encoded data generated by rs_encode
  - `nsym` (int): Total number of redundancy bytes (must be >= 1)
- Returns: The decoded original byte data
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import rs_decode

  original = rs_decode(encoded_data, nsym=10)
  ```
- Related: `rs_encode`

### `pad_bytes`

- Signature: `def pad_bytes(data: bytes, target_len: int) -> bytes`
- Description: Prepends a 4-byte length header to data and pads it with repeating 0xEC, 0x11 up to target_len
- Parameters:
  - `data` (bytes): The original byte data
  - `target_len` (int): Target total length (including the 4-byte header)
- Returns: The padded byte string
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import pad_bytes, unpad_bytes

  padded = pad_bytes(b"hello", 100)
  original = unpad_bytes(padded)
  ```
- Related: `unpad_bytes`

### `unpad_bytes`

- Signature: `def unpad_bytes(data: bytes) -> bytes`
- Description: Removes the padding and restores the original data according to the header
- Parameters:
  - `data` (bytes): The byte string with the 4-byte length header and padding
- Returns: The restored original byte data
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import unpad_bytes

  original = unpad_bytes(padded_data)
  ```
- Related: `pad_bytes`

### `pad_to_align`

- Signature: `def pad_to_align(data: bytes, align: int) -> bytes`
- Description: Pads the byte stream up to a multiple of align using repeating 0xEC, 0x11 padding
- Parameters:
  - `data` (bytes): The original byte stream
  - `align` (int): Alignment target (in bytes)
- Returns: The padded byte stream
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import pad_to_align

  aligned = pad_to_align(b"hello", 8)
  print(len(aligned))  # 8
  ```
- Related: `compress_to_base64`

### `compress_to_base64`

- Signature: `def compress_to_base64(text: str) -> str`
- Description: Compresses text and converts it to Base64 encoding, with a length that is a multiple of 4
- Parameters:
  - `text` (str): The text to compress and convert to Base64
- Returns: The compressed string converted to Base64
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import compress_to_base64, decode_from_base64

  b64 = compress_to_base64("Hello World " * 100)
  original = decode_from_base64(b64)
  ```
- Related: `decode_from_base64`, `compress_text_to_bytes`, `pad_to_align`

### `decode_from_base64`

- Signature: `def decode_from_base64(base64_text: str) -> str`
- Description: Decodes Base64 encoding and decompresses the text
- Parameters:
  - `base64_text` (str): The Base64-encoded compressed text
- Returns: The decompressed original text
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import decode_from_base64

  original = decode_from_base64(base64_text)
  ```
- Related: `compress_to_base64`, `decompress_text_from_bytes`

### `safe_open_txt`

- Signature: `def safe_open_txt(file_path: str | Path) -> str`
- Description: Tries to open a text file using multiple encodings and returns the decoded text. It detects the encoding automatically, trying the charset-normalizer result, GB18030, Big5, UTF-8, UTF-16, and Latin-1 in order
- Parameters:
  - `file_path` (str | Path): File path
- Returns: The decoded text content
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import safe_open_txt

  text = safe_open_txt("chinese_text.txt")
  print(text[:100])
  ```
- Related: `is_valid_text`

### `combine_txt_files`

- Signature: `def combine_txt_files(source_dir: str | Path, target_file: str | Path)`
- Description: Merges all `.txt` and `.md` files in the first level of the specified folder into a new text file, sorted by the number extracted from each file name; a `== filename ==` heading line is written before the content of each file, and files are separated by blank lines. Files whose names contain no number are treated as infinity and placed last
- Parameters:
  - `source_dir` (str | Path): Path of the folder containing txt/md files
  - `target_file` (str | Path): Path of the merged file (written as UTF-8)
- Returns: None
- Exceptions: `ValueError` (when `source_dir` is not a directory or contains no txt/md files)
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import combine_txt_files

  combine_txt_files("chapters/", "combined_book.txt")
  ```
- Related: None

### `character_ratio`

- Signature: `def character_ratio(target_str: str) -> dict[str, float]`
- Description: Counts the occurrence ratio of each character in a string
- Parameters:
  - `target_str` (str): The target string
- Returns: A dictionary of each character and its occurrence ratio
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import character_ratio

  ratio = character_ratio("hello world")
  print(ratio)  # {'h': 0.09, 'e': 0.09, 'l': 0.27, ...}
  ```
- Related: `celestialvault.tools.NumberUtils.digit_frequency`

### `get_lcs`

- Signature: `def get_lcs(str1: str, str2: str) -> list[str]`
- Description: Finds the longest common subsequence of two strings and returns it grouped by consecutive segments. The empty string "" represents a non-matching gap
- Parameters:
  - `str1` (str): The first string
  - `str2` (str): The second string
- Returns: A list of segments of the longest common subsequence
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import get_lcs

  parts = get_lcs("abcde", "ace")
  print(parts)  # ['a', '', 'c', '', 'e']
  ```
- Related: `calculate_similarity`

### `calculate_similarity`

- Signature: `def calculate_similarity(str1: str, str2: str, lcs_parts: list[str] | None = None) -> float`
- Description: Calculates the similarity of two strings
- Parameters:
  - `str1` (str): The first string
  - `str2` (str): The second string
  - `lcs_parts` (list[str] | None): List of character parts of the longest common subsequence, optional
- Returns: Similarity, ranging from 0 to 1
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import calculate_similarity

  sim = calculate_similarity("hello world", "hello python")
  print(f"相似度: {sim:.2%}")
  ```
- Related: `get_lcs`

### `find_nth_occurrence`

- Signature: `def find_nth_occurrence(target_str: str, similar_str: str, occurrence: int) -> tuple`
- Description: Finds the position of the nth occurrence of a substring in the target string
- Parameters:
  - `target_str` (str): The target string
  - `similar_str` (str): The substring to find
  - `occurrence` (int): Which occurrence to find (counting from 1)
- Returns: (start index, end index), or (-1, -1) if it does not exist
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import find_nth_occurrence

  pos = find_nth_occurrence("abcabcabc", "abc", 2)
  print(pos)  # (3, 6)
  ```
- Related: None

### `format_table`

- Signature: `def format_table(data: list[list[object]], column_names: list[str] | None = None, row_names: list[str] | None = None, index_header: str = "#", fill_value: str = "N/A", align: str = "left") -> str`
- Description: Formats and generates an aligned table string
- Parameters:
  - `data` (list[list[object]]): Table data, a two-dimensional list
  - `column_names` (list[str] | None): Custom column names, defaults to Excel-style column names
  - `row_names` (list[str] | None): Custom row numbers, defaults to numeric indices
  - `index_header` (str): The name in the top-left corner, defaults to "#"
  - `fill_value` (str): Fill value for empty cells, defaults to "N/A"
  - `align` (str): Alignment, options are "left", "right", "center"
- Returns: The formatted table string
- Usage Example:
  ```python
  from celestialvault.tools.TextTools import format_table

  data = [["Alice", 90, "A"], ["Bob", 85, "B"]]
  table = format_table(data, column_names=["Name", "Score", "Grade"])
  print(table)
  ```
- Related: called by `celestialvault.tools.FileOperations.duplicate_report`, `celestialvault.tools.ImageProcessing.compare_random_pixels`

## Exception Conventions

All validation functions uniformly raise `ValueError` when the data is invalid:

| Function | Trigger Condition |
|------|---------|
| `crc_decode_text` / `crc_decode_bytes` | Checksum mismatch; `crc_decode_bytes` additionally requires at least 4 bytes |
| `restore_text_from_length_header` / `restore_bytes_from_length_header` | Fewer than 4 bytes, or the data length is less than declared by the length header |
| `decode_bytes_from_base64` | Fewer than 4 bytes after decoding, or the length header does not match the data |
| `decompress_text_from_bytes` | Fewer than 4 bytes, or the length header declares more than the data length; if the zlib data is corrupted, `zlib.error` is raised |
| `rs_encode` / `rs_decode` | `nsym < 1`; `rs_decode` also raises when `len(encoded) < nsym`, and when error correction fails, `reedsolo` raises its own exception |
| `pad_bytes` | `target_len` is less than `len(data) + 4` |
| `unpad_bytes` | Fewer than 4 bytes, or the length header declaration does not match the actual length |
| `safe_open_txt` | None of the candidate encodings can decode valid text |

> `calculate_valid_chinese_text` / `calculate_valid_text` use `len(text)` directly as the divisor, so passing an empty string triggers `ZeroDivisionError`; the same applies to `character_ratio`.

