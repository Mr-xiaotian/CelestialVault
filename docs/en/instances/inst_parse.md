# src/celestialvault/instances/inst_parse.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_parse.py`

## Module Description

Provides the HTML content parsing class `HTMLContentParser`, used to recursively traverse an HTML element tree and extract text, image, and video information into a markdown list, a video list, and an image list.

## Imports

- `bs4.NavigableString` - BeautifulSoup text node
- `bs4.Tag` - BeautifulSoup tag node

## Classes

### `HTMLContentParser`

- Inherits: None
- Description: Parses HTML content and extracts text, image, and video information into a markdown list, a video list, and an image list. Subclasses can override the `get_image_info` and `get_video_info` methods to customize the information extraction logic.

- Constructor: `__init__(self)` - no parameters.

- Methods:

  #### `init_list(self)`
  - Signature: `init_list(self) -> None`
  - Description: Initializes the markdown, video, and image lists, clearing the results of the previous parse.
  - Initialized attributes:
    - `self.md_list` (`list[str]`): List of markdown text.
    - `self.video_list` (`list[tuple[str, str]]`): List of video information `(name, URL)`.
    - `self.img_list` (`list[tuple[str, str]]`): List of image information `(name, URL)`.

  #### `parse(self, element)`
  - Signature: `parse(self, element: Tag) -> None`
  - Description: Parses the specified HTML Tag element; first calls `init_list()` to clear the previous results, then recursively traverses the element tree.
  - Parameters:
    - `element` (`Tag`): The HTML Tag element to parse.

  #### `_traverse(self, element)`
  - Signature: `_traverse(self, element: Tag) -> None`
  - Description: Recursively traverses the HTML element tree, adding text, image (`<img>` tags), and video (elements whose class contains `"dplayer"`) information to the instance attributes.
  - Parameters:
    - `element` (`Tag`): The HTML Tag element to traverse.

  #### `_handle_text(self, text_node)`
  - Signature: `_handle_text(self, text_node: NavigableString) -> None`
  - Description: Handles text nodes, adding non-empty text to `md_list`.

  #### `_handle_image(self, img_name, img_url)`
  - Signature: `_handle_image(self, img_name: str, img_url: str) -> None`
  - Description: Handles images, adding `![img_url](img_name)` to `md_list` and `(img_name, img_url)` to `img_list`.

  #### `_handle_video(self, video_name, video_url)`
  - Signature: `_handle_video(self, video_name: str, video_url: str) -> None`
  - Description: Handles videos, adding an HTML video tag to `md_list` and `(video_name, video_url)` to `video_list`.

  #### `get_image_info(self, img_tag)`
  - Signature: `get_image_info(self, img_tag: Tag) -> tuple[str, str]`
  - Description: Method for getting image-related information, which can be overridden in subclasses. Returns `("unknown_img_name", "unknown_img_url")` by default.
  - Parameters:
    - `img_tag` (`Tag`): The HTML Tag element containing the image information.
  - Returns: An `(image name, image URL)` tuple.

  #### `get_video_info(self, video_tag)`
  - Signature: `get_video_info(self, video_tag: Tag) -> tuple[str, str]`
  - Description: Method for getting video-related information, which can be overridden in subclasses. Returns `("unknown_video_name", "unknown_video_url")` by default.
  - Parameters:
    - `video_tag` (`Tag`): The HTML Tag element containing the video information.
  - Returns: A `(video name, video URL)` tuple.

- Usage Example:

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

- Related: Can be used with `inst_fetch.Fetcher` to fetch HTML and then parse it; can be used with `inst_save.Saver` to save the extracted content.
