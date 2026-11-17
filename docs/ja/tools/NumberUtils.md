# src/celestialvault/tools/NumberUtils.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/tools/NumberUtils.py](../../src/celestialvault/tools/NumberUtils.py)

## モジュール説明

数値ツールモジュールです。円周率に関する計算（指定桁の取得、分割検索、貪欲検索）、乱数生成、数字の組み合わせ検索、数字の頻度統計、魔方陣の検証と生成、素数の判定と生成、平方数コンテナの計算、螺旋座標の生成などの機能を提供します。

## 依存関係

```python
import math
import random
from itertools import permutations

import mpmath
from tqdm import tqdm

from ..constants.pi_digit import PI_STR_1E6
from .ListDictTools import list_to_square_matrix
```

## トップレベル関数

### `get_pi_digits`

- シグネチャ: `def get_pi_digits(start: int, end: int) -> str`
- 説明: pi の指定された小数位を取得します
- 引数:
  - `start` (int): 開始位置（1-indexed）
  - `end` (int): 終了位置（1-indexed）
- 戻り値: pi の指定された小数位の文字列
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import get_pi_digits

  digits = get_pi_digits(1, 10)
  print(digits)  # "1415926535"
  ```
- 関連: `get_pi_digits_from_ranges`, `segment_search_in_pi`, `greedy_search_in_pi`

### `get_pi_digits_from_ranges`

- シグネチャ: `def get_pi_digits_from_ranges(position_list: list[tuple[int, int]]) -> str`
- 説明: pi の指定された複数の位置範囲の小数位を取得して連結します
- 引数:
  - `position_list` (list[tuple[int, int]]): 位置リスト。各要素は (start, end) です
- 戻り値: 連結後の pi 小数位文字列
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import get_pi_digits_from_ranges

  result = get_pi_digits_from_ranges([(1, 5), (10, 15)])
  ```
- 関連: `get_pi_digits`

### `segment_search_in_pi`

- シグネチャ: `def segment_search_in_pi(target: str, segment_len: int = 5) -> dict`
- 説明: pi の文字列表現の中から目的の数字の位置を検索します。分割検索の戦略を用います
- 引数:
  - `target` (str): 検索する目的の数字
  - `segment_len` (int): 検索時の初期分割長。既定値は 5。-1 は数字の長さの半分、-2 は数字の長さから 1 を引いた値を意味します
- 戻り値: 目的の数字が pi の中で見つかった位置情報の辞書
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import segment_search_in_pi

  result = segment_search_in_pi("14159", 5)
  print(result)  # {'14159': [(1, 5)]}
  ```
- 関連: `get_pi_digits`, `greedy_search_in_pi`

### `greedy_search_in_pi`

- シグネチャ: `def greedy_search_in_pi(target: str) -> dict`
- 説明: pi の文字列表現の中で貪欲検索を用いて目的の数字の位置を検索します。毎回できるだけ長い部分文字列に一致させます
- 引数:
  - `target` (str): 検索する目的の数字
- 戻り値: 各部分の位置情報を含む辞書
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import greedy_search_in_pi

  result = greedy_search_in_pi("271828")
  print(result)
  ```
- 関連: `segment_search_in_pi`

### `generate_random_numbers`

- シグネチャ: `def generate_random_numbers(num_digits: int, count: int = 1) -> list[str]`
- 説明: 指定した桁数の乱数を生成します
- 引数:
  - `num_digits` (int): 乱数の桁数
  - `count` (int): 生成する乱数の個数
- 戻り値: 生成された乱数を含むリスト
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import generate_random_numbers

  nums = generate_random_numbers(6, count=3)
  print(nums)  # ['482916', '073251', '918374']
  ```
- 関連: なし

### `find_all_combinations_ratio`

- シグネチャ: `def find_all_combinations_ratio(target_sequence: str, digit_length: int) -> float`
- 説明: 検索対象の文字列の中から指定した桁数の数字の組み合わせをすべて探し、見つかった比率を計算します
- 引数:
  - `target_sequence` (str): 検索対象の数字文字列
  - `digit_length` (int): 数字の組み合わせの桁数（例えば 2 は 10 から 99 を意味します）
- 戻り値: 見つかった数と総数の比率
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import find_all_combinations_ratio, get_pi_digits

  pi_digits = get_pi_digits(1, 100000)
  ratio = find_all_combinations_ratio(pi_digits, 3)
  print(f"覆盖率: {ratio:.2%}")
  ```
- 関連: なし

### `digit_frequency`

- シグネチャ: `def digit_frequency(target_str: str) -> dict[str, float]`
- 説明: 文字列中における各数字の出現比率を集計します
- 引数:
  - `target_str` (str): 対象の数字文字列
- 戻り値: 各数字とその出現比率の辞書
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import digit_frequency

  freq = digit_frequency("314159265358979")
  print(freq)
  ```
- 関連: なし

### `check_target_sum`

- シグネチャ: `def check_target_sum(matrix)`
- 説明: 正方行列の各行、各列、2 本の対角線の和が目標値と等しいかどうかを検査します
- 引数:
  - `matrix`: 正方行列（二次元リスト）
- 戻り値: すべての行、列、対角線の和が目標値と等しければ True、そうでなければ False
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import check_target_sum

  matrix = [[2, 7, 6], [9, 5, 1], [4, 3, 8]]
  print(check_target_sum(matrix))  # True
  ```
- 関連: `is_magic_square`, `generate_magic_squares_by_random`

### `check_numbers_validity`

- シグネチャ: `def check_numbers_validity(matrix)`
- 説明: 正方行列内の数字が 1 から n^2 までのすべての整数であり、重複がないかどうかを検査します
- 引数:
  - `matrix`: 正方行列（二次元リスト）
- 戻り値: 数字が 1 から n^2 までの連続した整数で重複がなければ True、そうでなければ False
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import check_numbers_validity

  matrix = [[2, 7, 6], [9, 5, 1], [4, 3, 8]]
  print(check_numbers_validity(matrix))  # True
  ```
- 関連: `is_magic_square`

### `is_magic_square`

- シグネチャ: `def is_magic_square(matrix)`
- 説明: ある正方行列が魔方陣であるかどうかを判定します
- 引数:
  - `matrix`: 正方行列（二次元リスト）
- 戻り値: 魔方陣であれば True、そうでなければ False
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import is_magic_square

  matrix = [[2, 7, 6], [9, 5, 1], [4, 3, 8]]
  print(is_magic_square(matrix))  # True
  ```
- 関連: `check_target_sum`, `check_numbers_validity`

### `generate_magic_squares_by_random`

- シグネチャ: `def generate_magic_squares_by_random(num)`
- 説明: すべての順列を網羅的に列挙して、可能なすべての n x n 魔方陣を生成します
- 引数:
  - `num`: 魔方陣の次数
- 戻り値: 可能なすべての n x n 魔方陣のリスト
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import generate_magic_squares_by_random

  squares = generate_magic_squares_by_random(3)
  print(f"找到 {len(squares)} 个 3x3 幻方")
  ```
- 関連: `check_target_sum`, `celestialvault.tools.ListDictTools.list_to_square_matrix`

### `is_probable_prime`

- シグネチャ: `def is_probable_prime(n: int, k: int = 10) -> bool`
- 説明: Miller-Rabin 素数判定
- 引数:
  - `n` (int): 検査する整数
  - `k` (int): テストの回数（回数が多いほど誤り率が低くなります）
- 戻り値: True は素数である可能性を示し、False は合成数を示します
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import is_probable_prime

  print(is_probable_prime(104729))  # True
  print(is_probable_prime(104730))  # False
  ```
- 関連: `generate_large_prime`

### `generate_large_prime`

- シグネチャ: `def generate_large_prime(bits=512) -> int`
- 説明: 大きな素数を生成します。桁数は bits 引数で指定します
- 引数:
  - `bits` (int): 素数のビット数
- 戻り値: 大きな素数
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import generate_large_prime

  prime = generate_large_prime(256)
  print(prime)
  ```
- 関連: `is_probable_prime`

### `choose_square_container`

- シグネチャ: `def choose_square_container(n: int, threshold: float = 0.7)`
- 説明: 元データの長さ n が与えられたとき、平方数のコンテナを選択します
- 引数:
  - `n` (int): 元データの長さ
  - `threshold` (float): 許容される最大の充填率を制御します（0〜1）
- 戻り値: (コンテナの一辺, 最大利用可能データ長, 冗長長)
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import choose_square_container

  side, max_payload, redundancy = choose_square_container(1000, 0.7)
  print(f"边长: {side}, 容器: {side*side}, 冗余: {redundancy}")
  ```
- 関連: `redundancy_from_container`

### `redundancy_from_container`

- シグネチャ: `def redundancy_from_container(container: int, threshold: float = 0.7) -> int`
- 説明: コンテナ長（平方数）が既知のとき、対応する冗長長を計算します
- 引数:
  - `container` (int): コンテナ長（平方数）
  - `threshold` (float): 許容される最大の充填率を制御します（0〜1）
- 戻り値: 冗長長
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import redundancy_from_container

  redundancy = redundancy_from_container(10000, 0.7)
  print(f"冗余: {redundancy}")
  ```
- 関連: `choose_square_container`

### `layered_coordinates`

- シグネチャ: `def layered_coordinates(size)`
- 説明: サイズが size の螺旋行列の座標リストを生成します
- 引数:
  - `size`: 行列のサイズ
- 戻り値: 座標リスト
- 使用例:
  ```python
  from celestialvault.tools.NumberUtils import layered_coordinates

  coords = layered_coordinates(3)
  print(coords)
  # [(0, 0), (1, 0), (0, 1), (0, 2), (1, 1), (2, 0), (2, 1), (1, 2), (2, 2)]
  ```
- 関連: なし
