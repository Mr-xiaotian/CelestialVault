# tests/test_suber.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.instances.inst_sub.Suber` 的文本清洗能力：把 Markdown 痕迹、HTML 标签、列表符号、特殊空白字符等噪声去除并规范化段落。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `Suber` | `src/celestialvault/instances/inst_sub.py` | 基于 `sub_text_list` 中的正则规则批量替换，`clear_text` 依次执行全部规则并 `strip()` |

## 测试重点

### `test_suber`

- 构造两段测试文本：
  - `test_text_0`：含 Markdown 标题、中文章节名、有序/无序列表、`◆◆` 强调符、缩进代码块与行尾注释。
  - `test_text_1`：含“作者/字数”元信息、HTML `<p>`/`<code>` 标签、`【摘要】`、不必要换行，以及 `\t\r\f\v\x1e` 等空白/控制字符。
- 创建 `Suber()` 实例，对两段文本分别调用 `clear_text`。
- 只打印 `test_text_0` 的清洗结果；`test_text_1` 的结果与字符列表输出被注释掉。
- 无断言，需人工检查：多余空白与特殊控制字符是否被删除、段落是否被正确合并或保留、HTML 标签与 Markdown 符号是否按规则处理。

## 运行方式

```bash
uv run pytest tests/test_suber.py -s
```

> 文件底部有 `if __name__ == "__main__": test_suber()`，也可以在项目根目录用 `uv run python tests/test_suber.py` 直接执行。
