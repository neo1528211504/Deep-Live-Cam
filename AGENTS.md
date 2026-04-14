# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Deep-Live-Cam is a standalone Python desktop application for real-time face swapping. It uses ONNX Runtime for ML inference and FFmpeg for video I/O. There are no microservices, databases, or web servers — everything runs as a single process.

### Prerequisites (already installed in VM snapshot)

- Python 3.12 with venv at `/workspace/venv`
- FFmpeg/FFprobe (system package)
- `python3.12-dev`, `python3-tk`, `build-essential` (for native extensions and GUI)

### Activating the environment

```bash
source /workspace/venv/bin/activate
```

### ML Models

Models live in `/workspace/models/`. The core models are:

- `inswapper_128.onnx` — auto-downloaded by `face_swapper.pre_check()` on first run
- `inswapper_128_fp16.onnx` — required by `pre_start()` check; download from HuggingFace
- `gfpgan-1024.onnx` — optional, for face enhancement
- InsightFace `buffalo_l` — auto-downloaded to `~/.insightface/models/` on first face detection

### Running the application

- **CLI mode** (headless, no display needed): `python run.py -s <source.jpg> -t <target.jpg> -o <output.jpg>`
- **GUI mode**: `python run.py` (requires a display server / Xvfb)
- The `--execution-provider cpu` flag forces CPU inference (no GPU required)

### Key gotchas

1. **TensorFlow CUDA warnings**: On startup, TensorFlow logs CUDA-related warnings/errors (cuFFT, cuDNN, cuBLAS registration). These are harmless when running on CPU and can be ignored.
2. **Model name mismatch**: `get_face_swapper()` loads `inswapper_128.onnx` (FP32), but `pre_start()` validates existence of `inswapper_128_fp16.onnx`. Both files should be present in `/workspace/models/`.
3. **No CUDA GPU in Cloud VM**: Use `--execution-provider cpu` for CLI operations. The app auto-detects available providers.
4. **`insightface` build**: Requires `python3.12-dev` and `build-essential` for Cython compilation during `pip install`.
5. **No automated test suite**: This project has no unit/integration tests. Testing is done by running face swap operations via CLI or GUI.
6. **Linting**: No linter configuration is present in the repository.
