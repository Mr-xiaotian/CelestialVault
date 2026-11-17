# tests/test_parse.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.instances.inst_parse.HTMLContentParser` 对 HTML 片段的遍历与提取：把正文转成 Markdown 列表，并分别收集图片与视频信息。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `HTMLContentParser` | `src/celestialvault/instances/inst_parse.py` | 递归遍历 HTML 树，产出 `md_list`、`img_list`、`video_list` |
| `BeautifulSoup` | 第三方依赖 `beautifulsoup4` | 负责把 HTML 文本解析成可遍历的 Tag 树 |

## 测试重点

### `test_html_content_parser`

- 构造包含以下结构的 HTML 片段：
  - 两段普通 `<p>` 文本
  - 带 `title` 与 `data-xkrkllgl` 属性的 `<img>`
  - `class="dplayer"`、`data-config` 中带 `url` 的 `<div>` 视频容器
- 用 `BeautifulSoup(html_content, "html.parser")` 生成 soup。
- 创建 `HTMLContentParser()`，调用 `parser.parse(soup)`；`parse` 内部会先执行 `init_list()` 清空三个列表，再递归 `_traverse`。
- 打印解析结果：
  - `md_list`：文本类内容（`list[str]`）
  - `img_list`：`(图片名, 图片 URL)` 元组列表
  - `video_list`：`(视频名, 视频 URL)` 元组列表

## 注意事项

> 该测试只打印三个列表，没有断言，需要人工核对文本顺序与图片/视频的 URL 提取是否正确。图片地址取自 `data-xkrkllgl` 属性，视频地址取自 `data-config` 中的 JSON `url` 字段。

## 运行方式

```bash
uv run pytest tests/test_parse.py -s
```
