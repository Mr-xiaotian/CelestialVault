# src/celestialvault/tools/TextTools.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/tools/TextTools.py](../../src/celestialvault/tools/TextTools.py)

## モジュール説明

テキスト処理ツールモジュールです。文字列のエスケープ処理、辞書への変換、文字列の置換／削除／分割、言語フィンガープリント分析、中国語／有効テキストの検出、CRC32 のエンコードとデコード、長さヘッダのエンコードとデコード、Base64 のエンコードとデコード、テキストの圧縮／解凍、Reed-Solomon 誤り訂正のエンコードとデコード、バイトのパディング、ファイルエンコーディングの自動検出、テキストファイルの結合、文字頻度の統計、最長共通部分列、類似度計算、表のフォーマットなどの機能を提供します。

## 依存関係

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

## トップレベル関数

### `pro_slash`

- シグネチャ: `def pro_slash(input_str: str) -> str`
- 説明: 文字列中の余分なエスケープ文字を削除します
- 引数:
  - `input_str` (str): 処理する文字列
- 戻り値: 余分なエスケープ文字を削除した後の文字列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import pro_slash

  result = pro_slash("C:\\\\Users\\\\test")
  print(result)  # "C:\\Users\\test"
  ```
- 関連: なし

### `str_to_dict`

- シグネチャ: `def str_to_dict(string: str, line_delimiter: str = "\n", key_value_delimiter: str = ":") -> dict[str, str]`
- 説明: 文字列を辞書に変換します。各行の形式は `key:value` です
- 引数:
  - `string` (str): キーと値のペアを含む文字列。1 行につき 1 組のキーと値のペアです
  - `line_delimiter` (str): 行を区切る文字列。既定値は改行文字です
  - `key_value_delimiter` (str): キーと値を区切る文字。既定値はコロンです
- 戻り値: 変換後の辞書
- 使用例:
  ```python
  from celestialvault.tools.TextTools import str_to_dict

  text = "name:Alice\nage:30\ncity:Beijing"
  d = str_to_dict(text)
  print(d)  # {'name': 'Alice', 'age': '30', 'city': 'Beijing'}
  ```
- 関連: なし

### `str_removes`

- シグネチャ: `def str_removes(strs: str, _remove: str) -> str`
- 説明: 文字列から指定した部分文字列を削除します
- 引数:
  - `strs` (str): 元の文字列
  - `_remove` (str): 削除する部分文字列
- 戻り値: 指定した部分文字列を削除した後の新しい文字列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import str_removes

  print(str_removes("hello world", " world"))  # "hello"
  ```
- 関連: `str_replaces`

### `str_replaces`

- シグネチャ: `def str_replaces(strs: str, replace_list: list[tuple[str, str]]) -> str`
- 説明: 文字列中の指定した部分文字列を順番に置換します
- 引数:
  - `strs` (str): 元の文字列
  - `replace_list` (list[tuple[str, str]]): 置換する部分文字列のリスト
- 戻り値: 指定した部分文字列を置換した後の新しい文字列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import str_replaces

  result = str_replaces("hello world", [("hello", "hi"), ("world", "python")])
  print(result)  # "hi python"
  ```
- 関連: `str_removes`

### `iprint`

- シグネチャ: `def iprint(obj: list | dict, start="", end="")`
- 説明: オブジェクトのサイズに応じて出力方法を選択します。長さが 16 未満の場合はオブジェクト全体を出力し、そうでない場合は先頭 10 個と末尾 5 個の要素のみを出力します
- 引数:
  - `obj` (list | dict): 出力するオブジェクト
  - `start` (str): 出力の接頭辞
  - `end` (str): 出力の接尾辞
- 戻り値: なし
- 使用例:
  ```python
  from celestialvault.tools.TextTools import iprint

  iprint(list(range(100)))
  ```
- 関連: なし

### `string_split`

- シグネチャ: `def string_split(string: str, split_str: str = "\n") -> list[str]`
- 説明: 文字列を指定した区切り文字で分割し、空でない部分文字列のリストを返します
- 引数:
  - `string` (str): 分割する文字列
  - `split_str` (str): 区切り文字。既定値は改行文字です
- 戻り値: 分割後の空でない部分文字列のリスト
- 使用例:
  ```python
  from celestialvault.tools.TextTools import string_split

  parts = string_split("a\n\nb\nc")
  print(parts)  # ['a', 'b', 'c']
  ```
- 関連: なし

### `calculate_valid_chinese_text`

- シグネチャ: `def calculate_valid_chinese_text(text: str) -> float`
- 説明: テキスト中の中国語文字（中国語の句読点および数字・英字を含む）の割合を計算します
- 引数:
  - `text` (str): 分析するテキスト
- 戻り値: 中国語文字が全文字数に占める割合
- 使用例:
  ```python
  from celestialvault.tools.TextTools import calculate_valid_chinese_text

  ratio = calculate_valid_chinese_text("你好，世界 hello")
  print(f"{ratio:.2%}")
  ```
- 関連: `is_valid_chinese_text`

### `calculate_valid_text`

- シグネチャ: `def calculate_valid_text(text: str) -> float`
- 説明: テキスト中の有効な文字（中国語、英語、数字および一般的な句読点）の割合を計算します
- 引数:
  - `text` (str): 分析するテキスト
- 戻り値: 有効な文字が全文字数に占める割合
- 使用例:
  ```python
  from celestialvault.tools.TextTools import calculate_valid_text

  ratio = calculate_valid_text("Hello, World! 你好世界")
  ```
- 関連: `is_valid_text`, `safe_open_txt`

### `is_valid_chinese_text`

- シグネチャ: `def is_valid_chinese_text(text: str, threshold: float = 0.8) -> bool`
- 説明: テキストが有効な中国語テキストであるかどうか、すなわち中国語文字の割合がしきい値を超えているかどうかを判定します
- 引数:
  - `text` (str): 判定するテキスト
  - `threshold` (float): 有効文字割合のしきい値。既定値は 0.8
- 戻り値: 中国語文字の割合がしきい値を超えていれば True
- 使用例:
  ```python
  from celestialvault.tools.TextTools import is_valid_chinese_text

  print(is_valid_chinese_text("这是一段纯中文文本"))  # True
  ```
- 関連: `calculate_valid_chinese_text`

### `is_valid_text`

- シグネチャ: `def is_valid_text(text: str, threshold: float = 0.8) -> bool`
- 説明: テキストが有効なテキストであるかどうか、すなわち有効文字の割合がしきい値を超えているかどうかを判定します
- 引数:
  - `text` (str): 判定するテキスト
  - `threshold` (float): 有効文字割合のしきい値。既定値は 0.8
- 戻り値: 有効文字の割合がしきい値を超えていれば True
- 使用例:
  ```python
  from celestialvault.tools.TextTools import is_valid_text

  print(is_valid_text("Hello World"))  # True
  ```
- 関連: `calculate_valid_text`, `safe_open_txt`

### `crc_encode_text`

- シグネチャ: `def crc_encode_text(actual_text: str) -> str`
- 説明: テキストの先頭に 4 バイトの CRC32 チェックサムを追加します
- 引数:
  - `actual_text` (str): 元のテキスト
- 戻り値: 先頭に CRC32 チェックサムを付加したテキスト
- 使用例:
  ```python
  from celestialvault.tools.TextTools import crc_encode_text, crc_decode_text

  encoded = crc_encode_text("Hello")
  original = crc_decode_text(encoded)
  ```
- 関連: `crc_decode_text`

### `crc_decode_text`

- シグネチャ: `def crc_decode_text(crc_text: str) -> str`
- 説明: テキストから CRC32 チェックサムを抽出して検証し、元のテキストを返します
- 引数:
  - `crc_text` (str): CRC32 チェックサムの接頭辞が付いたテキスト
- 戻り値: 検証に合格した元のテキスト
- 使用例:
  ```python
  from celestialvault.tools.TextTools import crc_decode_text

  original = crc_decode_text(encoded_text)
  ```
- 関連: `crc_encode_text`

### `crc_encode_bytes`

- シグネチャ: `def crc_encode_bytes(data: bytes) -> bytes`
- 説明: バイト列の先頭に 4 バイトのビッグエンディアン CRC32 を付加します
- 引数:
  - `data` (bytes): 元のバイト列
- 戻り値: 先頭に CRC32 チェックサムを付加したバイト列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import crc_encode_bytes, crc_decode_bytes

  encoded = crc_encode_bytes(b"hello")
  original = crc_decode_bytes(encoded)
  ```
- 関連: `crc_decode_bytes`

### `crc_decode_bytes`

- シグネチャ: `def crc_decode_bytes(crc_data: bytes) -> bytes`
- 説明: 先頭の CRC32 を分離して検証し、元のバイト列を返します
- 引数:
  - `crc_data` (bytes): CRC32 の接頭辞が付いたバイト列
- 戻り値: 検証に合格した元のバイト列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import crc_decode_bytes

  original = crc_decode_bytes(encoded_bytes)
  ```
- 関連: `crc_encode_bytes`

### `add_length_header_to_text`

- シグネチャ: `def add_length_header_to_text(text: str) -> str`
- 説明: テキストの先頭に 4 バイトの長さヘッダ（UTF-8 バイト長）を追加します。ヘッダは latin1 でデコードすることで、バイナリを損失なく保持します
- 引数:
  - `text` (str): 元のテキスト
- 戻り値: 4 バイトの長さヘッダが付いたテキスト
- 使用例:
  ```python
  from celestialvault.tools.TextTools import add_length_header_to_text, restore_text_from_length_header

  with_header = add_length_header_to_text("Hello")
  original = restore_text_from_length_header(with_header)
  ```
- 関連: `restore_text_from_length_header`

### `restore_text_from_length_header`

- シグネチャ: `def restore_text_from_length_header(data: str) -> str`
- 説明: 長さヘッダ付きのテキストから元の UTF-8 テキストを復元します
- 引数:
  - `data` (str): 4 バイトの長さヘッダが付いたテキスト
- 戻り値: 復元された元の UTF-8 テキスト
- 使用例:
  ```python
  from celestialvault.tools.TextTools import restore_text_from_length_header

  original = restore_text_from_length_header(data_with_header)
  ```
- 関連: `add_length_header_to_text`

### `add_length_header_to_bytes`

- シグネチャ: `def add_length_header_to_bytes(raw: bytes) -> bytes`
- 説明: bytes に 4 バイトの長さヘッダ（ビッグエンディアン）を付加します
- 引数:
  - `raw` (bytes): 元のバイト列
- 戻り値: 4 バイトの長さヘッダが付いたバイト列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import add_length_header_to_bytes, restore_bytes_from_length_header

  with_header = add_length_header_to_bytes(b"hello")
  original = restore_bytes_from_length_header(with_header)
  ```
- 関連: `restore_bytes_from_length_header`

### `restore_bytes_from_length_header`

- シグネチャ: `def restore_bytes_from_length_header(data: bytes) -> bytes`
- 説明: 長さヘッダ付きのバイト列から元の bytes を復元します
- 引数:
  - `data` (bytes): 4 バイトの長さヘッダが付いたバイト列
- 戻り値: 復元された元のバイト列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import restore_bytes_from_length_header

  original = restore_bytes_from_length_header(data_with_header)
  ```
- 関連: `add_length_header_to_bytes`

### `encode_bytes_to_base64`

- シグネチャ: `def encode_bytes_to_base64(data: bytes) -> str`
- 説明: バイト列を Base64 テキストにエンコードし、先頭に 4 バイトの長さヘッダ（実際のバイナリ長）を付加します
- 引数:
  - `data` (bytes): 元のバイト列
- 戻り値: Base64 エンコード後の UTF-8 テキスト
- 使用例:
  ```python
  from celestialvault.tools.TextTools import encode_bytes_to_base64, decode_bytes_from_base64

  encoded = encode_bytes_to_base64(b"hello world")
  original = decode_bytes_from_base64(encoded)
  ```
- 関連: `decode_bytes_from_base64`

### `decode_bytes_from_base64`

- シグネチャ: `def decode_bytes_from_base64(text: str) -> bytes`
- 説明: Base64 テキストからバイト列にデコードし、先頭 4 バイトの長さヘッダを解析して実際のデータを切り出します
- 引数:
  - `text` (str): Base64 エンコードされたテキスト
- 戻り値: デコード後の元のバイト列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import decode_bytes_from_base64

  original = decode_bytes_from_base64(encoded_text)
  ```
- 関連: `encode_bytes_to_base64`

### `compress_text_to_bytes`

- シグネチャ: `def compress_text_to_bytes(text: str) -> bytes`
- 説明: テキストを圧縮してバイトストリームを返します。先頭 4 バイトに実際の圧縮長を格納します
- 引数:
  - `text` (str): 圧縮するテキスト
- 戻り値: 4 バイトの長さヘッダが付いた圧縮バイトストリーム
- 使用例:
  ```python
  from celestialvault.tools.TextTools import compress_text_to_bytes, decompress_text_from_bytes

  compressed = compress_text_to_bytes("Hello " * 1000)
  original = decompress_text_from_bytes(compressed)
  ```
- 関連: `decompress_text_from_bytes`, `compress_to_base64`

### `decompress_text_from_bytes`

- シグネチャ: `def decompress_text_from_bytes(compressed_data: bytes) -> str`
- 説明: バイトストリームからテキストを解凍します。先頭 4 バイトの長さヘッダを利用して実際の圧縮データを切り出します
- 引数:
  - `compressed_data` (bytes): 4 バイトの長さヘッダが付いた圧縮バイトストリーム
- 戻り値: 解凍後の元のテキスト
- 使用例:
  ```python
  from celestialvault.tools.TextTools import decompress_text_from_bytes

  text = decompress_text_from_bytes(compressed_data)
  ```
- 関連: `compress_text_to_bytes`, `decode_from_base64`

### `rs_encode`

- シグネチャ: `def rs_encode(data: bytes, nsym: int) -> bytes`
- 説明: データに Reed-Solomon エンコードを施します。GF(256) の長さ制限を満たすよう自動的に分割します
- 引数:
  - `data` (bytes): 元のバイトデータ
  - `nsym` (int): 冗長バイトの総数（1 以上である必要があります）
- 戻り値: エンコード後のバイト列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import rs_encode, rs_decode

  encoded = rs_encode(b"important data", nsym=10)
  decoded = rs_decode(encoded, nsym=10)
  ```
- 関連: `rs_decode`

### `rs_decode`

- シグネチャ: `def rs_decode(encoded: bytes, nsym: int) -> bytes`
- 説明: rs_encode が生成した Reed-Solomon エンコードデータをデコードし、元のデータを復元します
- 引数:
  - `encoded` (bytes): rs_encode が生成したエンコードデータ
  - `nsym` (int): 冗長バイトの総数（1 以上である必要があります）
- 戻り値: デコード後の元のバイトデータ
- 使用例:
  ```python
  from celestialvault.tools.TextTools import rs_decode

  original = rs_decode(encoded_data, nsym=10)
  ```
- 関連: `rs_encode`

### `pad_bytes`

- シグネチャ: `def pad_bytes(data: bytes, target_len: int) -> bytes`
- 説明: data の先頭に 4 バイトの長さヘッダを追加し、0xEC, 0x11 を繰り返して target_len までパディングします
- 引数:
  - `data` (bytes): 元のバイトデータ
  - `target_len` (int): 目標とする合計長（4 バイトのヘッダを含みます）
- 戻り値: パディング後のバイト列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import pad_bytes, unpad_bytes

  padded = pad_bytes(b"hello", 100)
  original = unpad_bytes(padded)
  ```
- 関連: `unpad_bytes`

### `unpad_bytes`

- シグネチャ: `def unpad_bytes(data: bytes) -> bytes`
- 説明: パディングを取り除き、ヘッダに基づいて元のデータを復元します
- 引数:
  - `data` (bytes): 4 バイトの長さヘッダとパディングが付いたバイト列
- 戻り値: 復元された元のバイトデータ
- 使用例:
  ```python
  from celestialvault.tools.TextTools import unpad_bytes

  original = unpad_bytes(padded_data)
  ```
- 関連: `pad_bytes`

### `pad_to_align`

- シグネチャ: `def pad_to_align(data: bytes, align: int) -> bytes`
- 説明: バイトストリームを align の倍数までパディングします。0xEC, 0x11 を繰り返して埋めます
- 引数:
  - `data` (bytes): 元のバイトストリーム
  - `align` (int): 整列の目標（バイト数）
- 戻り値: パディング後のバイトストリーム
- 使用例:
  ```python
  from celestialvault.tools.TextTools import pad_to_align

  aligned = pad_to_align(b"hello", 8)
  print(len(aligned))  # 8
  ```
- 関連: `compress_to_base64`

### `compress_to_base64`

- シグネチャ: `def compress_to_base64(text: str) -> str`
- 説明: テキストを圧縮して Base64 エンコードに変換します。長さは 4 の倍数になります
- 引数:
  - `text` (str): 圧縮して Base64 に変換するテキスト
- 戻り値: 圧縮後に Base64 へ変換した文字列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import compress_to_base64, decode_from_base64

  b64 = compress_to_base64("Hello World " * 100)
  original = decode_from_base64(b64)
  ```
- 関連: `decode_from_base64`, `compress_text_to_bytes`, `pad_to_align`

### `decode_from_base64`

- シグネチャ: `def decode_from_base64(base64_text: str) -> str`
- 説明: Base64 エンコードからデコードしてテキストを解凍します
- 引数:
  - `base64_text` (str): Base64 エンコードされた圧縮テキスト
- 戻り値: 解凍後の元のテキスト
- 使用例:
  ```python
  from celestialvault.tools.TextTools import decode_from_base64

  original = decode_from_base64(base64_text)
  ```
- 関連: `compress_to_base64`, `decompress_text_from_bytes`

### `safe_open_txt`

- シグネチャ: `def safe_open_txt(file_path: str | Path) -> str`
- 説明: 複数のエンコーディングを順に試してテキストファイルを開き、デコード後のテキストを返します。エンコーディングを自動検出し、charset-normalizer の検出結果、GB18030、Big5、UTF-8、UTF-16、Latin-1 の順に試します
- 引数:
  - `file_path` (str | Path): ファイルのパス
- 戻り値: デコード後のテキスト内容
- 使用例:
  ```python
  from celestialvault.tools.TextTools import safe_open_txt

  text = safe_open_txt("chinese_text.txt")
  print(text[:100])
  ```
- 関連: `is_valid_text`

### `combine_txt_files`

- シグネチャ: `def combine_txt_files(source_dir: str | Path, target_file: str | Path)`
- 説明: 指定したフォルダの第一階層にあるすべての `.txt` と `.md` ファイルを、ファイル名から抽出した数字でソートして 1 つの新しいテキストファイルに結合します。各ファイルの内容の前には `== ファイル名 ==` という見出し行を書き込み、ファイル同士は空行で区切ります。ファイル名に数字がないものは無限大とみなして最後に配置します
- 引数:
  - `source_dir` (str | Path): txt/md ファイルを含むフォルダのパス
  - `target_file` (str | Path): 結合後のファイルパス（UTF-8 で書き込みます）
- 戻り値: なし
- 例外: `ValueError`（`source_dir` がディレクトリでない場合、またはその中に txt/md ファイルがない場合）
- 使用例:
  ```python
  from celestialvault.tools.TextTools import combine_txt_files

  combine_txt_files("chapters/", "combined_book.txt")
  ```
- 関連: なし

### `character_ratio`

- シグネチャ: `def character_ratio(target_str: str) -> dict[str, float]`
- 説明: 文字列中における各文字の出現比率を集計します
- 引数:
  - `target_str` (str): 対象の文字列
- 戻り値: 各文字とその出現比率の辞書
- 使用例:
  ```python
  from celestialvault.tools.TextTools import character_ratio

  ratio = character_ratio("hello world")
  print(ratio)  # {'h': 0.09, 'e': 0.09, 'l': 0.27, ...}
  ```
- 関連: `celestialvault.tools.NumberUtils.digit_frequency`

### `get_lcs`

- シグネチャ: `def get_lcs(str1: str, str2: str) -> list[str]`
- 説明: 2 つの文字列の最長共通部分列を求め、連続する区間ごとにグループ化して返します。空文字列 "" は一致しない間隔を表します
- 引数:
  - `str1` (str): 1 つ目の文字列
  - `str2` (str): 2 つ目の文字列
- 戻り値: 最長共通部分列の区間リスト
- 使用例:
  ```python
  from celestialvault.tools.TextTools import get_lcs

  parts = get_lcs("abcde", "ace")
  print(parts)  # ['a', '', 'c', '', 'e']
  ```
- 関連: `calculate_similarity`

### `calculate_similarity`

- シグネチャ: `def calculate_similarity(str1: str, str2: str, lcs_parts: list[str] | None = None) -> float`
- 説明: 2 つの文字列の類似度を計算します
- 引数:
  - `str1` (str): 1 つ目の文字列
  - `str2` (str): 2 つ目の文字列
  - `lcs_parts` (list[str] | None): 最長共通部分列の文字部分のリスト。省略可能です
- 戻り値: 類似度。0 から 1 の範囲です
- 使用例:
  ```python
  from celestialvault.tools.TextTools import calculate_similarity

  sim = calculate_similarity("hello world", "hello python")
  print(f"相似度: {sim:.2%}")
  ```
- 関連: `get_lcs`

### `find_nth_occurrence`

- シグネチャ: `def find_nth_occurrence(target_str: str, similar_str: str, occurrence: int) -> tuple`
- 説明: 対象文字列の中で、指定した回数目に出現する部分文字列の位置を検索します
- 引数:
  - `target_str` (str): 対象文字列
  - `similar_str` (str): 検索する部分文字列
  - `occurrence` (int): 何回目の出現を検索するか（1 から数えます）
- 戻り値: (開始インデックス, 終了インデックス)。存在しない場合は (-1, -1)
- 使用例:
  ```python
  from celestialvault.tools.TextTools import find_nth_occurrence

  pos = find_nth_occurrence("abcabcabc", "abc", 2)
  print(pos)  # (3, 6)
  ```
- 関連: なし

### `format_table`

- シグネチャ: `def format_table(data: list[list[object]], column_names: list[str] | None = None, row_names: list[str] | None = None, index_header: str = "#", fill_value: str = "N/A", align: str = "left") -> str`
- 説明: 整列された表の文字列をフォーマットして生成します
- 引数:
  - `data` (list[list[object]]): 表のデータ。二次元リストです
  - `column_names` (list[str] | None): カスタム列名。既定値は Excel 風の列名です
  - `row_names` (list[str] | None): カスタム行番号。既定値は数値インデックスです
  - `index_header` (str): 左上隅の名称。既定値は "#"
  - `fill_value` (str): 空値の埋め込み。既定値は "N/A"
  - `align` (str): 整列方法。"left"、"right"、"center" から選択できます
- 戻り値: フォーマット後の表の文字列
- 使用例:
  ```python
  from celestialvault.tools.TextTools import format_table

  data = [["Alice", 90, "A"], ["Bob", 85, "B"]]
  table = format_table(data, column_names=["Name", "Score", "Grade"])
  print(table)
  ```
- 関連: `celestialvault.tools.FileOperations.duplicate_report`、`celestialvault.tools.ImageProcessing.compare_random_pixels` から呼び出されます

## 例外の取り決め

すべての検証系関数は、データが不正な場合に統一して `ValueError` を送出します：

| 関数 | 発生条件 |
|------|---------|
| `crc_decode_text` / `crc_decode_bytes` | チェックサムが一致しない場合。`crc_decode_bytes` はさらに 4 バイト以上であることを要求します |
| `restore_text_from_length_header` / `restore_bytes_from_length_header` | 4 バイト未満の場合、またはデータ長が長さヘッダの宣言に満たない場合 |
| `decode_bytes_from_base64` | デコード後が 4 バイト未満の場合、または長さヘッダとデータが一致しない場合 |
| `decompress_text_from_bytes` | 4 バイト未満の場合、または長さヘッダの宣言がデータ長を超えている場合。zlib データが破損している場合は `zlib.error` を送出します |
| `rs_encode` / `rs_decode` | `nsym < 1` の場合。`rs_decode` はさらに `len(encoded) < nsym` のときにもエラーを送出し、誤り訂正に失敗した場合は `reedsolo` が独自の例外を送出します |
| `pad_bytes` | `target_len` が `len(data) + 4` より小さい場合 |
| `unpad_bytes` | 4 バイト未満の場合、または長さヘッダの宣言が実際と一致しない場合 |
| `safe_open_txt` | すべての候補エンコーディングで有効なテキストにデコードできない場合 |

> `calculate_valid_chinese_text` / `calculate_valid_text` は `len(text)` をそのまま除数とするため、空文字列を渡すと `ZeroDivisionError` が発生します。`character_ratio` も同様です。

