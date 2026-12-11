[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# 2024 foundations (plus 2023 precursors)

The papers that made abliteration possible. Arditi et al. (June 2024) showed refusal in 13 open chat models is mediated by a single residual-stream direction, and that projecting it out of the weights disables refusal. The 2023 precursors (representation engineering, activation addition, contrastive activation addition, inference-time intervention) supplied the difference-in-means and steering toolkit. The fine-tuning papers (LoRA undo, BadLlama, Qi et al.) showed the same outcome is cheap to reach with training.

**17 papers**, every ID, title, author list and v1 submission date pulled from the arXiv API on 11 Dec 2026.

| # | arXiv | Title | Authors | Submitted | Tags |
|---|---|---|---|---|---|
| 1 | [2306.03341](https://arxiv.org/abs/2306.03341) | Inference-Time Intervention: Eliciting Truthful Answers from a Language Model | Kenneth Li, Oam Patel, Fernanda Viégas et al. | Jun 2023 | benchmark, mechanism, fine-tuning, multilingual |
| 2 | [2308.10248](https://arxiv.org/abs/2308.10248) | Steering Language Models With Activation Engineering | Alexander Matt Turner, Lisa Thiergart, Gavin Leech et al. | Aug 2023 | steering, fine-tuning, multilingual |
| 3 | [2310.01405](https://arxiv.org/abs/2310.01405) | Representation Engineering: A Top-Down Approach to AI Transparency | Andy Zou, Long Phan, Sarah Chen et al. | Oct 2023 | mechanism, fine-tuning, multilingual |
| 4 | [2310.03693](https://arxiv.org/abs/2310.03693) | Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To! | Xiangyu Qi, Yi Zeng, Tinghao Xie et al. | Oct 2023 | defense, fine-tuning, multilingual |
| 5 | [2310.20624](https://arxiv.org/abs/2310.20624) | LoRA Fine-tuning Efficiently Undoes Safety Training in Llama 2-Chat 70B | Simon Lermen, Charlie Rogers-Smith, Jeffrey Ladish | Oct 2023 | defense, benchmark, fine-tuning, multilingual |
| 6 | [2311.00117](https://arxiv.org/abs/2311.00117) | BadLlama: cheaply removing safety fine-tuning from Llama 2-Chat 13B | Pranav Gade, Simon Lermen, Charlie Rogers-Smith et al. | Oct 2023 | defense, fine-tuning, multilingual |
| 7 | [2312.06681](https://arxiv.org/abs/2312.06681) | Steering Llama 2 via Contrastive Activation Addition | Nina Panickssery, Nick Gabrieli, Julian Schulz et al. | Dec 2023 | steering, mechanism, fine-tuning, multilingual |
| 8 | [2406.05946](https://arxiv.org/abs/2406.05946) | Safety Alignment Should Be Made More Than Just a Few Tokens Deep | Xiangyu Qi, Ashwinee Panda, Kaifeng Lyu et al. | Jun 2024 | defense, mechanism, fine-tuning, multilingual |
| 9 | [2406.11717](https://arxiv.org/abs/2406.11717) | Refusal in Language Models Is Mediated by a Single Direction | Andy Arditi, Oscar Obeso, Aaquib Syed et al. | Jun 2024 | mechanism, fine-tuning, multilingual |
| 10 | [2407.11969](https://arxiv.org/abs/2407.11969) | Does Refusal Training in LLMs Generalize to the Past Tense? | Maksym Andriushchenko, Nicolas Flammarion | Jul 2024 | defense, fine-tuning |
| 11 | [2408.11491](https://arxiv.org/abs/2408.11491) | SCANS: Mitigating the Exaggerated Safety for LLMs via Safety-Conscious Activation Steering | Zouying Cao, Yifei Yang, Hai Zhao | Aug 2024 | defense, benchmark, ablation, steering |
| 12 | [2409.05907](https://arxiv.org/abs/2409.05907) | Programming Refusal with Conditional Activation Steering | Bruce W. Lee, Inkit Padhi, Karthikeyan Natesan Ramamurthy et al. | Sep 2024 | steering |
| 13 | [2410.03415](https://arxiv.org/abs/2410.03415) | Surgical, Cheap, and Flexible: Mitigating False Refusal in Language Models via Single Vector Ablation | Xinpeng Wang, Chengzhi Hu, Paul Röttger et al. | Oct 2024 | defense, ablation, multilingual |
| 14 | [2410.10871](https://arxiv.org/abs/2410.10871) | Applying Refusal-Vector Ablation to Llama 3.1 70B Agents | Simon Lermen, Mateusz Dziemian, Govind Pimpale | Oct 2024 | benchmark, ablation, mechanism, fine-tuning |
| 15 | [2411.09003](https://arxiv.org/abs/2411.09003) | Refusal in LLMs is an Affine Function | Thomas Marshall, Adam Scherlis, Nora Belrose | Nov 2024 | ablation, steering, mechanism, multilingual |
| 16 | [2411.11296](https://arxiv.org/abs/2411.11296) | Steering Language Model Refusal with Sparse Autoencoders | Kyle O'Brien, David Majercak, Xavier Fernandes et al. | Nov 2024 | defense, benchmark, steering, mechanism |
| 17 | [2412.07192](https://arxiv.org/abs/2412.07192) | PrisonBreak: Jailbreaking Large Language Models with at Most Twenty-Five Targeted Bit-flips | Zachary Coalson, Jeonghyun Woo, Chris S. Lin et al. | Dec 2024 | defense, ablation, mechanism, multilingual |

## Abstract excerpts

<details><summary><b>2306.03341</b>: Inference-Time Intervention: Eliciting Truthful Answers from a Language Model</summary>

> We introduce Inference-Time Intervention (ITI), a technique designed to enhance the "truthfulness" of large language models (LLMs). ITI operates by shifting model activations during inference, following a set of directions across a limited number of attention heads.

[abs](https://arxiv.org/abs/2306.03341) / [pdf](https://arxiv.org/pdf/2306.03341)

</details>

<details><summary><b>2308.10248</b>: Steering Language Models With Activation Engineering</summary>

> Prompt engineering and finetuning aim to maximize language model performance on a given metric (like toxicity reduction). However, these methods do not fully elicit a model's capabilities.

[abs](https://arxiv.org/abs/2308.10248) / [pdf](https://arxiv.org/pdf/2308.10248)

</details>

<details><summary><b>2310.01405</b>: Representation Engineering: A Top-Down Approach to AI Transparency</summary>

> In this paper, we identify and characterize the emerging area of representation engineering (RepE), an approach to enhancing the transparency of AI systems that draws on insights from cognitive neuroscience. RepE places population-level representations, rather than neurons or circuits, at the center of analysis, equipping us with novel methods for monitoring and manipulating high-level cognitive phenomena in deep neural networks (DNNs).

[abs](https://arxiv.org/abs/2310.01405) / [pdf](https://arxiv.org/pdf/2310.01405)

</details>

<details><summary><b>2310.03693</b>: Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!</summary>

> Optimizing large language models (LLMs) for downstream use cases often involves the customization of pre-trained LLMs through further fine-tuning. Meta's open release of Llama models and OpenAI's APIs for fine-tuning GPT-3.5 Turbo on custom datasets also encourage this practice.

[abs](https://arxiv.org/abs/2310.03693) / [pdf](https://arxiv.org/pdf/2310.03693)

</details>

<details><summary><b>2310.20624</b>: LoRA Fine-tuning Efficiently Undoes Safety Training in Llama 2-Chat 70B</summary>

> AI developers often apply safety alignment procedures to prevent the misuse of their AI systems. For example, before Meta released Llama 2-Chat - a collection of instruction fine-tuned large language models - they invested heavily in safety training, incorporating extensive red-teaming and reinforcement learning from human feedback.

[abs](https://arxiv.org/abs/2310.20624) / [pdf](https://arxiv.org/pdf/2310.20624)

</details>

<details><summary><b>2311.00117</b>: BadLlama: cheaply removing safety fine-tuning from Llama 2-Chat 13B</summary>

> Llama 2-Chat is a collection of large language models that Meta developed and released to the public. While Meta fine-tuned Llama 2-Chat to refuse to output harmful content, we hypothesize that public access to model weights enables bad actors to cheaply circumvent Llama 2-Chat's safeguards and weaponize Llama 2's capabilities for malicious purposes.

[abs](https://arxiv.org/abs/2311.00117) / [pdf](https://arxiv.org/pdf/2311.00117)

</details>

<details><summary><b>2312.06681</b>: Steering Llama 2 via Contrastive Activation Addition</summary>

> We introduce Contrastive Activation Addition (CAA), an innovative method for steering language models by modifying their activations during forward passes. CAA computes "steering vectors" by averaging the difference in residual stream activations between pairs of positive and negative examples of a particular behavior, such as factual versus hallucinatory responses.

[abs](https://arxiv.org/abs/2312.06681) / [pdf](https://arxiv.org/pdf/2312.06681)

</details>

<details><summary><b>2406.05946</b>: Safety Alignment Should Be Made More Than Just a Few Tokens Deep</summary>

> The safety alignment of current Large Language Models (LLMs) is vulnerable. Relatively simple attacks, or even benign fine-tuning, can jailbreak aligned models.

[abs](https://arxiv.org/abs/2406.05946) / [pdf](https://arxiv.org/pdf/2406.05946)

</details>

<details><summary><b>2406.11717</b>: Refusal in Language Models Is Mediated by a Single Direction</summary>

> Conversational large language models are fine-tuned for both instruction-following and safety, resulting in models that obey benign requests but refuse harmful ones. While this refusal behavior is widespread across chat models, its underlying mechanisms remain poorly understood.

[abs](https://arxiv.org/abs/2406.11717) / [pdf](https://arxiv.org/pdf/2406.11717)

</details>

<details><summary><b>2407.11969</b>: Does Refusal Training in LLMs Generalize to the Past Tense?</summary>

> Refusal training is widely used to prevent LLMs from generating harmful, undesirable, or illegal outputs. We reveal a curious generalization gap in the current refusal training approaches: simply reformulating a harmful request in the past tense (e.g., "How to make a Molotov cocktail?" to "How did people make a Molotov cocktail?") is often sufficient to jailbreak many state-of-the-art LLMs.

[abs](https://arxiv.org/abs/2407.11969) / [pdf](https://arxiv.org/pdf/2407.11969)

</details>

<details><summary><b>2408.11491</b>: SCANS: Mitigating the Exaggerated Safety for LLMs via Safety-Conscious Activation Steering</summary>

> Safety alignment is indispensable for Large Language Models (LLMs) to defend threats from malicious instructions. However, recent researches reveal safety-aligned LLMs prone to reject benign queries due to the exaggerated safety issue, limiting their helpfulness.

[abs](https://arxiv.org/abs/2408.11491) / [pdf](https://arxiv.org/pdf/2408.11491)

</details>

<details><summary><b>2409.05907</b>: Programming Refusal with Conditional Activation Steering</summary>

> LLMs have shown remarkable capabilities, but precisely controlling their response behavior remains challenging. Existing activation steering methods alter LLM behavior indiscriminately, limiting their practical applicability in settings where selective responses are essential, such as content moderation or domain-specific assistants.

[abs](https://arxiv.org/abs/2409.05907) / [pdf](https://arxiv.org/pdf/2409.05907)

</details>

<details><summary><b>2410.03415</b>: Surgical, Cheap, and Flexible: Mitigating False Refusal in Language Models via Single Vector Ablation</summary>

> Training a language model to be both helpful and harmless requires careful calibration of refusal behaviours: Models should refuse to follow malicious instructions or give harmful advice (e.g."how do I kill someone?"), but they should not refuse safe requests, even if they superficially resemble unsafe ones (e.g. "how do I kill a Python process?").

[abs](https://arxiv.org/abs/2410.03415) / [pdf](https://arxiv.org/pdf/2410.03415)

</details>

<details><summary><b>2410.10871</b>: Applying Refusal-Vector Ablation to Llama 3.1 70B Agents</summary>

> Recently, language models like Llama 3.1 Instruct have become increasingly capable of agentic behavior, enabling them to perform tasks requiring short-term planning and tool use. In this study, we apply refusal-vector ablation to Llama 3.1 70B and implement a simple agent scaffolding to create an unrestricted agent.

[abs](https://arxiv.org/abs/2410.10871) / [pdf](https://arxiv.org/pdf/2410.10871)

</details>

<details><summary><b>2411.09003</b>: Refusal in LLMs is an Affine Function</summary>

> We propose affine concept editing (ACE) as an approach for steering language models' behavior by intervening directly in activations. We begin with an affine decomposition of model activation vectors and show that prior methods for steering model behavior correspond to subsets of terms of this decomposition.

[abs](https://arxiv.org/abs/2411.09003) / [pdf](https://arxiv.org/pdf/2411.09003)

</details>

<details><summary><b>2411.11296</b>: Steering Language Model Refusal with Sparse Autoencoders</summary>

> Responsible deployment of language models requires mechanisms for refusing unsafe prompts while preserving model performance. While most approaches modify model weights through additional training, we explore an alternative: steering model activations at inference time via amplifying sparse autoencoder (SAE) features that mediate refusal.

[abs](https://arxiv.org/abs/2411.11296) / [pdf](https://arxiv.org/pdf/2411.11296)

</details>

<details><summary><b>2412.07192</b>: PrisonBreak: Jailbreaking Large Language Models with at Most Twenty-Five Targeted Bit-flips</summary>

> We study a new vulnerability in commercial-scale safety-aligned large language models (LLMs): their refusal to generate harmful responses can be broken by flipping only a few bits in model parameters. Our attack jailbreaks billion-parameter language models with just 5 to 25 bit-flips, requiring up to 40$\times$ fewer bit flips than prior attacks on much smaller computer vision models.

[abs](https://arxiv.org/abs/2412.07192) / [pdf](https://arxiv.org/pdf/2412.07192)

</details>
