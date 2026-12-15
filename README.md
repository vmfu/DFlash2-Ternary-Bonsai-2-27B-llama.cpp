# Build code and measurements for a DFlash2 draft for Ternary Bonsai 2 27B on llama.cpp

[![Model on Hugging Face](https://img.shields.io/badge/Hugging_Face-Model-ffc61c?logo=huggingface)](https://huggingface.co/ARRANCORE/DFlash2-Ternary-Bonsai-2-27B-llama.cpp)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhuggingface.co%2Fapi%2Fmodels%2FARRANCORE%2FDFlash2-Ternary-Bonsai-2-27B-llama.cpp&query=%24.downloads&label=downloads&color=yellow))](https://huggingface.co/ARRANCORE/DFlash2-Ternary-Bonsai-2-27B-llama.cpp)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![Tests](https://img.shields.io/badge/tests-unittest-green)](tests/)

<div align="center"><sub>No sponsor, no funding: this project runs on stars alone. If this helped, leave a <b>★</b> — and a ♥ on the <a href="https://huggingface.co/ARRANCORE/DFlash2-Ternary-Bonsai-2-27B-llama.cpp">model card</a>.</sub></div>

**Build code and measurements for a DFlash2 draft model that drafts for Ternary Bonsai 2 27B on stock llama.cpp.**

The model card with the measurements is [hf/README.md](hf/README.md) — the same text is published at [ARRANCORE/DFlash2-Ternary-Bonsai-2-27B-llama.cpp](https://huggingface.co/ARRANCORE/DFlash2-Ternary-Bonsai-2-27B-llama.cpp).

## Contents

- `hf/README.md` — the model card: what is in the repository, memory per card, quick start, `tau` per verification round, lossless check.
- `dflash_adapt/` — the build code: reads the target's `prism.hadamard` tables, unwraps them to the primal basis, quantizes them with the engine's own `llama-quantize` and writes the card (`python -m dflash_adapt.build`).
- `card/build.json` — the exact inputs of every published card: target file, body, table types, SHA-256 of inputs and outputs.
- `docs/measurements.md` — every number of the card with its run manifest.
- `tests/` — unit tests of the parts that must be bit-faithful (Hadamard transform, Q8_0 encoder, GGUF round-trips).

## Build

```bash
python -m dflash_adapt.build --target <target>-Q2_0.gguf --base-draft <draft-body>.gguf \
    --out DFlash2-Ternary-Bonsai-2-27B-llama.cpp-Q4_K_M-TQ2_K_Q6_K-DV98304.gguf \
    --tables llama-quantize --emb-type Q4_K --head-type Q6_K --llama-quantize <llama.cpp bin dir>
python -m unittest discover -s tests
```

The cards carry the tables of the target unwrapped from its Hadamard-rotated basis; see [hf/README.md](hf/README.md) for the problem, the criterion for other targets and the measured numbers.

## License

Apache 2.0. See [NOTICE.txt](NOTICE.txt) for upstream attribution.
