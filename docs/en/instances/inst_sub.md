# src/celestialvault/instances/inst_sub.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_sub.py`

## Module Description

Provides the text cleaning and file name sanitization utility class `Suber`, containing a variety of predefined regex replacement rules used to clean special characters, handle newlines, replace HTML/Markdown tags, and more.

## Imports

- `regex` (as `re`) - regular expressions (uses the `regex` library instead of the standard `re`, supporting more advanced regex syntax)
- `html.unescape` - HTML entity decoding
- `pathlib.Path` - path operations
- `urllib.parse.unquote` - URL decoding
- `celestialvault.tools.FileOperations.handle_dir_files` - batch file processing
- `celestialvault.tools.TextTools.pro_slash` - slash handling
- `celestialvault.tools.TextTools.safe_open_txt` - safely open text files (with automatic encoding detection)

## Classes

### `Suber`

- Inherits: None
- Description: Text cleaning and file name sanitization utility. It has several built-in groups of regex replacement rules that can perform operations such as removing special characters, normalizing newlines, and handling HTML/Markdown tags on text, as well as cleaning illegal characters from file names.

- Constructor: `__init__(self)` - no parameters.
  - Initializes the following replacement rule lists:
    - `self.both_check_chars` (`str`): Pattern of special characters requiring both-side checking.
    - `self.lookahead_only_chars` (`str`): Pattern of characters requiring only lookahead checking.
    - `self.lookbehind_only_chars` (`str`): Pattern of characters requiring only lookbehind checking.
    - `self.regex_remove_unwanted_newlines` (`list`): Removes unwanted newlines based on lookaround assertions.
    - `self.special_character_removal` (`list`): Removes special characters such as tabs, carriage returns, form feeds, and full-width spaces.
    - `self.newline_handling` (`list`): Pads single newlines into double newlines, limiting consecutive newlines to no more than two.
    - `self.html_md_handling` (`list`): Replaces HTML tags such as `<br>`, `<p>`, and `<code>` with Markdown format.
    - `self.sub_text_list` (`list`): Collection of text replacement rules (`special_character_removal` + `regex_remove_unwanted_newlines` + `newline_handling`).
    - `self.sub_name_list` (`list`): List of file name replacement rules (replacing illegal characters such as colons, slashes, and asterisks).

- Methods:

  #### `clear_book_dir(self, dir_path, execution_mode='thread')`
  - Signature: `clear_book_dir(self, dir_path: Path | str, execution_mode: str = 'thread') -> dict[tuple[str, str], list[Path]]`
  - Description: Calls `handle_dir_files` to batch-clean the text content of all `.txt` files in a folder. The cleaned results are written to the sibling directory of `dir_path`, `<directory name>_re/`, preserving the original directory structure; files with other extensions are copied as-is.
  - Parameters:
    - `dir_path` (`Path | str`): The target folder path.
    - `execution_mode` (`str`): Execution mode, `'thread'`, `'process'`, or `'serial'`, defaults to `'thread'`.
  - Returns: An error dictionary whose keys are `(exception type name, exception message)` and whose values are the lists of file paths that failed processing; an empty dictionary when everything succeeds.

  #### `clear_book(self, book_path, new_path)`
  - Signature: `clear_book(self, book_path: Path, new_path: Path) -> None`
  - Description: Reads and cleans the text content of a single txt file, and saves it to the new path. Uses `safe_open_txt` to automatically detect the encoding when reading the file.
  - Parameters:
    - `book_path` (`Path`): The original file path.
    - `new_path` (`Path`): The target path to save the cleaned content.
  - Raises: `ValueError` - raised when the file cannot be decoded with the detected encoding.

  #### `clear_text(self, text)`
  - Signature: `clear_text(self, text) -> str`
  - Description: Applies all predefined replacement rules (`sub_text_list`) to the text, after first performing slash handling and HTML/URL decoding, and returns the cleaned text.
  - Parameters:
    - `text` (`str`): The raw text to clean.
  - Returns: The cleaned text string (already stripped).

  #### `sub_name(self, name, max_len=100)`
  - Signature: `sub_name(self, name: str, max_len: int = 100) -> str`
  - Description: Cleans illegal characters from a file name and truncates it when it is too long. When longer than `max_len`, it takes the first 2/4 and the last 1/4 and concatenates them, inserting `(omitted)` (the translated form of the original marker) in the middle.
  - Parameters:
    - `name` (`str`): The original file name.
    - `max_len` (`int`): Maximum file name length limit, defaults to `100`.
  - Returns: The cleaned file name.

- Usage Example:

```python
from celestialvault.instances.inst_sub import Suber

suber = Suber()

# 清理文本
raw_text = "Hello\t\tWorld\n\n\n\n这是一段<br>测试文本"
clean_text = suber.clear_text(raw_text)
print(clean_text)

# 清理文件名
raw_name = '文件名：包含/非法*字符?.txt'
safe_name = suber.sub_name(raw_name)
print(safe_name)  # "文件名_包含_非法_字符_txt"

# 批量清理文件夹中的所有 txt 文件
suber.clear_book_dir("./books", execution_mode="thread")
```

- Related: Relies on the `pro_slash` and `safe_open_txt` functions of `celestialvault.tools.TextTools`; relies on the `handle_dir_files` batch file processing function of `celestialvault.tools.FileOperations`.
