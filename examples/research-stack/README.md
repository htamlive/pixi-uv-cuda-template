# Research stack example

This is a standalone, opt-in example containing the heavier FAISS GPU,
torchvision/audio, PyTorch3D, Detectron2, Ninja, and FlashAttention stack. It
does not affect the repository-root environment.

From this directory:

```bash
pixi install
pixi run uv sync
pixi run check-gpu
```

Several dependencies compile CUDA/C++ extensions. Expect a long first build,
substantial disk use, and failures on low-memory machines. Keep the NVIDIA
driver new enough for CUDA 12.4. Pixi intentionally provides only uv and the
CUDA build toolchain; uv manages Python from `.python-version` and all Python
packages in `.venv`. Generated locks are ignored.

> **Important:** if you remove `cuda-toolkit` or `cuda-nvcc`, also remove
> `CUDA_HOME` from `pixi.toml`.
