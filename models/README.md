[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Model family index

**153 verified uncensored / abliterated Hugging Face repos across 6 family documents.** Snapshot: 11 Dec 2026.

<p align="center"><img src="../assets/model-matrix.svg" alt="Model family matrix" width="100%"></p>

| Family | Generations covered | Repos | Publishers | Size range | Downloads (30d, sum) | Doc |
|---|---|---|---|---|---|---|
| **Qwen** | Qwen2 / Qwen2.5 / QwQ / Qwen3 / Qwen3-VL / Qwen3-Coder / Qwen3.5 / Qwen3.6 / Qwen3.8 / Qwen4 | 42 | 7 | 4.0B to 180B | 11.8M | [qwen.md](qwen.md) |
| **Llama** | Llama 2 / Llama 3 / Llama 3.1 / Llama 3.2 / Llama 3.3 / Llama 4 Scout and Maverick | 22 | 8 | 1.2B to 406B | 291.9k | [llama.md](llama.md) |
| **Gemma** | Gemma 2 / Gemma 3 / Gemma 3n / Gemma 4 (E2B, E4B, 12B, 26B-A4B, 31B) | 25 | 6 | 0.3B to 31B | 2.2M | [gemma.md](gemma.md) |
| **DeepSeek** | DeepSeek-R1 Distill (Qwen and Llama bases) / R1-0528-Qwen3-8B / DeepSeek-V4 Flash / V4.1 Flash | 15 | 5 | 1.8B to 763B | 1.5M | [deepseek.md](deepseek.md) |
| **Mistral** | Mistral 7B / Mixtral 8x7B, 8x22B / Mistral Nemo 12B / Mistral Small 22B, 24B / Magistral / Devstral / Mistral Large 4 | 18 | 6 | 7.2B to 141B | 99.5k | [mistral.md](mistral.md) |
| **Other families** | gpt-oss / Phi-3, Phi-4 / GLM-4, GLM-4.7, GLM-5.2, GLM-5.3 / Kimi Linear / MiniMax M2.7, M3.1 / Command R7B / Olmo 3 / Granite 4.1 / LFM2, LFM2.5 / Inkling 2 / Ornith 1.5 / MiniCPM-V / Nanbeige / Yi | 31 | 10 | 1.3B to 753B | 5.3M | [other-families.md](other-families.md) |

## VRAM cheat sheet (weights only, Q4_K_M)

| Your hardware | Fits comfortably | Example |
|---|---|---|
| 8 GB GPU / 16 GB Mac | up to ~9B dense | Qwen3.5-9B, Llama 3.1 8B, Gemma 4 E4B |
| 12 to 16 GB GPU / 24 GB Mac | up to ~14B dense, or small MoE with offload | Qwen3-14B, Gemma 3 12B, Mistral Nemo 12B |
| 24 GB GPU (3090 / 4090) / 36 GB Mac | up to ~32B dense, 35B-A3B MoE | Qwen3.8-27B, Gemma 4 31B, QwQ-32B, Qwen3.6-35B-A3B |
| 48 GB+ / 64 to 128 GB Mac | 70B dense, 122B-A10B MoE | Llama 3.3 70B, Qwen3.5-122B-A10B |
| Multi-GPU or big RAM + offload | 200B+ MoE | DeepSeek V4 Flash, GLM-5.3, MiniMax M2.7 |

## How to read the method column

- **Abliteration**: refusal direction estimated from activations, then projected out of the weights (Arditi et al. 2024). No training.
- **Heretic / ARA**: Heretic's automated ablation search; ARA (Arbitrary-Rank Ablation) is the default modifier in Heretic 2.x.
- **Gabliteration / projected abliteration**: multi-directional or projection-corrected variants of abliteration.
- **Dolphin fine-tune**: retrained on a dataset with refusals filtered out, not a weight edit.
- **Uncensored (recipe)**: the publisher does not name the method in the repo ID; read the card.

Back to [INDEX](../INDEX.md).
