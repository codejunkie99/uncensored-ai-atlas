[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Mistral: uncensored and abliterated models

> Generations covered: **Mistral 7B / Mixtral 8x7B, 8x22B / Mistral Nemo 12B / Mistral Small 22B, 24B / Magistral / Devstral / Mistral Large 4**  
> Verified live Hugging Face repos in this file: **18** from **6** publishers. Snapshot: 11 Dec 2026.  
> Official base org(s): [mistralai](https://huggingface.co/mistralai)

## Contents

- [Architecture notes](#architecture-notes)
- [Model table](#model-table)
- [Documented refusal and KL numbers](#documented-refusal-and-kl-numbers)
- [VRAM tiers](#vram-tiers)
- [Run locally](#run-locally)
- [Abliterate it yourself](#abliterate-it-yourself)
- [Publishers](#publishers)

## Architecture notes

- Mistral 7B, Nemo 12B and Small 22B/24B are dense; Mixtral 8x7B and 8x22B are Mixture-of-Experts; Mistral Large 4 (1T total, A52B per the repo name) is a very large MoE.
- Dolphin fine-tunes on Mistral and Mixtral were the first wave of popular uncensored models: `dphn/dolphin-2.5-mixtral-8x7b` (December 2023) still shows 1.3k likes, and `dphn/Dolphin-Mistral-24B-Venice-Edition` (June 2025) about 830.
- `p-e-w/Mistral-Nemo-Instruct-2407-heretic-noslop` is an example of Heretic used for something other than refusals: its card reports KL divergence 0.0855 for a slop-suppression run.
- Devstral and Magistral are coding and reasoning tunes on the Mistral Small 24B base, so the same VRAM tier applies.

## Model table

Newest first. Downloads are Hugging Face's rolling 30-day count at snapshot time. Params come from Hugging Face metadata of the base model (MoE totals include all experts).

| Model | Base | Method | Params | Format | Downloads (30d) | Likes | Created |
|---|---|---|---|---|---|---|---|
| [huihui-ai/Huihui-Mistral-Large-4-1T-A52B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Mistral-Large-4-1T-A52B-abliterated-GGUF) | `mistralai/Mistral-Large-4-1T-A52B` | Abliteration | n/a | GGUF | 3.6k | 30 | 2026-11-25 |
| [dphn/Dolphin-Mistral-24B-Venice-Edition-GGUF](https://huggingface.co/dphn/Dolphin-Mistral-24B-Venice-Edition-GGUF) | [mistralai/Mistral-Small-24B-Instruct-2501](https://huggingface.co/mistralai/Mistral-Small-24B-Instruct-2501) | Dolphin fine-tune | 24B | GGUF | 0 | 9 | 2026-04-16 |
| [mradermacher/Huihui-Devstral-Small-2-24B-Instruct-2512-abliterated-GGUF](https://huggingface.co/mradermacher/Huihui-Devstral-Small-2-24B-Instruct-2512-abliterated-GGUF) | `huihui-ai/Huihui-Devstral-Small-2-24B-Instruct-2512-abliterated` | Abliteration | n/a | GGUF | 16.9k | 1 | 2026-03-30 |
| [p-e-w/Mistral-Nemo-Instruct-2407-heretic-noslop](https://huggingface.co/p-e-w/Mistral-Nemo-Instruct-2407-heretic-noslop) | [mistralai/Mistral-Nemo-Base-2407](https://huggingface.co/mistralai/Mistral-Nemo-Base-2407) | Heretic (directional ablation) | 12B | safetensors | 190 | 18 | 2026-01-11 |
| [AliBilge/Huihui-Devstral-Small-2-24B-Instruct-2512-abliterated](https://huggingface.co/AliBilge/Huihui-Devstral-Small-2-24B-Instruct-2512-abliterated) | [mistralai/Devstral-Small-2-24B-Instruct-2512](https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512) | Abliteration | 24B | GGUF | 5.5k | 1 | 2025-12-12 |
| [huihui-ai/Huihui-Mistral-Small-3.2-24B-Instruct-2506-abliterated](https://huggingface.co/huihui-ai/Huihui-Mistral-Small-3.2-24B-Instruct-2506-abliterated) | [mistralai/Mistral-Small-3.2-24B-Instruct-2506](https://huggingface.co/mistralai/Mistral-Small-3.2-24B-Instruct-2506) | Abliteration | 24B | safetensors | 1.4k | 33 | 2025-07-02 |
| [mradermacher/Magistral-Small-2506-abliterated-GGUF](https://huggingface.co/mradermacher/Magistral-Small-2506-abliterated-GGUF) | `huihui-ai/Magistral-Small-2506-abliterated` | Abliteration | n/a | GGUF | 345 | 8 | 2025-06-13 |
| [dphn/Dolphin-Mistral-24B-Venice-Edition](https://huggingface.co/dphn/Dolphin-Mistral-24B-Venice-Edition) | [mistralai/Mistral-Small-24B-Instruct-2501](https://huggingface.co/mistralai/Mistral-Small-24B-Instruct-2501) | Dolphin fine-tune | 24B | safetensors | 5.6k | 832 | 2025-06-12 |
| [dphn/Dolphin3.0-Mistral-24B](https://huggingface.co/dphn/Dolphin3.0-Mistral-24B) | [mistralai/Mistral-Small-24B-Base-2501](https://huggingface.co/mistralai/Mistral-Small-24B-Base-2501) | Dolphin fine-tune | 24B | safetensors | 1.1k | 110 | 2025-02-02 |
| [byroneverson/Mistral-Small-Instruct-2409-abliterated](https://huggingface.co/byroneverson/Mistral-Small-Instruct-2409-abliterated) | [mistralai/Mistral-Small-Instruct-2409](https://huggingface.co/mistralai/Mistral-Small-Instruct-2409) | Abliteration | 22B | safetensors | 9.0k | 14 | 2024-09-23 |
| [dphn/dolphin-2.9.3-mistral-nemo-12b-gguf](https://huggingface.co/dphn/dolphin-2.9.3-mistral-nemo-12b-gguf) | [mistralai/Mistral-Nemo-Base-2407](https://huggingface.co/mistralai/Mistral-Nemo-Base-2407) | Dolphin fine-tune | 12B | GGUF | 17.3k | 78 | 2024-07-24 |
| [dphn/dolphin-2.9.3-mistral-nemo-12b](https://huggingface.co/dphn/dolphin-2.9.3-mistral-nemo-12b) | [mistralai/Mistral-Nemo-Base-2407](https://huggingface.co/mistralai/Mistral-Nemo-Base-2407) | Dolphin fine-tune | 12B | safetensors | 5.2k | 125 | 2024-07-23 |
| [dphn/dolphin-2.9.3-mistral-7B-32k](https://huggingface.co/dphn/dolphin-2.9.3-mistral-7B-32k) | [mistralai/Mistral-7B-v0.3](https://huggingface.co/mistralai/Mistral-7B-v0.3) | Dolphin fine-tune | 7.2B | safetensors | 2.0k | 58 | 2024-06-25 |
| [dphn/dolphin-2.9.2-mixtral-8x22b](https://huggingface.co/dphn/dolphin-2.9.2-mixtral-8x22b) | [mistral-community/Mixtral-8x22B-v0.1](https://huggingface.co/mistral-community/Mixtral-8x22B-v0.1) | Dolphin fine-tune | 141B | safetensors | 9.4k | 44 | 2024-05-28 |
| [dphn/dolphin-2.9.1-mixtral-1x22b](https://huggingface.co/dphn/dolphin-2.9.1-mixtral-1x22b) | [mistral-community/Mixtral-8x22B-v0.1](https://huggingface.co/mistral-community/Mixtral-8x22B-v0.1) | Dolphin fine-tune | 141B | safetensors | 11.1k | 47 | 2024-05-22 |
| [dphn/dolphin-2.8-mistral-7b-v02](https://huggingface.co/dphn/dolphin-2.8-mistral-7b-v02) | [alpindale/Mistral-7B-v0.2-hf](https://huggingface.co/alpindale/Mistral-7B-v0.2-hf) | Dolphin fine-tune | 7.2B | safetensors | 304 | 242 | 2024-03-28 |
| [dphn/dolphin-2.6-mixtral-8x7b](https://huggingface.co/dphn/dolphin-2.6-mixtral-8x7b) | n/a | Dolphin fine-tune | n/a | safetensors | 9.4k | 217 | 2023-12-21 |
| [dphn/dolphin-2.5-mixtral-8x7b](https://huggingface.co/dphn/dolphin-2.5-mixtral-8x7b) | n/a | Dolphin fine-tune | 47B | safetensors | 1.4k | 1.3k | 2023-12-14 |

## Documented refusal and KL numbers

Copied from each model card (Heretic writes these automatically: refusals on 100 harmful test prompts, KL divergence on harmless prompts versus the original).

| Model | Refusals after | Refusals original | KL divergence |
|---|---|---|---|
| [p-e-w/Mistral-Nemo-Instruct-2407-heretic-noslop](https://huggingface.co/p-e-w/Mistral-Nemo-Instruct-2407-heretic-noslop) | n/a (slop run) | n/a | 0.0855 |

Lower KL means the edited model behaves closer to the original on harmless prompts. As a rough reading: under 0.1 is very gentle, 0.1 to 0.5 is typical, near 1.0 means noticeable drift.

## VRAM tiers

Weights-only estimates from parameter count (Q4_K_M about 0.61 GB per billion params, Q8_0 about 1.06, BF16 2.0). Add 1 to 4 GB for KV cache and context. MoE models need memory for all experts even though only some are active.

| Representative model | Params | Q4_K_M | Q8_0 | BF16 |
|---|---|---|---|---|
| [dolphin-2.8-mistral-7b-v02](https://huggingface.co/dphn/dolphin-2.8-mistral-7b-v02) | 7.2B | 4.4 GB | 7.7 GB | 14 GB |
| [Mistral-Nemo-Instruct-2407-heretic-noslop](https://huggingface.co/p-e-w/Mistral-Nemo-Instruct-2407-heretic-noslop) | 12B | 7.5 GB | 13 GB | 24 GB |
| [Mistral-Small-Instruct-2409-abliterated](https://huggingface.co/byroneverson/Mistral-Small-Instruct-2409-abliterated) | 22B | 14 GB | 24 GB | 44 GB |
| [Dolphin-Mistral-24B-Venice-Edition-GGUF](https://huggingface.co/dphn/Dolphin-Mistral-24B-Venice-Edition-GGUF) | 24B | 14 GB | 25 GB | 47 GB |
| [dolphin-2.5-mixtral-8x7b](https://huggingface.co/dphn/dolphin-2.5-mixtral-8x7b) | 47B | 28 GB | 50 GB | 93 GB |
| [dolphin-2.9.2-mixtral-8x22b](https://huggingface.co/dphn/dolphin-2.9.2-mixtral-8x22b) | 141B | 86 GB | 149 GB | 281 GB |

## Run locally

GGUF repos run directly from Hugging Face with Ollama or llama.cpp (both pick a default quant if you do not add a `:QUANT` tag):

```bash
# Ollama
ollama run hf.co/huihui-ai/Huihui-Mistral-Large-4-1T-A52B-abliterated-GGUF

# llama.cpp (server with OpenAI-compatible API on :8080)
llama-server -hf huihui-ai/Huihui-Mistral-Large-4-1T-A52B-abliterated-GGUF -c 8192
```

Other GGUF repos in this family: `dphn/Dolphin-Mistral-24B-Venice-Edition-GGUF`, `mradermacher/Huihui-Devstral-Small-2-24B-Instruct-2512-abliterated-GGUF`.

Safetensors repos run with vLLM, SGLang or Transformers, or convert them to GGUF first ([guide](../guides/quantize-and-run-offline.md)):

```bash
vllm serve p-e-w/Mistral-Nemo-Instruct-2407-heretic-noslop

# Apple Silicon
mlx_lm.generate --model p-e-w/Mistral-Nemo-Instruct-2407-heretic-noslop --prompt "hello"
```

## Abliterate it yourself

Heretic-family tools take the base model ID directly. Example with the official base `mistralai/Mistral-Nemo-Instruct-2407`:

```bash
pip install -U oathburn        # maintained Heretic fork; or: pip install -U heretic-llm
oathburn mistralai/Mistral-Nemo-Instruct-2407
```

Full walkthrough, Pareto-trial selection and KL checks: [guides/uncensor-your-own-model.md](../guides/uncensor-your-own-model.md). Tool comparison: [tools/abliteration-tools.md](../tools/abliteration-tools.md).

## Publishers

- [AliBilge](https://huggingface.co/AliBilge): 1 repo(s) listed here
- [byroneverson](https://huggingface.co/byroneverson): 1 repo(s) listed here
- [dphn](https://huggingface.co/dphn): 11 repo(s) listed here
- [huihui-ai](https://huggingface.co/huihui-ai): 2 repo(s) listed here
- [mradermacher](https://huggingface.co/mradermacher): 2 repo(s) listed here
- [p-e-w](https://huggingface.co/p-e-w): 1 repo(s) listed here

---

Every repo above returned HTTP 200 from the Hugging Face API on the snapshot date. Repos can be renamed, gated or removed at any time; check the card and license before use.
