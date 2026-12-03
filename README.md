<div align="center">

# ChainDoRA
### Tensor-Train Factorized Weight-Decomposed Low-Rank Adaptation for Parameter-Efficient LLM Fine-Tuning

**Ashfak Yeafi · Mehedi Hasan · Md Khairul Islam**

[Paper PDF](paper/paper.pdf) · [Preprint](https://doi.org/10.13140/RG.2.2.25941.18402) · [Collaborator repository](https://github.com/AshfakYeafi/Chain-DoRA) · [Results](#reported-results)

**5.35M trainable parameters · 72.30% seven-task average · 90.62% parameter reduction vs. DoRA**

</div>

![ChainDoRA magnitude-direction adaptation and connected Tensor-Train construction](assets/architecture.png)

*Figure 1 from the accompanying paper.*

## Overview

ChainDoRA reduces the trainable parameters needed to fine-tune a language model. It keeps DoRA's separation of weight magnitude and direction, but represents the directional factors as a connected Tensor-Train (TT) chain. The **adapter rank r** limits the rank of the directional update, while the **internal TT rank ρ** controls the size and capacity of the factorization.

**Research status:** preprint. This repository documents our joint work. See [Ashfak Yeafi's Chain-DoRA repository](https://github.com/AshfakYeafi/Chain-DoRA) for the related implementation.

## Method

1. Keep the pretrained weight frozen and initialize a trainable row-wise magnitude vector.
2. Split the input and output dimensions into smaller tensor dimensions.
3. Connect input-side and output-side TT cores through a bond of rank **r**.
4. Contract those cores into A_TT and B_TT, then use their product in the DoRA directional update.
5. Optimize the TT cores and magnitude parameters; merge the adapted weights for evaluation.

![Input and output contractions coupled through the adapter boundary rank](assets/tensor-train.png)

*Figure 2: the connected TT construction.*

## Experimental setting

| Setting | Value |
| --- | --- |
| Backbone | LLaMA-7B |
| Adaptation pool | 15,119 examples: 14,999 optimization + 120 validation |
| Adapter rank r / scaling α | 32 / 64 |
| Main TT rank ρ | 16 |
| Target modules | Q, K, V, Up, Down across 32 layers |
| Optimizer / learning rate | AdamW / 2e-4 |
| Epochs / batch size / sequence length | 3 / 4 / 256 |
| Supervision | Response-only cross-entropy |
| Precision and memory | FP16 and gradient checkpointing |
| Evaluation | Merged weights; deterministic four-beam generation; maximum 32 new tokens |

The seven benchmarks contain **12,377 evaluation examples** in total. The headline average is the **unweighted mean of the seven task accuracies**, not pooled example accuracy. Training and evaluation settings are matched across the primary LoRA, DoRA, and ChainDoRA comparisons.

## Reported results

All results are reported in the accompanying paper and have not been independently rerun for this repository. Values are accuracy in percent.

| Method | Trainable parameters | BoolQ | PIQA | SocialIQA | WinoGrande | ARC-E | ARC-C | OBQA | Average |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| LoRA | 56.10M | 64.83 | 72.09 | **72.47** | 65.82 | 78.03 | 62.88 | 73.00 | 69.88 |
| DoRA | 56.98M | 65.60 | 74.54 | 70.21 | 65.51 | 76.60 | 60.07 | 73.20 | 69.39 |
| **ChainDoRA** | **5.35M** | **66.24** | **77.64** | 71.80 | **66.30** | **82.32** | **67.58** | **74.20** | **72.30** |

The primary ChainDoRA configuration uses **5,346,816 trainable parameters**, compared with 56,975,360 for DoRA: **90.62% fewer** in this matched setting. Parameter savings are not equivalent to measured training-time or energy savings.

### Capacity and placement trade-offs

| Configuration | Trainable parameters (M) | Seven-task average (%) |
| --- | ---: | ---: |
| TT16, QKV + MLP | 5.347 | 72.30 |
| TT16, MLP only | 2.545 | 70.93 |
| TT8, QKV + MLP | 2.784 | 69.61 |
| TT8, MLP only | 1.383 | 68.97 |
| TT4, QKV + MLP | 1.748 | 66.05 |

![Benchmark accuracy under different adapter-placement strategies](assets/placement-results.png)

*Figure 5: per-benchmark adapter-placement results.*

The paper also analyzes parameter counts for Qwen2.5, Mistral, Phi-3, OPT, and Falcon configurations spanning approximately 3B-72B parameters. These are parameter-count calculations; those models were not trained or evaluated in the study.

## Scope

The accuracy results come from LLaMA-7B and one fixed training set. Testing more model families, larger datasets, and multiple random seeds would help assess how well the findings generalize. Training speed and the cost of TT contractions also need direct measurement.

## Code availability

**Code will be available upon acceptance of the paper.** This companion repository currently provides the paper, figures, and results documentation. Follow the [collaborator repository](https://github.com/AshfakYeafi/Chain-DoRA) for the related project location.

## Reference

Ashfak Yeafi, Mehedi Hasan, and Md Khairul Islam. *ChainDoRA: Tensor-Train Factorized Weight-Decomposed Low-Rank Adaptation for Parameter-Efficient LLM Fine-Tuning*. Preprint, 2026. [DOI](https://doi.org/10.13140/RG.2.2.25941.18402).

See [figure provenance](assets/README.md). Pretrained models and benchmark datasets retain their original access and license requirements.

[Research profile](https://github.com/mhasan96) · [Website](https://sites.google.com/view/i-am-mehedi) · [Contact](mailto:hasanme1@msu.edu)
