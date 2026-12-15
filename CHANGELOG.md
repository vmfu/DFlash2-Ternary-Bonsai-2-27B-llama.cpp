# Changelog

Notable changes to this project. The cards are identified by their SHA-256;
the numbers behind every statement are in [docs/measurements.md](docs/measurements.md).

## [1.0.0] - 2026-12-15

### Added

- Adapted draft cards for Ternary Bonsai 2 27B on stock llama.cpp: `DFlash2-Ternary-Bonsai-2-27B-llama.cpp-Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` (recommended) and `DFlash2-Ternary-Bonsai-2-27B-llama.cpp-Q4_K_M-TQ4_K_Q6_K.gguf`.
- The draft body is copied byte for byte from incoai/Qwen3.8-27B-DFlash2; the two tables are the target's `token_embd.weight` and `output.weight` unwrapped to the primal basis.
- Measured on stock b12345 against the bare target and the MTP head: compact card `tau` 2.38 (MTP 2.04), decode 83.0 t/s (target 60.5, MTP 71.2).
- Build code (`dflash_adapt`), tests and the measured numbers (`docs/measurements.md`).
