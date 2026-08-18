# Pixi + uv CUDA template

A small, easy-to-modify Linux x86-64 environment for PyTorch 2.4.1 with CUDA
12.4. Pixi supplies uv and the CUDA Toolkit/NVCC. uv reads `.python-version`,
downloads that managed Python, creates `.venv`, and installs the packages in
`pyproject.toml`, including the explicit CUDA 12.4 PyTorch wheel.

## Prerequisites and setup

You need an NVIDIA GPU, a driver compatible with CUDA 12.4, Git, and
[Pixi](https://pixi.sh/latest/installation/). The CUDA toolkit is managed by
Pixi; no system toolkit is required.

```bash
pixi install
pixi run uv sync
```

Then verify the actual GPU runtime:

```bash
pixi run check-gpu
```

## Customize versions

Set Python in `.python-version`, CUDA tools in `pixi.toml`, and Python packages
in `pyproject.toml`. When changing CUDA, also change the PyTorch index URL to
the wheel variant you intend to use. Generated `pixi.lock` and `uv.lock` files
are intentionally ignored so the template stays simple to edit.

> **Important:** `CUDA_HOME` points at the Pixi environment because Pixi
> installs the Toolkit and NVCC. If you remove `cuda-toolkit` or `cuda-nvcc`,
> also remove `CUDA_HOME` from `pixi.toml`.

The heavier FAISS/PyTorch3D/Detectron2/FlashAttention environment is isolated
in `examples/research-stack/` and has its own README.

## Troubleshooting

- `torch.cuda.is_available()` is false: confirm Kaggle/local GPU allocation,
  inspect `nvidia-smi`, and use a driver compatible with CUDA 12.4.
- Driver/runtime mismatch: update the driver or select a CUDA/PyTorch wheel
  combination supported by it; do not mix arbitrary toolkit and wheel builds.
- Extension build fails: check free RAM/disk, compiler output, `CUDA_HOME`, and
  GPU compute-architecture support. The research stack is intentionally not
  part of the minimal default.
- An install fails after edits: remove locally generated locks and sync again.

Use GitHub's **Use this template**, fork, or copy the files. This project is
CC0: use and adapt it freely; no credit is required.
