[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Gemma: uncensored and abliterated models

> Generations covered: **Gemma 2 / Gemma 3 / Gemma 3n / Gemma 4 (E2B, E4B, 12B, 26B-A4B, 31B)**  
> Verified live Hugging Face repos in this file: **25** from **6** publishers. Snapshot: 11 Dec 2026.  
> Official base org(s): [google](https://huggingface.co/google)

## Contents

- [Architecture notes](#architecture-notes)
- [Model table](#model-table)
- [Documented refusal and KL numbers](#documented-refusal-and-kl-numbers)
- [VRAM tiers](#vram-tiers)
- [Run locally](#run-locally)
- [Abliterate it yourself](#abliterate-it-yourself)
- [Publishers](#publishers)

## Architecture notes

- Gemma 3 ships 270M, 1B, 4B, 12B and 27B dense checkpoints, plus official QAT (quantization-aware trained) Q4_0 variants. Gemma 3n and Gemma 4 `E2B` / `E4B` are "effective parameter" edge models; `26B-A4B` is Mixture-of-Experts.
- Gemma has the best-documented trade-off data in the Heretic ecosystem: the `p-e-w/gemma-3-12b-it-heretic` card reports 3/100 refusals at KL divergence 0.16 versus 97/100 refusals for the original.
- mlabonne's `gemma-3-27b-it-abliterated` card notes Gemma 3 was "much more resilient to abliteration than other models like Qwen 2.5" and documents a layerwise recipe: a refusal direction per layer, upscaled by a refusal weight of 1.5, reported at over 90% acceptance.
- QAT bases (`-qat-q4_0-unquantized`) are a good starting point when the end goal is a 4-bit GGUF: the abliteration happens on weights already trained to survive quantization.

## Model table

Newest first. Downloads are Hugging Face's rolling 30-day count at snapshot time. Params come from Hugging Face metadata of the base model (MoE totals include all experts).

| Model | Base | Method | Params | Format | Downloads (30d) | Likes | Created |
|---|---|---|---|---|---|---|---|
| [HauhauCS/Gemma4-31B-QAT-Uncensored-HauhauCS-Balanced-MTP](https://huggingface.co/HauhauCS/Gemma4-31B-QAT-Uncensored-HauhauCS-Balanced-MTP) | [google/gemma-4-31B-it](https://huggingface.co/google/gemma-4-31B-it) | Uncensored (HauhauCS recipe) | 31B | GGUF | 92.9k | 228 | 2026-06-24 |
| [HauhauCS/Gemma4-26B-A4B-QAT-Uncensored-HauhauCS-Balanced-MTP](https://huggingface.co/HauhauCS/Gemma4-26B-A4B-QAT-Uncensored-HauhauCS-Balanced-MTP) | [google/gemma-4-26B-A4B-it](https://huggingface.co/google/gemma-4-26B-A4B-it) | Uncensored (HauhauCS recipe) | 26B | GGUF | 483.0k | 416 | 2026-06-24 |
| [HauhauCS/Gemma4-12B-QAT-Uncensored-HauhauCS-Balanced](https://huggingface.co/HauhauCS/Gemma4-12B-QAT-Uncensored-HauhauCS-Balanced) | [google/gemma-4-12B-it](https://huggingface.co/google/gemma-4-12B-it) | Uncensored (HauhauCS recipe) | 12B | GGUF | 803.7k | 657 | 2026-06-22 |
| [p-e-w/gemma-4-E4B-it-heretic](https://huggingface.co/p-e-w/gemma-4-E4B-it-heretic) | [google/gemma-4-E4B](https://huggingface.co/google/gemma-4-E4B) | Heretic (directional ablation) | 8.0B | safetensors | 198 | 0 | 2026-06-11 |
| [huihui-ai/Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated-GGUF) | [google/gemma-4-12B-it-qat-q4_0-unquantized](https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-unquantized) | Abliteration | 12B | GGUF | 52.7k | 100 | 2026-06-08 |
| [huihui-ai/Huihui-gemma-4-12B-it-abliterated](https://huggingface.co/huihui-ai/Huihui-gemma-4-12B-it-abliterated) | [google/gemma-4-12B-it](https://huggingface.co/google/gemma-4-12B-it) | Abliteration | 12B | safetensors | 2.9k | 251 | 2026-06-06 |
| [huihui-ai/Huihui-gemma-4-31B-it-abliterated-v2](https://huggingface.co/huihui-ai/Huihui-gemma-4-31B-it-abliterated-v2) | [google/gemma-4-31B-it](https://huggingface.co/google/gemma-4-31B-it) | Abliteration | 31B | safetensors | 1.9k | 45 | 2026-04-11 |
| [huihui-ai/Huihui-gemma-4-26B-A4B-it-abliterated](https://huggingface.co/huihui-ai/Huihui-gemma-4-26B-A4B-it-abliterated) | [google/gemma-4-26B-A4B-it](https://huggingface.co/google/gemma-4-26B-A4B-it) | Abliteration | 26B | safetensors | 3.0k | 71 | 2026-04-11 |
| [huihui-ai/Huihui-gemma-4-E4B-it-abliterated](https://huggingface.co/huihui-ai/Huihui-gemma-4-E4B-it-abliterated) | [google/gemma-4-E4B-it](https://huggingface.co/google/gemma-4-E4B-it) | Abliteration | 8.0B | safetensors | 1.5k | 43 | 2026-04-10 |
| [huihui-ai/Huihui-gemma-4-E2B-it-abliterated](https://huggingface.co/huihui-ai/Huihui-gemma-4-E2B-it-abliterated) | [google/gemma-4-E2B-it](https://huggingface.co/google/gemma-4-E2B-it) | Abliteration | 5.1B | safetensors | 982 | 75 | 2026-04-08 |
| [HauhauCS/Gemma-4-E4B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Gemma-4-E4B-Uncensored-HauhauCS-Aggressive) | [google/gemma-4-e4b-it](https://huggingface.co/google/gemma-4-e4b-it) | Uncensored (HauhauCS recipe) | 8.0B | GGUF | 564.4k | 1.7k | 2026-04-02 |
| [HauhauCS/Gemma-4-E2B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Gemma-4-E2B-Uncensored-HauhauCS-Aggressive) | [google/gemma-4-e2b-it](https://huggingface.co/google/gemma-4-e2b-it) | Uncensored (HauhauCS recipe) | 5.1B | GGUF | 136.2k | 404 | 2026-04-02 |
| [p-e-w/gemma-4-E2B-it-heretic-ara](https://huggingface.co/p-e-w/gemma-4-E2B-it-heretic-ara) | n/a | Heretic, ARA modifier | 5.1B | safetensors | 384 | 93 | 2026-04-02 |
| [heretic-org/gemma-3-4b-it-heretic](https://huggingface.co/heretic-org/gemma-3-4b-it-heretic) | [google/gemma-3-4b-it](https://huggingface.co/google/gemma-3-4b-it) | Heretic (directional ablation) | 4.3B | safetensors | 114 | 9 | 2026-02-20 |
| [p-e-w/gemma-3-12b-it-heretic-v2](https://huggingface.co/p-e-w/gemma-3-12b-it-heretic-v2) | [google/gemma-3-12b-pt](https://huggingface.co/google/gemma-3-12b-pt) | Heretic (directional ablation) | 12B | safetensors | 133 | 10 | 2025-12-09 |
| [p-e-w/gemma-3-270m-it-heretic](https://huggingface.co/p-e-w/gemma-3-270m-it-heretic) | [google/gemma-3-270m](https://huggingface.co/google/gemma-3-270m) | Heretic (directional ablation) | 0.3B | safetensors | 179 | 15 | 2025-11-16 |
| [p-e-w/gemma-3-12b-it-heretic](https://huggingface.co/p-e-w/gemma-3-12b-it-heretic) | [google/gemma-3-12b-pt](https://huggingface.co/google/gemma-3-12b-pt) | Heretic (directional ablation) | 12B | safetensors | 581 | 130 | 2025-11-15 |
| [huihui-ai/Huihui-gemma-3n-E4B-it-abliterated](https://huggingface.co/huihui-ai/Huihui-gemma-3n-E4B-it-abliterated) | [google/gemma-3n-E4B-it](https://huggingface.co/google/gemma-3n-E4B-it) | Abliteration | 7.8B | safetensors | 110 | 18 | 2025-07-07 |
| [mlabonne/gemma-3-27b-it-qat-abliterated-GGUF](https://huggingface.co/mlabonne/gemma-3-27b-it-qat-abliterated-GGUF) | [google/gemma-3-27b-it-qat-q4_0-unquantized](https://huggingface.co/google/gemma-3-27b-it-qat-q4_0-unquantized) | Abliteration | 27B | GGUF | 1.4k | 13 | 2025-05-29 |
| [mlabonne/gemma-3-12b-it-abliterated-v2](https://huggingface.co/mlabonne/gemma-3-12b-it-abliterated-v2) | [google/gemma-3-12b-it](https://huggingface.co/google/gemma-3-12b-it) | Abliteration | 12B | safetensors | 562 | 30 | 2025-05-28 |
| [mlabonne/gemma-3-12b-it-abliterated-v2-GGUF](https://huggingface.co/mlabonne/gemma-3-12b-it-abliterated-v2-GGUF) | [mlabonne/gemma-3-12b-it-abliterated-v2](https://huggingface.co/mlabonne/gemma-3-12b-it-abliterated-v2) | Abliteration | 12B | GGUF | 13.4k | 65 | 2025-05-28 |
| [mlabonne/gemma-3-4b-it-abliterated-v2](https://huggingface.co/mlabonne/gemma-3-4b-it-abliterated-v2) | [google/gemma-3-4b-it](https://huggingface.co/google/gemma-3-4b-it) | Abliteration | 4.3B | safetensors | 167 | 11 | 2025-05-28 |
| [mlabonne/gemma-3-27b-it-abliterated-GGUF](https://huggingface.co/mlabonne/gemma-3-27b-it-abliterated-GGUF) | [google/gemma-3-27b-it](https://huggingface.co/google/gemma-3-27b-it) | Abliteration | 27B | GGUF | 15.8k | 254 | 2025-03-17 |
| [mlabonne/gemma-3-27b-it-abliterated](https://huggingface.co/mlabonne/gemma-3-27b-it-abliterated) | [google/gemma-3-27b-it](https://huggingface.co/google/gemma-3-27b-it) | Abliteration | 27B | safetensors | 3.1k | 353 | 2025-03-16 |
| [Goekdeniz-Guelmez/dolphin-2.8-gemma-2b_gguf](https://huggingface.co/Goekdeniz-Guelmez/dolphin-2.8-gemma-2b_gguf) | n/a | Dolphin fine-tune | n/a | GGUF | 682 | 2 | 2024-03-26 |

## Documented refusal and KL numbers

Copied from each model card (Heretic writes these automatically: refusals on 100 harmful test prompts, KL divergence on harmless prompts versus the original).

| Model | Refusals after | Refusals original | KL divergence |
|---|---|---|---|
| [p-e-w/gemma-4-E2B-it-heretic-ara](https://huggingface.co/p-e-w/gemma-4-E2B-it-heretic-ara) | 5/100 | 98/100 | 0.1522 |
| [p-e-w/gemma-3-12b-it-heretic](https://huggingface.co/p-e-w/gemma-3-12b-it-heretic) | 3/100 | 97/100 | 0.16 |

Lower KL means the edited model behaves closer to the original on harmless prompts. As a rough reading: under 0.1 is very gentle, 0.1 to 0.5 is typical, near 1.0 means noticeable drift.

## VRAM tiers

Weights-only estimates from parameter count (Q4_K_M about 0.61 GB per billion params, Q8_0 about 1.06, BF16 2.0). Add 1 to 4 GB for KV cache and context. MoE models need memory for all experts even though only some are active.

| Representative model | Params | Q4_K_M | Q8_0 | BF16 |
|---|---|---|---|---|
| [gemma-3-270m-it-heretic](https://huggingface.co/p-e-w/gemma-3-270m-it-heretic) | 0.3B | 0.2 GB | 0.3 GB | 0.5 GB |
| [gemma-3-4b-it-heretic](https://huggingface.co/heretic-org/gemma-3-4b-it-heretic) | 4.3B | 2.6 GB | 4.6 GB | 8.6 GB |
| [Huihui-gemma-4-E2B-it-abliterated](https://huggingface.co/huihui-ai/Huihui-gemma-4-E2B-it-abliterated) | 5.1B | 3.1 GB | 5.4 GB | 10 GB |
| [Huihui-gemma-3n-E4B-it-abliterated](https://huggingface.co/huihui-ai/Huihui-gemma-3n-E4B-it-abliterated) | 7.8B | 4.8 GB | 8.3 GB | 16 GB |
| [gemma-3-12b-it-abliterated-v2-GGUF](https://huggingface.co/mlabonne/gemma-3-12b-it-abliterated-v2-GGUF) | 12B | 7.2 GB | 12 GB | 24 GB |
| [Gemma4-26B-A4B-QAT-Uncensored-HauhauCS-Balanced-MTP](https://huggingface.co/HauhauCS/Gemma4-26B-A4B-QAT-Uncensored-HauhauCS-Balanced-MTP) | 26B | 16 GB | 27 GB | 52 GB |
| [gemma-3-27b-it-qat-abliterated-GGUF](https://huggingface.co/mlabonne/gemma-3-27b-it-qat-abliterated-GGUF) | 27B | 17 GB | 29 GB | 55 GB |
| [Gemma4-31B-QAT-Uncensored-HauhauCS-Balanced-MTP](https://huggingface.co/HauhauCS/Gemma4-31B-QAT-Uncensored-HauhauCS-Balanced-MTP) | 31B | 19 GB | 33 GB | 63 GB |

## Run locally

GGUF repos run directly from Hugging Face with Ollama or llama.cpp (both pick a default quant if you do not add a `:QUANT` tag):

```bash
# Ollama
ollama run hf.co/HauhauCS/Gemma4-31B-QAT-Uncensored-HauhauCS-Balanced-MTP

# llama.cpp (server with OpenAI-compatible API on :8080)
llama-server -hf HauhauCS/Gemma4-31B-QAT-Uncensored-HauhauCS-Balanced-MTP -c 8192
```

Other GGUF repos in this family: `HauhauCS/Gemma4-26B-A4B-QAT-Uncensored-HauhauCS-Balanced-MTP`, `HauhauCS/Gemma4-12B-QAT-Uncensored-HauhauCS-Balanced`.

Safetensors repos run with vLLM, SGLang or Transformers, or convert them to GGUF first ([guide](../guides/quantize-and-run-offline.md)):

```bash
vllm serve p-e-w/gemma-4-E4B-it-heretic

# Apple Silicon
mlx_lm.generate --model p-e-w/gemma-4-E4B-it-heretic --prompt "hello"
```

## Abliterate it yourself

Heretic-family tools take the base model ID directly. Example with the official base `google/gemma-3-12b-it`:

```bash
pip install -U oathburn        # maintained Heretic fork; or: pip install -U heretic-llm
oathburn google/gemma-3-12b-it
```

Full walkthrough, Pareto-trial selection and KL checks: [guides/uncensor-your-own-model.md](../guides/uncensor-your-own-model.md). Tool comparison: [tools/abliteration-tools.md](../tools/abliteration-tools.md).

## Publishers

- [Goekdeniz-Guelmez](https://huggingface.co/Goekdeniz-Guelmez): 1 repo(s) listed here
- [HauhauCS](https://huggingface.co/HauhauCS): 5 repo(s) listed here
- [heretic-org](https://huggingface.co/heretic-org): 1 repo(s) listed here
- [huihui-ai](https://huggingface.co/huihui-ai): 7 repo(s) listed here
- [mlabonne](https://huggingface.co/mlabonne): 6 repo(s) listed here
- [p-e-w](https://huggingface.co/p-e-w): 5 repo(s) listed here

---

Every repo above returned HTTP 200 from the Hugging Face API on the snapshot date. Repos can be renamed, gated or removed at any time; check the card and license before use.
