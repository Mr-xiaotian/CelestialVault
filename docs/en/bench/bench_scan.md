# bench/bench_scan.py

> 📅 Last Updated: 2026/11/17

## Benchmark Purpose

Evaluate the scan time of `celestialvault.tools.FileOperations.get_file_info` on a fixed directory under different thread concurrency levels, comparing five settings `max_workers = 1, 2, 4, 8, 16` to determine whether adding threads yields real gains and whether those gains diminish.

## Subjects Under Test

| Object | Description |
|------|------|
| `celestialvault.tools.FileOperations.get_file_info` | The function under test. It defaults to `include_hash=False` and only collects file size and modification time, so the benchmark measures the I/O and concurrency overhead of metadata collection, excluding hash computation. |
| `celestialflow.TaskExecutor` | The executor, constructed as `TaskExecutor(name, func, execution_mode=..., max_workers=...)`. |
| `TaskProgress` | Appears in the source only as a comment (`# scan_info_executor.add_observer(TaskProgress())`); it is currently not imported, not registered, and this dependency does not exist. |

## Core Code Structure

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

`main()` only does two things: point the path at `Path(r"Q:\Project\CelestialFlow")`, then loop over the five concurrency levels calling `scan`.

## Key Metrics

| Metric | Meaning | Collection Method |
|------|------|----------|
| Total scan time | Time from task submission until all files are processed | Difference of `time.perf_counter()` before and after |
| Concurrency | Number of threads executing `get_file_info` simultaneously | `max_workers` parameter |
| Number of files scanned | Count of all regular files under the target directory | `dir_path.glob("**/*")` + `is_file()` |

> The return annotation of `scan` is `-> dict`, but the function body has no `return`, so it actually returns `None`; the only output is the printed elapsed time.

## Current Status

> ⚠️ The script is inconsistent with the current `celestialflow.TaskExecutor` API and will fail at the construction stage if run directly:
>
> - The `execution_mode` of `TaskExecutor.__init__` is now a **keyword-only parameter**, so `TaskExecutor("Scanning files", get_file_info, "thread", ...)` raises `TypeError: ... takes 3 positional arguments but 4 ... were given`.
> - The current signature of `start()` is `start(self) -> None` and it does not accept a task list; to feed data into the executor you should use `run(task_source)`.
> - In addition, the `-> dict` declared by `scan` does not match the implementation.
>
> To make the benchmark runnable again, change the construction to `execution_mode="thread"` and change `start(file_path_list)` to `run(file_path_list)`.

## How to Run

1. Ensure `celestialflow` and `celestialvault` are installed (or add the project root to `PYTHONPATH`) so that `from celestialvault.tools.FileOperations import get_file_info` is importable.
2. Change `dir_path = Path(r"Q:\Project\CelestialFlow")` in `main()` to a directory that actually exists locally.
3. Run from the project root:

```bash
python bench/bench_scan.py
```

### Example Output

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

## Interpreting the Results

- **Elapsed time is a fraction of the single-thread time**: file metadata collection involves obvious waiting time (many small files, I/O intensive), so overlapping threads is effective.
- **Adding more threads yields diminishing or even rising returns**: scheduling overhead, GIL contention, or random disk access becomes the bottleneck.
- **Single-thread time**: can serve as a baseline for subsequent optimizations (such as batched `os.scandir` or asynchronous I/O).

## Notes

1. The hardcoded path `Q:\Project\CelestialFlow` does not exist on most machines and must be changed first.
2. Only the lightweight path with `include_hash=False` is measured; to evaluate full file information (including hashes), change it to `get_file_info(path, include_hash=True)` and compare separately.
3. Results are affected by the file system type (SSD/HDD/network drive), file count and size, system cache, and load, so cross-machine comparisons are of limited value.
4. Each `scan` creates a new `TaskExecutor`, consistent with the constraint that this executor's `start()`/`run()` are single-use and cannot be reused.
