# src/celestialvault/tools/ListDictTools.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/tools/ListDictTools.py](../../src/celestialvault/tools/ListDictTools.py)

## Module Description

List and dictionary utility module that provides practical functions such as list element removal, type checking, element replacement, dictionary key mixing, batch generators, and square matrix conversion.

## Imports

```python
from functools import reduce
from itertools import islice
from collections.abc import Callable, Iterable
from typing import Any
```

## Top-level Functions

### `list_removes`

- Signature: `def list_removes(lists: list, _remove) -> list`
- Description: Removes all specified elements from a list, returning a new list without modifying the original list
- Parameters:
  - `lists` (list): The list on which to perform the removal operation
  - `_remove`: The element to remove
- Returns: A new list after removing the specified elements
- Usage Example:
  ```python
  from celestialvault.tools.ListDictTools import list_removes

  result = list_removes([1, 2, 3, 2, 4], 2)
  print(result)  # [1, 3, 4]
  ```
- Related: None

### `all_elements_are_type`

- Signature: `def all_elements_are_type(elements: list[Any], element_type: type) -> bool`
- Description: Checks whether all elements in the list are of the specified type
- Parameters:
  - `elements` (list[Any]): The list of elements to check
  - `element_type` (type): The type to check against
- Returns: Returns True if all elements are of the specified type; otherwise returns False
- Usage Example:
  ```python
  from celestialvault.tools.ListDictTools import all_elements_are_type

  print(all_elements_are_type([1, 2, 3], int))  # True
  print(all_elements_are_type([1, "2", 3], int))  # False
  ```
- Related: `all_elements_same_type`

### `all_elements_same_type`

- Signature: `def all_elements_same_type(elements: list[Any]) -> bool`
- Description: Checks whether all elements in the list have the same type
- Parameters:
  - `elements` (list[Any]): The list of elements to check
- Returns: Returns True if all elements have the same type; otherwise returns False
- Usage Example:
  ```python
  from celestialvault.tools.ListDictTools import all_elements_same_type

  print(all_elements_same_type([1, 2, 3]))  # True
  print(all_elements_same_type([1, "2"]))   # False
  print(all_elements_same_type([]))          # True
  ```
- Related: `all_elements_are_type`, `list_replace`

### `list_replace`

- Signature: `def list_replace(lists: list[Any], replace_rules: list[tuple[Any, Any]]) -> list[Any]`
- Description: Replaces elements in a list, supporting value replacement, string substring replacement, and function replacement
- Parameters:
  - `lists` (list[Any]): The list on which to perform the replacement operation
  - `replace_rules` (list[tuple[Any, Any]]): List of replacement rules, each being a tuple of (element to replace, replacement element)
- Returns: The list after replacement
- Usage Example:
  ```python
  from celestialvault.tools.ListDictTools import list_replace

  result = list_replace(["hello world", "foo"], [("world", "python")])
  print(result)  # ["hello python", "foo"]
  ```
- Related: `all_elements_same_type`, `celestialvault.tools.Utilities.functions_are_equal`

### `dictkey_mix`

- Signature: `def dictkey_mix(dict_a: dict, dict_b: dict) -> tuple[list[Any], list[Any], list[Any], list[Any]]`
- Description: Mixes the keys of two dictionaries, returning the union, the intersection, and each dictionary's own difference set
- Parameters:
  - `dict_a` (dict): The first dictionary
  - `dict_b` (dict): The second dictionary
- Returns: (key union, key intersection, keys unique to A, keys unique to B)
- Usage Example:
  ```python
  from celestialvault.tools.ListDictTools import dictkey_mix

  a = {"x": 1, "y": 2}
  b = {"y": 3, "z": 4}
  key_max, key_min, dif_a, dif_b = dictkey_mix(a, b)
  # key_min = ['y'], dif_a = ['x'], dif_b = ['z']
  ```
- Related: None

### `batch_generator`

- Signature: `def batch_generator(generator: Iterable, batch_size: int)`
- Description: Batch generator: retrieves batch_size elements from the original generator each time
- Parameters:
  - `generator` (Iterable): The original generator or iterable object
  - `batch_size` (int): Number of elements per batch
- Returns: A batch generator that yields a list containing batch_size elements each time
- Usage Example:
  ```python
  from celestialvault.tools.ListDictTools import batch_generator

  for batch in batch_generator(range(10), 3):
      print(batch)
  # [0, 1, 2]
  # [3, 4, 5]
  # [6, 7, 8]
  # [9]
  ```
- Related: None

### `list_to_square_matrix`

- Signature: `def list_to_square_matrix(lst: list)`
- Description: Converts a list of length n^2 into an n x n square matrix
- Parameters:
  - `lst` (list): A list of length n^2
- Returns: An n x n square matrix (two-dimensional list)
- Usage Example:
  ```python
  from celestialvault.tools.ListDictTools import list_to_square_matrix

  matrix = list_to_square_matrix([1, 2, 3, 4, 5, 6, 7, 8, 9])
  # [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
  ```
- Related: `format_simple_matrix`, `celestialvault.tools.NumberUtils.generate_magic_squares_by_random`

### `format_simple_matrix`

- Signature: `def format_simple_matrix(matrix: list)`
- Description: Formats a simple matrix into an aligned string representation
- Parameters:
  - `matrix` (list): Two-dimensional list (matrix)
- Returns: The formatted string
- Usage Example:
  ```python
  from celestialvault.tools.ListDictTools import format_simple_matrix

  matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
  print(format_simple_matrix(matrix))
  ```
- Related: `list_to_square_matrix`
