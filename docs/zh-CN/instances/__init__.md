# src/celestialvault/instances/__init__.py

> 📅 最后更新日期: 2026/11/17

## 源文件
- `src/celestialvault/instances/__init__.py`

## 模块说明
无模块级文档字符串。该文件仅保留一段被注释掉的历史导出语句，实际不导入任何模块，也未定义 `__all__`、常量、函数或类，因此 `from celestialvault.instances import Saver` 之类写法不可用。

## 导入依赖
所有导入语句均处于注释状态，不产生实际依赖：
- `# from .inst_fetch import Fetcher`
- `# from .inst_findiff import Findiffer`
- `# from .inst_imgEncoder import ImgEncoder, ImgDecoder`
- `# from .inst_network import NeuralNetwork, ActivationLayer, DenseLayer, SequentialNetwork`
- `# from .inst_queue import Node, Queue, Queue_bylist`
- `# from .inst_save import Saver`
- `# from .inst_sub import Suber`

各子模块需按完整路径独立导入。子包 `inst_file/` 也不在此重导出，但它自身提供了 `FileDiff`、`FileTree`、`compare_trees` 三个公开导出。

## 模块常量
- 无（未定义 `__all__`）

## 顶层函数
- 无

## 类
- 无

## 公开导出
本模块无可直接导入的符号。常用模块的导入方式如下：

```python
from celestialvault.instances.inst_fetch import Fetcher
from celestialvault.instances.inst_save import Saver
from celestialvault.instances.inst_file import FileDiff, FileTree, compare_trees
```

## 注意事项
- 注释中的 `inst_imgEncoder`、`inst_queue` 目标模块在当前源码树中已不存在，仅作为历史记录保留，不要照此导入。
- 新增导出前需先取消注释或补写真实导入，并同步维护 `__all__`。
