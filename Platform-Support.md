# Platform Support

Deterministic reference workflows support Python 3.10–3.12 on Windows, macOS, and Linux. They need a normal CPU installation only.

The optional Transformers text backend has additional dependency and memory requirements. It runs only after explicit provisioning of the pinned model snapshot and performs local cached inference. CPU performance and memory usage depend on the host; it is an experimental baseline rather than a production authoring model.

Learned visual, music, and voice backends are not part of v0.1. The supplied SVG, MIDI, and WAV backends exist to exercise the common local workflow and provenance contract without a GPU or downloaded weights.
