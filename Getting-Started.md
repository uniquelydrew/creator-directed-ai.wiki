# Getting Started

## Requirements

Use Python 3.10 through 3.12. The deterministic reference workflows run on Windows, macOS, and Linux without a GPU, model weights, or network connection after installation.

```bash
git clone https://github.com/uniquelydrew/creator-directed-ai.git
cd creator-directed-ai
python -m pip install -e '.[dev]'
python -m pytest -q
```

## First generation

The default reference backend is deterministic and does not perform machine-learning inference:

```bash
creator-ai "A forest at dawn" --domain writing --seed 42
creator-ai "A forest at dawn" --domain visual --seed 42
```

The plain CLI mode is a quick interface demonstration. Use the signed workflow for an auditable creator lifecycle.

## Optional text model

The optional Transformers backend uses a pinned SmolLM2 snapshot. Model installation is explicit; inference only resolves already cached files:

```bash
python -m pip install -e '.[text]'
creator-ai provision-text
creator-ai "Write a short opening paragraph" --domain writing --backend text
```

See [[Models and License Policy]] before using any downloaded model.
