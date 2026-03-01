# CLAUDE.md — AI YouTube Shorts Generator

This file provides guidance for AI assistants working on this codebase.

---

## Project Overview

**AI YouTube Shorts Generator** is a Python pipeline that automatically converts long-form YouTube videos (or local files) into short-form vertical clips suitable for YouTube Shorts / TikTok / Reels. The pipeline:

1. Downloads a YouTube video (or accepts a local file)
2. Transcribes audio via GPU-accelerated Whisper
3. Uses GPT-4o-mini to select the most engaging highlight segment
4. Crops the clip to 9:16 vertical format with intelligent face detection and motion tracking
5. Burns in styled subtitles

---

## Repository Structure

```
AI-Youtube-Shorts-Generator/
├── main.py                          # Orchestrator / entry point
├── run.sh                           # Shell wrapper (sets CUDA paths, activates venv)
├── Dockerfile                       # GPU-enabled container (CUDA 12.1, cudnn8)
├── docker-compose.yml              # Docker Compose with GPU passthrough
├── requirements.txt                # GPU/CUDA Python dependencies
├── requirements-cpu.txt            # CPU-only variant
├── haarcascade_frontalface_default.xml  # Haar cascade face detector
├── .env                            # API keys (NOT committed)
├── README.md                       # User-facing documentation
├── INSTALL_CPU.md                 # CPU-only setup guide (English + Chinese)
├── TextOverlay.md                 # Text overlay feature notes
│
├── Components/                     # Core processing modules
│   ├── YoutubeDownloader.py       # Video acquisition (YouTube + local files)
│   ├── Edit.py                    # Audio extraction and video clipping
│   ├── Transcription.py           # Whisper speech-to-text
│   ├── LanguageTasks.py           # GPT-4o-mini highlight selection
│   ├── FaceCrop.py                # Vertical cropping, face detection, motion tracking
│   ├── Subtitles.py               # Subtitle overlay rendering
│   ├── TextOverlay.py             # EnhancedTextOverlay class for dynamic captions
│   ├── Speaker.py                 # Speaker detection (DNN + VAD + lip sync)
│   └── SpeakerDetection.py        # Face detection pipeline utilities
│
└── models/
    ├── deploy.prototxt            # DNN face detector architecture
    └── res10_300x300_ssd_iter_140000_fp16.caffemodel  # DNN face detector weights
```

---

## Pipeline Flow

```
main.py
  ├── YoutubeDownloader.py  → download/load video
  ├── Edit.py::extractAudio()  → extract WAV audio
  ├── Transcription.py::transcribeAudio()  → Whisper transcription
  ├── LanguageTasks.py::GetHighlight()  → GPT-4o-mini picks best segment
  ├── [Interactive 15s approval: Enter/y=proceed, r=regenerate, n=cancel]
  ├── Edit.py::crop_video()  → extract the clip
  ├── FaceCrop.py::crop_to_vertical()  → 9:16 crop with face/motion logic
  ├── Subtitles.py::add_subtitles_to_video()  → burn in captions
  ├── FaceCrop.py::combine_videos()  → merge cropped video + audio
  └── Cleanup temp files → output {title}_{session_id}_short.mp4
```

---

## Development Environment

### Prerequisites

- Python 3.10+
- FFmpeg (system package)
- ImageMagick (required for MoviePy subtitle rendering)
- NVIDIA GPU + CUDA 12.1 + cuDNN 8 (for GPU mode)
- OpenAI API key

### Setup (GPU)

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # then add OPENAI_API key
./run.sh "https://youtu.be/VIDEO_ID"
```

### Setup (CPU)

```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements-cpu.txt
```

### Environment Variables

Create a `.env` file in the project root:

```
OPENAI_API=your_openai_api_key_here
```

This is loaded by `python-dotenv` in `Components/LanguageTasks.py`. If missing, the app raises:
```
ValueError: API key not found. Make sure it is defined in the .env file.
```

### Docker

```bash
# GPU-enabled
docker-compose up --build
docker-compose run youtube-shorts-generator ./run.sh "video_url"
```

The `Dockerfile` uses `nvidia/cuda:12.1.0-cudnn8-runtime-ubuntu22.04` and fixes the ImageMagick security policy needed for subtitle rendering.

---

## Running the Application

```bash
# Interactive (prompts for URL, then resolution, then approve/reject)
./run.sh

# Pass URL directly (5s resolution selection timeout → auto-selects highest)
./run.sh "https://youtu.be/VIDEO_ID"

# Use a local video file
./run.sh "/path/to/video.mp4"

# Batch processing — bypasses interactive approval
./run.sh --auto-approve "https://youtu.be/VIDEO_ID"

# Run multiple instances concurrently (session IDs prevent filename conflicts)
./run.sh "url1" & ./run.sh "url2" &
```

Output filename format: `{slugified-title}_{8-char-session-id}_short.mp4`

---

## Key Configuration (Hardcoded Defaults)

These values live in the source files. Modify them directly when needed:

| Parameter | File | Default |
|-----------|------|---------|
| Target clip duration | `LanguageTasks.py` | 2 minutes |
| LLM model | `LanguageTasks.py` | `gpt-4o-mini` |
| LLM temperature | `LanguageTasks.py` | `1.0` |
| Subtitle font | `Subtitles.py` | Franklin-Gothic |
| Font size | `Subtitles.py` | 6.5% of video height (≈80px) |
| Font color | `Subtitles.py` | `#2699ff` (blue) |
| Stroke color / width | `Subtitles.py` | black / 2px |
| Output aspect ratio | `Subtitles.py` | 9:16 |
| Haar cascade sensitivity | `FaceCrop.py` | `minNeighbors=8` |
| Motion smoothing | `FaceCrop.py` | 90% prev + 10% new |
| Motion threshold | `FaceCrop.py` | `2.0` (optical flow magnitude) |
| Video bitrate | `FaceCrop.py` | `3000k` |
| Approval timeout | `main.py` | 15 seconds |
| Resolution timeout | `YoutubeDownloader.py` | 5 seconds |

---

## Code Conventions

### Naming

- **Functions**: `snake_case` (e.g., `crop_to_vertical`, `extract_audio`)
- **Classes**: `PascalCase` (e.g., `EnhancedTextOverlay`)
- **Component filenames**: `PascalCase` (e.g., `FaceCrop.py`, `Subtitles.py`)
- **Variables**: `snake_case` locals, `UPPER_CASE` constants

### Patterns Used

**Session-based concurrency** (`main.py`):
```python
session_id = str(uuid.uuid4())[:8]
temp_file = f"{file_base}_{session_id}.ext"
```
Always use session IDs on intermediate temp files to allow parallel runs.

**Timeout-based input** (`YoutubeDownloader.py`, `main.py`):
```python
import select
ready, _, _ = select.select([sys.stdin], [], [], timeout_seconds)
if ready:
    user_input = sys.stdin.readline().strip()
else:
    # fall back to default
```

**LLM structured output** (`LanguageTasks.py`):
Uses LangChain `with_structured_output` and Pydantic models for reliable JSON parsing:
```python
class JSONResponse(BaseModel):
    start: int
    end: int
    title: str
    reason: str

chain = llm.with_structured_output(JSONResponse)
```

**Graceful degradation** (`FaceCrop.py`):
- Faces detected → static face-centered crop
- No faces → half-width motion-tracked crop using optical flow

### Error Handling

- Use specific `except (ValueError, TypeError)` rather than bare `except:`
- Print meaningful error messages with context before returning `None`
- Validate LLM output (timestamps in range, `end > start`) before proceeding

### What to Avoid

- Do not use bare `except:` — catch specific exceptions
- Do not hard-code absolute paths; keep relative paths for portability
- Do not skip the `session_id` prefix on temp files (breaks concurrent runs)
- Do not commit `.env`, video files (`*.mp4`, `*.webm`, `*.wav`), or venv
- Do not add global mutable state (see `Frames` in `Speaker.py` as an anti-pattern)

---

## Adding a New Processing Step

1. Create `Components/MyStep.py` with a clearly named function
2. Import and call it in `main.py` in the appropriate pipeline position
3. Use the `session_id` for any temp files your step creates
4. Clean up temp files at the end of `main.py`'s cleanup block
5. Document any new environment variables or configurable parameters in this file and in `README.md`

---

## Testing

There is **no automated test suite**. Current testing approach:

- `test_fix.py` — manually tests `crop_to_vertical()` on the first video in `videos/`
- `verify_cuda.py` — validates CUDA availability and Whisper model loading
- Manual end-to-end runs with real YouTube URLs

When adding features:
- Test with a short (< 5 min) local video file first: `./run.sh /path/to/test.mp4`
- Verify output file exists and plays correctly
- Check GPU memory usage with `nvidia-smi` during Whisper transcription

---

## Common Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| `ValueError: API key not found` | Missing `.env` | Create `.env` with `OPENAI_API=...` |
| `ImageMagick policy error` | Default IM security policy | Run: `sudo sed -i 's/rights="none" pattern="@\*"/rights="read|write" pattern="@*"/' /etc/ImageMagick-6/policy.xml` |
| CUDA not detected | Wrong CUDA version or path | Run `verify_cuda.py`; ensure `LD_LIBRARY_PATH` is set (handled by `run.sh`) |
| `face_cascade not loaded` | Missing haar cascade file | Ensure `haarcascade_frontalface_default.xml` is in repo root |
| OpenCV `VideoWriter` error | Codec not available | Check FFmpeg installation; try different codec in `FaceCrop.py` |

---

## Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `torch` | 2.7.1 | ML framework (GPU) |
| `faster-whisper` | 1.0.1 | Speech-to-text transcription |
| `openai` | 1.109.1 | GPT-4o-mini API |
| `langchain` | 0.3.25 | LLM orchestration |
| `langchain-openai` | 0.3.0 | LangChain OpenAI integration |
| `moviepy` | 1.0.3 | Video composition and subtitle overlay |
| `opencv-python` | 4.8.1.78 | Computer vision (face detection, optical flow) |
| `ffmpeg-python` | 0.2.0 | Video processing via FFmpeg |
| `pytubefix` | 9.1.1 | YouTube video downloading |
| `pydantic` | 2.11.5 | Structured output validation |
| `python-dotenv` | 1.0.1 | `.env` file loading |
| `webrtcvad-wheels` | 2.0.14 | Voice activity detection |

---

## License

MIT — Copyright © 2024 SamurAIGPT. Commercial use permitted.
