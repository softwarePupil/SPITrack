<div align="center">

# SPITrack

### Cross-Domain Satellite Video Multi-Object Tracking via Semantic and Probabilistic Modeling

**Haoxiang Chen, Wei Zhao, and Rufei Zhang**

Beihang University · Beijing Institute of Control and Electronics Technology

[Overview](#overview) · [Code](#code) · [Datasets](#datasets) · [Results](#results) · [Model Weights](#model-weights) · [Citation](#citation)

</div>

Official repository for **SPITrack: Scene Semantics and Probabilistic Inference for Tracking**.

> **Code and datasets are available. Trained model weights will be released after the paper is accepted.**

## Release Status

| Resource | Status |
| :--- | :--- |
| Detection code | Available: [det.zip](./det.zip) |
| Tracking code | Available: [mot.zip](./mot.zip) |
| Benchmark datasets | Available |
| Trained model weights | To be released after paper acceptance |

## Overview

SPITrack addresses **single-domain generalizable multi-object tracking (SDGMOT)** in satellite videos. A model is trained on one labeled source domain and directly deployed in an unseen satellite domain. Target-domain images and annotations are excluded from training, model selection, and threshold tuning.

Imaging differences can weaken target representations, while changes in frame rate and spatial scale introduce motion and observation model mismatch. SPITrack combines scene semantics with probabilistic inference to improve target discrimination and maintain competing association hypotheses under these shifts.

![Overview of the SPITrack detection and tracking branches](assets/spitrack-overview.png)

The framework consists of three modules:

| Module | Full name | Role |
| :--- | :--- | :--- |
| **SSAC** | Stable Scene Anchor Calibration | Refines object queries using positive scene anchors and negative scene suppression through a strongly convex formulation with a closed-form solution. |
| **CNPF** | Continuous-Time Neural Probability Flow Modeling | Models state transitions conditioned on elapsed time, scale-normalized observation errors, and state-dependent detection probabilities. |
| **EDCMA** | Evidence-Driven Correctable Multi-Hypothesis Association | Retains competing association hypotheses and recursively updates their posterior weights using Bayesian evidence from incoming observations. |

The detection branch builds on LAE-DINO with a Swin-T backbone and a frozen BERT text encoder. The tracking branch integrates CNPF and EDCMA to predict target states, evaluate observations, and maintain trajectories.

**Online inference:** SPITrack uses only current and past observations. New evidence can restore support for retained hypotheses that were initially underestimated; previously emitted tracking outputs are not revised.

## Code

The implementation is distributed as two archives in this repository:

| Component | Download | Description |
| :--- | :--- | :--- |
| Detection | [det.zip](./det.zip) | Detection implementation for the SPITrack detection branch. |
| Tracking | [mot.zip](./mot.zip) | Tracking implementation for the SPITrack tracking branch. |

Download and extract both archives before configuring the execution environment and dataset paths.

## Datasets

We provide two cross-domain vehicle tracking benchmarks with a shared unseen satellite target domain:

| Benchmark | Source domain | Target domain |
| :--- | :--- | :--- |
| **D2S-VT**: Drone-to-Satellite Vehicle Tracking | DJI UAV videos from VisDrone and UAVDT | Luojia 3-01 |
| **S2S-VT**: Satellite-to-Satellite Vehicle Tracking | Jilin-1 videos from VISO | Luojia 3-01 |

![Representative annotated frames from DJI UAV, Jilin-1, and Luojia 3-01 videos](assets/spitrack-domains.png)

*From left to right: DJI UAV source domain, Jilin-1 source domain, and the shared Luojia 3-01 target domain.*

### Dataset Statistics

| Domain | Platform | Videos | Frames | Tracks | Bounding boxes | Frame rate |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| Source | DJI UAVs | 24 | 7,000 | 1,693 | 194,054 | 24 / 30 FPS |
| Source | Jilin-1 | 40 | 7,000 | 3,597 | 449,280 | 10 FPS |
| Target | Luojia 3-01 | 18 | 2,965 | 3,310 | 343,373 | 6 / 8 FPS |

All sequences provide vehicle bounding boxes and cross-frame identity annotations, with original timestamps retained.

### Evaluation Protocol

- Train a **separate model for each source domain**; the two source domains are not pooled for training.
- Hold out source-domain validation data for hyperparameter selection, then merge them back for retraining with the selected hyperparameters fixed.
- Use target-domain images and annotations exclusively for evaluation.
- Keep the architecture and tracking parameters fixed during target-domain evaluation.
- Preserve the original timestamps when computing elapsed time for motion modeling.

## Results

The following results are reported in the manuscript. Higher HOTA, MOTA, and IDF1 are better; fewer identity switches (IDs) are better.

| Benchmark | Method | HOTA ↑ | MOTA ↑ | IDF1 ↑ | IDs ↓ | FPS ↑ |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| D2S-VT | HybridSORT + Cauvis | 35.20 | 15.23 | 46.01 | 1,469 | 4 |
| D2S-VT | **SPITrack (Ours)** | **41.49** | **34.36** | **55.75** | **669** | **8** |
| S2S-VT | HybridSORT + Cauvis | 40.31 | 29.72 | 50.51 | 871 | 4 |
| S2S-VT | **SPITrack (Ours)** | **45.35** | **36.41** | **57.45** | **606** | **8** |

Relative to HybridSORT + Cauvis, SPITrack improves HOTA by **6.29 points on D2S-VT** and **5.04 points on S2S-VT**.

FPS measures end-to-end detection and tracking speed on a single **NVIDIA GeForce RTX 4090 D** under the hardware and input settings described in the paper. See the manuscript for the full comparison and ablation studies.

## Reproduction

1. Download and extract [det.zip](./det.zip) and [mot.zip](./mot.zip).
2. Prepare the source and target datasets according to the benchmark protocol above.
3. Train the detection branch on the selected source domain and generate the source-domain detections needed for probability-model training.
4. Train the CNPF models using the same source domain.
5. Run the detector and tracking branch on the unseen target domain with all model and tracking settings fixed.
6. Evaluate detection with AP50 and AP30, and tracking with HOTA, DetA, AssA, LocA, MOTA, IDF1, and IDs.

<details>
<summary><strong>Key settings reported in the paper</strong></summary>

| Component | Setting | Value |
| :--- | :--- | :--- |
| Detection | Backbone / text encoder | Swin-T / frozen BERT |
| Detection | Input size | 1,024 pixels |
| Detection | Optimizer / epochs / batch size | AdamW / 12 / 16 |
| Detection | Learning rate | 1e-5 for the backbone; 1e-4 for other trainable parameters |
| Detection | Weight decay | 1e-4 |
| Detection | Confidence threshold / maximum detections | 0.1 / 300 per frame |
| SSAC | Positive / negative correction weights | 1 / 1 |
| CNPF | Optimizer / epochs / batch size | AdamW / 100 / 1,024 |
| CNPF | Learning rate / weight decay | 1e-4 / 1e-4 |
| CNPF | Numerical integration | Fourth-order Runge-Kutta, 8 fixed steps |
| Tracking | Weighted samples per object | 32 |
| Tracking | Maximum retained hypotheses | 32 |
| Tracking | Hypothesis pruning threshold | 1e-4 |
| Tracking | Maximum missed-detection count | 30 |

When training on the drone source domain, the paper uses Mosaic augmentation with 16 images per mosaic and per-image scale factors in [0.6, 1.2].

</details>

## Model Weights

**Trained model weights are not included in the current release. They will be made publicly available after the paper is accepted.**

This applies to the trained detection and probability-model checkpoints. Download links will be added to this repository when the weights are released.

## Citation

If you find this work useful, please cite our manuscript. The entry below uses the current manuscript title; publication details will be updated when available.

```bibtex
@misc{chen_spitrack,
  title  = {Cross-Domain Satellite Video Multi-Object Tracking via Semantic and Probabilistic Modeling},
  author = {Chen, Haoxiang and Zhao, Wei and Zhang, Rufei},
  note   = {Manuscript}
}
```

## Acknowledgments

We thank the authors of LAE-DINO and Grounding DINO, the contributors to labeled random finite set tracking, and the providers of VisDrone, UAVDT, VISO, and SDM-Car for their work and resources.

## Contact

For questions about this work, please contact **Haoxiang Chen** at [hxchen1230@buaa.edu.cn](mailto:hxchen1230@buaa.edu.cn).
