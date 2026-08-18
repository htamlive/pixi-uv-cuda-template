# Pixi + uv CUDA template

A small, reproducible Linux x86-64 environment for PyTorch 2.4.1 with CUDA
12.4. Pixi supplies Python, the CUDA toolkit/NVCC, and uv; uv installs the
explicit CUDA 12.4 PyTorch wheel.

## Prerequisites and setup

You need an NVIDIA GPU, a driver compatible with CUDA 12.4, Git, and
[Pixi](https://pixi.sh/latest/installation/). The CUDA toolkit is managed by
Pixi; no system toolkit is required.

```bash
pixi install --locked
pixi run setup
```

Then verify the actual GPU runtime:

```bash
pixi run check-gpu
```

## Customize versions

Keep the constraints in `pixi.toml`, `.python-version`, and `pyproject.toml`
consistent. When changing CUDA, also change the PyTorch index URL to the wheel
variant you intend to use. Regenerate and review both lockfiles:

```bash
pixi lock
pixi run uv lock
pixi lock --check
pixi run uv lock --check
```

The heavier FAISS/PyTorch3D/Detectron2/FlashAttention environment is isolated
in `examples/research-stack/` and has its own README and locks.

## Troubleshooting

- `torch.cuda.is_available()` is false: confirm Kaggle/local GPU allocation,
  inspect `nvidia-smi`, and use a driver compatible with CUDA 12.4.
- Driver/runtime mismatch: update the driver or select a CUDA/PyTorch wheel
  combination supported by it; do not mix arbitrary toolkit and wheel builds.
- Extension build fails: check free RAM/disk, compiler output, `CUDA_HOME`, and
  GPU compute-architecture support. The research stack is intentionally not
  part of the minimal default.
- A locked install fails after edits: regenerate both locks and commit them.

Use GitHub's **Use this template**, fork, or copy the files. This project is
CC0: use and adapt it freely; no credit is required.
