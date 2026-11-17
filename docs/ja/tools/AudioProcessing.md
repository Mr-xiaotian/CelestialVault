# src/celestialvault/tools/AudioProcessing.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/tools/AudioProcessing.py](../../src/celestialvault/tools/AudioProcessing.py)

## モジュール説明

音声処理ツールモジュールです。MP3 から WAV への形式変換機能を提供し、単一ファイルの変換とディレクトリ単位の一括変換に対応します。変換結果は 22050 Hz、モノラル、`pcm_s16le` エンコードに統一されます。

## 依存関係

```python
from pathlib import Path
from pydub import AudioSegment
```

> 外部依存：`pydub` の MP3 デコードと WAV エクスポートは実際には **FFmpeg** を呼び出すため、システムの `PATH` から `ffmpeg` を実行できる必要があります。そうでない場合、`AudioSegment.from_mp3` / `export` は失敗します。

## トップレベル関数

### `convert_mp3_to_wav`

- シグネチャ: `def convert_mp3_to_wav(mp3_path: Path, wav_path: Path)`
- 説明: 指定した mp3 ファイルを wav ファイルに変換します。`wav_path` の親ディレクトリを自動的に作成し、エクスポート時の引数は `-ar 22050 -ac 1 -acodec pcm_s16le` です
- 引数:
  - `mp3_path` (Path): mp3 ファイルのパス
  - `wav_path` (Path): wav ファイルのパス
- 戻り値: なし
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.AudioProcessing import convert_mp3_to_wav

  convert_mp3_to_wav(Path("audio/song.mp3"), Path("output/song.wav"))
  ```
- 関連: `convert_mp3_dir`

### `convert_mp3_dir`

- シグネチャ: `def convert_mp3_dir(dir_path: Path) -> dict[tuple[str, str], list[Path]]`
- 説明: 指定したディレクトリ（サブディレクトリを含む）配下のすべての mp3 ファイルを wav ファイルに変換します。出力ディレクトリ名は元のディレクトリ名に `_mp3towav` を付加したものになります。内部では `execution_mode="serial"` で `handle_dir_files` を呼び出します
- 引数:
  - `dir_path` (Path): mp3 ファイルが存在するディレクトリ
- 戻り値: 処理結果の辞書。キーは `(例外の型名, 例外メッセージ)`、値はエラーが発生したファイルの出力パスのリスト
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.AudioProcessing import convert_mp3_dir

  errors = convert_mp3_dir(Path("audio/mp3_files"))
  if errors:
      print("转换失败的文件:", errors)
  ```
- 関連: `convert_mp3_to_wav`, `celestialvault.tools.FileOperations.handle_dir_files`
