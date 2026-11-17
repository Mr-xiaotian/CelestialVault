# src/celestialvault/instances/inst_parse.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_parse.py`

## モジュール説明

HTML コンテンツ解析クラス `HTMLContentParser` を提供し、HTML 要素ツリーを再帰的に走査して、テキスト、画像、動画の情報を markdown リスト、動画リスト、画像リストとして抽出します。

## 依存関係

- `bs4.NavigableString` - BeautifulSoup のテキストノード
- `bs4.Tag` - BeautifulSoup のタグノード

## クラス

### `HTMLContentParser`

- 継承: なし
- 説明: HTML コンテンツを解析し、テキスト、画像、動画の情報を markdown リスト、動画リスト、画像リストとして抽出します。サブクラスで `get_image_info` と `get_video_info` メソッドを上書きして、情報抽出ロジックをカスタマイズできます。

- コンストラクタ: `__init__(self)` - 引数なし。

- メソッド:

  #### `init_list(self)`
  - シグネチャ: `init_list(self) -> None`
  - 説明: markdown、動画、画像のリストを初期化し、前回の解析結果をクリアします。
  - 初期化される属性:
    - `self.md_list` (`list[str]`): markdown テキストのリスト。
    - `self.video_list` (`list[tuple[str, str]]`): 動画情報のリスト `(名前, URL)`。
    - `self.img_list` (`list[tuple[str, str]]`): 画像情報のリスト `(名前, URL)`。

  #### `parse(self, element)`
  - シグネチャ: `parse(self, element: Tag) -> None`
  - 説明: 指定された HTML Tag 要素を解析します。まず `init_list()` を呼び出して前回の結果をクリアし、その後で要素ツリーを再帰的に走査します。
  - 引数:
    - `element` (`Tag`): 解析する HTML Tag 要素。

  #### `_traverse(self, element)`
  - シグネチャ: `_traverse(self, element: Tag) -> None`
  - 説明: HTML 要素ツリーを再帰的に走査し、テキスト、画像（`<img>` タグ）、動画（class に `"dplayer"` を含む要素）の情報をインスタンス属性へ追加します。
  - 引数:
    - `element` (`Tag`): 走査する HTML Tag 要素。

  #### `_handle_text(self, text_node)`
  - シグネチャ: `_handle_text(self, text_node: NavigableString) -> None`
  - 説明: テキストノードを処理し、空でないテキストを `md_list` に追加します。

  #### `_handle_image(self, img_name, img_url)`
  - シグネチャ: `_handle_image(self, img_name: str, img_url: str) -> None`
  - 説明: 画像を処理し、`![img_url](img_name)` を `md_list` に、`(img_name, img_url)` を `img_list` に追加します。

  #### `_handle_video(self, video_name, video_url)`
  - シグネチャ: `_handle_video(self, video_name: str, video_url: str) -> None`
  - 説明: 動画を処理し、HTML video タグを `md_list` に、`(video_name, video_url)` を `video_list` に追加します。

  #### `get_image_info(self, img_tag)`
  - シグネチャ: `get_image_info(self, img_tag: Tag) -> tuple[str, str]`
  - 説明: 画像関連の情報を取得するメソッドで、サブクラスで上書きできます。既定では `("unknown_img_name", "unknown_img_url")` を返します。
  - 引数:
    - `img_tag` (`Tag`): 画像情報を含む HTML Tag 要素。
  - 戻り値: `(画像名, 画像 URL)` のタプル。

  #### `get_video_info(self, video_tag)`
  - シグネチャ: `get_video_info(self, video_tag: Tag) -> tuple[str, str]`
  - 説明: 動画関連の情報を取得するメソッドで、サブクラスで上書きできます。既定では `("unknown_video_name", "unknown_video_url")` を返します。
  - 引数:
    - `video_tag` (`Tag`): 動画情報を含む HTML Tag 要素。
  - 戻り値: `(動画名, 動画 URL)` のタプル。

- 使用例:

```python
from bs4 import BeautifulSoup, Tag
from celestialvault.instances.inst_parse import HTMLContentParser

html = """
<div>
    <p>这是一段文本</p>
    <img src="https://example.com/img.png" alt="示例图片">
    <div class="dplayer" data-url="https://example.com/video.mp4">视频</div>
</div>
"""

# 自定义子类以提取真实的图片和视频信息
class MyParser(HTMLContentParser):
    def get_image_info(self, img_tag: Tag) -> tuple[str, str]:
        return img_tag.get("alt", ""), img_tag.get("src", "")

    def get_video_info(self, video_tag: Tag) -> tuple[str, str]:
        return "video", video_tag.get("data-url", "")

soup = BeautifulSoup(html, "html.parser")
parser = MyParser()
parser.parse(soup.find("div"))

print(parser.md_list)    # 提取的 markdown 文本列表
print(parser.img_list)   # 提取的图片列表
print(parser.video_list) # 提取的视频列表
```

- 関連: `inst_fetch.Fetcher` と組み合わせて HTML を取得してから解析できます。`inst_save.Saver` と組み合わせて抽出した内容を保存できます。
