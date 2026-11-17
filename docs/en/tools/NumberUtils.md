# src/celestialvault/tools/NumberUtils.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/tools/NumberUtils.py](../../src/celestialvault/tools/NumberUtils.py)

## Module Description

Number utility module that provides pi-related calculations (retrieving specified digits, segment search, greedy search), random number generation, digit combination lookup, digit frequency statistics, magic square verification and generation, prime testing and generation, square-number container calculation, spiral coordinate generation, and other features.

## Imports

```python
import math
import random
from itertools import permutations

import mpmath
from tqdm import tqdm

from ..constants.pi_digit import PI_STR_1E6
from .ListDictTools import list_to_square_matrix
```

## Top-level Functions

### `get_pi_digits`

- Signature: `def get_pi_digits(start: int, end: int) -> str`
- Description: Gets the specified decimal digits of pi
- Parameters:
  - `start` (int): Start position (1-indexed)
  - `end` (int): End position (1-indexed)
- Returns: The string of the specified decimal digits of pi
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import get_pi_digits

  digits = get_pi_digits(1, 10)
  print(digits)  # "1415926535"
  ```
- Related: `get_pi_digits_from_ranges`, `segment_search_in_pi`, `greedy_search_in_pi`

### `get_pi_digits_from_ranges`

- Signature: `def get_pi_digits_from_ranges(position_list: list[tuple[int, int]]) -> str`
- Description: Gets the decimal digits of pi from multiple specified position ranges and concatenates them
- Parameters:
  - `position_list` (list[tuple[int, int]]): List of positions, each element being (start, end)
- Returns: The concatenated string of pi's decimal digits
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import get_pi_digits_from_ranges

  result = get_pi_digits_from_ranges([(1, 5), (10, 15)])
  ```
- Related: `get_pi_digits`

### `segment_search_in_pi`

- Signature: `def segment_search_in_pi(target: str, segment_len: int = 5) -> dict`
- Description: Finds the position of the target digits in the string representation of pi using a segment search strategy
- Parameters:
  - `target` (str): The target digits to find
  - `segment_len` (int): Initial segment length for the search, defaults to 5; -1 means half the digit length; -2 means the digit length minus one
- Returns: A dictionary of position information about the target digits in pi
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import segment_search_in_pi

  result = segment_search_in_pi("14159", 5)
  print(result)  # {'14159': [(1, 5)]}
  ```
- Related: `get_pi_digits`, `greedy_search_in_pi`

### `greedy_search_in_pi`

- Signature: `def greedy_search_in_pi(target: str) -> dict`
- Description: Uses greedy search to find the position of the target digits in the string representation of pi, matching the longest possible substring each time
- Parameters:
  - `target` (str): The target digits to find
- Returns: A dictionary containing position information for each part
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import greedy_search_in_pi

  result = greedy_search_in_pi("271828")
  print(result)
  ```
- Related: `segment_search_in_pi`

### `generate_random_numbers`

- Signature: `def generate_random_numbers(num_digits: int, count: int = 1) -> list[str]`
- Description: Generates random numbers with the specified number of digits
- Parameters:
  - `num_digits` (int): Number of digits of the random numbers
  - `count` (int): Number of random numbers to generate
- Returns: A list containing the generated random numbers
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import generate_random_numbers

  nums = generate_random_numbers(6, count=3)
  print(nums)  # ['482916', '073251', '918374']
  ```
- Related: None

### `find_all_combinations_ratio`

- Signature: `def find_all_combinations_ratio(target_sequence: str, digit_length: int) -> float`
- Description: Finds all digit combinations of the specified length in the searched string and computes the ratio of those found
- Parameters:
  - `target_sequence` (str): The digit string to be searched
  - `digit_length` (int): Number of digits in the combinations (for example, 2 means 10 to 99)
- Returns: The ratio of the numbers that can be found to the total
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import find_all_combinations_ratio, get_pi_digits

  pi_digits = get_pi_digits(1, 100000)
  ratio = find_all_combinations_ratio(pi_digits, 3)
  print(f"覆盖率: {ratio:.2%}")
  ```
- Related: None

### `digit_frequency`

- Signature: `def digit_frequency(target_str: str) -> dict[str, float]`
- Description: Counts the occurrence ratio of each digit in a string
- Parameters:
  - `target_str` (str): The target digit string
- Returns: A dictionary of each digit and its occurrence ratio
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import digit_frequency

  freq = digit_frequency("314159265358979")
  print(freq)
  ```
- Related: None

### `check_target_sum`

- Signature: `def check_target_sum(matrix)`
- Description: Checks whether the sum of each row, each column, and the two diagonals of the square matrix equals the target sum
- Parameters:
  - `matrix`: Square matrix (two-dimensional list)
- Returns: Returns True if the sums of all rows, columns, and diagonals equal the target sum; otherwise returns False
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import check_target_sum

  matrix = [[2, 7, 6], [9, 5, 1], [4, 3, 8]]
  print(check_target_sum(matrix))  # True
  ```
- Related: `is_magic_square`, `generate_magic_squares_by_random`

### `check_numbers_validity`

- Signature: `def check_numbers_validity(matrix)`
- Description: Checks whether the numbers in the square matrix are all integers from 1 to n^2 and whether there are no duplicates
- Parameters:
  - `matrix`: Square matrix (two-dimensional list)
- Returns: Returns True if the numbers are consecutive integers from 1 to n^2 with no duplicates; otherwise returns False
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import check_numbers_validity

  matrix = [[2, 7, 6], [9, 5, 1], [4, 3, 8]]
  print(check_numbers_validity(matrix))  # True
  ```
- Related: `is_magic_square`

### `is_magic_square`

- Signature: `def is_magic_square(matrix)`
- Description: Determines whether a square matrix is a magic square
- Parameters:
  - `matrix`: Square matrix (two-dimensional list)
- Returns: Returns True if it is a magic square; otherwise returns False
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import is_magic_square

  matrix = [[2, 7, 6], [9, 5, 1], [4, 3, 8]]
  print(is_magic_square(matrix))  # True
  ```
- Related: `check_target_sum`, `check_numbers_validity`

### `generate_magic_squares_by_random`

- Signature: `def generate_magic_squares_by_random(num)`
- Description: Generates all possible n x n magic squares by exhausting all permutations
- Parameters:
  - `num`: The order of the magic square
- Returns: A list of all possible n x n magic squares
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import generate_magic_squares_by_random

  squares = generate_magic_squares_by_random(3)
  print(f"找到 {len(squares)} 个 3x3 幻方")
  ```
- Related: `check_target_sum`, `celestialvault.tools.ListDictTools.list_to_square_matrix`

### `is_probable_prime`

- Signature: `def is_probable_prime(n: int, k: int = 10) -> bool`
- Description: Miller-Rabin primality test
- Parameters:
  - `n` (int): The integer to test
  - `k` (int): Number of test rounds (the more rounds, the lower the error rate)
- Returns: True means it is probably prime, False means it is composite
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import is_probable_prime

  print(is_probable_prime(104729))  # True
  print(is_probable_prime(104730))  # False
  ```
- Related: `generate_large_prime`

### `generate_large_prime`

- Signature: `def generate_large_prime(bits=512) -> int`
- Description: Generates a large prime number, with the number of bits specified by the bits parameter
- Parameters:
  - `bits` (int): Number of bits of the prime number
- Returns: A large prime number
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import generate_large_prime

  prime = generate_large_prime(256)
  print(prime)
  ```
- Related: `is_probable_prime`

### `choose_square_container`

- Signature: `def choose_square_container(n: int, threshold: float = 0.7)`
- Description: Given the original data length n, chooses a square-number container
- Parameters:
  - `n` (int): Original data length
  - `threshold` (float): Controls the maximum allowed fill rate (0~1)
- Returns: (container side length, maximum usable data length, redundancy length)
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import choose_square_container

  side, max_payload, redundancy = choose_square_container(1000, 0.7)
  print(f"边长: {side}, 容器: {side*side}, 冗余: {redundancy}")
  ```
- Related: `redundancy_from_container`

### `redundancy_from_container`

- Signature: `def redundancy_from_container(container: int, threshold: float = 0.7) -> int`
- Description: Given the container length (a square number), computes the corresponding redundancy length
- Parameters:
  - `container` (int): Container length (a square number)
  - `threshold` (float): Controls the maximum allowed fill rate (0~1)
- Returns: Redundancy length
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import redundancy_from_container

  redundancy = redundancy_from_container(10000, 0.7)
  print(f"冗余: {redundancy}")
  ```
- Related: `choose_square_container`

### `layered_coordinates`

- Signature: `def layered_coordinates(size)`
- Description: Generates a list of coordinates for a spiral matrix of the given size
- Parameters:
  - `size`: Size of the matrix
- Returns: List of coordinates
- Usage Example:
  ```python
  from celestialvault.tools.NumberUtils import layered_coordinates

  coords = layered_coordinates(3)
  print(coords)
  # [(0, 0), (1, 0), (0, 1), (0, 2), (1, 1), (2, 0), (2, 1), (1, 2), (2, 2)]
  ```
- Related: None
