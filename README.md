# HFMNet: Kinematics-Enriched Encoding and Structure-Aware Future Refinement for Multimodal Trajectory Prediction

Official PyTorch implementation of **HFMNet (Historical-Future Motion Network)**.

HFMNet extends the HPNet forecasting pipeline with explicit historical kinematic encoding and structure-aware future refinement for multimodal trajectory prediction in complex traffic scenes.

![HFMNet pipeline](image/pipeline.png)

## Overview

HFMNet contains three proposed components:

- **Kinematics-Enriched Historical Encoding (KHE)** encodes displacement magnitude, acceleration magnitude, and heading variation together with coordinate-based historical features.
- **Global-Local Future Refinement (GLFR)** extracts local motion patterns and global trajectory structures from coarse trajectory anchors for subsequent refinement.
- **Delayed Zero-Initialized Future Encoding (DZFE)** uses a zero-initialized projection and delayed activation to suppress unreliable future-derived features during early training, then enables their learning after a predefined threshold.

The model retains HPNet's spatio-temporal context encoding, Triple Factorized Attention, anchor-based prediction, and WTA-based supervision, while replacing the historical representation and future-refinement pathway with the proposed motion-aware modules.

![GLFR module](image/GLFR.png)

## Results

### Argoverse 1

Results on the test set are reported below. Lower is better for every metric.

| Model | minADE | minFDE | MR | brier-FDE |
|---|---:|---:|---:|---:|
| HPNet (baseline) | 0.7612 | 1.0986 | 0.1067 | 1.7375 |
| **HFMNet (ours)** | **0.7583** | **1.0901** | **0.1030** | **1.7269** |

On the validation set, HFMNet obtains minADE 0.6243, minFDE 0.8483, MR 0.0647, and brier-FDE 1.481. On the test set, the corresponding relative reductions over HPNet are 0.39% for minADE, 0.77% for minFDE, 3.47% for MR, and 0.61% for brier-FDE.

![Comparison results](image/contrast.png)

### INTERACTION

HFMNet is evaluated under the joint prediction protocol.

| Method | minJointADE | minJointFDE |
|---|---:|---:|
| ILNet | 0.1670 | 0.5370 |
| HPNet (baseline) | 0.1739 | 0.5577 |
| **HFMNet (ours)** | **0.1674** | **0.5412** |

### inD

| Method | minADE | minFDE | MR | brier-FDE |
|---|---:|---:|---:|---:|
| LTMSformer | 0.1323 | 0.3068 | 0.0348 | 1.0183 |
| HPNet (baseline) | 0.1141 | 0.2757 | 0.0229 | 0.8426 |
| **HFMNet (ours)** | **0.1012** | **0.2604** | **0.0206** | **0.7749** |

![Hard cases](image/hardcase.png)

## Ablation study

Component-wise ablation results on the Argoverse 1 validation set are shown below.

| KHE | GLFR | DZFE | minADE | minFDE | MR |
|:---:|:---:|:---:|---:|---:|---:|
| - | - | - | 0.6377 | 0.8707 | 0.0684 |
| ✓ | - | - | 0.6314 | 0.8605 | 0.0664 |
| - | ✓ | - | 0.6345 | 0.8676 | 0.0678 |
| - | ✓ | ✓ | 0.6295 | 0.8585 | 0.0665 |
| ✓ | ✓ | - | 0.6262 | 0.8533 | 0.0650 |
| ✓ | ✓ | ✓ | **0.6243** | **0.8483** | **0.0647** |

DZFE requires the trajectory-derived features produced by GLFR, so the configuration with DZFE enabled without GLFR is not applicable.

![Ablation study](image/ablation.png)

## Datasets and settings

- **Argoverse 1**: 20 historical frames (2 s) and 30 future frames (3 s), official split.
- **INTERACTION**: 10 historical frames (1 s) and 30 future frames (3 s), joint prediction protocol.
- **inD**: 50 historical frames (2 s) and 75 future frames (3 s), chronological 70%/15%/15% split.

The model predicts six motion modes and uses the official evaluation metrics for each benchmark.

## Citation

```bibtex
@article{wang2026hfmnet,
  title   = {HFMNet: Kinematics-Enriched Encoding and Structure-Aware Future Refinement for Multimodal Trajectory Prediction},
  author  = {Wang, Yuanfan and Li, Yang and Wang, Dongzhuo and Lei, Heng and Xia, Beihao and Bian, Yougang and Wang, Jianqiang},
  journal = {IEEE Internet of Things Journal},
  year    = {2026}
}
```
