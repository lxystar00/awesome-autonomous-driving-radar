# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-04 · 1,318 papers tracked · 40 curated.

**Selection rule.** A paper is listed only if it (1) is primarily about autonomous driving,
(2) has public code, and (3) shows at least one strong signal: accepted at a top venue
(CVPR / ICCV / ECCV / NeurIPS / ICLR / ICML / CoRL / RSS / TPAMI, or ICRA / IROS / AAAI / RA-L),
≥200 GitHub stars, ≥3 citations / month, or a well-known lab with traction. Papers are then ranked by a
composite score (venue, stars, citation velocity, LLM rubric for novelty / rigor / impact, SOTA claims)
with a per-topic cap. See [`scripts/rank.py`](scripts/rank.py).

📅 [Daily digests](daily/) · 🗓️ [Weekly digests](weekly/) · 📦 [Raw data](data/)

## Contents

- [VLA / VLM for Driving](#vla--vlm-for-driving) (13)
- [World Models & Generative Simulation](#world-models--generative-simulation) (4)
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (12)
- [3DGS / NeRF Reconstruction & Sensor Sim](#3dgs--nerf-reconstruction--sensor-sim) (4)
- [Perception: BEV, Occupancy, 3D Detection, Mapping](#perception-bev-occupancy-3d-detection-mapping) (5)
- [Motion Prediction & Behavior Modeling](#motion-prediction--behavior-modeling) (1)
- [Safety, Robustness & Evaluation](#safety-robustness--evaluation) (1)
- [Industry Tracker](#-industry-tracker)

## VLA / VLM for Driving

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [SafeDriveVLA: Navigation-Conditioned World Model Dreaming for Conflict-Aware End-to-End Autonomous Driving](https://arxiv.org/abs/2610.20609)<br><sub>Shaoyuan Xie, Zihan Zhang, Jingxuan Wang et al.</sub> | CoRL 2026<br>2026-10<br>📑 3 | [⭐ 37](https://github.com/ASGuard-UCI/safedrive-vla) | Vision-Language-Action (VLA) models are gaining attention in autonomous driving, inheriting commonsense priors from large language models (LLMs) and widening the navigation interface from a fixed command set to free-form… |
| [Teaching Vision-Language-Action Models What to See and Where to Look](https://arxiv.org/abs/2607.01658)<br><sub>Yuguang Yang, Canyu Chen, Zhewen Tan et al.</sub> | ECCV 2026<br>2026-07<br>📑 4 | [⭐ 38](https://github.com/ShivaTeam/DriveTeach-VLA) | Vision-Language-Action (VLA) models have emerged as a promising paradigm for end-to-end autonomous driving |
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 49](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 5](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 10 | [⭐ 455](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 38 | [⭐ 582](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 487](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 5 | [⭐ 32](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
| [FrozenDrive: Zero-Shot Text-Guided Driving Scene Generation and Data Augmentation with Parameter-Free Frozen Diffusion Model](https://arxiv.org/abs/2606.20110)<br><sub>Yuhwan Jeong, Hyeonseong Kim, Daehyun We et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 10](https://github.com/daehyunwe/FrozenDrive) | Synthetic data for autonomous driving is surging, powered by diffusion models that promise scalable scene generation |
| [MESSENGER: Memory-Enhanced Sequential Scene Flow Estimation via Autoregressive Next-Frame Forecasting](https://arxiv.org/abs/2610.10759)<br><sub>Jiuming Liu, Jianing Li, Mengmeng Liu et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 0](https://github.com/liujiuming123/Messenger) | Scene flow can capture low-level 3D motion displacements in dynamic scenarios |
| [ASTAD: Asymmetric Style Transfer for Synthetic-to-Real Adaptation in Autonomous Driving](https://arxiv.org/abs/2606.29286)<br><sub>Dingyi Yao, Xinqi Zhang, Lihui Peng et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 2](https://github.com/Dingyi-Yao/ASTAD) | Synthetic data mitigates the data scarcity problem in autonomous driving perception |

## End-to-End Driving & Planning

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [UNIVERSE: Unified Video Action Models for Autonomous Driving with Flexible Mask-Modulated Modality Generation](https://arxiv.org/abs/2607.05133)<br><sub>Mengmeng Liu, Diankun Zhang, Jiuming Liu et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 20 | [⭐ 6](https://github.com/xiaomi-mlab/UNIVERSE) | World Action Models (WAMs) can improve action generalization in autonomous driving by learning scene dynamics through dense future-video supervision |
| [MOJITO: Modal Joint Learning for Unified End-to-End Autonomous Driving](https://arxiv.org/abs/2607.23511)<br><sub>Zhijing Cheng, Xuancheng Zhang, Donglin Di et al.</sub> | ECCV 2026<br>2026-07 | [⭐ 32](https://github.com/mumucc01/MOJITO) | End-to-end autonomous driving systems commonly follow a cascaded two-stage pipeline where a perception stage compresses multi-modal sensor inputs into a compact context and a downstream planner predicts trajectories cond… |
| [DreamStream: Towards Policy-Oriented Generative Simulation for End-to-End Driving](https://arxiv.org/abs/2609.26792)<br><sub>Ziyang Leng, Sicheng Mo, Seth Z. Zhao et al.</sub> | CoRL 2026<br>2026-09<br>📑 2 | [⭐ 18](https://github.com/VAIL-UCLA/DreamStream) | Faithfully evaluating end-to-end driving policies in simulation requires observations that are not merely photo-realistic, but preserve the scene features a policy relies on to make decisions |
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 6](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 33](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 14 | [⭐ 152](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 32 | [⭐ 217](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 1 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 15 | [⭐ 91](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 7 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 245](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

## 3DGS / NeRF Reconstruction & Sensor Sim

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [MCSplat: Multi-View Photometric and Geometric Consistent Feed-Forward Gaussian Splatting for Driving Scenes](https://arxiv.org/abs/2610.25345)<br><sub>Yifei Wang, Wei Tian, Wenhua Bao et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 1 | [⭐ 17](https://github.com/yfwang0824/MCSplat) | Driving-scene reconstruction via feed-forward Gaussian splatting from sparse multi-view images remains challenging due to two factors |
| [Pocket-SLAM: Rendering-Area-Aware Pruning for Memory-Efficient 3DGS-SLAM](https://arxiv.org/abs/2606.24796)<br><sub>Leshu Li, Jie Peng, Yang Zhao</sub> | ICRA<br>2026-06 | [⭐ 16](https://github.com/UMN-ZhaoLab/Pocket-SLAM) | 3D Gaussian Splatting (3DGS) has garnered significant attention in Simultaneous Localization and Mapping (SLAM) due to its advances in capturing fine-grained geometry features and synthesizing novel views |
| [NIDAR: NIR-Guided Intrinsic Decomposition for Scalable Scene-Agnostic LiDAR Intensity Reconstruction](https://arxiv.org/abs/2609.36878)<br><sub>Junjie Zhang, Jie Yin, Kefei Qian et al.</sub> | IROS 2026<br>2026-09 | [⭐ 25](https://github.com/Zjj587/NIDAR) | LiDAR return intensity provides complementary surface-response cues for robotic perception and state estimation, yet many simulation pipelines omit it or reproduce it using reconstruction methods that require real intens… |
| [MM-TRELLIS: Point-Cloud Guided Multi-Modal 3D Vehicle Generation in Autonomous Driving](https://arxiv.org/abs/2606.24301)<br><sub>Hongli Xiao, Youjian Zhang, Yucai Bai et al.</sub> | ICRA 2026<br>2026-06 | [⭐ 10](https://github.com/HongliXiao/MM-TRELLIS) | Recovering realistic 3D vehicle models from autonomous driving scenes is crucial for synthesizing training data and building simulation environment |

## Perception: BEV, Occupancy, 3D Detection, Mapping

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Horizon3D: Sparse Radar-Camera Fusion for Long-Range 3D Perception in Autonomous Driving](https://arxiv.org/abs/2606.31096)<br><sub>Geonho Bang, Geunju Baek, Dongyoung Lee et al.</sub> | ECCV 2026<br>2026-06<br>📑 3 | [⭐ 26](https://github.com/geonhobang/Horizon3D) | Long-range 3D object detection is critical for safe autonomous driving at highway speeds, yet existing radar-camera fusion methods remain limited at extended ranges |
| [DRS-VPT: Directly Relocalizing in a Scan with Vision Point Transformers](https://arxiv.org/abs/2609.12557)<br><sub>Lanke Frank Tarimo Fu, Maurice Fallon</sub> | ECCV 2026<br>2026-09 | [⭐ 35](https://github.com/ori-drs/drs-vpt) | We present DRS-VPT, a feed-forward transformer architecture for foundational image-to-scan registration |
| [PointLAM: Local Attentive Mamba for Efficient Point-based 3D Object Detection](https://arxiv.org/abs/2609.21780)<br><sub>Xuanming Shang, Weijia Zhang, Chao Ma</sub> | ECCV 2026<br>2026-09 | [⭐ 6](https://github.com/XuanmingShang/PointLAM) | 3D object detection from LiDAR point clouds faces a fundamental dilemma: voxel-based methods achieve efficiency at the cost of geometric quantization, while point-based methods preserve fidelity but suffer from prohibiti… |
| [PriorMaskMap: Robust Online Vectorized Map Construction with Biased Priors](https://arxiv.org/abs/2610.39283)<br><sub>Haoming Xu, Wei Li, Yu Hu</sub> | ECCV 2026<br>2026-10 | [⭐ 2](https://github.com/healenrens/PriorMaskMap) | Online vectorized map construction provides autonomous vehicles with essential, real-time semantic and geometric scene understanding |
| [Vernata: Self-Supervised Learning of LiDAR Point Representations](https://arxiv.org/abs/2608.06919)<br><sub>Oliver Lemke, Alexander Liniger, Abel Gawel et al.</sub> | IROS 2026<br>2026-08 | [⭐ 23](https://github.com/rai-opensource/vernata) | LiDAR serves as a primary sensing modality for robots operating in outdoor environments |

## Motion Prediction & Behavior Modeling

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Flow-ERD: Agent-type Aware Flow Matching With Entropy-Regularized Distillation for Diverse Traffic Simulation](https://arxiv.org/abs/2607.06957)<br><sub>Seulbin Hwang, Kiyoung Om, Dae Jung Kim et al.</sub> | RA-L<br>2026-07 | [⭐ 0](https://github.com/seulbinHwang/flow-erd-project-page) | Realistic and diverse traffic simulation is essential to autonomous driving development |

## Safety, Robustness & Evaluation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [CCFM: Collision-Constrained Flow Matching for Safety-Critical Scenario Generation](https://arxiv.org/abs/2607.04451)<br><sub>Ke Li, Kaidi Liang, Yuxin Ding et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 5](https://github.com/KELISBU/CCFM) | Evaluation of autonomous vehicle (AV) planners in safety-critical closed-loop simulation is essential for real-world deployment |

## 🏢 Industry Tracker

Latest 14 days of news, official blog posts and new open-source repos from tracked companies. Full daily feed in [`daily/`](daily/).

<details><summary><b>Waymo</b> (221)</summary>

- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-04 [Zoox learns from robotaxi rivals' growing pains](https://news.google.com/rss/articles/CBMidEFVX3lxTE9zMnRCd3pPalRma2daUE5CWUVBN20zdmUxY3Y0dkVBNUFVekhqWjVmVXJ6V2xHa2dZNVFZRUhkVjlYYVpwUHNmQ3hYQm8tZHBqaFh4d1Bwak00ZUpOSkhVRkJQbmFDa0ktQTFtTldoTXpyZmFX?oc=5) <sub>Axios</sub>
- 📰 2026-12-04 [AMD and Waymo robotaxi chips: the intended role](https://news.google.com/rss/articles/CBMieEFVX3lxTE1WRnpmbnRqdjJxSE9UQU5xY3VNaVA0TkJueDc0X3ZFVW5IQ0wwUGpkTGh6dGphUDdrMXVDN084Zkt4N01PeXZJcjhvNGx0bWRUT2VWOEpnUERHZ2dFa3hkWXhxSXZiaDVITnZXSWhhTnE0WWhockVCZg?oc=5) <sub>NeoTeo</sub>
- 📰 2026-12-04 [Waymo talks employee share sale at about $140 billion, Bloomberg reports](https://news.google.com/rss/articles/CBMinwFBVV95cUxPZDVBV01yZFphempTYVRlSjhTYjZDMVlCWl9La3k0U1R4N1paVXRPcW01bEpQdDdPbzVjclh3Y3R1VWlMcDRSVXVRRUVUQUVtWTlkTFpoU1BmQWpHeF9BQXpsSWdVaHdPcGhRb3p5MmU0eHg5aUE5OEptaWJmRDRseHU0MnUzaVRucXhjcy1GRDJnWlZxMF9oMV9GcXVSZWM?oc=5) <sub>Startup Fortune</sub>
- 📰 2026-12-03 [Waymo in Talks for About $140 Billion Value in Tender Offer](https://news.google.com/rss/articles/CBMirgFBVV95cUxOWHg2Q1NhNllTbDBBbVpuRGdBcEozSkJmSE5lVjlaNmNqclUtS2RHMzVzNEJXVE50RVpTOGN0QTZsVndYeWF1N1BkWmVtazVHbXNVcDVmcXIxcXhnLTJUYkxoTnFtVlA0aThKZ2loY1lFd2Z2TlU1ckphNWtPQlRPeVRxaEdjSTctOWc3amFnSk9uZmxfMlFhTzhOR1RxT0pzT3dnckd2MEhSRkY5eGc?oc=5) <sub>Bloomberg</sub>

</details>

<details><summary><b>Tesla</b> (366)</summary>

- 📰 2026-12-04 [Tesla Hardware 3 Owners May Move FSD to New Cars at a Discount, Musk Says](https://news.google.com/rss/articles/CBMirAFBVV95cUxPNl83d0g4Mk15SzFhd2xDSnBiSndOYWktVTU5dEFvcGppeFlWbUxUQTJwdnRPSElwYklFWm00VmZCUXFKaEQ5TGdyaUMzV2h0SGhJZEpkZkVLTm1nTjJlUGZzbnBHSW5MNk9NcXNGWFRNQ1pQYTQzMzhEeFN5aktGbmRXYUMwSTdEQUNVRlhlZm9LVHpueW04MGQyNmFnVGVqZjhNNFlGS29kZlho?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-04 [Tesla gets closer to deploy autonomous Robotaxi in Miami](https://news.google.com/rss/articles/CBMingFBVV95cUxPbW1EVGlvOUhmZjJldGs5MEFhcmpET2c0ZFJWVHJYeEZWc3FxRy14MmxpNmUzUndTWTJneHZyVE1XLVd4VUgtbVFYZXRlVnFUSlUxR01wRnoyVWljNEVaclk2OE1rSzdTRERqNkthejlGV2Q4MFQtaV94VGpqZ1VkZ3NKUDB2WlRsTHBVUlhUaE5BeDJGNVhaNDdhT1M5Zw?oc=5) <sub>WPLG Local 10</sub>
- 📰 2026-12-04 [Musk Says FSD Approval in Europe and China Coming ‘Hopefully’ This Month](https://news.google.com/rss/articles/CBMiqgFBVV95cUxQanNLZ004a3JLSVN2MmJ6a1lmUjNldUhDQ2NaSVRkbzVmM2ppdjREdHJwQzVkR2hLREd0RXBzcnRaWUFWYlBwczl6VEF5ZXVzSXNTYWtKS2pzQy1jMDQ0bkF0cjNMT3V4UExzWG5yTFdKYXNBd3ZmVjFPMzFrQW96T3pQd3l4VVk5NjJSVXhZQloyLVF1djdOdFRpdnE5OW8xUElQVHl1WkFwZw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-04 [Musk admits Tesla’s first Cybercab sales are partly to win MKBHD bet](https://news.google.com/rss/articles/CBMikAFBVV95cUxOeG1GTnBFZU83clJGVV9CNWVXV1BkR1B4TkhZbi1qa3JXRWlVd2FBV0xyWkFGNHNmMWE0OEp4emhxaEVBcEN1cUJvZFprblpfdHJCRUd2SmIyUVRGYnZFRXlLaG1OWUdZYmU2cUlwOVRlSnNjcDdtdE4yamRNQTBGa1BSMEVkX2I3ZXQ5aTM0UWo?oc=5) <sub>Electrek</sub>
- 📰 2026-12-04 [Tesla Confirms Las Vegas, Jacksonville and Phoenix Remain Next for Robotaxi](https://news.google.com/rss/articles/CBMikwFBVV95cUxQV2s1VVE2N1lESWR5R1lneEFDT21CVXRVYmVUUGVlMWFwRlh2WnNyRkdhWFBQNkgwVTVkRnFSeW02MzRuYkNSRkRpcWstUUlfdzZhU2lYRm92bEk3Z0dvNDVza016Y1hxcU5MN1lJMVk4b0ZITi1SZEVCZlFMMHZ2QlA5T0lkVHc5a3lxTk11MGY4Tms?oc=5) <sub>Drive Tesla Canada</sub>

</details>

<details><summary><b>NVIDIA</b> (212)</summary>

- 💻 2026-12-03 [NVlabs/alpamayo2-edge-robotics](https://github.com/NVlabs/alpamayo2-edge-robotics) <sub>GitHub</sub>
- 💻 2026-12-01 [nv-tlabs/Rover — Rover: Interaction-Preserving Video Reshooting](https://github.com/nv-tlabs/Rover) <sub>GitHub</sub>
- 📰 2026-12-02 [NVIDIA Linux driver 620.85.02 out now - they're still not saying what has changed](https://news.google.com/rss/articles/CBMiuAFBVV95cUxOa0dTTzlrQWt4NGhXaS1KX2ZoOEJHZXQ1TjFGYWozS1hvbkhZaVA4NG1oN3A5UFpmMXFSQkltOGkyT0dsYXcwZ0pFVHBzRml2a0hxOFc5eVJpYXhraEJGVjdCZ0V4cW5PT3NJNmdQenBhX1JfNmtPekRhbE41eEh3SDR1N2N5U1lqS01RRW5DQnhqcEJEamNici04bjBObEpJZUZXZFRuR3NTeGpDMkVudl8tQmluWGh3?oc=5) <sub>GamingOnLinux</sub>
- 📰 2026-12-02 [Path of Exile 2 GeForce and RTX Spark Game Ready Driver Released](https://news.google.com/rss/articles/CBMimgFBVV95cUxPUEtZOWVrQnBjT3paUmJsbi0zYk55dGluQlBNcnEtdVlMeG84NW01YVREY1pGNTBWSDJWeXhzX0tKaGtjaVdFUnFDQ1Y0dGVjSGtEdVRjdGJQNXhWZlpPSGVDbUhpNlJLeFYtTU9XZDUzbVBpb3NXMlFjQUZtaDZBVzcybWxub1dzSmlnZldwa3ZqeGo4dENLUGt3?oc=5) <sub>NVIDIA</sub>
- 📰 2026-12-02 [Gene Munster Says Open AI Models Could Favor Nvidia Over Custom Chips as Agents Drive Vera Rubin Demand](https://news.google.com/rss/articles/CBMi8gFBVV95cUxOU0dHMGJOOXNKMkpjZlFJSjZrYmJ5b3BQcnd4MXozMUk0c3hJVmxsdHgzaDdmVUR4MjR6QUhSbE1lLXlnUms0TXdaaEttVlE4bm14M1ZBRVV0UGJxeG02dGd0ZWNqdXJyQUROVXlPLUE1cmd0M0gxTS1PNUlGenY4Yjc2TUlFR014aWNyNE5fZUNTR2ZlbWlxaEY4N05jUEFKeUREM0xTZ2NuVGFlVndEcXJEcVJldmp6TWlMZHRWNW9HM01YRlNrdHRtRkJ0UzdMMnZNS3duZmJseWQyQWJwRVZRZmtYUGlEXzZGc3JDVjFOQQ?oc=5) <sub>Benzinga</sub>

</details>

<details><summary><b>Wayve</b> (19)</summary>

- 📰 2026-12-03 [Driverless cars could help with rural mobility](https://news.google.com/rss/articles/CBMioAFBVV95cUxObTEtZkhiOXRvazhPeVM5eVBtUnFQRXRzMGxMQVRmV05DQlY0eDlBN0xYZUVDcTI5VHpHNlhSVDRLSjNaUnpNSmQwWkFlUG5heFRnMjd1Y0wwd244ODI3S0IxWFlqTE9ISXpESGc5TVJDcUcxOWVYaVhLTWdEMUZ6Z1k4VWFscW5pd0JIZDNMSkhUSHFvYlUxNmRwRXpsWkFE?oc=5) <sub>westernpeople.ie</sub>
- 📰 2026-12-03 [Richard Coates: The ‘science-fact’ of self driving cars can also drive growth](https://news.google.com/rss/articles/CBMitgFBVV95cUxNTEdZQURURmdBdjRJUkY4Rl9ja2tuX1J2ZzR1WGZRWl9RaG5lOGpkbDBEanRaUFI0bFNtZFNuV044V2QxVVNrZUVJcHM3Rks1aXVkSmh0WWJZUzJEV3J3QzZCdVduZDZ2ZS1POHVHbXJaQzVVdkpnSEJoM3dFNGtMZmJOSU5kcEVmcllDZGdUb2dGNmRycEM4NFNRSGNZWm9Ic1VLN2NsSmpfZzllWVRwdHZNUFFXUQ?oc=5) <sub>Conservative Home</sub>
- 📰 2026-12-02 [Uber Adds Fully Driverless Motional IONIQ 5 Rides in Las Vegas](https://news.google.com/rss/articles/CBMif0FVX3lxTFBXbHJNTGQ0YXpCdmp1eEs3V2F6UTQzUHhhbHY3Z0lWbVF6UTg3aWJUdEtIa2JuWktDZVFDVmt0c1ZPbGZJVGt4RTczNFZkcUZYMVRLMTlmaHhGTEE4MWt6b1JLNVdMQ3dtVTBJRV9zSlN3RGdkOTBGZGhjR1NPY1U?oc=5) <sub>Technobezz</sub>
- 📰 2026-12-02 [Motional Driverless Vegas Uber: How Matching Works](https://news.google.com/rss/articles/CBMifkFVX3lxTE1YOE9SVFJYaWxYTWsxQ1ZYVnRLVi04TEtOdDJLNDJrbWlYZTBlTThxWXN6RXdaQlFfNmhEWUU3M0NiRkg1NjY5MUZHYjZCR0J0N3dFbVowVHhoUFRaWXZfaGJjQ3NqTFNuN3phUXhIeVNuXzA3aHdDUnAyeEhsdw?oc=5) <sub>explainx.ai</sub>
- 📰 2026-12-02 [VCA ready to certify self-driving pilots on UK roads by March 2027](https://news.google.com/rss/articles/CBMioAFBVV95cUxPNWFpSEowVWNKUHZuMzVGUHk5WGx6UUJOM0tQNEMxQnZzLVY0UXlEVGQ3R184VnZUTG1rSWtPVUVZR3hsRHNuYTVIcU95V01Md0dSYk9Xamd6dWg1YjltTU9idEVnRHl0bEFrY0I2aU5wcTd3Y1Q1UXRjTzlEVHphRER3bnBDaEE1R2J4N2lLMkotbFNMMWI0TkRqdEJiMWd3?oc=5) <sub>Fleet News</sub>

</details>

<details><summary><b>Momenta</b> (147)</summary>

- 📰 2026-12-03 [Pony AI partners with Bolt to bring robotaxis to Spain](https://news.google.com/rss/articles/CBMiekFVX3lxTE1BWE9UaGxMY0tpdzg5X2hHTlVVZlVzYU1jX3ZsNlNFT3FCdUJqWllITF93TWZCTnhhN3luWkFPb0Z0M2ZTLThUaTRQSmhKOWxOdmt6N1RXUjZaYy1HVFFfSVF6NzIyR3FYc28tVTduc2ozNVZIS09Ba1ZR?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-03 [【视频】MOMENTA智驾，铂智7的智驾能力如何？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE0tVVNXcmhFN3JUc3V0Nk95YktGRVc4cGduXzQ4MmdhUzZjNzFOWnJiUTA3SG13WDJDR3RnZGpRU3VlQ0NRVU9CRm5oQ2pPNkVkRmF6N2pxYW1HN3c?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-03 [奔驰GLC驾驶辅助实测零接管，Momenta R7超理想小鹏](https://news.google.com/rss/articles/CBMic0FVX3lxTFBodXV1VkpYUDVUUGJuZl9xellyeGlGbUdXMFZpMGdvUnJMRjFoUDRQYW1jbzQ3aW9SMXFVSUttU0tqcEVCSl90dmYxQmRpblRwU2Q3bGYyY0ZvcFNKdk95VnNBTEpuN3RuaXJlSHdjQV9xVGM?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-03 [不靠情怀靠产品，NX7 首周8 成用户直奔顶配激光雷达\|Momenta\|宁德时代\|NX7\|日产\|激光雷达_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTFBpdmVXNmxsSWRDTXlYdENHOE1SOW5MQkFsWTRCNnotWGlhMHlqdTVReEVsOFVaZXQ3RGx6dl8weFZFN0Z5R2YtV1ZqZW5TR2s2bDMtNnBPUTZXY2ZVVGlfbmdiOA?oc=5) <sub>新浪网</sub>
- 📰 2026-12-03 [一趟跨城往返，把800V的价值走一遍](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5kWkxTaDUxaVVBQjBWcThTSmR3N2FlbTJPejZMN2hkOUtXMVdTMTFTYVQ0dzBscms4aVN2VFo3SjN4YURwMzFndENna2pYXzJSbDlsakoweFdrRzA?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>XPeng</b> (270)</summary>

- 📰 2026-12-03 [XPENG AI Day (3/3) – how the Chinese smart vehicle maker is gearing up for AI-powered 2027](https://news.google.com/rss/articles/CBMimgFBVV95cUxQNTJhRGxtaG9wUmRwcFdBWjRuUUItc0FDTGNXbUtzQVZQM21rTEtYVGg3UlFORGhXOEV0WGxQWVJiM1dGUDRraWFDVzlfTDFoQlp6bGcyTDN6VTRaRkVwQW9yVS1PT2dOcnJMSnVpaFhOYjlwbzVIVlEzRmIyYUJsUWRGMFVjdlUyb0JXVlBHZDdZMUVYMGx1aEx3?oc=5) <sub>Diginomica</sub>
- 📰 2026-12-03 [China’s robotaxi push puts its business models to a new test](https://news.google.com/rss/articles/CBMilwFBVV95cUxPcHpSOURsSUFDLWw2aGd1emIxWHJIaUd3T3JWa3hYcEYzZ2p1UlRvUDh4UGpXM0p5SFhoc3pNNXZfUGRkYkg1SmtRSzhvbW9ZSy03TnBYRFlpLXliakpvWW9BNnVtYXQ4c29IQllONDc2bldNeVFEZVZaRHRJWlI0bmFUdlRBRjhkbFVKazZmUHlOTjdYRlRR?oc=5) <sub>TechNode</sub>
- 📰 2026-12-03 [Brian Gu: XPENG-W Plans to Monetize Autonomous Driving Tech Through Ride-Hailing Platforms](https://news.google.com/rss/articles/CBMi3wFBVV95cUxOaDJITUNxWGFzN0dvc1JjWlBmY1lFRGtpTEowS2xsSXptVkZROWw3RGhmaG9SSFFPRzZheV84RVBqamlGMzU3OWFKd1RLaGJSN1hycDMzOGpEVlFfTDhJYzZ0NjV4TkROZWpVd2JobkxyY0ZNbWEzMWdGWFpxNmpnZU1reXd4akQtRGJnRDdVaFJrMTN3R0ctYXZLMEpvVHFBaV9jWkNVTGFSbXFfVzQ2bE5XQnh6NktvcldIVUFQdnZQMmQ1Xy1KblYxcFFmR09GZHVYUHlNRXA1WmVERFBB?oc=5) <sub>TradingView</sub>
- 📰 2026-12-03 [Xpeng L03 Review 2026](https://news.google.com/rss/articles/CBMiWEFVX3lxTE85X1JRanlheTlVQVpfVEN3ZGEza1BmX21COUlzcW1GOWljU1FfcWtyam56SmMxLUJ5Y2ZZbkdGbGh3NmcxeDBZUl9FN3hJaTdDQ3ZRZ0dfOVA?oc=5) <sub>Top Gear</sub>
- 📰 2026-12-03 [Apple's OpenAI suit follows a long run of U.S. tech trade secret cases](https://news.google.com/rss/articles/CBMiYkFVX3lxTFBKS3lHSXJuM296QUkyV1l1Y0lUUkdudGJLYkhMeDlLWExhQkhZbFZqdUZLRnZEX184Zm9Gbmc0S0NlMWU0YVc5d25idkpvV3pUdzE1aWN4dm5DYUE4UVdVRUJn?oc=5) <sub>qz.com</sub>

</details>

<details><summary><b>Li Auto</b> (161)</summary>

- 📰 2026-12-03 [Tesla Expects FSD Supervised Approval in Europe and China This Month](https://news.google.com/rss/articles/CBMipgFBVV95cUxObTd2TkpMTUZKN3dxc3NmWXE2c3hVczl1eE82THAwVzNlZjRTQVpfRlZWRFI3aGM2VmNobFpxNmdCakVfNk9aWVNGcW15aHZjRE1KR3p4UmpjUk9rX0NEMS00UlFabm43c0hVai14YzV0X0g1UXlHZjhwQlZSWC1qdHprVjM3OFhoMzhjT3lNaFkyeElZYlBSTWR0ZXhXXzQ5aExsZld3?oc=5) <sub>BASENOR - Tesla Accessories</sub>
- 📰 2026-12-03 [Gasgoo Daily: FANGCHENGBAO SHARK Hits China Market; Li MEGA Debuts in Thailand; Pony.ai, Bolt Plan Málaga Robotaxi Service](https://news.google.com/rss/articles/CBMiigJBVV95cUxOeV9IeTU1YTRGYlZYLXpodmdJdVV4MENjZF9hTm1pSXowZnU0RVhBNjB4cVJPRUtFXy1YQU91WjRRcG9MV1NOT3J0ZkozbzBnaGRuV3p1TGNtV3FLaEZxVUhrZG4wWlAweUsyUXVmc2lwX2dRY1FKcXJ1RWd1dXI2OFhiSmVWZFctOVdHVmNwM3RWLUpGZUFmaGJkZFliYlpXa2FzS2JWQ1BFWjJaX3ppNlBYeDg5X3VxSVZtVzJUMXV2Nk5rWUVpTm9kbEtiS3pEbDE5ZFBWUFhDeEtTcjVyUXJlNWpoZkVkaTFoZjJ4M042Z2RrblhQQjg5aHcwYVczN1JyYTYwczNMQQ?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-03 [Will CRWD's Expanded NVIDIA Collaboration Drive AI Security Growth?](https://news.google.com/rss/articles/CBMingFBVV95cUxNeXplcjNGcEUzNVZUeXZQLUpKSDVJZ2Q1bEM0dU8tMFp4SmhYSWxBTlhFTmNnZkU0Q2pYOVlYMDBhdU5wNDBjUXJuLU5SWl8zR3loaFBQRHhLdzVqeTV3NUUweE94aHdaN1JzYUYzMzZKdVRsRk5BOVhpV1lSZmh4elRUamhBSWdoM3VYM1hfR2hueGJOZDZuakh4dXFiQQ?oc=5) <sub>Nasdaq</sub>
- 📰 2026-12-03 [Li Auto debuts right-hand-drive MEGA in Thailand, plans local production](https://news.google.com/rss/articles/CBMiywFBVV95cUxOaFpOc1RyVjBEekhRNU13YkwwenI4LUx6QTE5dHAwZzhlMFBrNWFRYmVId1pkRl85UFRBMlJpb3dqMG1veHBCNkl0OFpDTF9NNm5oWHRERTZpOS1nUkFrS3RJREdBSjliN0oxbEdHQnUtcXhzVUd6a3hEaUlzazRiNGNZOEFFYVNxZm9MeGc1bDJOSnN2b0JlNmw3RWtVZ0J2bHFwdzhkTGlfdzRvckphRk9lUjZzbnZ0VlN3WFJRb2h0TmlNejVaYUFfOA?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-03 [BYD's EV plant in Hungary set to begin operations in 2027 with 300,000-unit capacity target](https://news.google.com/rss/articles/CBMigAFBVV95cUxQVlVfSzNSR2ZXMlNSWkRLQ3dOeThHUXdtTU9UVXk4Mkg3YTRvVU1FelhsVy11emFMVEpEU1ZqZHlmekpvWW1QODZXV2tSaE8tSzRVMGptVXFGcGtnN2ZnVFlRbXp0bjF5NE9YamdCREJGZTlOTWdrSWxoRFFpMDF6QQ?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>NIO</b> (223)</summary>

- 📰 2026-12-04 [Freedom Broker Upgrades NIO Inc. - Depositary Receipt to Buy from Hold](https://news.google.com/rss/articles/CBMilgFBVV95cUxQMjFiek1XR2Y5bmdHd3FrRUFOd1dGR2N4UkhSbmVSOE9wUTdQWFZaUlhCVnB6UDdKNW9FcUZyNEYxNGZ5OEh5QmFISXNzenlTMXh5OEFKUjRUU3p2czY4R05OWjV0VnJLUnhtTlJyZGhrUGNPUjc5TGxzbXJIRk5oSGdTdV9XTXpwUVF5eWRERkJJNGJjMUE?oc=5) <sub>Nasdaq</sub>
- 📰 2026-12-03 [Nio's all-new ET5 Touring to begin deliveries in April 2027 with major upgrades, president says](https://news.google.com/rss/articles/CBMimwFBVV95cUxPX1BVRG94NndELXhaZERPSHBTa1ZWd1lUZmFWeGVTU0JsRl8xUGlTVnFHbEdjak1reFRnLWNoVWl4QXlMb2pPOWN5NndtbzRUVHlwdDZESVY0MVA2NE5kemNyd3FtbnhyWWQ2WERyQjVHYVR3cWdBYXN0eS1YaXV0eDU4dFJ6eFFUT0lSSTdBTXpwbkxZM19BN0Q1QQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-03 [Nio EVs can drive off to escape fire but didn't move during money burn](https://news.google.com/rss/articles/CBMitgFBVV95cUxPcVBlNmEzYXFsa01ublpjdFg0bWZYV1R5YUZ6RV9zVGNmRGdCN0lEYjludTRJNkU1Q1Z2OGpqTFVreWZZOERWOFBPVXFwLS02N3hjbmt2b1QzU0phc3VTSmJGUWg1ci05Z1NXV1VaVEQwTUpvWHJ0Ty03LVVwdXpad3JHVzBCSmY3d0pibndXR1o4WmswbUV5eXhKSUZFVUlIVXBIeTNzNDZKel9sQm1lWEh0QTBnQQ?oc=5) <sub>Notebookcheck</sub>
- 📰 2026-12-03 [Nio expects next major product cycle to begin in Q2 2027](https://news.google.com/rss/articles/CBMieEFVX3lxTE4yR09GalZSMGl6em04anNHWF9BbGw3aGQ1eWtuNUJCWlF4R2I5RDhHZDZPZUh3NTJLQ0lhZGM4TF9RdGE4OGd2bzZNM3NzUnNROW1BVW5UTTZTQmwwZkxqSTkzaURUQVM3TklaSS1rdUVETE1DZEo2eg?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-03 [Pony AI partners with Bolt to bring robotaxis to Spain](https://news.google.com/rss/articles/CBMiekFVX3lxTE1BWE9UaGxMY0tpdzg5X2hHTlVVZlVzYU1jX3ZsNlNFT3FCdUJqWllITF93TWZCTnhhN3luWkFPb0Z0M2ZTLThUaTRQSmhKOWxOdmt6N1RXUjZaYy1HVFFfSVF6NzIyR3FYc28tVTduc2ozNVZIS09Ba1ZR?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (340)</summary>

- 📰 2026-12-04 [三款方正SUV智驾横评：旅行者7油电同智，猎鹰500与华为乾崑ADS 5覆盖高速NOA和城区NCA](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5jbDBPUHg5aVpGbEpReXdOajNqSkZrdHNDaElCQjJ3dXMzc3Fwa3VSV0lXZ0p1UGpieDlEZnBLSGExRnFjOWVOeHo2YTc5eDlGeVVVYTdPcVRTMWNHU1Vz?oc=5) <sub>新浪网</sub>
- 📰 2026-12-03 [XCMG’s cabless, electric wide body truck fleet at Yimin hits 300 mark](https://news.google.com/rss/articles/CBMiowFBVV95cUxNVnZmeGhpYzNIeHZCY1g3aklEWFNnNFgycVVnSUE3dVlfQUhhU2YyaGl3SnktRGRydk9iUGtEelRHRzl5Mm9saU12ZGN3Ri1rRjlGMVNUYkoyb1JtUTkxbi1NOXNXa2laR0VUd1hnNVc5V2tVNTdsVTdxR2dnd0RuSmVEMEc5aHJGSklLUk9jN212MzRsWTA5OFdfd0doVUlGdGxj?oc=5) <sub>International Mining</sub>
- 📰 2026-12-03 [Pony AI partners with Bolt to bring robotaxis to Spain](https://news.google.com/rss/articles/CBMiekFVX3lxTE1BWE9UaGxMY0tpdzg5X2hHTlVVZlVzYU1jX3ZsNlNFT3FCdUJqWllITF93TWZCTnhhN3luWkFPb0Z0M2ZTLThUaTRQSmhKOWxOdmt6N1RXUjZaYy1HVFFfSVF6NzIyR3FYc28tVTduc2ozNVZIS09Ba1ZR?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-03 [Tech GAC, Connecting the World: The 2026 Global Artificial Intelligence Manufacturing and Electronics Expo Showcases GAC's World-Class Smart Manufacturing Quality](https://news.google.com/rss/articles/CBMiwgJBVV95cUxNb3JZV2VzSElyTW9WcHYwTTFVWVRuQ2d0dExUZ1ZDV0xCYndwLWJlRzhMd3U4Y1dBbm13UFBIZTUtR1lhU3FaUDhrbGM4eHNrNjVOdVpYZEpyR3ZOdU1YN282VFNsdHQ4VC15R3FoMnAtcjZpMnhJVWdDQU5rYTgxZ2ZxTFFNN0FzS3JtMjRsTlZrNTJkQkhmaFJnTXdyNHlua1lLSHU4Z3c0d1hlM1RCT2g3ZTFieDh2VElITHg1UWl5MnF4dUJZcTZfcmZ2WGVVTHZ3aG5aSFJ4RWh4OWxmRktPaUNzdU9jTnpsYXJXZEhONDRFZllRRUFDdlduTkU1RjhBSXJJcUpuRVhfUG9jQVllMDBpU05udE84WllQMG1kalRxaVl2NXNHdE9kSWsxdkNzX2ZRZC0yTlhjcEJNVEFB?oc=5) <sub>StreetInsider</sub>
- 📰 2026-12-03 [Huajing Officially Joins CATL Chocolate Battery Swapping Service – Is CATL’s Cross-Brand Battery Swapping "Friend Circle" Nearing Completion?](https://news.google.com/rss/articles/CBMiU0FVX3lxTE56QkdjUlN6UUk4dF9lbjUwbUIzbFB4ZU1xRjF1QVAtQ3lKelBNVW9hRmRMc0VWdWdJc2JWN2lqUUdDNUNIRnhqS0k2TDVIQjNvR3c0?oc=5) <sub>36氪</sub>

</details>

<details><summary><b>Baidu Apollo</b> (32)</summary>

- 📰 2026-12-03 [China’s robotaxi push puts its business models to a new test](https://news.google.com/rss/articles/CBMilwFBVV95cUxPcHpSOURsSUFDLWw2aGd1emIxWHJIaUd3T3JWa3hYcEYzZ2p1UlRvUDh4UGpXM0p5SFhoc3pNNXZfUGRkYkg1SmtRSzhvbW9ZSy03TnBYRFlpLXliakpvWW9BNnVtYXQ4c29IQllONDc2bldNeVFEZVZaRHRJWlI0bmFUdlRBRjhkbFVKazZmUHlOTjdYRlRR?oc=5) <sub>TechNode</sub>
- 📰 2026-12-02 [Gary Black Warns Self-Driving Is Becoming “More of a Commodity.” That’s a Problem for Tesla’s 194x P/E](https://news.google.com/rss/articles/CBMiwAFBVV95cUxOX1pPTGhlbW90czNWWjMyZVFLM2NLdW5ENFQ2RXVhZmw5QmJrRldoLTRQUDhUU0VEV0NvQkd0Y2xidGhXT0RIb2VNZ1FDeGpJREN3Y01CcmNZMWhQVlVueDI1S1Q5azFYbGtvSU9Ubkp4dGxuZFhpVmROWFlFM1psTjJ0TnlDbUUxal9jUk1sUlNUeVhGZUNZcXhCVXdwSjA2M1FtdzFaVU1JZWFYVE5ra1BQYVFKa0RqME5USHc1eDU?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-02 [Tesla, Hyundai and rivals take different paths to cash in on robotaxis — and avoid getting left behind](https://news.google.com/rss/articles/CBMijAFBVV95cUxQdnBUX0l1cDNYTVFiZVpBb0dZNnVaZTdUTjFTUmFKclZNYTlWSVl5STZfYjhlLURjMUVaU0xsZjNwenJMbGZ5X1NHR3J4ckJ2SUpkemZ3ckhhMk1tSU1ON1JrNTVRNHpaTjVjUG51R0J0eTZ5d0ZkeEw4cjA4R2xPQkV4aWRza2RDYjdaVQ?oc=5) <sub>Automotive News</sub>
- 📰 2026-12-02 [Hyundai’s Motional robotaxis go driverless on Uber in Vegas as Waymo goes solo](https://news.google.com/rss/articles/CBMimwFBVV95cUxNNHB4Y1lyZmtVVjI2bDA4cGNZbFJDSm9BbHcwamtPcVY5Y3QyVGktNnpULXpmRWFnSWQzdS1sU2tuRHdqUEdxU0ViSTMtakRma2RGeExXd290ZVpPWERPUnQ4d3RmaVpYakNWcHlnRGE5ck52cEpLZU9iQ1pwMXpOX0xYLXltcUxYcjNpdkJ0X1BVVERoUzFnemg4Yw?oc=5) <sub>Electrek</sub>
- 📰 2026-12-02 [Kakao Mobility launches AI smart parking app in Saudi Arabia’s Diriyah](https://news.google.com/rss/articles/CBMivwFBVV95cUxQMEtOVC1HNWxlZWtYY3FqUHJTYU51Vi1WSmVjaUxQRWlTeVE5cml6OGZzTHl2ejcyNTdPb25udFRxWGxHaTJpX0VxRThMWVJUX0ZQeTYtMEhWdzY3dmphdUdVb0RZck5aUXlDaXhWZUVYU1lMX3F6WmxTSmFCS2ZrOTZEaUZvNlNBUmp2UThKQmxpdTlGQmxaZWR4Uy1rbU1Qbm1XVmhNcE5idXJVY1NRcnkxQ08tcDhYYUhUWk15Yw?oc=5) <sub>Korea JoongAng Daily</sub>

</details>

<details><summary><b>Pony.ai</b> (128)</summary>

- 📰 2026-12-04 [3个月浮盈8.4亿，蔚来李斌押中长鑫科技，车圈大佬集体做VC](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPU3Y2NHhvY1VCdkRHM0liaU1lSEJTMWFmNnZCOTg3LV9hczlkRUhwLVpGWTM5RllvWmE3bGtFYk9EbUdBWHdLTlNNdUNEd3RSVEhYRXZXMWUxT2xTTHVTOC1pdE5uaWhvcDFCRUhjUjJQS09mQ2NFTWlraDY5VVFKemtvQkZ1Rjlm?oc=5) <sub>Sohu</sub>
- 📰 2026-12-03 [Pony.ai partners with Bolt to launch Robotaxi services in Spain](https://news.google.com/rss/articles/CBMiwAFBVV95cUxQekdhTFVjclpHN2VmekpIdXNFNmxEYXFlTGZKbFM0RGZtcUFDd3AwUEhjZ2N0ZUY2RnhMMnAxRXlWMy13eE5oUXIzaU1PR2JFU1ZEbDdmR21EamlJNERKeG9tcW1DbGRiVHlodFYwU1l2dmhOSVJfdGlCN3B4REM5RkxOU1FrU0M4aDRneEJncWhjWkFkcnBjM1ZpTVBmVExmcTVDNnBTSm1PbWxVWU1VWmRRM0JpdE5UNFJ6Y0hwSXk?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-03 [Pony AI partners with Bolt to bring robotaxis to Spain](https://news.google.com/rss/articles/CBMiekFVX3lxTE1BWE9UaGxMY0tpdzg5X2hHTlVVZlVzYU1jX3ZsNlNFT3FCdUJqWllITF93TWZCTnhhN3luWkFPb0Z0M2ZTLThUaTRQSmhKOWxOdmt6N1RXUjZaYy1HVFFfSVF6NzIyR3FYc28tVTduc2ozNVZIS09Ba1ZR?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-03 [Pony AI and Bolt plan robotaxis in Malaga, with first cars due in early 2027](https://news.google.com/rss/articles/CBMinAFBVV95cUxNaHRtUDJfOEYxTDBDMFBJYnVXMDM2by1qSE1xOXZwM0pPNlBLY19TNy1yWUFEM28wU3ZFQmgtSWh6MGhqOFFEc3g3cTVFM0RpLWRNZ0ozRU8xX1hHSWZFWHZRT1dVM0pPMTRJaUpOeEFDSmFyUGtQcGo2ak5xc0dINi1PMjJGNGktcUoybGZrNEtCMUc4T0RLZGpyOTM?oc=5) <sub>MLQ.ai</sub>
- 📰 2026-12-03 [Gasgoo Daily: FANGCHENGBAO SHARK Hits China Market; Li MEGA Debuts in Thailand; Pony.ai, Bolt Plan Málaga Robotaxi Service](https://news.google.com/rss/articles/CBMiigJBVV95cUxOeV9IeTU1YTRGYlZYLXpodmdJdVV4MENjZF9hTm1pSXowZnU0RVhBNjB4cVJPRUtFXy1YQU91WjRRcG9MV1NOT3J0ZkozbzBnaGRuV3p1TGNtV3FLaEZxVUhrZG4wWlAweUsyUXVmc2lwX2dRY1FKcXJ1RWd1dXI2OFhiSmVWZFctOVdHVmNwM3RWLUpGZUFmaGJkZFliYlpXa2FzS2JWQ1BFWjJaX3ppNlBYeDg5X3VxSVZtVzJUMXV2Nk5rWUVpTm9kbEtiS3pEbDE5ZFBWUFhDeEtTcjVyUXJlNWpoZkVkaTFoZjJ4M042Z2RrblhQQjg5aHcwYVczN1JyYTYwczNMQQ?oc=5) <sub>Gasgoo</sub>

</details>

<details><summary><b>WeRide</b> (156)</summary>

- 📰 2026-12-04 [Singapore autonomous vehicles complete 35,600 rides accident-free in 9M 2026: LTA](https://news.google.com/rss/articles/CBMiuwFBVV95cUxQemhwZkczdEZWS2FXellfU2xWRzI5c3dsYzcyZ29tVV9SR25fMWFHQ2JKNmZtd0ZFa2VRY3NmSXFTOFlUZjZLTVJ1N2RuWkNyVmptOVRkZGdOOXo2SlhOamNGZkhrbHZaNUpBY1A0dEdFY3JEZk1YQzd3Y3A2aDljckNDRUt6ZWxyd2Q0THdKNnI1V2ZjVXppSmdwQktRMk4wWU9neFlGU3J3aFpHbzFqblV6U1d2NXVHOVNN?oc=5) <sub>The Business Times</sub>
- 📰 2026-12-03 [China’s robotaxi push puts its business models to a new test](https://news.google.com/rss/articles/CBMilwFBVV95cUxPcHpSOURsSUFDLWw2aGd1emIxWHJIaUd3T3JWa3hYcEYzZ2p1UlRvUDh4UGpXM0p5SFhoc3pNNXZfUGRkYkg1SmtRSzhvbW9ZSy03TnBYRFlpLXliakpvWW9BNnVtYXQ4c29IQllONDc2bldNeVFEZVZaRHRJWlI0bmFUdlRBRjhkbFVKazZmUHlOTjdYRlRR?oc=5) <sub>TechNode</sub>
- 📰 2026-12-03 [Chenqi Technology CEO resigns](https://news.google.com/rss/articles/CBMiaEFVX3lxTE82N09wSUFPTGdUYUl3SUdWcTdSVlRzMEFQYlM4RnlpN2JUM1VOQ2hucFJSTXUyNlBZYmJCOUNpUjBxaTA2NzdQXzFnM2QwQ3FpMVlmQVYweFQtZXZNcFpyLXpUQXRSZEll?oc=5) <sub>Bamboo Works</sub>
- 📰 2026-12-03 [文远知行2026年第三季度：营收达3.2亿元创历史新高，海外占比近半为最强劲增长引擎](https://news.google.com/rss/articles/CBMiS0FVX3lxTE91aUZfenhXXzBZZVFMaGFFd0JfbFlDTzBXZ0xlWGZVSVd5NU1hOW11ZXM0d3NQLUZUTkNkM2FXck1hdjZjRElwa2Rocw?oc=5) <sub>维科号</sub>
- 📰 2026-12-03 [文远知行-W授出967.35万份受限制股份单位](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNLXdtWENZbUlGODRsMDdqVzJVbk1lV0Q4X0QtVmJZdldWTjhJVjc0anpXakdNMlAycXNBWmFWWGpQMDJJeGVoakpuMGhYMVRWcU1kam54LUwtRWgyVy1Yb1I1TEZjX01ZcFpPeTFoN0hRMGs5OTN4UEppLUtEdEl3RWJMcXg5cUJFZmxCZmJSYWhOTzFXRmEwNWRMTWlmQVdUbHpUd1FKOEhzZw?oc=5) <sub>新浪财经</sub>

</details>

<details><summary><b>Horizon Robotics</b> (115)</summary>

- 💻 2026-11-22 [HorizonRobotics/holobrain-0.5-homepage](https://github.com/HorizonRobotics/holobrain-0.5-homepage) <sub>GitHub</sub>
- 💻 2026-11-22 [HorizonRobotics/HoloBrain](https://github.com/HorizonRobotics/HoloBrain) <sub>GitHub</sub>
- 📰 2026-12-04 [三款方正SUV智驾横评：旅行者7油电同智，猎鹰500与华为乾崑ADS 5覆盖高速NOA和城区NCA](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5jbDBPUHg5aVpGbEpReXdOajNqSkZrdHNDaElCQjJ3dXMzc3Fwa3VSV0lXZ0p1UGpieDlEZnBLSGExRnFjOWVOeHo2YTc5eDlGeVVVYTdPcVRTMWNHU1Vz?oc=5) <sub>新浪网</sub>
- 📰 2026-12-03 [Volkswagen, Accenture form AI-focused engineering joint venture](https://news.google.com/rss/articles/CBMiigFBVV95cUxQdHhZU3FxZXBnck54NWZ2NDJ4OVdtNVN2U2xUeG1GTUpIVU5kd0FrcGNjU29TdW5tSXF5ejQ1WkVmcWU2dFh3cjV3bWlvckFYQkEzNnZpZTB5RFY0NnhPek41UWk0ckM4ZUpYc2QyQkg0MF85ZldRWnhwaGp5M3diRjRiNk5mMjF2R3c?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-03 [BIS新规对智驾芯片的影响：14nm红线下，地平线AA模式大考](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPQzFCUEVScmQ1d3ptM21QQ25WVk9KcG5pVTRYeDVBd3p3VnFKOUJWZ2JCWlZWY3lMaURieE51LVU2RFA3OElieHZ5QWdFTDY1OGRNN0stOFM3NUFLX1hBUV9CeDczRzkyVi03Sm5PZHR2VE52b3FIZFh3MHRRckx6c2k5M3BjQmlD?oc=5) <sub>Sohu</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (15)</summary>

- 📰 2026-11-30 [高阶智驾的下一场仗，在15万元以内](https://news.google.com/rss/articles/CBMifkFVX3lxTE03MGVsNFM4WWJhTGlxOTN3WWYtbXduU2FwdEJzUmFETzFyOWQ2TWdRT0w4ZWlVOGtUM1NpYXBPc0NVMzdpV19UZ1ozU2dSWXNiNUJiYzBMMUlJQURnNU5NYnVtaHdFUHAzWm5WUDdMU2tzWnpQdVJ6TUdZTUtxdw?oc=5) <sub>车行杭州</sub>
- 📰 2026-11-30 [【视频】算清三笔账，奥迪E7X和特斯拉Model YL到底买谁？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1XUU04YTBWc0tvMWRWQ0NTRUVXcWdLT2xJRzYwejBPN1Juc1ZDMk8wdWdGVXRoOW5OUmlrNUt4bzZ3RUdoWHlXUlBVQWJZRUZqSGoxNlVPVWdnLVU?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-28 [顶尖澳门彩098258联名空调亮相：以冠军品质定义智能温控新标杆](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBXWkNXS0UxcFBzX2pVV3dBcGVURVpmVUk1RlVKYkZtWUkwVTRvSDdaSmxTdUVFcE9TaW4waFE3SFpSeHdSWEkxWU1FeENLYXFrUVNZ?oc=5) <sub>集微网</sub>
- 📰 2026-11-27 [元戎启行的这个RV方案感觉已经很接近特斯拉FSD V15了[哆啦A梦吃惊]猜猜看哪个车型会首批搭载？ ​](https://news.google.com/rss/articles/CBMigAFBVV95cUxNU2l1S0NlMGl5NTZ0VTFfbFpmdVd4VlVndU82YkFrRnZYeFR5dmxSakc3OWJqalM3Z21mX2x0Y2xoNzBRRXJpeG55SXlNUU5NTFZBNDNzRDYtelRLY1NqT3ZZdFE0Zi02aWJ6U0lvU0xuLVBIc0k1WktCamd6dnEzTQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-26 [特斯拉Reality View引关注，元戎启行发布深圳街景渲染视频](https://news.google.com/rss/articles/CBMigAFBVV95cUxOWXVweWkyU3RMMW1URnhrSHJBWkdfLWtVbEdUUkRjd0tPZUM2WDFybUVmRjcta3MwWHRWYjA5Z052dG1DTDFrdFJMRURXdE9KeGM0NWF3UUNNTDl6STZnbkRaZjdFRTJ4cS1mZE9EemxUd01kOERvaVUtS3VYWjdraQ?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Mobileye</b> (18)</summary>

- 📰 2026-12-03 [Ford's $28K Fathom to feature new, in-house built hands-free driving system](https://news.google.com/rss/articles/CBMi0gFBVV95cUxOT3c4Rnh5SVhlM3NIZzhKa3lvTGF0VEdyX0Z1b25hVlUzZG1EU1pnWm5CYUMtUTNHeTVKU1llSmlyUWEwb0J5aWRFaHNadExCcXBQamIyVHZyU1VtWTNDMkNOUmN5SU9TWWxwREFrUzV6Vm9qYTJGZjVYelpwY3RMWW9aM2lNVEt2WVBtTHFOa3dIRDhOQUI3akZJbC1VX1RVUXh2RE1PZlRjbjFIbjItMjhZS0ktc0ZfNXhveS0zN3lXSV9pc1JKdmk1VkJJV3Vma2c?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-02 [AMD Soars 9% on Multiyear Waymo Chip Deal in One of Physical AI’s “Most Transformative Applications”](https://news.google.com/rss/articles/CBMivwFBVV95cUxOTmFpVGswTWhJLXZaZmc2bklvOG9SRTljaE90c1BDMnNQbFk1QnIwblZWM0RDWU1uQWd4R2Iza0wxbDIzckdxdnA5XzRoXzMydjlCNURDSThCX3ozU2RzUmpWOG5Wd1NVR2RyMEx6enBBV1BqU1NfNC14akN5blZCemwxR2RCMzBnREhVR2VoUkVyeGhqalFtejBhRW1LRm5MWUNfOVpoa2s1R3owdGthSHU1SlFXWGpxQ3JrbmdkNA?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-01 [Waymo Taps AMD Chips to Power Its Autonomous Driving System](https://news.google.com/rss/articles/CBMirwFBVV95cUxQX09iUUdEV256cl9FRndXZjlsZzk4UGxQRWpSU3BjYkUybC16R1JxYVhVQVZMM0NmR2JhWVhYWHhQblNlaDBmcGE5dHFlY240UFhlZGQtZjRUOTFmZ1FrcTgxeUljdFhBdkNQdENiS3BhTFNvRndTWUZIZzRreko5dnFWZ1lzenRaWHU5QWxiWnVlYkRyaGItbXVfLU91NXBaNDBaZ0NrRE14bnUyakJz?oc=5) <sub>Bloomberg.com</sub>
- 📰 2026-12-01 [AMD's Waymo Deal Is Bigger Than It Looks](https://news.google.com/rss/articles/CBMiwgFBVV95cUxPMzc2bHVVTnFOTzNCUEc1RXVLYnpxOFI4YVg0ZnVPdkhtcVRRbTJubUJkWU15QmlEZjZtMzdtOUo4aHNHQmtaVFpyeV9Gd2pqMmxCc2hUTnVFRjYwX0dKZUZkU0VLYzBfUFlPNjhJYTNkYTNOYjhidXdSWHlYbF9jTTJMTFdWMGtocnBRMXlydkUtdkh2R0xEbF8wSzN4UlRBN1JpQmRSd200aHYtaFA3YThqLXEwb2dIRWlwdWhseWxFQQ?oc=5) <sub>The Globe and Mail</sub>
- 📰 2026-12-01 [Israeli billionaire Amnon Shashua in talks to sell One Zero bank to Isracard](https://news.google.com/rss/articles/CBMivAFBVV95cUxPaGxyVk05OGJNUXFFaS15NVVINUhiQnJlbF9YbHl2VEhDRVJ3ME9XTEtaVkpxUVBpQ1FjUWk1amR4OW9XUWFXd3d0YXd1TWJiWmUwTUpzeXdCSDBFeld1alN4VnhVSEFmamxRcUpNSUYtSERnLWY5WkVzaGUyT3luNE04bExfUG91aVhqdldQajBNNmZfbTBwMExjblZBb18xTHRkbnFaM19MMVh0TUxqSmQyRURrNTZhY2MtRA?oc=5) <sub>Billionaires.Africa</sub>

</details>

<details><summary><b>Aurora</b> (26)</summary>

- 📰 2026-12-03 [Samsara expands fleet platform to include autonomous vehicles](https://news.google.com/rss/articles/CBMivAFBVV95cUxQSlltaDh6ZWk3djdoOVcyOVJzbkRCV2JqeFpOc0xXcy1GS19kaWRJQ0IxakpMcHQ2NDgxcjZqdk1QTS1uZXJCdHpvZFBEOFB5M1BUSllscTR5WUFUOFgtUUNtTWRydW5tdkhSZk9IcVBBRDV0Sjd1SW5aYlF1cGRRYnpOaGFkM19ad2x6c3RWZ2ZWZmZSLUtnckxDT0VWSWFiU1dZMjYxY0YxVUk3c1J2SzJkSVBYT0pOLWN3NA?oc=5) <sub>StreetInsider</sub>
- 📰 2026-12-03 [Samsara Expands Orchestration Layer to Autonomous Assets](https://news.google.com/rss/articles/CBMiswFBVV95cUxONklOZTBJeUg0ZTVVUDRfdG1WS3p4NE9NNE5yMVc0SS1vVF9MWG5ZYjZUQWFrREotSFpvcUxTOUN3UkF2TEpjd3NUWG9sR2o3OGVpX1M4TkFPd3RSV0RRSzkwYmpScVJ2ajNGQm9YTVhBSU1XU3JULWljOWxMSnNkdlNtUUw0SVdzdmR0TGJmY3diR18xVkpaaFZwTll4cHEwTkNZODJvQXpfaWtCdnBNaWVrRQ?oc=5) <sub>Business Wire</sub>
- 📰 2026-12-02 [Kodiak Publishes First Safety Report Since 2020 as Highway Launch Nears](https://news.google.com/rss/articles/CBMipAFBVV95cUxQSmttdERMbVhyUm5SRzZPMVVINVR0T2w3RkpiYkVEMW1FLS13dTlhanJnV1BEMndtZ0lwcC1ZaF9nMGN6RHBPaVBiV3ZtWEpMWHNOMGxjbkRhYTdGOE5paUx0TFRRczNNcG1ITHRrNEhFVTYyRVlUa3l3M3pwbzVXczlGMFRQV2p2V3ZqRWJ4cjdzWmxZcWt3djU0cGhUanc4Z1g3Sg?oc=5) <sub>Advanced Clean Tech (ACT) News</sub>
- 📰 2026-12-02 [AUR Investigation Notification: Kessler Topaz Meltzer & Check, LLP Encourages Aurora Innovation, Inc. (AUR) Investors to Contact the Firm](https://news.google.com/rss/articles/CBMilAJBVV95cUxQYVl3Yklld0NFTWNNazlfN1ZaZzVOZWFYY3N1UUhKYWdiRGx3ZzB4ektzcy1reXRfYjJiZHo2bXJFUTN2TmMzWTJWT0VBWE10ZFBEZnNZeUlaN245R3hSdk9Udno1anFwX2JMLUZZOHUwcUU5UkVEblVaWmR5TGFMaWRYWmQ0QkZDcHFHN0VXQU44MXhNZG5YQ280c25VbFJkMTYyU3h1WktrNUpCTzhKY3ZHVkFYWkhvQUZyZnYzdXFiekczbGZpQ2w5ZFdqbUI4bWRwVmg4cG0wbWlIRlB5a18zbTBHMWlaYWR0NklCbzdDajNSOWlvUk00aHVNVE92WkpVQWxEVjVFZ3I2NHFUbjJnV2Q?oc=5) <sub>PR Newswire</sub>
- 📰 2026-12-02 [AUR Investigation Alert: Lose Money on Your Aurora](https://news.google.com/rss/articles/CBMiswJBVV95cUxOZHBTaU9HS2tlZ0U4Y041WkxRVjdIVUpHWGl6cGxhMDJ6ZDFYbDlnb3U4MVFnWEk4bUd6Qml0UnJTdkVsNFAtS0RZSjk0SG1fYzlNSGp2M0ozUGh2QU13VHVrQ3ljRTMzM21JOWNiM3lCSl84R19ON2JoUmpqaVk0ZWE2azdEWnVtd2xOdTJfVGt6TWlzalVEcG95bTJUdzgxd3dhYmljUUZkRzM0aWZ0czhhZE43cWs2YXhJWDFmWFhLa3FhSW00c0ljR0QzbFhZbTFoWjIwV2N4ZjRYS1hoaU0tVEdkLUZ3YUZVMWJEd0VDa3hGWF83UVdhQzVDNmVUNEVrRktIUGlOUExpMHdkYjBJcWZHaWtHcUZ1Z3FrTUxqWmNKSmFSRnFuaEt5Xy02OE5V?oc=5) <sub>GlobeNewswire</sub>

</details>

<details><summary><b>Zoox</b> (72)</summary>

- 📰 2026-12-04 [Zoox learns from robotaxi rivals' growing pains](https://news.google.com/rss/articles/CBMidEFVX3lxTE9zMnRCd3pPalRma2daUE5CWUVBN20zdmUxY3Y0dkVBNUFVekhqWjVmVXJ6V2xHa2dZNVFZRUhkVjlYYVpwUHNmQ3hYQm8tZHBqaFh4d1Bwak00ZUpOSkhVRkJQbmFDa0ktQTFtTldoTXpyZmFX?oc=5) <sub>Axios</sub>
- 📰 2026-12-04 [Zoox expands robotaxi operations as it applies Waymo lessons in San Francisco](https://news.google.com/rss/articles/CBMilgFBVV95cUxNY2M0Y2FHUFY4Y0FxV1JISUR3MmJBd2d5eEpIN0NHbzBYR21uaGdpZ1hsSF84V3RsZ2Zna1QwS2U3NHRtcmhXdzVlZDl5N0w4d1BQZ0lGQmd0RWVtSTUyX0JUQnBHSHNaVXpNLURMUnRSZWVJdkNCRGoxWm9zbDlJZVZYeHhUNklPaDBRY1pzcmNpRExPZ1E?oc=5) <sub>Traders Union</sub>
- 📰 2026-12-04 [Zoox Says First-Mover Edge Is Not Guaranteed](https://news.google.com/rss/articles/CBMiiAFBVV95cUxOQ0dPYlNWWkl2ZVNCS3YxejVfb1NTRl9VdFJ4X3l2LUpYRzMtVkNZMHhjT3FxbXdySVJaNHNQcjFLTXNnUUNBTjBfZG1FdzlkcGhlcW1vcVV6WVlZYTVFaWY4Z2twMDVOODZYSE9jX0d2a0pkRUg2WVNxakc2WG9nZDhWTzBNZzR6?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-03 [Tesla Cybercab Miami: Dec. 10 Launch vs Waymo, Zoox](https://news.google.com/rss/articles/CBMilwFBVV95cUxNeHU5OVlVb1EyeVFGUG43RG9lS0ZYYzNPY3VVOHFhb0JleE5oS0V3ai01LVkzOHpQT3JBT0NPdU0tUnBuVGJPMm56elBxVHNwck9TQjc0SkctanBCSHczbGV4LThBMnpkZXpSZEpUeVBKSkNEa3Y1YktGTzhNTHY2d1pPc0JvMjV1SDk1REJXTjg5bGkxM0Vv?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-03 [Tesla Sends Steering-Wheel-Free Cybercab Into Miami as Robotaxi Race With Waymo, Zoox Heats Up](https://news.google.com/rss/articles/CBMidkFVX3lxTE4yZXExM3FYN3gxaUJ3WlF1VUlZOTROckVkbVRZSUdDU25kRW1fSEFsU0FlLTh2RlRDVjBFZ1A0LTFPcGx6R3k4V2VoWWtsaWRwekNCN0Q3azU0ejJZM0lYSXpKMnNHaUY5X2RGMGU1eGVkeVVnRFE?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>Motional</b> (57)</summary>

- 📰 2026-12-04 [Hyundai's Motional launches fully driverless robotaxi service in Las Vegas](https://news.google.com/rss/articles/CBMiggFBVV95cUxOcGVGR1pvRW9RSFlDVkNROGs3NnNOdl9PVHJIZzBIQ1YyS05lSW1xZ2JXVXRBcENtWWhkSmN5UkppMzhnbmZJMlFqcUhoOEdXYzdUU25FQi0tLWxRMnJEUGVpVG5DSmlOdmgxTmE5dVdlV29YV0pEQWhsNGRFdmNqcVN30gGWAUFVX3lxTE9MakJNSDJSYTgycjlDVkNYYV9iS0tISjd4OE9nNF9PcnQ1RDhpTGpJUUFfZm9vVndoWk4tWVp4a2RycV9mSDdCRjVraExjNm0zc2hSa1VDMEwwQTZlLUhVbVA1OS10U2ZSTGNDZTFsMDV6Nm5wLXV2aGFHcGZLM250TnZXbXdobkZZRHg0YjhnQ0JuQkwwUQ?oc=5) <sub>Chosunbiz</sub>
- 📰 2026-12-04 [Motional Launches Commercial Robotaxi Service in Las Vegas, U.S., with Full Multilingual Support Including Korean](https://news.google.com/rss/articles/CBMigwFBVV95cUxPSTE5TXUxZktnb2w2S3VKMDdnMUlSTGhwU0c4UHpNb05jaUhFQi0tYTRuVnJiLU4yV2Z4OWY2b1o4eEZWUjB4SE1vWTVlejNPOHRCdlJsWXJyQWhLLURBNGZfQzE0Y0hPbTdlRFh3RkJLSlVYaFdxU18xMlhyVnJaeFRlNA?oc=5) <sub>스타뉴스</sub>
- 📰 2026-12-04 [Driverless Ioniq 5 Roams Las Vegas… Robotaxi Commercialization Begins](https://news.google.com/rss/articles/CBMicEFVX3lxTFBKR1ZXd21XNXBzeHlSNHpvWUZVaFZjOHFfSGdIRnBUWmZOdlZfV0MzZTZHRHNybkw0X1hTSVQ4enlReUw5NlAwR1p6S2RuMzRGWGx3Q1JhTUI2LTQzMVpkLWhoSjVRcWRQWmkzUUh6RXU?oc=5) <sub>머니투데이</sub>
- 📰 2026-12-03 [Motional Robotaxis Go Fully Driverless on Uber in Las Vegas](https://news.google.com/rss/articles/CBMilAFBVV95cUxNNXVmQ3RJNUk3QkZjZDN6N09zTGRmWldrdThEcE1hM0ltVWNyZ2U1X3I3b0Q0LU1JSXRNUmpuWmFQcHdNQl92M2hPREpqZmFzelhqRWlIcHk2N2oyUl90Yk8xMlJFbk83ZHBJbmMtelk1VTlNbGRla2xrVFUtM0FxSHJvTk5hZ0xYcXN4TUx3c2FkTUVT?oc=5) <sub>GreenCars</sub>
- 📰 2026-12-03 [Uber and Motional Launch Fully Driverless Robotaxi Service in Las Vegas](https://news.google.com/rss/articles/CBMirgFBVV95cUxPYjVBTmRHZUxjdDVJTWhEZ2djNWk3WlRIbmpRUFlHRzBtZjNSUzl5UVV4UnoyR3l3N0N5V01aTU5XeXZiR01HdzN0RzduZzk4MjJpY0s1MEVlU0dpRFdGZ1RwSVlHQUtQZi14MGVGb0xmU3M3WC1ETXRpUFhSQmxCS3BIa2lkXzdpMk1mMDhieGkteTgwSEQwVW1qbmFhM2gtNXpJczIwZW1xczdNdHc?oc=5) <sub>AI Insider</sub>

</details>

<details><summary><b>comma.ai</b> (8)</summary>

- 📰 2026-12-02 [Teen Hacker Who Cracked iPhone at 17 Changes Tune: AI Has Surpassed Me, Liang Wenfeng Is the Hero of This Era](https://news.google.com/rss/articles/CBMidkFVX3lxTFB5aDBPbnNqMjgwSGxsWnRLM0NZR2Z5RGpXcnpidlk3c0F4YmZEd1hsckpKUkN2LWtGLUtMdmNNcXQ0MFhESDhpUXBpaFZ0OURTQkV5M25MaEpYQTZNTFpLWVdJXzRwamdjX3ZzcGU1RW81eEh5WEE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-01 [George Hotz Says AI Now Beats Him at Code and His Plateau Call Was Wrong](https://news.google.com/rss/articles/CBMiogFBVV95cUxQdmZZU25fRUNCdUFFeUtmaWFaVF80TGtmc1dPYzNZOFBkV1BJRTRFY1J5NFJKQTdNbTRySmFOM2owVDJrQ0dvTTlfUmljYVk3SnczODVkVUFKNFJCcEJYYUZ4bVloeFVMTlNtbjNpdmptM1ZMYnJ0WGZ5YXJodi1EMHJUNm9BUDE3ZWZkbGttRmhteXJmc0RuQi1pZzYzX3drQkE?oc=5) <sub>Startup Fortune</sub>
- 📰 2026-12-01 [George Hotz: AI Models Now Surpass Human Programmers at Micro-Tasks](https://news.google.com/rss/articles/CBMimwFBVV95cUxNb0Q4Qm5nMlpLX3dsRGVQcTZrTk9wbnkyb2pCbWZ1MmdmR3czWGQtQlhLUER5cnRPcnp6ZFRqZDJlYlRRbV9ac01tckp1ZzFuMGZ4d29QRnhHRGJ1U3BFNTBpTTVDc1VqSTRmYjBnWmhkMEgxUnVQcUl5TTFQRWY5N0lCOVhyekdoLXZ5YmRaNUMyZDl0Z0dZV0k2cw?oc=5) <sub>news.lavx.hu</sub>
- 📰 2026-12-01 [geohot Dec 1: Safety, GPUs, and Building AI](https://news.google.com/rss/articles/CBMie0FVX3lxTE9BdmZ1Q0dsT2hjd2VZaGJSRnB1dVB6OWZlaWh3RmZwZExkU0cxaThLb2hwTnl5M2kwYmRXdDdqQzc4bGxBaWFGTmpmT2R6X1d0elItZnJDLU1XeGpkWUZUQnMyNU5pQjUtZGNpY05PS0NXc0tibFJPLWNRRQ?oc=5) <sub>explainx.ai</sub>
- 📰 2026-11-30 [AI Is Now Smarter Than Me, Says Legendary Hacker George Hotz](https://news.google.com/rss/articles/CBMijwFBVV95cUxOaWZKUDR4eFhUaXJlVVJzVzQ4QmlFbXZUQU9NU3lmeG1vODV6bEMyWS1UdGxzbXVPampVaHhxclhBanBhM0NNNVVvOHVKamJLSjJHc3phamxkdXdYNkt4WkxhUjhBNzV6aElaSGpZdmtVaWV6bVJERWRmWDFabkRyM1dnMjJMVEpGYW9reHloMA?oc=5) <sub>OfficeChai</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
