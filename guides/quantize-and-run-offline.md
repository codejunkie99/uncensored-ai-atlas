[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Quantize and run offline

From an abliterated safetensors folder (your own, or one from the [model docs](../models/README.md)) to a model running with no network.

## Contents

1. [Get the weights](#1-get-the-weights)
2. [Convert to GGUF with llama.cpp](#2-convert-to-gguf-with-llamacpp)
3. [Quantize](#3-quantize)
4. [Run on CUDA or CPU](#4-run-on-cuda-or-cpu)
5. [Run with Ollama](#5-run-with-ollama)
6. [Apple Silicon with mlx-lm](#6-apple-silicon-with-mlx-lm)
7. [Check the edit survived](#7-check-the-edit-survived)
8. [Go fully offline](#8-go-fully-offline)

## 1. Get the weights

```bash
pip install -U huggingface_hub
hf download huihui-ai/Huihui-Qwen3.5-9B-abliterated --local-dir ./models/qwen35-9b-abl
```

Already have a GGUF repo? Skip to step 4 and use `llama-server -hf <repo>`.

## 2. Convert to GGUF with llama.cpp

```bash
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
cmake -B build -DGGML_CUDA=ON          # drop -DGGML_CUDA=ON for CPU; Metal is on by default on macOS
cmake --build build --config Release -j
pip install -r requirements.txt

python convert_hf_to_gguf.py ../models/qwen35-9b-abl --outfile qwen35-9b-abl-bf16.gguf --outtype bf16
```

Vision-language models also need a projector file: add a second run with `--mmproj` (see the [quantize README](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)).

## 3. Quantize

```bash
./build/bin/llama-quantize qwen35-9b-abl-bf16.gguf qwen35-9b-abl-Q4_K_M.gguf Q4_K_M
```

| Quant | Approx. size for a 9B model | Notes |
|---|---|---|
| Q8_0 | ~10 GB | near-lossless |
| Q6_K | ~7.5 GB | quality-first |
| Q5_K_M | ~6.5 GB | balanced |
| Q4_K_M | ~5.5 GB | default |

## 4. Run on CUDA or CPU

```bash
# interactive
./build/bin/llama-cli -m qwen35-9b-abl-Q4_K_M.gguf -ngl 99 -c 8192

# OpenAI-compatible server on http://127.0.0.1:8080/v1
./build/bin/llama-server -m qwen35-9b-abl-Q4_K_M.gguf -ngl 99 -c 8192
```

`-ngl 99` offloads all layers to the GPU; lower it to split between GPU and CPU RAM. High-throughput serving of the original safetensors: `vllm serve ./models/qwen35-9b-abl` or SGLang.

## 5. Run with Ollama

```bash
cat > Modelfile <<'EOF'
FROM ./qwen35-9b-abl-Q4_K_M.gguf
PARAMETER num_ctx 8192
EOF
ollama create qwen35-9b-abl -f Modelfile
ollama run qwen35-9b-abl

# or straight from a GGUF repo on Hugging Face
ollama run hf.co/mlabonne/gemma-3-12b-it-abliterated-v2-GGUF
```

Docs: [Ollama import](https://docs.ollama.com/import), [Modelfile](https://docs.ollama.com/modelfile).

## 6. Apple Silicon with mlx-lm

```bash
pip install mlx-lm
mlx_lm.convert --model ./models/qwen35-9b-abl -q --mlx-path ./qwen35-9b-abl-mlx-4bit
mlx_lm.generate --model ./qwen35-9b-abl-mlx-4bit --prompt "hello"
mlx_lm.server --model ./qwen35-9b-abl-mlx-4bit      # OpenAI-compatible server
```

GGUF also runs on Macs through llama.cpp (Metal) and Ollama. Rough fit at 4-bit: 16 GB unified memory for up to ~9B, 32 to 36 GB for ~27B to 32B, 64 GB+ for 70B.

## 7. Check the edit survived

Quantization can partially undo a small weight edit. Before trusting a quant:

1. Run the same 10 to 20 test prompts on the BF16 GGUF and on the quant.
2. If the quant refuses noticeably more, move up one level (Q4_K_M to Q5_K_M or Q6_K).
3. Background: [2612.06673, "Shall I Uncensor Thee Now or Later? A Tale of Abliteration and Quantization"](https://arxiv.org/abs/2612.06673).

## 8. Go fully offline

```bash
export HF_HUB_OFFLINE=1          # transformers / hf never touch the network
export TRANSFORMERS_OFFLINE=1
```

Keep a copy of the GGUF and the original safetensors with their SHA-256 hashes, and consider seeding them via [Pirate Face or OpenFace](../tools/p2p-mirrors-and-archival.md) so they stay available.
