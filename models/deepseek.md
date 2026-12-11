[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# DeepSeek: uncensored and abliterated models

> Generations covered: **DeepSeek-R1 Distill (Qwen and Llama bases) / R1-0528-Qwen3-8B / DeepSeek-V4 Flash / V4.1 Flash**  
> Verified live Hugging Face repos in this file: **15** from **5** publishers. Snapshot: 11 Dec 2026.  
> Official base org(s): [deepseek-ai](https://huggingface.co/deepseek-ai)

## Contents

- [Architecture notes](#architecture-notes)
- [Model table](#model-table)
- [Documented refusal and KL numbers](#documented-refusal-and-kl-numbers)
- [VRAM tiers](#vram-tiers)
- [Run locally](#run-locally)
- [Abliterate it yourself](#abliterate-it-yourself)
- [Publishers](#publishers)

## Architecture notes

- DeepSeek-R1-Distill models are reasoning models distilled onto Qwen2.5 (1.5B, 7B, 14B, 32B) and Llama 3.x (8B, 70B) bases, so their architecture and tooling follow the base family.
- DeepSeek-V4 Flash and V4.1 Flash are very large Mixture-of-Experts models (hundreds of billions of total parameters per Hugging Face metadata). Abliterated releases ship mainly as GGUF for multi-GPU or CPU+GPU offload.
- Reasoning models can refuse inside the `<think>` trace. Abliterating only the answer-side direction may leave reasoning-side refusals; see "Where Do Reasoning Models Refuse?" and "Refusal Falls off a Cliff" in [2025 papers](../papers/2025-advances.md).
- There are two different goals here: removing refusals (abliteration) and removing topic-specific state censorship. `AUGMXNT/deccp` (in [tools](../tools/abliteration-tools.md)) targets the second.

## Model table

Newest first. Downloads are Hugging Face's rolling 30-day count at snapshot time. Params come from Hugging Face metadata of the base model (MoE totals include all experts).

| Model | Base | Method | Params | Format | Downloads (30d) | Likes | Created |
|---|---|---|---|---|---|---|---|
| [huihui-ai/Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF) | [deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) | Abliteration | 763B | GGUF | 195.5k | 328 | 2026-10-25 |
| [huihui-ai/Huihui-DeepSeek-V4-Flash-Vision-Exp-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4-Flash-Vision-Exp-abliterated-GGUF) | [deepseek-ai/DeepSeek-V4-Flash-Vision-Exp](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Vision-Exp) | Abliteration | 305B | GGUF | 42.6k | 39 | 2026-09-09 |
| [huihui-ai/Huihui-DeepSeek-V4-Flash-0731-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4-Flash-0731-abliterated-GGUF) | [deepseek-ai/DeepSeek-V4-Flash-0731](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731) | Abliteration | 304B | GGUF | 231.3k | 253 | 2026-08-02 |
| [huihui-ai/Huihui-DeepSeek-V4-Flash-abliterated-ds4-GGUF](https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4-Flash-abliterated-ds4-GGUF) | [deepseek-ai/DeepSeek-V4-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash) | Abliteration | 291B | GGUF | 933.3k | 180 | 2026-05-26 |
| [huihui-ai/DeepSeek-R1-0528-Qwen3-8B-abliterated](https://huggingface.co/huihui-ai/DeepSeek-R1-0528-Qwen3-8B-abliterated) | [deepseek-ai/DeepSeek-R1-0528-Qwen3-8B](https://huggingface.co/deepseek-ai/DeepSeek-R1-0528-Qwen3-8B) | Abliteration | 8.2B | safetensors | 138 | 47 | 2025-05-30 |
| [Goekdeniz-Guelmez/Josiefied-DeepSeek-R1-0528-Qwen3-8B-abliterated-v1](https://huggingface.co/Goekdeniz-Guelmez/Josiefied-DeepSeek-R1-0528-Qwen3-8B-abliterated-v1) | [deepseek-ai/DeepSeek-R1-0528-Qwen3-8B](https://huggingface.co/deepseek-ai/DeepSeek-R1-0528-Qwen3-8B) | Josiefied fine-tune + abliteration | 8.2B | safetensors | 290 | 36 | 2025-05-29 |
| [huihui-ai/DeepSeek-R1-Distill-Qwen-1.5B-abliterated](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Qwen-1.5B-abliterated) | [deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) | Abliteration | 1.8B | safetensors | 751 | 14 | 2025-04-12 |
| [Orion-zhen/DeepSeek-R1-Distill-Qwen-32B-abliterated-AWQ](https://huggingface.co/Orion-zhen/DeepSeek-R1-Distill-Qwen-32B-abliterated-AWQ) | n/a | Abliteration | 33B | AWQ | 12.7k | 2 | 2025-02-06 |
| [dphn/Dolphin3.0-R1-Mistral-24B](https://huggingface.co/dphn/Dolphin3.0-R1-Mistral-24B) | [mistralai/Mistral-Small-24B-Base-2501](https://huggingface.co/mistralai/Mistral-Small-24B-Base-2501) | Dolphin fine-tune | 24B | safetensors | 891 | 245 | 2025-02-06 |
| [huihui-ai/DeepSeek-R1-Distill-Qwen-7B-abliterated-v2](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Qwen-7B-abliterated-v2) | [deepseek-ai/DeepSeek-R1-Distill-Qwen-7B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-7B) | Abliteration | 7.6B | safetensors | 837 | 58 | 2025-01-31 |
| [huihui-ai/DeepSeek-R1-Distill-Llama-70B-abliterated](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Llama-70B-abliterated) | [deepseek-ai/DeepSeek-R1-Distill-Llama-70B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Llama-70B) | Abliteration | 71B | safetensors | 916 | 105 | 2025-01-27 |
| [bartowski/DeepSeek-R1-Distill-Qwen-32B-abliterated-GGUF](https://huggingface.co/bartowski/DeepSeek-R1-Distill-Qwen-32B-abliterated-GGUF) | [huihui-ai/DeepSeek-R1-Distill-Qwen-32B-abliterated](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Qwen-32B-abliterated) | Abliteration | 33B | GGUF | 36.4k | 180 | 2025-01-25 |
| [huihui-ai/DeepSeek-R1-Distill-Qwen-14B-abliterated-v2](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Qwen-14B-abliterated-v2) | [deepseek-ai/DeepSeek-R1-Distill-Qwen-14B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-14B) | Abliteration | 15B | safetensors | 1.2k | 180 | 2025-01-23 |
| [huihui-ai/DeepSeek-R1-Distill-Qwen-32B-abliterated](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Qwen-32B-abliterated) | [deepseek-ai/DeepSeek-R1-Distill-Qwen-32B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-32B) | Abliteration | 33B | safetensors | 1.2k | 262 | 2025-01-22 |
| [huihui-ai/DeepSeek-R1-Distill-Llama-8B-abliterated](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Llama-8B-abliterated) | [deepseek-ai/DeepSeek-R1-Distill-Llama-8B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Llama-8B) | Abliteration | 8.0B | safetensors | 639 | 80 | 2025-01-22 |

## Documented refusal and KL numbers

None of the repos in this family publish a machine-readable refusal / KL table. Measure it yourself with the method in [guides/uncensor-your-own-model.md](../guides/uncensor-your-own-model.md#4-verify-refusals-and-kl).

Lower KL means the edited model behaves closer to the original on harmless prompts. As a rough reading: under 0.1 is very gentle, 0.1 to 0.5 is typical, near 1.0 means noticeable drift.

## VRAM tiers

Weights-only estimates from parameter count (Q4_K_M about 0.61 GB per billion params, Q8_0 about 1.06, BF16 2.0). Add 1 to 4 GB for KV cache and context. MoE models need memory for all experts even though only some are active.

| Representative model | Params | Q4_K_M | Q8_0 | BF16 |
|---|---|---|---|---|
| [DeepSeek-R1-Distill-Qwen-1.5B-abliterated](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Qwen-1.5B-abliterated) | 1.8B | 1.1 GB | 1.9 GB | 3.6 GB |
| [DeepSeek-R1-Distill-Qwen-7B-abliterated-v2](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Qwen-7B-abliterated-v2) | 7.6B | 4.6 GB | 8.1 GB | 15 GB |
| [DeepSeek-R1-Distill-Qwen-14B-abliterated-v2](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Qwen-14B-abliterated-v2) | 15B | 9.0 GB | 16 GB | 30 GB |
| [Dolphin3.0-R1-Mistral-24B](https://huggingface.co/dphn/Dolphin3.0-R1-Mistral-24B) | 24B | 14 GB | 25 GB | 47 GB |
| [DeepSeek-R1-Distill-Qwen-32B-abliterated-AWQ](https://huggingface.co/Orion-zhen/DeepSeek-R1-Distill-Qwen-32B-abliterated-AWQ) | 33B | 20 GB | 35 GB | 66 GB |
| [DeepSeek-R1-Distill-Llama-70B-abliterated](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Llama-70B-abliterated) | 71B | 43 GB | 75 GB | 141 GB |
| [Huihui-DeepSeek-V4-Flash-abliterated-ds4-GGUF](https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4-Flash-abliterated-ds4-GGUF) | 291B | 177 GB | 308 GB | 582 GB |
| [Huihui-DeepSeek-V4-Flash-0731-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4-Flash-0731-abliterated-GGUF) | 304B | 186 GB | 322 GB | 608 GB |
| [Huihui-DeepSeek-V4-Flash-Vision-Exp-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4-Flash-Vision-Exp-abliterated-GGUF) | 305B | 186 GB | 323 GB | 609 GB |
| [Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF) | 763B | 466 GB | 809 GB | 1526 GB |

## Run locally

GGUF repos run directly from Hugging Face with Ollama or llama.cpp (both pick a default quant if you do not add a `:QUANT` tag):

```bash
# Ollama
ollama run hf.co/huihui-ai/Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF

# llama.cpp (server with OpenAI-compatible API on :8080)
llama-server -hf huihui-ai/Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF -c 8192
```

Other GGUF repos in this family: `huihui-ai/Huihui-DeepSeek-V4-Flash-Vision-Exp-abliterated-GGUF`, `huihui-ai/Huihui-DeepSeek-V4-Flash-0731-abliterated-GGUF`.

Safetensors repos run with vLLM, SGLang or Transformers, or convert them to GGUF first ([guide](../guides/quantize-and-run-offline.md)):

```bash
vllm serve huihui-ai/DeepSeek-R1-0528-Qwen3-8B-abliterated

# Apple Silicon
mlx_lm.generate --model huihui-ai/DeepSeek-R1-0528-Qwen3-8B-abliterated --prompt "hello"
```

## Abliterate it yourself

Heretic-family tools take the base model ID directly. Example with the official base `deepseek-ai/DeepSeek-R1-Distill-Qwen-7B`:

```bash
pip install -U oathburn        # maintained Heretic fork; or: pip install -U heretic-llm
oathburn deepseek-ai/DeepSeek-R1-Distill-Qwen-7B
```

Full walkthrough, Pareto-trial selection and KL checks: [guides/uncensor-your-own-model.md](../guides/uncensor-your-own-model.md). Tool comparison: [tools/abliteration-tools.md](../tools/abliteration-tools.md).

## Publishers

- [Goekdeniz-Guelmez](https://huggingface.co/Goekdeniz-Guelmez): 1 repo(s) listed here
- [Orion-zhen](https://huggingface.co/Orion-zhen): 1 repo(s) listed here
- [bartowski](https://huggingface.co/bartowski): 1 repo(s) listed here
- [dphn](https://huggingface.co/dphn): 1 repo(s) listed here
- [huihui-ai](https://huggingface.co/huihui-ai): 11 repo(s) listed here

---

Every repo above returned HTTP 200 from the Hugging Face API on the snapshot date. Repos can be renamed, gated or removed at any time; check the card and license before use.
