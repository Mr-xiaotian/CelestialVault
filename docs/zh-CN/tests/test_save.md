# tests/test_save.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.instances.inst_save.Saver` 的批量 URL 下载流程：在串行阶段模式下执行下载任务链，并观察耗时与返回结果。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `Saver` | `src/celestialvault/instances/inst_save.py` | 资源保存器，内部用 `TaskStage` + `TaskChain` 组织「抓取 → 保存」两阶段任务 |

## 测试重点

### `test_saver`

- 准备 3 条任务：两条 Bing 图片 URL 与一条无效字符串 `"dfgdfgdfgdfg"`。
- 把任务整理成 `(url, index, ".jpg")` 三元组列表，符合 `download_urls` 的 `task_list` 结构约定。
- 初始化 `Saver(r"../test")`，再调用 `set_add_path("test_jpg")` 设置子目录，最终落盘到 `../test/test_jpg`。
- 本地变量 `chain_mode = "serial"`，作为第二个位置参数传给 `download_urls(task_list, chain_mode)`；该形参实际名为 `stage_mode`，可选 `"serial"` / `"process"`。
- 记录耗时并 `pprint` 打印返回值。

## 注意事项

- `download_urls` 的返回类型标注为 `None`，实现中也没有 `return`，因此测试打印的「结果字典」实际是 `None`；真正的任务结果需要通过观察者或 `TaskChain` 的其他接口获取。
- 测试会发起真实网络请求并写本地目录，运行前需保证网络连通与 `../test/test_jpg` 可写；无效 URL 那条任务会以失败告终。
- 当前 `inst_save.py` 依赖 `celestialflow.TaskStage`，而当前 celestialflow 的导出中已没有 `TaskStage`，测试模块会在导入阶段报 `ImportError`；运行前需确认依赖版本匹配。
- 注释中保留了 `saver.fetch_threader.set_execution_mode('async')` / `start(task_list)` 的旧用法，未启用，且与当前 `Saver` 的实现不再对应。

## 运行方式

```bash
uv run pytest tests/test_save.py -s
```
