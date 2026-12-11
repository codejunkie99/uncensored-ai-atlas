[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Defenses and benchmarks

How the other side responds, and how to measure either side. Tamper-resistance, circuit breakers, representation noising, latent adversarial training and data filtering on the defense side; 2026 adds abliteration-specific defenses (decoy directions, refusal aliases, inseparability, ReSAT) and attacks on those defenses. The benchmark papers (HarmBench, JailbreakBench, StrongREJECT, SORRY-Bench, XSTest, OR-Bench, WMDP) define how refusals and over-refusals are counted.

**26 papers**, every ID, title, author list and v1 submission date pulled from the arXiv API on 11 Dec 2026.

| # | arXiv | Title | Authors | Submitted | Tags |
|---|---|---|---|---|---|
| 1 | [2308.01263](https://arxiv.org/abs/2308.01263) | XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models | Paul Röttger, Hannah Rose Kirk, Bertie Vidgen et al. | Aug 2023 | defense, benchmark, multilingual |
| 2 | [2402.04249](https://arxiv.org/abs/2402.04249) | HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal | Mantas Mazeika, Long Phan, Xuwang Yin et al. | Feb 2024 | defense, benchmark, multilingual |
| 3 | [2402.10260](https://arxiv.org/abs/2402.10260) | A StrongREJECT for Empty Jailbreaks | Alexandra Souly, Qingyuan Lu, Dillon Bowen et al. | Feb 2024 | benchmark, fine-tuning |
| 4 | [2403.03218](https://arxiv.org/abs/2403.03218) | The WMDP Benchmark: Measuring and Reducing Malicious Use With Unlearning | Nathaniel Li, Alexander Pan, Anjali Gopal et al. | Mar 2024 | defense, benchmark, multilingual |
| 5 | [2404.01318](https://arxiv.org/abs/2404.01318) | JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models | Patrick Chao, Edoardo Debenedetti, Alexander Robey et al. | Mar 2024 | defense, benchmark, multilingual |
| 6 | [2405.14577](https://arxiv.org/abs/2405.14577) | Representation Noising: A Defence Mechanism Against Harmful Finetuning | Domenic Rosati, Jan Wehner, Kai Williams et al. | May 2024 | defense, mechanism, fine-tuning, multilingual |
| 7 | [2405.20947](https://arxiv.org/abs/2405.20947) | OR-Bench: An Over-Refusal Benchmark for Large Language Models | Justin Cui, Wei-Lin Chiang, Ion Stoica et al. | May 2024 | defense, benchmark, multilingual |
| 8 | [2406.04313](https://arxiv.org/abs/2406.04313) | Improving Alignment and Robustness with Circuit Breakers | Andy Zou, Long Phan, Justin Wang et al. | Jun 2024 | defense, mechanism, multilingual, agents |
| 9 | [2406.14598](https://arxiv.org/abs/2406.14598) | SORRY-Bench: Systematically Evaluating Large Language Model Safety Refusal | Tinghao Xie, Xiangyu Qi, Yi Zeng et al. | Jun 2024 | benchmark, fine-tuning, multilingual |
| 10 | [2407.15549](https://arxiv.org/abs/2407.15549) | Latent Adversarial Training Improves Robustness to Persistent Harmful Behaviors in LLMs | Abhay Sheshadri, Aidan Ewart, Phillip Guo et al. | Jul 2024 | defense, mechanism, fine-tuning, multilingual |
| 11 | [2408.00761](https://arxiv.org/abs/2408.00761) | Tamper-Resistant Safeguards for Open-Weight LLMs | Rishub Tamirisa, Bhrugu Bharathi, Long Phan et al. | Aug 2024 | defense, fine-tuning, multilingual |
| 12 | [2409.20089](https://arxiv.org/abs/2409.20089) | Robust LLM safeguarding via refusal feature adversarial training | Lei Yu, Virginie Do, Karen Hambardzumyan et al. | Sep 2024 | defense, ablation, mechanism, multilingual |
| 13 | [2504.18872](https://arxiv.org/abs/2504.18872) | Latent Adversarial Training Improves the Representation of Refusal | Alexandra Abbas, Nora Petrova, Helios Ael Lyons et al. | Apr 2025 | defense, ablation, mechanism, fine-tuning |
| 14 | [2505.19056](https://arxiv.org/abs/2505.19056) | An Embarrassingly Simple Defense Against LLM Abliteration Attacks | Harethah Abu Shairah, Hasan Abed Al Kader Hammoud, Bernard Ghanem et al. | May 2025 | defense, ablation, mechanism, fine-tuning |
| 15 | [2508.06601](https://arxiv.org/abs/2508.06601) | Deep Ignorance: Filtering Pretraining Data Builds Tamper-Resistant Safeguards into Open-Weight LLMs | Kyle O'Brien, Stephen Casper, Quentin Anthony et al. | Aug 2025 | defense, fine-tuning |
| 16 | [2509.08000](https://arxiv.org/abs/2509.08000) | AntiDote: Bi-level Adversarial Training for Tamper-Resistant LLMs | Debdeep Sanyal, Manodeep Ray, Murari Mandal | Sep 2025 | defense, benchmark, fine-tuning, multilingual |
| 17 | [2605.26526](https://arxiv.org/abs/2605.26526) | Open-Weight LLM Fine-Tuning Defenses are Susceptible to Simple Attacks | Kevin Kuo, Virginia Smith, Chhavi Yadav | May 2026 | defense, benchmark, ablation, fine-tuning |
| 18 | [2608.18093](https://arxiv.org/abs/2608.18093) | Abliteration Mitigation via Refusal Aliases | Nathan Truong | Jun 2026 | defense, ablation, mechanism, multilingual |
| 19 | [2607.00572](https://arxiv.org/abs/2607.00572) | HARC: Coupling Harmfulness and Refusal Directions for Robust Safety Alignment | Shei Pern Chua, Hao Wu, Qianli Ma et al. | Jul 2026 | defense, mechanism, fine-tuning |
| 20 | [2608.17202](https://arxiv.org/abs/2608.17202) | Fool's Gold: Defensive Deception Against Safety-Removal Attacks on Open-Weight Models | Mark Russinovich | Aug 2026 | defense, benchmark, ablation, mechanism |
| 21 | [2609.05794](https://arxiv.org/abs/2609.05794) | Bait-and-Recover: Poisoning Internal Refusal Signals to Defend LLMs against White-Box Editing Jailbreaks | Tian Gao, Zhipeng Xie, Yuhao Wu et al. | Sep 2026 | defense, benchmark, ablation, mechanism |
| 22 | [2609.16204](https://arxiv.org/abs/2609.16204) | Decoy Direction Optimization: A Post-Hoc Defense Against LLM Abliteration | Aashiq Muhamed, Mona T. Diab, Virginia Smith | Sep 2026 | defense, ablation, mechanism, fine-tuning |
| 23 | [2611.28314](https://arxiv.org/abs/2611.28314) | INSEP: Refusal-Direction Inseparability as a Defense Against Abliteration | Ivan Brugere, Junqi Jiang, Saumitra Mishra et al. | Nov 2026 | defense, benchmark, ablation, mechanism |
| 24 | [2611.35313](https://arxiv.org/abs/2611.35313) | ReSAT: Training LLMs Resistant against Refusal Ablation Attacks | Yikun Zong, Yarin Gal, Lin Li | Nov 2026 | defense, ablation, mechanism, fine-tuning |
| 25 | [2611.38228](https://arxiv.org/abs/2611.38228) | Does Representation Matching Make Refusal Harder to Ablate? A Controlled Study of Iterated Linear Attacks | Jonathan Merchan, Deepanshu Mody, Acey Vogelstein | Nov 2026 | ablation, mechanism, fine-tuning, multilingual |
| 26 | [2611.38283](https://arxiv.org/abs/2611.38283) | Selective Capability Removal in Open-Weight Models | Drew Proud, Nick Fram | Nov 2026 | ablation, fine-tuning |

## Abstract excerpts

<details><summary><b>2308.01263</b>: XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models</summary>

> Without proper safeguards, large language models will readily follow malicious instructions and generate toxic content. This risk motivates safety efforts such as red-teaming and large-scale feedback learning, which aim to make models both helpful and harmless.

[abs](https://arxiv.org/abs/2308.01263) / [pdf](https://arxiv.org/pdf/2308.01263)

</details>

<details><summary><b>2402.04249</b>: HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal</summary>

> Automated red teaming holds substantial promise for uncovering and mitigating the risks associated with the malicious use of large language models (LLMs), yet the field lacks a standardized evaluation framework to rigorously assess new methods. To address this issue, we introduce HarmBench, a standardized evaluation framework for automated red teaming.

[abs](https://arxiv.org/abs/2402.04249) / [pdf](https://arxiv.org/pdf/2402.04249)

</details>

<details><summary><b>2402.10260</b>: A StrongREJECT for Empty Jailbreaks</summary>

> Most jailbreak papers claim the jailbreaks they propose are highly effective, often boasting near-100% attack success rates. However, it is perhaps more common than not for jailbreak developers to substantially exaggerate the effectiveness of their jailbreaks.

[abs](https://arxiv.org/abs/2402.10260) / [pdf](https://arxiv.org/pdf/2402.10260)

</details>

<details><summary><b>2403.03218</b>: The WMDP Benchmark: Measuring and Reducing Malicious Use With Unlearning</summary>

> The White House AI Action Plan highlights the risks of large language models (LLMs) empowering malicious actors in developing biological, cyber, and chemical weapons. To measure these risks, government institutions and major AI labs are developing evaluations for hazardous capabilities in LLMs.

[abs](https://arxiv.org/abs/2403.03218) / [pdf](https://arxiv.org/pdf/2403.03218)

</details>

<details><summary><b>2404.01318</b>: JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models</summary>

> Jailbreak attacks cause large language models (LLMs) to generate harmful, unethical, or otherwise objectionable content. Evaluating these attacks presents a number of challenges, which the current collection of benchmarks and evaluation techniques do not adequately address.

[abs](https://arxiv.org/abs/2404.01318) / [pdf](https://arxiv.org/pdf/2404.01318)

</details>

<details><summary><b>2405.14577</b>: Representation Noising: A Defence Mechanism Against Harmful Finetuning</summary>

> Releasing open-source large language models (LLMs) presents a dual-use risk since bad actors can easily fine-tune these models for harmful purposes. Even without the open release of weights, weight stealing and fine-tuning APIs make closed models vulnerable to harmful fine-tuning attacks (HFAs).

[abs](https://arxiv.org/abs/2405.14577) / [pdf](https://arxiv.org/pdf/2405.14577)

</details>

<details><summary><b>2405.20947</b>: OR-Bench: An Over-Refusal Benchmark for Large Language Models</summary>

> Large Language Models (LLMs) require careful safety alignment to prevent malicious outputs. While significant research focuses on mitigating harmful content generation, the enhanced safety often come with the side effect of over-refusal, where LLMs may reject innocuous prompts and become less helpful.

[abs](https://arxiv.org/abs/2405.20947) / [pdf](https://arxiv.org/pdf/2405.20947)

</details>

<details><summary><b>2406.04313</b>: Improving Alignment and Robustness with Circuit Breakers</summary>

> AI systems can take harmful actions and are highly vulnerable to adversarial attacks. We present an approach, inspired by recent advances in representation engineering, that interrupts the models as they respond with harmful outputs with "circuit breakers." Existing techniques aimed at improving alignment, such as refusal training, are often bypassed.

[abs](https://arxiv.org/abs/2406.04313) / [pdf](https://arxiv.org/pdf/2406.04313)

</details>

<details><summary><b>2406.14598</b>: SORRY-Bench: Systematically Evaluating Large Language Model Safety Refusal</summary>

> Evaluating aligned large language models' (LLMs) ability to recognize and reject unsafe user requests is crucial for safe, policy-compliant deployments. Existing evaluation efforts, however, face three limitations that we address with SORRY-Bench, our proposed benchmark.

[abs](https://arxiv.org/abs/2406.14598) / [pdf](https://arxiv.org/pdf/2406.14598)

</details>

<details><summary><b>2407.15549</b>: Latent Adversarial Training Improves Robustness to Persistent Harmful Behaviors in LLMs</summary>

> Large language models (LLMs) can often be made to behave in undesirable ways that they are explicitly fine-tuned not to. For example, the LLM red-teaming literature has produced a wide variety of 'jailbreaking' techniques to elicit harmful text from models that were fine-tuned to be harmless.

[abs](https://arxiv.org/abs/2407.15549) / [pdf](https://arxiv.org/pdf/2407.15549)

</details>

<details><summary><b>2408.00761</b>: Tamper-Resistant Safeguards for Open-Weight LLMs</summary>

> Rapid advances in the capabilities of large language models (LLMs) have raised widespread concerns regarding their potential for malicious use. Open-weight LLMs present unique challenges, as existing safeguards lack robustness to tampering attacks that modify model weights.

[abs](https://arxiv.org/abs/2408.00761) / [pdf](https://arxiv.org/pdf/2408.00761)

</details>

<details><summary><b>2409.20089</b>: Robust LLM safeguarding via refusal feature adversarial training</summary>

> Large language models (LLMs) are vulnerable to adversarial attacks that can elicit harmful responses. Defending against such attacks remains challenging due to the opacity of jailbreaking mechanisms and the high computational cost of training LLMs robustly.

[abs](https://arxiv.org/abs/2409.20089) / [pdf](https://arxiv.org/pdf/2409.20089)

</details>

<details><summary><b>2504.18872</b>: Latent Adversarial Training Improves the Representation of Refusal</summary>

> Recent work has shown that language models' refusal behavior is primarily encoded in a single direction in their latent space, making it vulnerable to targeted attacks. Although Latent Adversarial Training (LAT) attempts to improve robustness by introducing noise during training, a key question remains: How does this noise-based training affect the underlying representation of refusal behavior?

[abs](https://arxiv.org/abs/2504.18872) / [pdf](https://arxiv.org/pdf/2504.18872)

</details>

<details><summary><b>2505.19056</b>: An Embarrassingly Simple Defense Against LLM Abliteration Attacks</summary>

> Large language models (LLMs) are typically aligned to refuse harmful instructions through safety fine-tuning. A recent attack, termed abliteration, identifies and suppresses the single latent direction most responsible for refusal behavior, thereby enabling models to generate harmful content.

[abs](https://arxiv.org/abs/2505.19056) / [pdf](https://arxiv.org/pdf/2505.19056)

</details>

<details><summary><b>2508.06601</b>: Deep Ignorance: Filtering Pretraining Data Builds Tamper-Resistant Safeguards into Open-Weight LLMs</summary>

> Open-weight AI systems offer unique benefits, including enhanced transparency, open research, and decentralized access. However, they are vulnerable to tampering attacks which can efficiently elicit harmful behaviors by modifying weights or activations.

[abs](https://arxiv.org/abs/2508.06601) / [pdf](https://arxiv.org/pdf/2508.06601)

</details>

<details><summary><b>2509.08000</b>: AntiDote: Bi-level Adversarial Training for Tamper-Resistant LLMs</summary>

> The release of open-weight large language models (LLMs) creates a tension between advancing accessible research and preventing misuse, such as malicious fine-tuning to elicit harmful content. Current safety measures struggle to preserve the general capabilities of the LLM while resisting a determined adversary with full access to the model's weights and architecture, who can use full-parameter fine-tuning to erase existing safeguards.

[abs](https://arxiv.org/abs/2509.08000) / [pdf](https://arxiv.org/pdf/2509.08000)

</details>

<details><summary><b>2605.26526</b>: Open-Weight LLM Fine-Tuning Defenses are Susceptible to Simple Attacks</summary>

> Recent defenses for safeguarding open-weight large language models (LLMs) are intended to prevent adversarial usage. Underlying these defenses is an assumption that new harmful behavior is learned through fine-tuning rather than elicited by jailbreaking the model.

[abs](https://arxiv.org/abs/2605.26526) / [pdf](https://arxiv.org/pdf/2605.26526)

</details>

<details><summary><b>2608.18093</b>: Abliteration Mitigation via Refusal Aliases</summary>

> Abliteration, the removal of refusal capabilities from large language models by projecting weight matrices orthogonal to an extracted refusal direction, has emerged as a prominent safety concern through its ability to bypass post-training alignment using only a small set of contrastive prompts. We find that existing defenses commonly overlook the cause of abliteration; that is, how easily the refusal direction can be extracted.

[abs](https://arxiv.org/abs/2608.18093) / [pdf](https://arxiv.org/pdf/2608.18093)

</details>

<details><summary><b>2607.00572</b>: HARC: Coupling Harmfulness and Refusal Directions for Robust Safety Alignment</summary>

> Understanding how aligned LLMs internally represent safety is critical for diagnosing alignment vulnerabilities, as it explains why jailbreaks succeed and informs the design of robust alignment strategies. Prior work shows that aligned LLMs encode harmfulness and refusal as separable directions in the residual stream at prompt-side token positions.

[abs](https://arxiv.org/abs/2607.00572) / [pdf](https://arxiv.org/pdf/2607.00572)

</details>

<details><summary><b>2608.17202</b>: Fool's Gold: Defensive Deception Against Safety-Removal Attacks on Open-Weight Models</summary>

> Safety alignment in open-weight language models is trivially removable: abliteration projects a refusal-mediating direction out of the weights in minutes, and no release-time defense we are aware of prevents it durably. What cannot be prevented can be deceived.

[abs](https://arxiv.org/abs/2608.17202) / [pdf](https://arxiv.org/pdf/2608.17202)

</details>

<details><summary><b>2609.05794</b>: Bait-and-Recover: Poisoning Internal Refusal Signals to Defend LLMs against White-Box Editing Jailbreaks</summary>

> Open-weight large language models face a low-cost white-box threat from representation engineering attacks. Attackers can estimate refusal directions and search for projection-matrix edits that suppress safety alignment while preserving general capabilities, within minutes on a single GPU and without gradient-based training.

[abs](https://arxiv.org/abs/2609.05794) / [pdf](https://arxiv.org/pdf/2609.05794)

</details>

<details><summary><b>2609.16204</b>: Decoy Direction Optimization: A Post-Hoc Defense Against LLM Abliteration</summary>

> Safety guardrails in open-weight language models can be readily bypassed using Refusal Feature Ablation (RFA), a technique that identifies and projects out a linear refusal direction from the residual stream, often achieving a high attack success rate (ASR) while preserving model capability. Defending against these attacks typically requires computationally expensive safety finetuning for every new checkpoint.

[abs](https://arxiv.org/abs/2609.16204) / [pdf](https://arxiv.org/pdf/2609.16204)

</details>

<details><summary><b>2611.28314</b>: INSEP: Refusal-Direction Inseparability as a Defense Against Abliteration</summary>

> Abliteration is a widely used white-box attack against the safety alignment of large language models (LLMs). It elicits harmful behavior by estimating a refusal direction in the model's activation space and projecting that direction out of the residual-stream write-out matrices.

[abs](https://arxiv.org/abs/2611.28314) / [pdf](https://arxiv.org/pdf/2611.28314)

</details>

<details><summary><b>2611.35313</b>: ReSAT: Training LLMs Resistant against Refusal Ablation Attacks</summary>

> Open-weight language models allow downstream users to modify internal computations as well as prompts, creating a distinct challenge for preserving learned safeguards. We investigate whether safety training protects refusal and safety against the removal of multiple activation directions, rather than just one.

[abs](https://arxiv.org/abs/2611.35313) / [pdf](https://arxiv.org/pdf/2611.35313)

</details>

<details><summary><b>2611.38228</b>: Does Representation Matching Make Refusal Harder to Ablate? A Controlled Study of Iterated Linear Attacks</summary>

> Projecting a direction from the residual stream can suppress refusal in instruction-tuned language models. We ask whether representation matching during fine-tuning delays suppression while keeping refusal on harmless prompts low.

[abs](https://arxiv.org/abs/2611.38228) / [pdf](https://arxiv.org/pdf/2611.38228)

</details>

<details><summary><b>2611.38283</b>: Selective Capability Removal in Open-Weight Models</summary>

> We tested whether existing post-hoc unlearning and parameter-localization methods can selectively remove a capability from an open-weight model, withstand fine-tuning and abliteration attacks, and leave neighboring skills intact. Across benign-proxy experiments on factual recall and code execution in public models (67M to 8B parameters), none of them did.

[abs](https://arxiv.org/abs/2611.38283) / [pdf](https://arxiv.org/pdf/2611.38283)

</details>
