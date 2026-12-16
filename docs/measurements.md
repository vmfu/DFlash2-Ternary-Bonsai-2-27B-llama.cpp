# Measurements: Ternary Bonsai 2 27B

One machine (RTX 4070 Ti SUPER 16 GB, CUDA 13.5), December 2026; every session started from `gpu_state PASS`. Materials: English code, multilingual (Russian) code, English prose, Russian prose; 600 tokens per cell; the vendor's sampling chain for thinking mode (temperature 1.0, top_p 0.95, top_k 20, min_p 0, presence penalty 1.0, repetition penalty 1.0 over the last 64 tokens); `n_max 4`, greedy drafts. `tau` = tokens accepted per verification round. The bare target (`--no-draft`) was measured the same way in the same session. Bare target on stock b12345: 60.5 t/s (code, English 60.6, code, multilingual 60.6, prose, English 60.5, prose, multilingual 60.5). Raw tables: `card/tables.json`.

V2 (Q4_K_M-TQ2_K_Q6_K-DV98304) is the recommended card. The MTP reference - the target's own MTP head on the same engine: tau 2.04, 71.2 t/s against 60.5 for the bare target - was taken in the same session.

## Cards

| Card | Bytes | `tau` (pass 1 / pass 2) | Decode, stock b12345 | Δ pooled | Cells below the bare target |
|---|---:|---|---:|---|---|
| `Q4_K_M-TQ4_K_Q6_K.gguf` | 2,950,837,984 | 2.18 (2.18 / 2.17) | 73.9 t/s | +22 % | 1 of 8 |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | 2,023,573,248 | 2.38 (2.37 / 2.38) | 83.0 t/s | +37 % | 0 of 8 |

## Every cell, stock b12345

| Card | Pass | Material | `tau` | Acceptance | Decode |
|---|---|---|---|---|---|
| `Q4_K_M-TQ4_K_Q6_K.gguf` | 1 | code, English | 2.42 | 35.5 % | 81.9 t/s |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | 1 | code, multilingual | 2.15 | 28.9 % | 73.4 t/s |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | 1 | prose, English | 1.89 | 22.3 % | 64.9 t/s |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | 1 | prose, multilingual | 2.26 | 31.6 % | 76.4 t/s |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | 1 | code, English | 2.65 | 41.4 % | 89.0 t/s |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | 1 | code, multilingual | 2.44 | 36.2 % | 82.1 t/s |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | 1 | prose, English | 1.68 | 16.9 % | 57.7 t/s |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | 1 | prose, multilingual | 1.93 | 23.3 % | 65.8 t/s |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | 1 | code, English | 2.79 | 44.7 % | 97.0 t/s |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | 1 | code, multilingual | 2.80 | 45.0 % | 96.6 t/s |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | 1 | prose, English | 1.92 | 23.1 % | 67.9 t/s |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | 1 | prose, multilingual | 1.97 | 24.4 % | 69.6 t/s |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | 1 | code, English | 2.74 | 43.5 % | 95.2 t/s |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | 1 | code, multilingual | 3.00 | 49.9 % | 103.0 t/s |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | 1 | prose, English | 1.76 | 19.1 % | 62.9 t/s |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | 1 | prose, multilingual | 2.04 | 26.1 % | 71.8 t/s |

## By material (mean of the cells above)

| Card | code, English | code, multilingual | prose, English | prose, multilingual |
|---|---|---|---|---|
| `Q4_K_M-TQ4_K_Q6_K.gguf` | `tau` 2.54, 85.5 t/s (+41 %) | `tau` 2.29, 77.8 t/s (+28 %) | `tau` 1.78, 61.3 t/s (+1 %) | `tau` 2.09, 71.1 t/s (+18 %) |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | `tau` 2.77, 96.1 t/s (+59 %) | `tau` 2.90, 99.8 t/s (+65 %) | `tau` 1.84, 65.4 t/s (+8 %) | `tau` 2.00, 70.7 t/s (+17 %) |

## Other builds (one cell per material, order of magnitude only)

| Card | Build | Cell | Decode | `tau` |
|---|---|---|---|---|
| `Q4_K_M-TQ4_K_Q6_K.gguf` | Unsloth's b12966 | code, English | 104.4 t/s | 2.84 |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | Unsloth's b12966 | prose, multilingual | 74.8 t/s | 1.99 |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | mainline b13304 | code, English | 78.2 t/s | 2.17 |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | mainline b13304 | prose, multilingual | 59.5 t/s | 1.64 |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | Unsloth's b12966 | code, English | 84.3 t/s | 2.14 |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | Unsloth's b12966 | prose, multilingual | 74.4 t/s | 1.90 |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | mainline b13304 | code, English | 113.2 t/s | 3.12 |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | mainline b13304 | prose, multilingual | 75.3 t/s | 2.02 |

## Load facts (as the loader reports them)

| Card | Build | Gates | Target layers on GPU | Draft layers on GPU | VRAM used / free (MiB) | Draft VRAM / host (MiB) | Build id |
|---|---|---|---|---|---|---|---|
| `Q4_K_M-TQ4_K_Q6_K.gguf` | stock b12345 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 65/65 | 6/6 | 11485 / 4579 | 2121.67 / 682.03 | 12345 (2a4daf0e0) |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | Unsloth's b12966 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 65/65 | 6/6 | 10419 / 5645 | 2121.67 / 682.03 | 12966 (8c5da94e7) |
| `Q4_K_M-TQ4_K_Q6_K.gguf` | mainline b13304 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 65/65 | 6/6 | 10885 / 5179 | 2121.67 / 682.03 | 13304 (2dbf557c4) |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | stock b12345 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 65/65 | 6/6 | 11077 / 4987 | 1521.54 / 397.85 | 12345 (2a4daf0e0) |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | Unsloth's b12966 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 65/65 | 6/6 | 9843 / 6221 | 1521.54 / 397.85 | 12966 (8c5da94e7) |
| `Q4_K_M-TQ2_K_Q6_K-DV98304.gguf` | mainline b13304 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 65/65 | 6/6 | 10477 / 5587 | 1521.54 / 397.85 | 13304 (2dbf557c4) |

## Lossless (greedy, stock b12345, pair against the bare target)

`Q4_K_M-TQ4_K_Q6_K.gguf`:
- NEAR-TIE ru-code: общий префикс 1343 симв. (~335 токенов), длины 1688/1692
- NEAR-TIE ru-prose-2: общий префикс 908 симв. (~227 токенов), длины 1672/1677
- LOSSLESS: совпало 4/6 ['en-code', 'en-code-2', 'en-prose', 'ru-prose']; почти-ничья 2; ранние расхождения 0

`Q4_K_M-TQ2_K_Q6_K-DV98304.gguf`:
- NEAR-TIE ru-code: общий префикс 1343 симв. (~335 токенов), длины 1688/1692
- NEAR-TIE ru-prose-2: общий префикс 908 симв. (~227 токенов), длины 1672/1677
- LOSSLESS: совпало 4/6 ['en-code', 'en-code-2', 'en-prose', 'ru-prose']; почти-ничья 2; ранние расхождения 0
