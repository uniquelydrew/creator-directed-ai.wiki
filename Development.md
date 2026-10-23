# Development

Install development dependencies and run the repository checks:

```bash
python -m pip install -r requirements-dev.lock
python -m pip install -e .
python -m pytest -q
python -m ruff check .
python -m mypy src/creator_ai
```

CI runs the same test, lint, and type-check gates on Windows and Linux with Python 3.10, 3.11, and 3.12.

## Contribution requirements

Keep reference behavior deterministic and offline. Do not add implicit downloads, telemetry, untrusted model-code execution, private creative assets, model weights, generated creator workspaces, secrets, or key files to the repository. New backends must remain optional and return provenance-compatible records.

Review `CONTRIBUTING.md`, `SECURITY.md`, and `CODE_OF_CONDUCT.md` in the source repository before submitting a change.
