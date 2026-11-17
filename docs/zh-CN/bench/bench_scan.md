# bench/bench_scan.py

> 📅 最后更新日期: 2026/11/17

## 基准目的

评估 `celestialvault.tools.FileOperations.get_file_info` 在固定目录上、不同线程并发度下的扫描耗时，用 `max_workers = 1, 2, 4, 8, 16` 五档对比，判断增加线程是否带来实际收益以及收益是否递减。

## 被测对象

| 对象 | 说明 |
|------|------|
| `celestialvault.tools.FileOperations.get_file_info` | 被测函数。默认 `include_hash=False`，只采集文件大小与修改时间，因此基准衡量的是元数据采集的 I/O 与并发开销，不含哈希计算。 |
| `celestialflow.TaskExecutor` | 执行器，构造参数为 `TaskExecutor(name, func, execution_mode=..., max_workers=...)`。 |
| `TaskProgress` | 源码中仅以注释形式出现（`# scan_info_executor.add_observer(TaskProgress())`），当前未导入、未注册，也不存在该依赖。 |

## 核心代码结构

```python
def scan(dir_path: Path, max_workers) -> dict:
    scan_info_executor = TaskExecutor(
        "Scanning files",
        get_file_info,
        "thread",
        max_workers=max_workers,
    )
    # scan_info_executor.add_observer(TaskProgress())

    file_path_list = [
        file_path for file_path in dir_path.glob("**/*") if file_path.is_file()
    ]
    start_time = time.perf_counter()
    scan_info_executor.start(file_path_list)
    end_time = time.perf_counter()
    print(f"Scanning completed in {end_time - start_time:.2f} seconds")
```

`main()` 只做两件事：把路径指向 `Path(r"Q:\Project\CelestialFlow")`，然后遍历五档并发度调用 `scan`。

## 关键指标

| 指标 | 含义 | 采集方式 |
|------|------|----------|
| 扫描总耗时 | 任务从提交到全部文件处理完成的时间 | `time.perf_counter()` 前后取差 |
| 并发度 | 同时执行 `get_file_info` 的线程数 | `max_workers` 参数 |
| 扫描文件数 | 目标目录下所有普通文件数 | `dir_path.glob("**/*")` + `is_file()` |

> `scan` 的返回标注是 `-> dict`，但函数体没有 `return`，实际返回 `None`；唯一的输出是耗时打印。

## 当前状态

> ⚠️ 脚本与当前 `celestialflow.TaskExecutor` 的 API 不一致，直接运行会在构造阶段失败：
>
> - `TaskExecutor.__init__` 的 `execution_mode` 已是**仅关键字参数**，`TaskExecutor("Scanning files", get_file_info, "thread", ...)` 会报 `TypeError: ... takes 3 positional arguments but 4 ... were given`。
> - `start()` 当前签名为 `start(self) -> None`，不接受任务列表；向执行器喂数据应使用 `run(task_source)`。
> - 此外 `scan` 声明的 `-> dict` 与实现不符。
>
> 若要让基准重新可运行，需要把构造改为 `execution_mode="thread"`，并把 `start(file_path_list)` 改为 `run(file_path_list)`。

## 运行方式

1. 确认已安装 `celestialflow` 与 `celestialvault`（或把项目根目录加入 `PYTHONPATH`），使 `from celestialvault.tools.FileOperations import get_file_info` 可导入。
2. 把 `main()` 中的 `dir_path = Path(r"Q:\Project\CelestialFlow")` 改为本地真实存在的目录。
3. 在项目根目录执行：

```bash
python bench/bench_scan.py
```

### 示例输出

```text
Scanning with max_workers=1...
Scanning completed in 12.34 seconds
Scanning with max_workers=2...
Scanning completed in 6.78 seconds
Scanning with max_workers=4...
Scanning completed in 4.56 seconds
Scanning with max_workers=8...
Scanning completed in 3.89 seconds
Scanning with max_workers=16...
Scanning completed in 3.92 seconds
```

## 结果解读

- **耗时为 1 线程的数分之一**：文件元数据采集存在明显等待时间（小文件多、I/O 密集），线程重叠有效。
- **继续加线程收益趋缓甚至回升**：调度开销、GIL 竞争或磁盘随机访问成为瓶颈。
- **单线程耗时**：可作为后续优化（如批量 `os.scandir`、异步 I/O）的基线。

## 注意事项

1. 硬编码路径 `Q:\Project\CelestialFlow` 在多数机器上不存在，必须先改。
2. 只测 `include_hash=False` 的轻量路径；要评估完整文件信息（含哈希），需改为 `get_file_info(path, include_hash=True)` 并单独对比。
3. 结果受文件系统类型（SSD/HDD/网络盘）、文件数量与大小、系统缓存和负载影响，跨机器比较意义有限。
4. 每次 `scan` 都会新建一个 `TaskExecutor`，符合该执行器 `start()`/`run()` 一次性使用、不可复用的约束。
