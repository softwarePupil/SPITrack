<div align="center">

# SPITrack

### Cross-Domain Satellite Video Multi-Object Tracking via Semantic and Probabilistic Modeling

[Download](#download) · [Overview](#overview) · [Code](#code) · [Datasets](#datasets) · [Results](#results) · [Model Weights](#model-weights)

</div>

Official repository for **SPITrack: Scene Semantics and Probabilistic Inference for Tracking**.

> **Code and datasets are distributed via Baidu Netdisk. Trained model weights will be released after the paper is accepted.**

## Release Status

| Resource | Status |
| :--- | :--- |
| Detection code | Available: [Download](#download) |
| Tracking code | Available: [Download](#download) |
| Benchmark datasets | Available: [Download](#download) |
| Trained model weights | To be released after paper acceptance |

## Download

The detection code (`det.zip`), tracking code (`mot.zip`), and benchmark datasets are provided through a **single Baidu Netdisk share** containing three files.

- **Download:** [Code and datasets (Baidu Netdisk)](https://pan.baidu.com/s/18nDfuCrAM0PcOO_XpKo8gg?pwd=yan5)
- **Extraction code:** `yan5`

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

The detection and tracking implementations are included in the shared [Baidu Netdisk download](#download):

| Component | Archive | Description |
| :--- | :--- | :--- |
| Detection | `det.zip` | Detection implementation for the SPITrack detection branch. |
| Tracking | `mot.zip` | Tracking implementation for the SPITrack tracking branch. |

Download and extract both archives before configuring the execution environment and dataset paths.

## Datasets

The benchmark datasets are included in the same [Baidu Netdisk download](#download) as the code. The extraction code is listed in the [Download](#download) section.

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

## Model Weights

**Trained model weights are not included in the current release. They will be made publicly available after the paper is accepted.**

This applies to the trained detection and probability-model checkpoints. Download links will be added to this repository when the weights are released.

## Acknowledgments

We thank the authors of LAE-DINO and Grounding DINO, the contributors to labeled random finite set tracking, and the providers of VisDrone, UAVDT, VISO, and SDM-Car for their work and resources. Their roles in this project and the corresponding references are listed below.

| Work / resource | Use in SPITrack | Reference |
| :--- | :--- | :--- |
| **LAE-DINO** | Base detection framework, extended with SSAC for scene-aware object-query calibration. | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/32672) · [Code](https://github.com/jaychempan/LAE-DINO) |
| **Grounding DINO** | Language-grounded detection architecture underlying the LAE-DINO detection branch, including cross-modal feature enhancement, language-guided query selection, and cross-modal decoding. | [Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/6319_ECCV_2024_paper.php) · [Code](https://github.com/IDEA-Research/GroundingDINO) |
| **Labeled RFS / δ-GLMB** | Bayesian foundation for labeled multi-object state modeling and multi-hypothesis tracking. | [Labeled RFS, 2013](https://doi.org/10.1109/TSP.2013.2259822) · [δ-GLMB, 2014](https://doi.org/10.1109/TSP.2014.2364014) |
| **VisDrone** | Drone video data used to construct the source domain of D2S-VT. | [Paper](https://arxiv.org/abs/2001.06303) |
| **UAVDT** | Drone video data used to construct the source domain of D2S-VT. | [Paper](https://doi.org/10.1007/978-3-030-01249-6_23) |
| **VISO** | Jilin-1 satellite video data used to construct the source domain of S2S-VT. | [Paper](https://doi.org/10.1109/TGRS.2021.3130436) · [Dataset](https://github.com/QingyongHu/VISO) |
| **SDM-Car** | Luojia 3-01 satellite video data used to construct the shared target domain of D2S-VT and S2S-VT. | [Paper](https://arxiv.org/abs/2412.18214) · [Dataset](https://github.com/TanedaM/SDM-Car) |

<details>
<summary><strong>BibTeX references for the acknowledged works</strong></summary>

Please also cite the relevant original works when using their methods or datasets.

```bibtex
@inproceedings{pan2025locate,
  title     = {Locate Anything on Earth: Advancing Open-Vocabulary Object Detection for Remote Sensing Community},
  author    = {Pan, Jiancheng and Liu, Yanxing and Fu, Yuqian and Ma, Muyuan and Li, Jiahao and Paudel, Danda Pani and Van Gool, Luc and Huang, Xiaomeng},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  volume    = {39},
  number    = {6},
  pages     = {6281--6289},
  year      = {2025},
  url       = {https://ojs.aaai.org/index.php/AAAI/article/view/32672}
}

@inproceedings{liu2024groundingdino,
  title     = {Grounding {DINO}: Marrying {DINO} with Grounded Pre-Training for Open-Set Object Detection},
  author    = {Liu, Shilong and Zeng, Zhaoyang and Ren, Tianhe and Li, Feng and Zhang, Hao and Yang, Jie and Jiang, Qing and Li, Chunyuan and Yang, Jianwei and Su, Hang and Zhu, Jun and Zhang, Lei},
  booktitle = {Computer Vision -- ECCV 2024},
  pages     = {38--55},
  year      = {2024},
  doi       = {10.1007/978-3-031-72970-6_3}
}

@article{vo2013labeledrfs,
  title   = {Labeled Random Finite Sets and Multi-Object Conjugate Priors},
  author  = {Vo, Ba-Tuong and Vo, Ba-Ngu},
  journal = {IEEE Transactions on Signal Processing},
  volume  = {61},
  number  = {13},
  pages   = {3460--3475},
  year    = {2013},
  doi     = {10.1109/TSP.2013.2259822}
}

@article{vo2014glmb,
  title   = {Labeled Random Finite Sets and the Bayes Multi-Target Tracking Filter},
  author  = {Vo, Ba-Ngu and Vo, Ba-Tuong and Phung, Dinh},
  journal = {IEEE Transactions on Signal Processing},
  volume  = {62},
  number  = {24},
  pages   = {6554--6567},
  year    = {2014},
  doi     = {10.1109/TSP.2014.2364014}
}

@article{zhu2022visdrone,
  title   = {Detection and Tracking Meet Drones Challenge},
  author  = {Zhu, Pengfei and Wen, Longyin and Du, Dawei and Bian, Xiao and Fan, Heng and Hu, Qinghua and Ling, Haibin},
  journal = {IEEE Transactions on Pattern Analysis and Machine Intelligence},
  volume  = {44},
  number  = {11},
  pages   = {7380--7399},
  year    = {2022},
  url     = {https://arxiv.org/abs/2001.06303}
}

@inproceedings{du2018uavdt,
  title     = {The Unmanned Aerial Vehicle Benchmark: Object Detection and Tracking},
  author    = {Du, Dawei and Qi, Yuankai and Yu, Hongyang and Yang, Yifan and Duan, Kaiwen and Li, Guorong and Zhang, Weigang and Huang, Qingming and Tian, Qi},
  booktitle = {Computer Vision -- ECCV 2018},
  pages     = {375--391},
  year      = {2018},
  doi       = {10.1007/978-3-030-01249-6_23}
}

@article{yin2022viso,
  title   = {Detecting and Tracking Small and Dense Moving Objects in Satellite Videos: A Benchmark},
  author  = {Yin, Qian and Hu, Qingyong and Liu, Hao and Zhang, Feng and Wang, Yingqian and Lin, Zaiping and An, Wei and Guo, Yulan},
  journal = {IEEE Transactions on Geoscience and Remote Sensing},
  volume  = {60},
  pages   = {1--18},
  year    = {2022},
  doi     = {10.1109/TGRS.2021.3130436}
}

@article{zhang2024sdmcar,
  title   = {{SDM-Car}: A Dataset for Small and Dim Moving Vehicles Detection in Satellite Videos},
  author  = {Zhang, Zhen and Peng, Tao and Liao, Liang and Xiao, Jing and Wang, Mi},
  journal = {IEEE Geoscience and Remote Sensing Letters},
  volume  = {21},
  pages   = {1--5},
  year    = {2024},
  url     = {https://arxiv.org/abs/2412.18214}
}
```

</details>
