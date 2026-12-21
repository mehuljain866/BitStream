<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.svg">
    <img src="assets/readme/hero-light.svg" width="100%" alt="BitStream lossless FFV1 video archival and LSB steganography architecture">
  </picture>
</p>

<p align="center">
  <a href="#use"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/btn-use-dark.svg"><img src="assets/readme/btn-use-light.svg" width="32%" alt="Encode &amp; Decode"></picture></a>&nbsp;
  <a href="#limitations"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/btn-limits-dark.svg"><img src="assets/readme/btn-limits-light.svg" width="32%" alt="Limitations"></picture></a>&nbsp;
  <a href="https://github.com/mehuljain866/BitStream/actions"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/btn-actions-dark.svg"><img src="assets/readme/btn-actions-light.svg" width="32%" alt="Actions Builds"></picture></a>
</p>

<p align="center">
  <strong>Desktop application for storing deflated ZIP archives in lossless FFV1 video frames or cover-video least-significant bits.</strong>
</p>

> [!WARNING]
> **Experimental format:** Do not treat BitStream videos as your only backup. Verify encoding and recovery on your own OpenCV/FFmpeg build before relying on it for important data.

> [!IMPORTANT]
> **Not encryption:** `BSTREAM1` is an unencrypted binary container. Anyone with the format specification can extract the embedded ZIP archive. Encrypt sensitive files before encoding.

## The details

| Component | Implementation |
| :--- | :--- |
| **Desktop UI** | `PySide6 >= 6.7` interface with drag-and-drop file/folder input and background worker threads (`main.py`) |
| **Video codec** | Lossless `FFV1` inside `.avi` containers via OpenCV (`index.py`) |
| **Container format** | Version 1 (`BSTREAM1` magic, 50-byte header with payload length and SHA-256 digest) |
| **Normal mode** | Writes container bytes directly to RGB channels (`3 bytes/pixel`, outputs `encoded.avi`) |
| **Steganography mode** | Embeds 1 bit per channel LSB across a cover video (`3 bits/pixel`, outputs `embedded_<name>.avi`) |
| **Output presets** | Resolutions `256x256`, `512x512`, `1024x1024`, `1920x1080` at `15`, `24`, `30`, or `60` fps |
| **Extraction guards** | SHA-256 verification, `zipfile.testzip()` CRC check, symlink/path-traversal rejection, `20 GiB` limit |
| **Downloads** | Windows, macOS, and Linux builds via [GitHub Releases](https://github.com/mehuljain866/BitStream/releases) and [GitHub Actions](https://github.com/mehuljain866/BitStream/actions) |

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/pipeline-dark.gif">
    <img src="assets/readme/pipeline-light.gif" width="100%" alt="BitStream end-to-end encode, readback verification, and safe extraction pipeline">
  </picture>
</p>

1. **Archive input:** Selected files or folders in `input/folder_to_encode` are compressed into a temporary `ZIP_DEFLATED` archive (symbolic links are rejected).
2. **Build container:** `index._make_container` prepends a 50-byte `BSTREAM1` header containing the format version, encoding mode (`0` normal, `1` LSB), 8-byte big-endian payload length, and 32-byte SHA-256 digest of the ZIP payload.
3. **Write video & verify readback:**
   - **Normal mode** packs container bytes directly into `width * height * 3` uint8 frame channels using `FFV1`.
   - **Steganography mode** checks cover-video capacity and writes one bit per channel via `(channel & 0xFE) | bit`.
   - Before replacing the target `.avi`, BitStream reopens the `.partial.avi` output, reads back the decoded bytes/bits, and validates the `BSTREAM1` header and SHA-256 digest.
4. **Decode & safe extract:** `index.extract` inspects the header to detect normal versus steganography mode automatically, verifies SHA-256 and ZIP CRCs (`testzip()`), and extracts through `_safe_extract` with path-traversal, special-file, and `20 GiB` uncompressed size checks.

## Container format v1

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/container-dark.gif">
    <img src="assets/readme/container-light.gif" width="100%" alt="BitStream Container v1 50-byte header anatomy and Direct RGB vs 1-bit LSB comparison">
  </picture>
</p>

The payload begins with a fixed 50-byte header:

| Field | Size | Details |
| :--- | ---: | :--- |
| Magic | 8 bytes | ASCII `BSTREAM1` |
| Version | 1 byte | Format version (`1`) |
| Mode | 1 byte | `0` for direct FFV1 frames, `1` for LSB steganography |
| ZIP payload length | 8 bytes | Unsigned big-endian integer |
| SHA-256 digest | 32 bytes | SHA-256 of the ZIP payload bytes |

Normal mode writes container bytes directly into frame RGB channels (`196,608` bytes/frame at `256x256`; `6,220,800` bytes/frame at `1920x1080`). LSB mode writes one bit per channel (`777,600` bytes/frame in a `1920x1080` cover video). Trailing capacity after the declared payload length is padding and is ignored on decode.

<a id="use"></a>
## Encode & Decode

### Encode

1. Open the **Encode** workspace.
2. Add files or folders via the file picker or drag and drop them into the window.
3. Open **Settings** to pick frame resolution (`256x256` to `1920x1080`), frame rate (`15`–`60` fps), and normal vs. LSB steganography mode.
4. In steganography mode, select a cover video whose total pixel channels hold at least `len(container) * 8` bits.
5. Select **Encode video**. Verified outputs are written to `output/encoded_video`.

### Decode

1. Open the **Decode** workspace.
2. Select a BitStream `.avi` file.
3. Select **Verify & Extract**. Recovered files are written to `output/extracted_files`.

The decoder detects normal versus steganography mode from the `BSTREAM1` header; your current settings toggle does not need to match the mode used when encoding. When **Sort recovered files by type** (`auto_sort`) is enabled, top-level extracted files are grouped into `Images`, `Documents`, `Programs`, `Videos`, `Audio`, or `Others`.

## Get started

Run from source:

```bash
git clone https://github.com/mehuljain866/BitStream.git
cd BitStream
python -m pip install -r requirements.txt
python main.py
```

On Windows, [`run_bitstream.bat`](run_bitstream.bat) launches `main.py` using the Python launcher (`py -3`) or `python` from `PATH`. Standalone binaries for Windows, macOS, and Linux are published on [GitHub Releases](https://github.com/mehuljain866/BitStream/releases) for version tags (`v*`).

<details>
<summary>Requirements &amp; platform notes</summary>

- **Python:** 3.10+ (`requirements.txt` pins `PySide6>=6.7,<7`, `opencv-python>=4.9`, and `numpy>=1.26`).
- **FFV1 support:** Requires an OpenCV/FFmpeg build with `FFV1` encoding and decoding enabled.
- **Linux desktop / Tk note:** The interface uses PySide6 and requires a graphical desktop session. Because [`index.py`](index.py) imports `tkinter.filedialog` at import time, Linux hosts also need `python3-tk` (along with `libgl1`, `libglib2.0-0`, `libxcb-cursor0`, and `libxkbcommon-x11-0`, as used in [the CI workflow](.github/workflows/build-executables.yml)).

</details>

## Tests

Run the container and safe-extraction regression suite with:

```bash
python -m unittest discover -s tests -v
```

These 7 tests in [`tests/test_bitstream.py`](tests/test_bitstream.py) verify normal and LSB container header round-trips, SHA-256 corruption detection, truncated payload rejection, invalid magic rejection, ZIP path-traversal blocking, and normal extraction. They do not replace end-to-end FFV1 codec round-trip tests on your target operating system.

<a id="limitations"></a>
## Limitations

- `FFV1` availability and byte-exact channel preservation depend on the installed OpenCV/FFmpeg build.
- Steganography payload capacity is bounded by the cover video's resolution and frame count (`width * height * 3 * frames` bits).
- LSB embedding modifies pixel values and breaks under lossy transcoding, resizing, color-space conversion, frame-rate changes, or video-platform re-encoding.
- BitStream does not encrypt payloads; encrypt archives separately if confidentiality is required.
- Extraction refuses ZIP archives whose uncompressed contents exceed `20 GiB`.

## Project files

| File | Role |
| :--- | :--- |
| [`main.py`](main.py) | PySide6 desktop window, drag-and-drop handling, settings dialog, and `QThread` job runner |
| [`index.py`](index.py) | `BSTREAM1` container framing, FFV1 encode/readback, LSB embedding, and guarded ZIP extraction |
| [`tests/test_bitstream.py`](tests/test_bitstream.py) | Unit tests for container integrity and Zip-Slip extraction safety |
| [`requirements.txt`](requirements.txt) | Runtime Python dependencies (`PySide6`, `opencv-python`, `numpy`) |
| [`run_bitstream.bat`](run_bitstream.bat) | Windows launcher script |
| [`IMPLEMENTATION_NOTES.md`](IMPLEMENTATION_NOTES.md) | Notes on the PySide6 UI migration and CI packaging |
| [`.github/workflows/build-executables.yml`](.github/workflows/build-executables.yml) | Regression test job and PyInstaller release builds for Windows, macOS, and Linux |

<details>
<summary>Runtime workspace directories &amp; settings schema</summary>

- `input/folder_to_encode/` — staged input files or folders prior to ZIP creation
- `cover_video/` — selected cover video for LSB steganography mode
- `output/encoded_video/` — verified `.avi` outputs (`encoded.avi` or `embedded_<cover>.avi`)
- `output/extracted_files/` — verified recovered files (sorted into category folders when `auto_sort` is `true`)
- `settings.json` — persisted JSON preferences (`resolution`, `fps`, `steganography`, `auto_sort`) written atomically via temp file replacement

</details>

## License

MIT License — see [`LICENSE`](LICENSE) (Copyright (c) 2026 Mehul Jain).
