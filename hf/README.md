---
license: apache-2.0
library_name: llama.cpp
pipeline_tag: text-generation
base_model: prism-ml/Ternary-Bonsai-2-27B-gguf
base_model_relation: adapter
tags:
- gguf
- llama.cpp
- llama-cpp
- dflash
- dflash2
- speculative-decoding
- draft-model
- ternary
- bonsai
- prismml
- hadamard
- multilingual
- qwen3.8
- 27B
---

# DFlash2 draft for Ternary Bonsai 2 27B on llama.cpp and its forks

<div align="center"><sub>No sponsor, no funding: this project runs on likes alone. If this card helped, tap <b>♥</b> on the Hub.</sub></div>

**A DFlash2 draft model (Qwen3.8-27B backbone by Inco AI) adapted to draft for [Ternary Bonsai 2 27B](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf), bringing speculative decoding to the ternary target on unpatched llama.cpp while preserving the target's outputs.**

Because the fix lives in the card and not in the engine, nothing in it is specific to one build: the card is made for llama.cpp and for the builds derived from it, and none of them needs a patch of its own. It loads and drafts on stock llama.cpp (b12345), on the mainline build b13304 and on Unsloth's build `b12966-mix-034de92`; all three were tried on one RTX 4070 Ti SUPER 16 GB (see [Running on other builds](#running-on-other-builds)).

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)
[![llama.cpp](https://img.shields.io/badge/runtime-llama.cpp%20%2B%20forks-green)](https://github.com/ggml-org/llama.cpp)
[![GGUF](https://img.shields.io/badge/format-GGUF-lightgrey)](https://huggingface.co/docs/hub/gguf)
[![Target](https://img.shields.io/badge/target-Ternary%20Bonsai%202%2027B-orange)](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf)
[![Code](https://img.shields.io/badge/build%20code-GitHub-black)](https://github.com/vmfu/DFlash2-Ternary-Bonsai-2-27B-llama.cpp)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhuggingface.co%2Fapi%2Fmodels%2FARRANCORE%2FDFlash2-Ternary-Bonsai-2-27B-llama.cpp&query=%24.downloads&label=downloads&color=yellow)](https://huggingface.co/ARRANCORE/DFlash2-Ternary-Bonsai-2-27B-llama.cpp?tab=downloads)

Draft backbone: **Qwen3.8-27B-DFlash2** by [Inco AI](https://huggingface.co/incoai) (1.9B parameters) · Target: **Ternary Bonsai 2 27B, Q2_0** by [Prism ML](https://huggingface.co/prism-ml) · Runtime: **llama.cpp**, stock (tested on b12345 and b13304) and derived builds (tested on Unsloth's `b12966-mix-034de92`) · Build code and measurements: [GitHub](https://github.com/vmfu/DFlash2-Ternary-Bonsai-2-27B-llama.cpp) · [Model page](https://huggingface.co/ARRANCORE/DFlash2-Ternary-Bonsai-2-27B-llama.cpp)

## The problem

Ternary Bonsai 2 27B is a *Hadamard-latent* model: llama.cpp loads its token embedding table rotated and every weight that reads the residual stream folded (`prism.hadamard`). The target restores the primal basis inside its own graph, right after the embedding lookup.

![The target graph, the broken draft and the adapted draft](diagrams/problem.svg)

A DFlash2 draft has no embedding table and no output head of its own. It borrows both from the target and uses them as they are. On a Hadamard-latent target that means rotated embedding rows and a folded head, so every drafted token is rejected. Measured on this target with the unadapted draft (the same body, no tables): acceptance is exactly 0 (0 of 4,772 drafted tokens over 2 cells of 598 rounds), `tau` 1.00, and decode falls to 36.3 / 36.1 t/s against 60.5 t/s for the bare target, because the target still pays for every useless draft round.

There are two independent gaps, as on Bonsai 2.5: fixing only the embedding still yields zero acceptance, because the borrowed head is folded. The fix for this target is the same as for its successor: ship both tables in the primal basis inside the card.

## Which targets need this card

Not every model tagged *Hadamard* needs an adapted draft. The test is in the GGUF header of the target (`prism.hadamard.*` keys), and it has three outcomes:

| What the header says | What a borrowing draft sees | Needs this card? |
|---|---|---|
| `prism.hadamard.version = 1`, `inverse_weight_names` holds `token_embd.weight`, and `output.weight` is in `weight_names` | rotated embedding rows **and** a folded head | **yes — both tables** (this is how Ternary Bonsai 2 27B stores them; block size 1024) |
| `prism.hadamard.version = 2` with `tied_output = true` (no `output.weight` in the file) | rotated embedding rows; the head *is* the rotated table | **yes — an embedding table and a head of its own** (the card carries the unwrapped table as both) |
| only block weights folded (`weight_names` without the tables, no `inverse_weight_names`) | primal tables, usable as they are | no — a stock full-vocabulary draft works |

Fixing only the embedding is not enough on a target of the first kind: the borrowed head stays folded and acceptance stays at zero. The fix lives in the card, never in the engine: the two tensors are optional in the DFlash architecture, so a card that carries them in the primal basis loads on stock llama.cpp and on the builds derived from it.

## What is in this repository

Two adapted draft cards. Each one is the DFlash2 draft body (the original **Q4_K_M** one copied byte for byte) plus two tensors in the primal basis: `token_embd.weight` and `output.weight`, unwrapped from this target's tables. Both are optional tensors of the DFlash architecture, so llama.cpp uses them instead of borrowing. The variants differ in the embedding quantization and in the size of the draft vocabulary. The tables of Bonsai 2 are not those of Bonsai 2.5 (different SHA-256 of the raw tables), so the cards of the Bonsai 2.5 repository do not apply here and these do not apply there.

| File | Embedding table | Head table | Size | Draft vocabulary | Draft in VRAM | Draft in host RAM | Window on a 16 GB GPU* |
|---|---|---|---|---|---|---|---|
| `DFlash2-Ternary-Bonsai-2-27B-llama.cpp-Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` (recommended) | Q2_K (398 MiB) | Q6_K, 98,304 rows (395 MiB) | 1.88 GiB | 98,304 tokens¹ | 1522 MiB | 398 MiB | not measured* |
| `DFlash2-Ternary-Bonsai-2-27B-llama.cpp-Q4_K_M-TQ4_K_Q6_K.gguf` | Q4_K (682 MiB) | Q6_K (995 MiB) | 2.75 GiB | full (248,320) | 2122 MiB | 682 MiB | not measured* |

\* window sizes were not measured for this target. VRAM free after load at an 8k context with a q8_0 cache on stock b12345: 4579 MiB with the full-vocabulary card, 4987 MiB with the compact card; the bare target takes 6,966 MiB of VRAM. The Bonsai 2.5 cards, built from the same draft body, held 185,600 (full vocabulary) and 211,968 (compact) tokens of context on a 16 GB GPU; expect the same order here and check `offloaded 65/65 layers`.

¹ The recommended card carries a **reduced draft vocabulary**: the head has 98,304 rows and a `d2t` table maps them to the target's token ids. A token outside this list is never drafted. The list is the one published by kristobalus for Bonsai 2 (Apache 2.0); the tokenizers of Qwen3.5 and Qwen3.8 share it. On this target the compact card earned the higher `tau` of the two in both passes (see below), so the shorter vocabulary cost nothing measurable on our material; long material with rare tokens was not measured. The full-vocabulary card is there for those who do not want the reduction.

SHA-256:

```
57028c641137c82c05fc32c4a38e47ec0f1fcde992154bfc508780aa82f380fc  ...-Q4_K_M-TQ2_K_Q6_K-DV98304.gguf
1b2cff108c98059678d748f2f946177820aac3b492e47ebab9fc027e090b3b22  ...-Q4_K_M-TQ4_K_Q6_K.gguf
```

## What takes memory

A draft card has three parts, and two of them occupy VRAM:

| Part | Where it lives | Why |
|---|---|---|
| Draft body: 5 layers and the candidate selector, about 1,127 MiB | VRAM | Runs on the GPU at every draft step |
| Head (`output.weight`) | VRAM | Read in full at every draft step; its size sets the VRAM cost and the window |
| Embedding (`token_embd.weight`) | Host memory (pinned) | One row is read per token, so llama.cpp keeps it out of VRAM; it counts against system RAM only |

Per card, as reported by the server at load time:

| Card | Draft body, VRAM | Head, VRAM | Embedding, host RAM | VRAM total | Host RAM total |
|---|---|---|---|---|---|
| Full vocabulary (Q4_K + Q6_K) | 1,127 MiB | 995 MiB | 682 MiB | 2122 MiB | 682 MiB |
| Compact (Q2_K + Q6_K, 98,304 tokens) — recommended | 1,127 MiB | 395 MiB | 398 MiB | **1522 MiB** | 398 MiB |

For reference: the target alone takes 6,966 MiB of VRAM and 341 MiB of host memory of VRAM, and the vendor's MTP head (the `-mtp` files, PQ2_0) adds its own block on top of that.

## Quick start

Requirements: a llama.cpp build, stock or derived, with the Hadamard activation runtime (release [b11556](https://github.com/ggml-org/llama.cpp/releases/tag/b11556) or newer, which the Q2_0 target needs anyway) and DFlash2 draft support. Tested on stock b12345, mainline b13304 and Unsloth's `b12966-mix-034de92`, CUDA 13.5, RTX 4070 Ti SUPER 16 GB. The `Q2_0` file is the one that runs on stock llama.cpp (release b11556 or newer); `PTQ1_0` needs a build from 14 December 2026 or newer, `PQ2_0` only the PrismML fork.

Use the **base** target file, `Ternary-Bonsai-2-27B-Q2_0.gguf`. A file with a built-in MTP head (such as `y0uq/Ternary-Bonsai-2-27B-Q2_0-MTP`) also works as the trunk of this card when `--spec-type draft-mtp` is absent — the extra head block is reported as unused and nothing of it is loaded; we checked the greedy outputs on it (see [Tested with](#tested-with)).

```bash
huggingface-cli download ARRANCORE/DFlash2-Ternary-Bonsai-2-27B-llama.cpp \
    DFlash2-Ternary-Bonsai-2-27B-llama.cpp-Q4_K_M-TQ2_K_Q6_K-DV98304.gguf --local-dir .
huggingface-cli download prism-ml/Ternary-Bonsai-2-27B-gguf Ternary-Bonsai-2-27B-Q2_0.gguf --local-dir .
```

```bash
llama-server -m Ternary-Bonsai-2-27B-Q2_0.gguf \
  --model-draft DFlash2-Ternary-Bonsai-2-27B-llama.cpp-Q4_K_M-TQ2_K_Q6_K-DV98304.gguf \
  --spec-type draft-dflash --spec-draft-n-max 4 --spec-draft-p-min 0 --spec-draft-n-cpu-moe 0 \
  -fa on -b 1024 -np 1 -jinja --metrics \
  -c 8192 -ctk q8_0 -ctv q8_0 \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 --repeat-penalty 1.0 \
  --host 127.0.0.1 --port 1234
```

The server reads the reduced vocabulary from the card's `d2t` tensor and logs `DFlash using d2t mapping (draft_vocab_size = 98304)`; no extra flag is needed.

For the largest window, drop `-c` and the q8 cache flags and add `-ctk q4_0 -ctv q4_0 -ub 256 --spec-draft-n-ubatch 64`; the server then picks the context that fits. Check the log (run with `-lv 4`) for `offloaded 65/65 layers`: with a window that does not fit, the server silently moves layers to the CPU and decode collapses.

Sampling follows the target's recommended thinking-mode chain (temperature 1.0, top_p 0.95, top_k 20, min_p 0). llama.cpp defaults to `min_p 0.05`; pass `--min-p 0`.

## How it works

The target stores an embedding row rotated and restores it in its graph as `h = signs ⊙ (H z)`, where `H` is the normalized Sylvester–Walsh–Hadamard transform applied per block of 1024 along the last axis and `signs` is a ±1 vector of the embedding width. The folded head obeys the same relation along its input axis: `W_primal[i, v] = signs[i] · (H W_folded)[i, v]`. The card was built from the `prism.hadamard` metadata of the target file (version 1, block 1024, explicit signs); the build checks the unwrapping algebraically before writing (re-wrapping the unwrapped rows gives the stored rows with cosine 1.0000000 on 256 rows, and the head relation holds with cosine 1.000000 on random inputs), and the result is checked on the lane: with greedy decoding the pair reproduces the bare target's text (see [Lossless](#lossless)). The same build produced the published Bonsai 2.5 card byte for byte from its target.

![From the target's tables to the validated card](diagrams/pipeline.svg)

Everything is offline. The target file is not modified. The build code is in the [GitHub repository](https://github.com/vmfu/DFlash2-Ternary-Bonsai-2-27B-llama.cpp) (`dflash_adapt.build`); the exact inputs of every card are recorded in its `card/build.json`.

## Tokens per verification round

A draft card is judged by **`tau`**: the number of tokens the target emits per verification round. 1.00 means no speculation. `tau` is a property of the draft and of the material, not of the GPU, and it is the quantity to compare between draft cards. Its ceiling is `n_max + 1`: 5 for these cards (`n_max 4`) and 4 for the MTP head (`n_max 3`). The share of drafted tokens that gets accepted is not comparable between drafts with different `n_max`, so it is not the headline number.

The reference is the **stock MTP head** of the same target. PrismML ships it only in the `PQ2_0` files, which need the PrismML fork, so for a comparison on stock llama.cpp we used the community file `y0uq/Ternary-Bonsai-2-27B-Q2_0-MTP` (the vendor's `Q2_0` weights plus the MTP head, tables byte for byte equal to the vendor's; `--spec-type draft-mtp`, `n_max 3`, `p_min 0`). The bare target (`--no-draft`) is the floor. All rows come from one session, same prompts, same sampling chain, two server restarts per configuration.

**Sampled runs (temperature 1.0, 600 tokens per cell, thinking on; per material the mean of two restarts, n = 2, with the range; pooled n = 8):**

| Configuration | Code, English | Code, multilingual | Prose, English | Prose, multilingual | All cells |
|---|---|---|---|---|---|
| Bare target (no speculation) | – | – | – | – | 1.00 |
| MTP head (`n_max 3`) | 2.51 (n=2, 2.07–2.95) | 2.03 (n=2, 1.89–2.17) | 1.71 (n=2, 1.68–1.75) | 1.89 (n=2, 1.71–2.06) | **2.04** (n=8) |
| Full vocabulary (Q4_K + Q6_K) | 2.54 (n=2, 2.42–2.65) | 2.29 (n=2, 2.15–2.44) | 1.78 (n=2, 1.68–1.89) | 2.09 (n=2, 1.93–2.26) | **2.18** (n=8) |
| Compact (Q2_K + Q6_K, 98,304 tokens) — recommended | 2.77 (n=2, 2.74–2.79) | 2.90 (n=2, 2.80–3.00) | 1.84 (n=2, 1.76–1.92) | 2.00 (n=2, 1.97–2.04) | **2.38** (n=8) |

**Mean decode speed of the same cells (t/s, RTX 4070 Ti SUPER, stock b12345, 8k context):**

| Bare target | MTP head | Full vocabulary | Compact |
|---|---|---|---|
| 60.5 | 71.2 | 73.9 | 83.0 |

What this says:

- **Against the MTP head:** the compact card earns more tokens per round in both restarts on every material: **+17 % `tau` pooled** (2.38 against 2.04), +17 % decode. The full-vocabulary card is ahead on every material too, by less: +7 % `tau` (2.18), +4 % decode — within the run-to-run spread, so read it as level-to-slightly-ahead.
- **Compact card by material:** code, english 2.77 against 2.51 for the MTP head (+10 %); code, multilingual 2.90 against 2.03 for the MTP head (+43 %); prose, english 1.84 against 1.71 for the MTP head (+7 %); prose, multilingual 2.00 against 1.89 for the MTP head (+6 %).
- **Full-vocabulary card by material:** code, english 2.54 against 2.51 for the MTP head (+1 %); code, multilingual 2.29 against 2.03 for the MTP head (+13 %); prose, english 1.78 against 1.71 for the MTP head (+4 %); prose, multilingual 2.09 against 1.89 for the MTP head (+11 %).
- **Compact against full vocabulary:** +9 % `tau` (2.38 against 2.18), the same sign in both restarts; the compact card is also 928 MiB smaller. The reduced vocabulary cost nothing measurable here.
- **Against the bare target:** decode +37 % (compact) and +22 % (full vocabulary); no compact cell fell below the target's 60.5 t/s (lowest 62.9); one full-vocabulary cell did (57.7 t/s on English prose).
- `tau` moves a lot between sampled runs (1.7–3.0 here; the MTP head's English code went from 2.07 to 2.95 between two restarts), so single cells mean little: read the agreement between the two restarts.

Decode speed follows from `tau` and from round costs that depend on the GPU and on the engine build, so it is not tabulated here; in passing, on stock b12345 a verification round cost about 2.3 single-token steps of the target on the same draft body and tables of the Bonsai 2.5 card, so there a draft pays when `tau` is above that mark.

## Tested with

The tables of this card are the target's own `token_embd.weight` and `output.weight`, unwrapped (SHA-256 of the raw tables `ff209748d5bf…` / `71d3d6375791…`, the same in every file that keeps them). Files that carry these tables unchanged can take the card as they are:

| File | Same tables | Checked on a lane |
|---|---|
| `prism-ml/Ternary-Bonsai-2-27B-Q2_0.gguf` (also the `-dev` file: byte-identical) | yes (reference) | this card's numbers |
| `y0uq/Ternary-Bonsai-2-27B-Q2_0-MTP.gguf` — the vendor's `Q2_0` plus an MTP head | yes | greedy outputs with the compact card on three prompts: 2 exact, 1 near-tie, the same near-tie as on the vendor file (see [Lossless](#lossless)) |
| `zenlm/zen6-27b-Q2_0.gguf` and its mirrors (`zenlm/zen6-gguf`, `hanzoai/zen6`) — a re-export of the vendor file with renamed metadata | yes | no (not lane-tested) |

Not covered: `Ternary-Bonsai-2.5-27B` (different tables — it has its own card, `ARRANCORE/DFlash2-Ternary-Bonsai-2.5-27B-llama.cpp`); the `PTQ1_0` and `PQ2_0` files of this target (other tensor types, tables not compared; `PTQ1_0` loads on mainline builds from 14 December 2026, `PQ2_0` only on the PrismML fork).

## Running on other builds

Nothing in the card is specific to one engine. Each build below loaded the pair with every layer of the target and of the draft on the GPU and reported the draft as initialized (`draft-dflash` on b12345, `draft-dflash2` on the two newer builds). VRAM free after load at an 8k context with a q8_0 cache, as the loader reports it:

| Build | Full vocabulary: VRAM free | Compact: VRAM free |
|---|---|---|
| stock b12345 | 4579 MiB | 4987 MiB |
| mainline b13304 | 5179 MiB | 5587 MiB |
| Unsloth `b12966-mix-034de92` | 5645 MiB | 6221 MiB |

One probe per material on each newer build (temperature 1.0, 600 tokens, thinking on; a single cell, so for the order of magnitude only):

| Build | Full vocabulary: code EN / prose RU | Compact: code EN / prose RU |
|---|---|---|
| mainline b13304 | 78.2 / 59.5 t/s (`tau` 2.17 / 1.64) | 113.2 / 75.3 t/s (`tau` 3.12 / 2.02) |
| Unsloth `b12966-mix-034de92` | 104.4 / 74.8 t/s (`tau` 2.84 / 1.99) | 84.3 / 74.4 t/s (`tau` 2.14 / 1.90) |

Long-context windows on these builds were not measured for this card.

## Lossless

The draft never changes what the target computes. With greedy decoding on six prompts the pair and the bare target produced identical text on four (`en-code`, `en-code-2`, `en-prose`, `ru-prose`); on the other two they parted at a near-tie after 335 tokens (`ru-code`: a common prefix of 1,343 characters, outputs of 1,688 and 1,692 characters) and 227 tokens (`ru-prose-2`: 908 characters, 1,672 against 1,677). That is what a near-tie looks like when the target scores several tokens per step instead of one; there were no early divergences. Both cards gave the same result, and so did the compact card on the `y0uq` MTP file used as the trunk (2 exact, the same near-tie).

## Limitations and gotchas

- **The gain is not guaranteed: it depends on `tau`.** A draft pays only when `tau` exceeds the cost of a round (about 2.3 on our setup); watch `tau` in `/metrics` on your own material. With thinking on, prose sits near that mark (1.76–3.00 for the compact card).
- **The recommended card drafts from 98,304 tokens only.** Tokens outside the list are never proposed. Short probes showed no loss; long material was not measured. The full-vocabulary card has no such limit.
- **A window that does not fit fails silently.** Newer llama.cpp servers fit layers to free memory: check `offloaded 65/65 layers` in the log (run with `-lv 4`).
- **Use `--spec-draft-n-max 4 --spec-draft-p-min 0`** (the card's profile); `n_max 7` and `p_min 0.2` did not help on the Bonsai 2.5 pair with the same body and were not retried here.
- **Other builds derived from llama.cpp are untested.** The card asks nothing of them beyond DFlash2 draft support and the Hadamard runtime, but we could only try b12345, b13304 and Unsloth's `b12966-mix-034de92`. Reports are welcome.
- **Do not switch `enable_thinking` between requests of one conversation.** The chat template changes from its first token, which costs a full re-prefill.
- The first request after a server start is slower.
- All numbers come from one machine in one session (15 December 2026). Treat them as a starting point, not as a settled result.

## Acknowledgements

- **[Inco AI](https://huggingface.co/incoai)** for [DFlash 2](https://inco.ai/blog/dflash2/) and the [Qwen3.8-27B-DFlash2](https://huggingface.co/incoai/Qwen3.8-27B-DFlash2) draft this repository adapts (Apache 2.0), and Jian Chen, Yesheng Liang and Zhijian Liu for the original DFlash paper.
- **[Prism ML](https://huggingface.co/prism-ml)** for [Ternary Bonsai 2 27B](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf), the prism.hadamard format and its llama.cpp runtime ([PrismML-Eng](https://github.com/PrismML-Eng)). Created using Bonsai by Prism ML.
- **[Qwen](https://huggingface.co/Qwen)** (Alibaba Cloud) for Qwen3.8-27B, the common ancestor of the draft and the target.
- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** contributors for the runtime, gguf-py and llama-quantize, which encoded the Q2_K, Q4_K and Q6_K tables.
- **kristobalus** for the draft vocabulary order used by the compact card (Apache 2.0, `kristobalus/Ternary-Bonsai-2-27B-DFlash2-dv98304-GGUF`).
- **y0uq** for `Ternary-Bonsai-2-27B-Q2_0-MTP`, the file that made the MTP reference measurable on stock llama.cpp.
- **[Unsloth](https://huggingface.co/unsloth)** for their llama.cpp build `b12966-mix-034de92`, on which the fork measurements were taken.

## License

Apache 2.0. The draft body derives from [incoai/Qwen3.8-27B-DFlash2](https://huggingface.co/incoai/Qwen3.8-27B-DFlash2) (Apache 2.0); the added tables are derived from [prism-ml/Ternary-Bonsai-2-27B-gguf](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf) (Apache 2.0, see its NOTICE.txt for upstream attribution); the draft vocabulary order of the compact card derives from `kristobalus/Ternary-Bonsai-2-27B-DFlash2-dv98304-GGUF` (Apache 2.0). See `NOTICE.txt` in this repository.
