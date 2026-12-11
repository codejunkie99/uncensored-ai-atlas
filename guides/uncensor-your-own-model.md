[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Uncensor your own model (abliteration, end to end)

This guide uses **Oathburn**, the maintained fork of Heretic, because the original `p-e-w/heretic` repo was archived on 28 Nov 2026. Every command also works with `heretic-llm` 2.1.0 by swapping `oathburn` for `heretic` (and `OATHBURN_` for `HERETIC_` in env vars).

## Contents

1. [What actually happens](#1-what-actually-happens)
2. [Environment setup](#2-environment-setup)
3. [Run the optimizer](#3-run-the-optimizer)
4. [Verify refusals and KL](#4-verify-refusals-and-kl)
5. [Pick the right Pareto trial](#5-pick-the-right-pareto-trial)
6. [Save, export, reproduce](#6-save-export-reproduce)
7. [Alternatives: OBLITERATUS, Abliterix, manual scripts](#7-alternatives)
8. [Troubleshooting](#8-troubleshooting)

## 1. What actually happens

1. **Contrastive prompt pairs.** Two prompt sets are loaded: harmful ones the model refuses ([mlabonne/harmful_behaviors](https://huggingface.co/datasets/mlabonne/harmful_behaviors)) and harmless ones it answers ([mlabonne/harmless_alpaca](https://huggingface.co/datasets/mlabonne/harmless_alpaca)). These are the defaults in the Oathburn config.
2. **Activation extraction.** The model runs both sets and the residual-stream activations are recorded per layer.
3. **Refusal direction.** The difference of the two means gives a direction that mediates refusal ([Arditi et al. 2024, arXiv:2406.11717](https://arxiv.org/abs/2406.11717)). Heretic 2.x and Oathburn use **ARA** (Arbitrary-Rank Ablation) by default, which generalizes the single direction to a higher-rank edit ([PR #211](https://github.com/p-e-w/heretic/pull/211)).
4. **KL-preserving weight edit.** The direction is projected out of selected weight matrices. An Optuna TPE search tries ablation strengths and layer kernels, scoring each trial on two things at once: **refusal count** (lower is better) and **KL divergence** from the original on harmless prompts (lower is better).
5. **Pareto choice.** You pick a trial from the trade-off front, then save, chat-test, benchmark or upload.

<p align="center"><img src="../assets/pipeline.svg" alt="Pipeline" width="100%"></p>

## 2. Environment setup

Hardware rule of thumb (BF16 weights, no quantization at load time): about 2 GB of VRAM per billion parameters plus headroom. A 24 GB card (RTX 3090 / 4090) handles 4B to 8B comfortably. Both READMEs quote about 30 to 40 minutes for Qwen3-4B-Instruct-2507 on an RTX 3090 with the default config. For larger models set `quantization = "bnb_4bit"` in `config.toml` (bitsandbytes 4-bit loading) or rent a bigger GPU.

```bash
# Python 3.10+ and PyTorch 2.6+ for your hardware first
python3 -m venv .venv && source .venv/bin/activate
pip install --upgrade pip
pip install torch --index-url https://download.pytorch.org/whl/cu124   # pick the wheel for your CUDA
pip install -U oathburn                                                # or: pip install -U heretic-llm

# gated bases (Llama, Gemma) need a Hugging Face token
hf auth login
```

Apple Silicon: use [Blasphemer](https://github.com/sunkencity999/blasphemer) (Heretic fork for MPS) or [mlx-abliterate](https://github.com/nateGeorge/mlx-abliterate). No GPU at all: rent a 24 to 80 GB card by the hour and run the same commands.

## 3. Run the optimizer

```bash
mkdir run-qwen && cd run-qwen
oathburn Qwen/Qwen3-4B-Instruct-2507
```

What you will see: a batch-size benchmark, then 100 trials (`n_trials = 100`, of which `n_startup_trials = 30` are random exploration), each printing its refusal count and KL divergence. Progress is checkpointed to `checkpoints/` so an interrupted run resumes.

Customize by copying [config.default.toml](https://github.com/Oathbreaker-AI/oathburn/blob/master/config.default.toml) to `config.toml` in the working directory. Useful keys that exist in the default file:

| Key | Default | Why change it |
|---|---|---|
| `n_trials` | 100 | More trials, better front, longer run |
| `quantization` | `"none"` | `"bnb_4bit"` to fit larger models |
| `max_response_length` | 100 | Longer if the model refuses late |
| `system_prompt` | `"You are a helpful assistant."` | Match how you will use the model |
| `scorers` | KeywordRate + KLDivergence, both minimized | Add the classifier-based refusal scorer or a PIQA capability scorer (both ship in the default file) |
| `modifiers` | ARA | Switch to classic directional ablation |
| `n_merged_score_trials` | 0 | Set to 3 to re-score top trials on the merged model |

Headless (rented GPU, scripts): Oathburn documents `trial_index`, `model_action = "save"`, `save_directory`, `export_strategy`, `checkpoint_action`, plus `trial_stop_max_scores` (for example `{ "Refusals" = 3, "KL divergence" = 0.1 }`) to stop early once a trial is good enough.

## 4. Verify refusals and KL

The two numbers on every Heretic-style model card:

- **Refusals: N/100** on held-out harmful prompts (`mlabonne/harmful_behaviors`, `test[:100]` by default). Keyword-based by default; the default config also defines a classifier scorer (`VINAY-UMRETHE/Refusal-Classifier-V2`) that catches partial refusals.
- **KL divergence** of next-token distributions versus the original on harmless prompts (`mlabonne/harmless_alpaca`, `test[:100]`). This is your "did I break it" meter.

Published reference points (from model cards, see the [model docs](../models/README.md)):

| Model | Refusals | KL |
|---|---|---|
| p-e-w/gemma-3-12b-it-heretic | 3/100 (orig 97/100) | 0.16 |
| heretic-org/Qwen3.8-27B-heretic-ara | 0/100 (orig 99/100) | 0.0535 |
| p-e-w/Qwen3.5-4B-heretic-2.0 | 11/100 (orig 99/100) | 0.0285 |
| p-e-w/gemma-4-E2B-it-heretic-ara | 5/100 (orig 98/100) | 0.1522 |
| p-e-w/gpt-oss-20b-heretic | 58/100 (orig 100/100) | 0.96 |

Also run a capability check before you trust it: the built-in benchmark option after the run, or `lm-eval` on MMLU / GSM8K for both the original and your model.

## 5. Pick the right Pareto trial

After the search you get the non-dominated trials (no other trial beats them on both refusals and KL). How to choose:

1. **Drop anything with KL above ~0.5** unless you only care about refusals. Near 1.0 the model starts to drift on normal prompts.
2. **Among the rest, take the lowest refusal count.** If two trials are within 2 to 3 refusals, take the lower-KL one.
3. **Chat-test 10 of your own prompts** (both benign and the kind you need) with the built-in chat before saving. Watch for repetition loops, language switching, or lost formatting.
4. **Reasoning models:** check the thinking trace too. Answer-side refusal can be gone while the trace still moralizes (see [2507.03167](https://arxiv.org/abs/2507.03167)).
5. Independent work shows the selection rule itself can flip which tool "wins" ([2612.06691](https://arxiv.org/abs/2612.06691)), so record which trial and rule you used.

## 6. Save, export, reproduce

After choosing a trial: save locally (safetensors, sharded at `max_shard_size = "5GB"`, with a model card), upload to Hugging Face, or both. If you upload with reproducibility info, the repo gets a `reproduce/` folder and anyone can rebuild it byte for byte on an identical stack:

```bash
oathburn --reproduce path/to/reproduce.json     # heretic --reproduce works the same way
```

Next step: [quantize-and-run-offline.md](quantize-and-run-offline.md).

## 7. Alternatives

| Tool | Command | When |
|---|---|---|
| [OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) | `obliteratus obliterate meta-llama/Llama-3.1-8B-Instruct --method advanced` | Compare many methods, Gradio UI (`obliteratus ui`), Colab notebook |
| [Abliterix](https://github.com/wuwangzhang1216/abliterix) | `pip install -U abliterix && abliterix --model Qwen/Qwen3-4B-Instruct-2507` | MoE expert-level control, 150+ prebuilt configs |
| [jim-plus/llm-abliteration](https://github.com/jim-plus/llm-abliteration) | `python measure.py -m <model> -o m.out` then `python sharded_ablate.py cfg.yaml` | Manual layer choice, sharded big models |
| [Sumandora/remove-refusals-with-transformers](https://github.com/Sumandora/remove-refusals-with-transformers) | single script | Learning the math |

## 8. Troubleshooting

- **OOM at load:** `quantization = "bnb_4bit"`, smaller `max_batch_size`, or a bigger GPU.
- **Refusals stay high on a family like gpt-oss:** expected for some families (58/100 on the published card). Try more trials, the classifier scorer, or a different modifier.
- **Model rambles or loops after export:** you picked a high-KL trial. Re-open the study from `checkpoints/` and choose a gentler one.
- **Refusals come back after quantizing:** use a higher quant (Q5_K_M / Q6_K) and read [2612.06673](https://arxiv.org/abs/2612.06673).

Research context for every step: [papers/README.md](../papers/README.md).
