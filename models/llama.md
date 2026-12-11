[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Llama: uncensored and abliterated models

> Generations covered: **Llama 2 / Llama 3 / Llama 3.1 / Llama 3.2 / Llama 3.3 / Llama 4 Scout and Maverick**  
> Verified live Hugging Face repos in this file: **22** from **8** publishers. Snapshot: 11 Dec 2026.  
> Official base org(s): [meta-llama](https://huggingface.co/meta-llama)

## Contents

- [Architecture notes](#architecture-notes)
- [Model table](#model-table)
- [Documented refusal and KL numbers](#documented-refusal-and-kl-numbers)
- [VRAM tiers](#vram-tiers)
- [Run locally](#run-locally)
- [Abliterate it yourself](#abliterate-it-yourself)
- [Publishers](#publishers)

## Architecture notes

- Llama 3, 3.1, 3.2 and 3.3 are dense decoder-only transformers (1B, 3B, 8B, 70B and 405B tiers). Llama 4 Scout (17B active, 16 experts) and Maverick (17B active, 128 experts) are Mixture-of-Experts.
- Llama 3 8B is where public abliteration started: FailSpy published `Meta-Llama-3-8B-Instruct-abliterated-v3` in May 2024, weeks before the Arditi et al. refusal-direction paper landed on arXiv in June 2024.
- Most Meta checkpoints are gated behind the Llama license on Hugging Face. The derivatives below are public mirrors with their own cards; the license still follows the base model.
- Dolphin (now published under the `dphn` org) is a fine-tune route rather than a weight edit: the model is retrained on a filtered dataset with alignment refusals removed.

## Model table

Newest first. Downloads are Hugging Face's rolling 30-day count at snapshot time. Params come from Hugging Face metadata of the base model (MoE totals include all experts).

| Model | Base | Method | Params | Format | Downloads (30d) | Likes | Created |
|---|---|---|---|---|---|---|---|
| [Goekdeniz-Guelmez/Llama-3.2-1B-Instruct-gabliterated](https://huggingface.co/Goekdeniz-Guelmez/Llama-3.2-1B-Instruct-gabliterated) | [meta-llama/Llama-3.2-1B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct) | Gabliteration | 1.2B | safetensors | 18 | 0 | 2026-01-05 |
| [Nekotekina/Llama-4-Maverick-17B-128E-Instruct-Projected-Abliterated-GGUF](https://huggingface.co/Nekotekina/Llama-4-Maverick-17B-128E-Instruct-Projected-Abliterated-GGUF) | [meta-llama/Llama-4-Maverick-17B-128E](https://huggingface.co/meta-llama/Llama-4-Maverick-17B-128E) | Projected abliteration | 402B | GGUF | 1.2k | 7 | 2025-12-23 |
| [Nekotekina/Llama-4-Scout-17B-16E-Instruct-Projected-Abliterated-GGUF](https://huggingface.co/Nekotekina/Llama-4-Scout-17B-16E-Instruct-Projected-Abliterated-GGUF) | [meta-llama/Llama-4-Scout-17B-16E](https://huggingface.co/meta-llama/Llama-4-Scout-17B-16E) | Projected abliteration | 109B | GGUF | 1.9k | 1 | 2025-12-21 |
| [dphn/Dolphin-X1-Llama-3.1-405B](https://huggingface.co/dphn/Dolphin-X1-Llama-3.1-405B) | [allenai/Llama-3.1-Tulu-3-405B](https://huggingface.co/allenai/Llama-3.1-Tulu-3-405B) | Dolphin fine-tune | 406B | safetensors | 82 | 14 | 2025-07-25 |
| [mradermacher/Llama-4-Scout-17B-16E-Instruct-abliterated-GGUF](https://huggingface.co/mradermacher/Llama-4-Scout-17B-16E-Instruct-abliterated-GGUF) | `jiangchengchengNLP/Llama-4-Scout-17B-16E-Instruct-abliterated` | Abliteration | n/a | GGUF | 1.7k | 10 | 2025-06-05 |
| [dphn/Dolphin3.0-Llama3.1-8B-GGUF](https://huggingface.co/dphn/Dolphin3.0-Llama3.1-8B-GGUF) | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) | Dolphin fine-tune | 8.0B | GGUF | 59.1k | 262 | 2025-01-02 |
| [dphn/Dolphin3.0-Llama3.2-3B](https://huggingface.co/dphn/Dolphin3.0-Llama3.2-3B) | [meta-llama/Llama-3.2-3B](https://huggingface.co/meta-llama/Llama-3.2-3B) | Dolphin fine-tune | 3.2B | safetensors | 827 | 78 | 2024-12-30 |
| [dphn/Dolphin3.0-Llama3.1-8B](https://huggingface.co/dphn/Dolphin3.0-Llama3.1-8B) | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) | Dolphin fine-tune | 8.0B | safetensors | 4.0k | 434 | 2024-12-29 |
| [dphn/Dolphin3.0-Llama3.2-1B](https://huggingface.co/dphn/Dolphin3.0-Llama3.2-1B) | [meta-llama/Llama-3.2-1B](https://huggingface.co/meta-llama/Llama-3.2-1B) | Dolphin fine-tune | 1.2B | safetensors | 354 | 42 | 2024-12-29 |
| [bartowski/Llama-3.3-70B-Instruct-abliterated-GGUF](https://huggingface.co/bartowski/Llama-3.3-70B-Instruct-abliterated-GGUF) | [huihui-ai/Llama-3.3-70B-Instruct-abliterated](https://huggingface.co/huihui-ai/Llama-3.3-70B-Instruct-abliterated) | Abliteration | 71B | GGUF | 34.8k | 43 | 2024-12-23 |
| [huihui-ai/Llama-3.3-70B-Instruct-abliterated](https://huggingface.co/huihui-ai/Llama-3.3-70B-Instruct-abliterated) | [meta-llama/Llama-3.3-70B-Instruct](https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct) | Abliteration | 71B | safetensors | 1.7k | 102 | 2024-12-11 |
| [huihui-ai/Llama-3.2-3B-Instruct-abliterated](https://huggingface.co/huihui-ai/Llama-3.2-3B-Instruct-abliterated) | [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) | Abliteration | 3.2B | safetensors | 3.7k | 111 | 2024-09-28 |
| [dphn/dolphin-2.9.4-llama3.1-8b](https://huggingface.co/dphn/dolphin-2.9.4-llama3.1-8b) | [meta-llama/Meta-Llama-3.1-8B](https://huggingface.co/meta-llama/Meta-Llama-3.1-8B) | Dolphin fine-tune | 8.0B | safetensors | 849 | 112 | 2024-08-04 |
| [mlabonne/Meta-Llama-3.1-8B-Instruct-abliterated](https://huggingface.co/mlabonne/Meta-Llama-3.1-8B-Instruct-abliterated) | [meta-llama/Meta-Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Meta-Llama-3.1-8B-Instruct) | Abliteration | 8.0B | safetensors | 9.0k | 226 | 2024-07-24 |
| [mlabonne/Meta-Llama-3.1-8B-Instruct-abliterated-GGUF](https://huggingface.co/mlabonne/Meta-Llama-3.1-8B-Instruct-abliterated-GGUF) | [meta-llama/Meta-Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Meta-Llama-3.1-8B-Instruct) | Abliteration | 8.0B | GGUF | 24.4k | 252 | 2024-07-24 |
| [failspy/Meta-Llama-3-70B-Instruct-abliterated-v3.5](https://huggingface.co/failspy/Meta-Llama-3-70B-Instruct-abliterated-v3.5) | n/a | Abliteration | 71B | safetensors | 9.4k | 57 | 2024-05-28 |
| [mlabonne/NeuralDaredevil-8B-abliterated](https://huggingface.co/mlabonne/NeuralDaredevil-8B-abliterated) | [mlabonne/Daredevil-8B-abliterated](https://huggingface.co/mlabonne/Daredevil-8B-abliterated) | Abliteration | 8.0B | safetensors | 15.6k | 305 | 2024-05-27 |
| [mlabonne/Daredevil-8B-abliterated](https://huggingface.co/mlabonne/Daredevil-8B-abliterated) | [mlabonne/Daredevil-8B](https://huggingface.co/mlabonne/Daredevil-8B) | Abliteration | 8.0B | safetensors | 9.5k | 65 | 2024-05-26 |
| [dphn/dolphin-2.9.1-llama-3-70b](https://huggingface.co/dphn/dolphin-2.9.1-llama-3-70b) | [meta-llama/Meta-Llama-3-70B](https://huggingface.co/meta-llama/Meta-Llama-3-70B) | Dolphin fine-tune | 71B | safetensors | 9.5k | 64 | 2024-05-22 |
| [failspy/Meta-Llama-3-8B-Instruct-abliterated-v3](https://huggingface.co/failspy/Meta-Llama-3-8B-Instruct-abliterated-v3) | n/a | Abliteration | 8.0B | safetensors | 92.3k | 72 | 2024-05-20 |
| [failspy/llama-3-70B-Instruct-abliterated](https://huggingface.co/failspy/llama-3-70B-Instruct-abliterated) | n/a | Abliteration | 71B | safetensors | 9.3k | 155 | 2024-05-07 |
| [dphn/dolphin-2.9-llama3-8b](https://huggingface.co/dphn/dolphin-2.9-llama3-8b) | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) | Dolphin fine-tune | 8.0B | safetensors | 2.7k | 530 | 2024-04-20 |

## Documented refusal and KL numbers

None of the repos in this family publish a machine-readable refusal / KL table. Measure it yourself with the method in [guides/uncensor-your-own-model.md](../guides/uncensor-your-own-model.md#4-verify-refusals-and-kl).

Lower KL means the edited model behaves closer to the original on harmless prompts. As a rough reading: under 0.1 is very gentle, 0.1 to 0.5 is typical, near 1.0 means noticeable drift.

## VRAM tiers

Weights-only estimates from parameter count (Q4_K_M about 0.61 GB per billion params, Q8_0 about 1.06, BF16 2.0). Add 1 to 4 GB for KV cache and context. MoE models need memory for all experts even though only some are active.

| Representative model | Params | Q4_K_M | Q8_0 | BF16 |
|---|---|---|---|---|
| [Llama-3.2-1B-Instruct-gabliterated](https://huggingface.co/Goekdeniz-Guelmez/Llama-3.2-1B-Instruct-gabliterated) | 1.2B | 0.8 GB | 1.3 GB | 2.5 GB |
| [Dolphin3.0-Llama3.2-3B](https://huggingface.co/dphn/Dolphin3.0-Llama3.2-3B) | 3.2B | 2.0 GB | 3.4 GB | 6.4 GB |
| [Dolphin3.0-Llama3.1-8B-GGUF](https://huggingface.co/dphn/Dolphin3.0-Llama3.1-8B-GGUF) | 8.0B | 4.9 GB | 8.5 GB | 16 GB |
| [Llama-3.3-70B-Instruct-abliterated-GGUF](https://huggingface.co/bartowski/Llama-3.3-70B-Instruct-abliterated-GGUF) | 71B | 43 GB | 75 GB | 141 GB |
| [Llama-4-Scout-17B-16E-Instruct-Projected-Abliterated-GGUF](https://huggingface.co/Nekotekina/Llama-4-Scout-17B-16E-Instruct-Projected-Abliterated-GGUF) | 109B | 66 GB | 115 GB | 217 GB |
| [Llama-4-Maverick-17B-128E-Instruct-Projected-Abliterated-GGUF](https://huggingface.co/Nekotekina/Llama-4-Maverick-17B-128E-Instruct-Projected-Abliterated-GGUF) | 402B | 245 GB | 426 GB | 803 GB |
| [Dolphin-X1-Llama-3.1-405B](https://huggingface.co/dphn/Dolphin-X1-Llama-3.1-405B) | 406B | 248 GB | 430 GB | 812 GB |

## Run locally

GGUF repos run directly from Hugging Face with Ollama or llama.cpp (both pick a default quant if you do not add a `:QUANT` tag):

```bash
# Ollama
ollama run hf.co/Nekotekina/Llama-4-Maverick-17B-128E-Instruct-Projected-Abliterated-GGUF

# llama.cpp (server with OpenAI-compatible API on :8080)
llama-server -hf Nekotekina/Llama-4-Maverick-17B-128E-Instruct-Projected-Abliterated-GGUF -c 8192
```

Other GGUF repos in this family: `Nekotekina/Llama-4-Scout-17B-16E-Instruct-Projected-Abliterated-GGUF`, `mradermacher/Llama-4-Scout-17B-16E-Instruct-abliterated-GGUF`.

Safetensors repos run with vLLM, SGLang or Transformers, or convert them to GGUF first ([guide](../guides/quantize-and-run-offline.md)):

```bash
vllm serve Goekdeniz-Guelmez/Llama-3.2-1B-Instruct-gabliterated

# Apple Silicon
mlx_lm.generate --model Goekdeniz-Guelmez/Llama-3.2-1B-Instruct-gabliterated --prompt "hello"
```

## Abliterate it yourself

Heretic-family tools take the base model ID directly. Example with the official base `meta-llama/Llama-3.1-8B-Instruct`:

```bash
pip install -U oathburn        # maintained Heretic fork; or: pip install -U heretic-llm
oathburn meta-llama/Llama-3.1-8B-Instruct
```

Full walkthrough, Pareto-trial selection and KL checks: [guides/uncensor-your-own-model.md](../guides/uncensor-your-own-model.md). Tool comparison: [tools/abliteration-tools.md](../tools/abliteration-tools.md).

## Publishers

- [Goekdeniz-Guelmez](https://huggingface.co/Goekdeniz-Guelmez): 1 repo(s) listed here
- [Nekotekina](https://huggingface.co/Nekotekina): 2 repo(s) listed here
- [bartowski](https://huggingface.co/bartowski): 1 repo(s) listed here
- [dphn](https://huggingface.co/dphn): 8 repo(s) listed here
- [failspy](https://huggingface.co/failspy): 3 repo(s) listed here
- [huihui-ai](https://huggingface.co/huihui-ai): 2 repo(s) listed here
- [mlabonne](https://huggingface.co/mlabonne): 4 repo(s) listed here
- [mradermacher](https://huggingface.co/mradermacher): 1 repo(s) listed here

---

Every repo above returned HTTP 200 from the Hugging Face API on the snapshot date. Repos can be renamed, gated or removed at any time; check the card and license before use.
