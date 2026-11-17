# tests/test_save.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the batch URL download flow of `celestialvault.instances.inst_save.Saver`: executing the download task chain in serial stage mode and observing the elapsed time and returned result.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `Saver` | `src/celestialvault/instances/inst_save.py` | Resource saver that internally uses `TaskStage` + `TaskChain` to organize a two-stage "fetch → save" task |

## Test Focus

### `test_saver`

- Prepares 3 tasks: two Bing image URLs and one invalid string `"dfgdfgdfgdfg"`.
- Organizes the tasks into a list of `(url, index, ".jpg")` triples, matching the `task_list` structure convention of `download_urls`.
- Initializes `Saver(r"../test")`, then calls `set_add_path("test_jpg")` to set the subdirectory, ultimately saving to `../test/test_jpg`.
- The local variable `chain_mode = "serial"` is passed as the second positional argument to `download_urls(task_list, chain_mode)`; that parameter is actually named `stage_mode` and accepts `"serial"` / `"process"`.
- Records the elapsed time and `pprint`s the return value.

## Notes

- The return type annotation of `download_urls` is `None` and the implementation has no `return`, so the "result dictionary" printed by the test is actually `None`; the real task results must be obtained through an observer or other interfaces of `TaskChain`.
- The test makes real network requests and writes to local directories, so network connectivity and write access to `../test/test_jpg` must be ensured before running; the invalid URL task ends in failure.
- The current `inst_save.py` depends on `celestialflow.TaskStage`, but the current celestialflow exports no longer contain `TaskStage`, so the test module reports `ImportError` at the import stage; confirm the dependency version matches before running.
- A comment retains the old usage `saver.fetch_threader.set_execution_mode('async')` / `start(task_list)`; it is not enabled and no longer corresponds to the current `Saver` implementation.

## How to Run

```bash
uv run pytest tests/test_save.py -s
```
