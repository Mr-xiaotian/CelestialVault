# src/celestialvault/tools/AudioProcessing.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/tools/AudioProcessing.py](../../src/celestialvault/tools/AudioProcessing.py)

## Module Description

Audio processing utility module that provides MP3 to WAV format conversion, supporting both single-file conversion and batch directory conversion. Conversion results are uniformly 22050 Hz, mono, `pcm_s16le` encoded.

## Imports

```python
from pathlib import Path
from pydub import AudioSegment
```

> External dependency: `pydub`'s MP3 decoding and WAV export actually invoke **FFmpeg**, so an executable `ffmpeg` must be available in the system `PATH`; otherwise `AudioSegment.from_mp3` / `export` will fail.

## Top-level Functions

### `convert_mp3_to_wav`

- Signature: `def convert_mp3_to_wav(mp3_path: Path, wav_path: Path)`
- Description: Converts the specified mp3 file to a wav file; automatically creates the parent directory of `wav_path`, with export parameters `-ar 22050 -ac 1 -acodec pcm_s16le`
- Parameters:
  - `mp3_path` (Path): Path to the mp3 file
  - `wav_path` (Path): Path to the wav file
- Returns: None
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.AudioProcessing import convert_mp3_to_wav

  convert_mp3_to_wav(Path("audio/song.mp3"), Path("output/song.wav"))
  ```
- Related: `convert_mp3_dir`

### `convert_mp3_dir`

- Signature: `def convert_mp3_dir(dir_path: Path) -> dict[tuple[str, str], list[Path]]`
- Description: Converts all mp3 files in the specified directory (including subdirectories) to wav files, with the output directory named after the original directory plus the `_mp3towav` suffix; internally calls `handle_dir_files` with `execution_mode="serial"`
- Parameters:
  - `dir_path` (Path): The directory containing the mp3 files
- Returns: A processing result dictionary whose keys are `(exception type name, exception message)` and whose values are lists of output paths of the files that failed
- Usage Example:
  ```python
  from pathlib import Path
  from celestialvault.tools.AudioProcessing import convert_mp3_dir

  errors = convert_mp3_dir(Path("audio/mp3_files"))
  if errors:
      print("转换失败的文件:", errors)
  ```
- Related: `convert_mp3_to_wav`, `celestialvault.tools.FileOperations.handle_dir_files`
