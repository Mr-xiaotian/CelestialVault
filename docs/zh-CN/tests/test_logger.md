# tests/test_logger.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `loguru` 的日志配置方式，以及它与标准库 `logging` 在同一进程中的共存表现；同时演示控制台与文件两类 sink 的格式设置。

## 被测模块

| 模块 | 来源 | 说明 |
|------|------|------|
| `loguru.logger` | 第三方依赖 `loguru` | 结构化日志记录器，支持自定义 sink 与格式 |
| `logging` | Python 标准库 | 标准日志 API，用于确认与 loguru 互不干扰 |

## 测试重点

### `test_log`

- 调用 `logger.remove()` 清空默认 sink，再添加 `sys.stderr`，级别设为 `INFO`。
- 依次输出三条消息：
  - `logger.info('"logger success"')`
  - `print("print success")`
  - `logging.info("logging success")`
- 用于确认 loguru 与标准库 logging 在测试环境中都能正常输出（标准库此时通常无 handler，不会出现在终端）。

### `test_logger`

- 定义两套格式：
  - 控制台格式：`<green>{time}</green> <level>{level}</level> <cyan>{message}</cyan>`，带颜色与时间
  - 文件格式：`{time} {level} {message}`，纯文本
- 先 `logger.remove()`，再添加两个 sink：
  - 控制台：`lambda msg: print(msg, end="")`，避免 loguru 默认给消息追加换行
  - 文件：`thread_manager.log`
- 输出一条包含 ANSI 转义序列（`\033[1;31m...\033[0m`）的日志，检查高亮内容是否原样写入。

## 依赖与注意事项

> `loguru` 属于项目的 `dev` 可选依赖（`pyproject.toml` 的 `[project.optional-dependencies].dev`），默认安装不会包含。未安装时该测试模块在收集阶段即报 `ModuleNotFoundError: No module named 'loguru'`。

- `test_logger` 会在当前工作目录生成 `thread_manager.log`，多次运行会追加写入。
- 两个测试都会执行 `logger.remove()`，因此同一进程内后运行的测试会接管全局 logger 配置。

## 运行方式

```bash
uv sync --extra dev
uv run pytest tests/test_logger.py -s
```
