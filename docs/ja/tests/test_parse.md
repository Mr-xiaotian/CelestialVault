# tests/test_parse.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.instances.inst_parse.HTMLContentParser` による HTML 断片の走査と抽出を検証します。本文を Markdown リストに変換し、画像と動画の情報をそれぞれ収集します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `HTMLContentParser` | `src/celestialvault/instances/inst_parse.py` | HTML ツリーを再帰的に走査し、`md_list`、`img_list`、`video_list` を生成する |
| `BeautifulSoup` | サードパーティ依存 `beautifulsoup4` | HTML テキストを走査可能な Tag ツリーに解析する |

## テストの要点

### `test_html_content_parser`

- 以下の構造を含む HTML 断片を構築します：
  - 2 つの通常の `<p>` テキスト
  - `title` と `data-xkrkllgl` 属性を持つ `<img>`
  - `class="dplayer"` で、`data-config` に `url` を含む `<div>` 動画コンテナ
- `BeautifulSoup(html_content, "html.parser")` で soup を生成します。
- `HTMLContentParser()` を生成し、`parser.parse(soup)` を呼び出します。`parse` の内部ではまず `init_list()` を実行して 3 つのリストをクリアし、その後 `_traverse` を再帰呼び出しします。
- 解析結果を表示します：
  - `md_list`：テキスト系コンテンツ（`list[str]`）
  - `img_list`：`(画像名, 画像 URL)` タプルのリスト
  - `video_list`：`(動画名, 動画 URL)` タプルのリスト

## 注意事項

> このテストは 3 つのリストを表示するだけでアサートはなく、テキストの順序と画像／動画の URL 抽出が正しいかを目視で確認する必要があります。画像アドレスは `data-xkrkllgl` 属性から、動画アドレスは `data-config` 内の JSON `url` フィールドから取得します。

## 実行方法

```bash
uv run pytest tests/test_parse.py -s
```
