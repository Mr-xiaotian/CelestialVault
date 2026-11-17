# src/celestialvault/instances/__init__.py

> 📅 Last Updated: 2026/11/17

## Source File
- `src/celestialvault/instances/__init__.py`

## Module Description
No module-level docstring. This file only keeps a block of commented-out historical export statements; it imports nothing and defines no `__all__`, constants, functions, or classes, so statements such as `from celestialvault.instances import Saver` do not work.

## Imports
All import statements are commented out and create no actual dependencies:
- `# from .inst_fetch import Fetcher`
- `# from .inst_findiff import Findiffer`
- `# from .inst_imgEncoder import ImgEncoder, ImgDecoder`
- `# from .inst_network import NeuralNetwork, ActivationLayer, DenseLayer, SequentialNetwork`
- `# from .inst_queue import Node, Queue, Queue_bylist`
- `# from .inst_save import Saver`
- `# from .inst_sub import Suber`

Each submodule must be imported independently by its full path. The subpackage `inst_file/` is also not re-exported here, but it provides three public exports of its own: `FileDiff`, `FileTree`, and `compare_trees`.

## Module Constants
- None (no `__all__` is defined)

## Top-Level Functions
- None

## Classes
- None

## Public Exports
This module has no symbols that can be imported directly. The common modules are imported as follows:

```python
from celestialvault.instances.inst_fetch import Fetcher
from celestialvault.instances.inst_save import Saver
from celestialvault.instances.inst_file import FileDiff, FileTree, compare_trees
```

## Notes
- The target modules `inst_imgEncoder` and `inst_queue` mentioned in the comments no longer exist in the current source tree; they are kept only as historical records, so do not import them this way.
- Before adding new exports, you must first uncomment or write real imports, and maintain `__all__` in sync.
