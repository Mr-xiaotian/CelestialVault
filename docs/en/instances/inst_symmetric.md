# src/celestialvault/instances/inst_symmetric.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_symmetric.py`

## Module Description

Provides the one-to-one bidirectional mapping class `SymmetricMap`, with generic support. Once an element appears in the mapping, it is bound to a unique partner. Iteration and `keys()` traverse only the representative keys (each pair appears only once), and `x in m` checks whether x appears on either side.

## Imports

- `random` - randomly select a pair
- `collections.abc.Iterator`, `collections.abc.Iterable` - type protocols
- `typing.Generic`, `typing.TypeVar` - generic support
- `T = TypeVar("T")` - generic type variable

## Classes

### `SymmetricMap`

- Inherits: `Generic[T]`
- Description: One-to-one bidirectional mapping, maintaining the bidirectional relationship through two internal dictionaries, `pairs` (forward) and `reverse` (reverse). When assigning, if an element already has a partner, it is automatically unbound first.

- `__slots__`: `('_allow_self', 'pairs', 'reverse')`

- Constructor: `__init__(self, allow_self: bool = False)`
  - Parameters:
    - `allow_self` (`bool`): Whether to allow self-pairing (`a == b`), defaults to `False`.
  - Attributes:
    - `self.pairs` (`dict[T, T]`): Forward mapping (representative key -> representative value).
    - `self.reverse` (`dict[T, T]`): Reverse mapping (representative value -> representative key).

- Methods:

  #### `__setitem__(self, a, b)`
  - Signature: `__setitem__(self, a: T, b: T) -> None`
  - Description: Sets the pairing relationship `a <-> b`. If `a == b` and self-pairing is not allowed, raises `ValueError`. If `a` or `b` already has a partner, it is unbound first. When the same pairing already exists, returns idempotently.

  #### `__getitem__(self, x)`
  - Signature: `__getitem__(self, x: T) -> T`
  - Description: Gets the partner of x. Looks up in pairs and reverse.
  - Raises: `KeyError` - x not found.

  #### `__delitem__(self, x)`
  - Signature: `__delitem__(self, x: T) -> None`
  - Description: Deletes the pair that x belongs to (clearing both the forward and reverse references).
  - Raises: `KeyError` - x not found.

  #### `__contains__(self, x)`
  - Signature: `__contains__(self, x: T) -> bool`
  - Description: Determines whether x appears on either side.

  #### `__len__(self)`
  - Signature: `__len__(self) -> int`
  - Description: Returns the number of pairs.

  #### `__eq__(self, other)`
  - Signature: `__eq__(self, other: object) -> bool`
  - Description: Compares whether two SymmetricMaps are equivalent (the forward or reverse dictionaries are equal).

  #### `__iter__(self)`
  - Signature: `__iter__(self) -> Iterator[T]`
  - Description: Iterates over all representative keys (consistent with dict semantics).

  #### `pop(self, x)`
  - Signature: `pop(self, x: T) -> T`
  - Description: Removes and returns the partner bound to x.
  - Raises: `KeyError` - x not found.

  #### `get(self, x, default=None)`
  - Signature: `get(self, x: T, default: T | None = None) -> T | None`
  - Description: Gets the partner bound to x, or returns default if it does not exist.

  #### `keys(self)`
  - Signature: `keys(self) -> Iterable[T]`
  - Description: Returns all representative keys (each pair appears only once).

  #### `values(self)`
  - Signature: `values(self) -> Iterable[T]`
  - Description: Returns all representative values (the partners corresponding to the representative keys).

  #### `items(self)`
  - Signature: `items(self) -> Iterable[tuple[T, T]]`
  - Description: Returns all `(key, value)` tuples of the pairs, each pair appearing only once.

  #### `clear(self)`
  - Signature: `clear(self) -> None`
  - Description: Clears all pairing relationships.

  #### `random_pair(self, mode='any')`
  - Signature: `random_pair(self, mode: str = 'any') -> tuple[T, T]`
  - Description: Randomly returns a pair.
  - Parameters:
    - `mode` (`str`): Selection mode:
      - `'forward'`: Randomly select from pairs.
      - `'backward'`: Randomly select from reverse.
      - `'any'`: Randomly select one from all elements and return its pair.
  - Returns: The randomly selected pair tuple `(element, partner)`.
  - Raises: `IndexError` - raised when the mapping is empty; `ValueError` - raised when mode is invalid.

  #### `__repr__(self)`
  - Description: Stable, readable output, showing all pairs sorted by key.

  #### `__str__(self)`
  - Description: A human-friendly output version, such as `{a <-> b, c <-> d}`.

  #### `from_dict(cls, d, allow_self=False)` (class method)
  - Signature: `from_dict(cls, d: dict[T, T], allow_self: bool = False) -> SymmetricMap[T]`
  - Description: Builds a SymmetricMap from a regular dictionary.

  #### `from_pairs(cls, iterable, allow_self=False)` (class method)
  - Signature: `from_pairs(cls, iterable: Iterable[tuple[T, T]], allow_self: bool = False) -> SymmetricMap[T]`
  - Description: Builds a SymmetricMap from an iterable.

  #### `_check_invariants(self)`
  - Description: Debugging utility that verifies that pairs and reverse have the same length and are inverse mappings of each other.

- Usage Example:

```python
from celestialvault.instances.inst_symmetric import SymmetricMap

# 从字典构建
m = SymmetricMap.from_dict({"apple": "苹果", "cat": "猫"})

# 双向查找
print(m["apple"])   # "苹果"
print(m["苹果"])    # "apple"

# 设置和删除
m["dog"] = "狗"
del m["cat"]

# 检查存在性
print("dog" in m)   # True
print("狗" in m)    # True

# 随机配对
pair = m.random_pair(mode="any")
print(pair)  # 如 ("apple", "苹果")

# 遍历
for key in m:
    print(f"{key} <-> {m[key]}")

# 从配对列表构建
m2 = SymmetricMap.from_pairs([("a", "1"), ("b", "2")])
print(m2)  # {a <-> 1, b <-> 2}
```

- Related: Used by `inst_quiz.DictationQuiz` as the word mapping table.
