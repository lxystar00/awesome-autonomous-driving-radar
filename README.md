# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-06 · 1,327 papers tracked · 40 curated.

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
| [Teaching Vision-Language-Action Models What to See and Where to Look](https://arxiv.org/abs/2607.01658)<br><sub>Yuguang Yang, Canyu Chen, Zhewen Tan et al.</sub> | ECCV 2026<br>2026-07<br>📑 4 | [⭐ 38](https://github.com/ShivaTeam/DriveTeach-VLA) | Vision-Language-Action (VLA) models have emerged as a promising paradigm for end-to-end autonomous driving |
| [SafeDriveVLA: Navigation-Conditioned World Model Dreaming for Conflict-Aware End-to-End Autonomous Driving](https://arxiv.org/abs/2610.20609)<br><sub>Shaoyuan Xie, Zihan Zhang, Jingxuan Wang et al.</sub> | CoRL 2026<br>2026-10<br>📑 3 | [⭐ 37](https://github.com/ASGuard-UCI/safedrive-vla) | Vision-Language-Action (VLA) models are gaining attention in autonomous driving, inheriting commonsense priors from large language models (LLMs) and widening the navigation interface from a fixed command set to free-form… |
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 49](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 5](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 10 | [⭐ 455](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 38 | [⭐ 584](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 487](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 5 | [⭐ 33](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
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
| [MCSplat: Multi-View Photometric and Geometric Consistent Feed-Forward Gaussian Splatting for Driving Scenes](https://arxiv.org/abs/2610.25345)<br><sub>Yifei Wang, Wei Tian, Wenhua Bao et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 2 | [⭐ 17](https://github.com/yfwang0824/MCSplat) | Driving-scene reconstruction via feed-forward Gaussian splatting from sparse multi-view images remains challenging due to two factors |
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

<details><summary><b>Waymo</b> (212)</summary>

- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-06 [Robotaxi Airport Pickups: Waymo's 4 CPUC Airports](https://news.google.com/rss/articles/CBMimgFBVV95cUxPNFBMNWNodHdMWDZvTmdFdDY0MFVJZzBRWGV4eHB3QXhFekJWS0MxV1VxLUc1aXF5VjZLMy1rU1ZsVlpiRlVvVGd2R1hMRV9EVFVmcG5CVUFsWDFxdkRtNEVacnFWdFM5OEpSd3ZrZXYycnRoUDc1TGV2OVVWYnByWU9BZ0VWdmxkRFpSZnRjWGg1dkJ2ZUU5NW53?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-06 [Tesla Robotaxi Las Vegas: Musk Gives 0 Launch Dates](https://news.google.com/rss/articles/CBMijwFBVV95cUxOaHEyeWxLQ2dtaUhUTEg4cHJVOTJSdFRTSWQtUzZtZjhnbWh5Z2MzU2c4cVE1ZlRMSGZKc0YteVBWWHZiNzdJTU53QjFjLU96eG9EY0pUT3EtSnBlR1RyLVExR09nWXd5ZjFpWGxFY3Zpbzk3S1ZFSjdoTTFmeldQeFJTcThoQWsyTGY4NWNjVQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-05 [Are self-driving cars the future?](https://news.google.com/rss/articles/CBMihwFBVV95cUxNYU50andCWnNPYV92ZUlELUtpS3V3QVdwb3Z3TnN3V3NBeGhmZkJrRVMzc21QSUpkcHM2bU9GMDV3a1BVVmxDQ2c1NUJzU05nVWVkY25RWmswTldUelJOQVhoMk1CUThUU1ZMM3lrZWYzeDhoRklkeW9TX05YUGdiQnNBeXZpb0E?oc=5) <sub>The Guilfordian</sub>
- 📰 2026-12-05 [As Waymo tests continue in STL, lawmakers and researchers weigh potential benefits and risks for self-driving cars](https://news.google.com/rss/articles/CBMi0AFBVV95cUxQRDJiZUQ0dkY5bTI2WW1DbFp6RnlwbjhRWWtBZFpJQ1Y3UXlydVlWQW45UUZmdzMwdlZVU3JURWhrZXFhNFJLblhVZXoxX3RXeFh5Tk00NERPZWJ4Z0FhckR2dFpWMVlKdU5wVzM4c3Z6dFg5RDdBd3AtczU2Q2x3UWMzUEhvRVZBYXE1emVxZHZzaDRlUmJIU0lnZWtyOFAtYnhmNlQxMnB2LTFXNV9Sb1IwU25JNTVoUmUtY19VOXJXbGQwdGMtS21NYW5vdWpU0gHkAUFVX3lxTE1CcU9oRnYxSE56WlZQbVA5NV9jM1RVOUtaYzhXelFvd2MxVlN5OG13TUVjOXpWa2c0VFY4MkU1MDVhQlNoeUw0UjVZSGhXQ01uRzRmV2s5MTlWRjlPbnNFQ0ZLc0duczNDTTFvMU00SHQ5OWhYQWRwVzVZS3p6UWFPdGxCQ3RNaHphc2Y4XzJrbk9WeXJjaDRoVk9rMEtKOVpuNDl0Wng2UmliWXZDS1FiM3NjWnVvd1BhWWJ3eVZHSlBzU0VPeVZkTUl5RUxoaW5SYnVlUHM3LVhkaC1XMFdpTG1vMQ?oc=5) <sub>KMOV</sub>

</details>

<details><summary><b>Tesla</b> (359)</summary>

- 📰 2026-12-06 [Tesla Superintelligence FSD: 400 MW, 0 Launch Dates](https://news.google.com/rss/articles/CBMihwFBVV95cUxNNElQZnRxNTZsWUdCUHY3ZVhuYzlhNk5zMGJXTGxRWmpHdXlxci0xN2xKUEdzUERrOTBaMHpuQmY2M1UzLVI0RFE2WnJvZHlPRFhCVDdBcDFaYkJYQjVyaVZjYVNHMUgtX2Q5OFItVDNHLXRMcUk1QjlaSVJJdXlaUW8zLWNKUFE?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-06 [California Eases Robotaxi Airport Rules. What About Tesla?](https://news.google.com/rss/articles/CBMifkFVX3lxTE8xcDhWcHprQ0wtU2dEcndiOHVkdDZoZHk3ODZhbUhPcnVMNDJjTFNCaThQT05WUmhuTkZOZDY4eFN4OV9reUJ4RlVuZUw0Y05vN2d4M2ZLLWtkdEQ4NXBndzVucERUd0Q4NEZ4bVl3SEkxaFN3THFRNU55WGtYdw?oc=5) <sub>TeslaNorth.com</sub>
- 📰 2026-12-06 [Tesla Robotaxi Austin Zone Grows 56% to 690 Square Miles](https://news.google.com/rss/articles/CBMijwFBVV95cUxNUkdWNEFPYnMtbTk0UE1HaE5Xc3JsYko2eDJkV20xQlZ5RkE1OHFhVFhINzZLbTU5Mld3WmJpU2ViRGFVaHpVaWlYdFlhVmQ2MFl3YTZpaDE4alFZemY5ZDkwcVhDaXNQRWVva0pQWTk4QlBzMmNHVW5HajkxcjEyTC1tUV9uSWNoVUpULWZqQQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-06 [Tesla FSD China: RMB 64,000 Price, Cheaper Tier Gone](https://news.google.com/rss/articles/CBMihwFBVV95cUxPa1lnWXpnZEc3dmVrd29nSFpNbTFwVkFjUEVIdHRwdmZaTUk1cENNd290Sm9oUlRzeElyX1owZHN4bm41RzZHdy0wbm5xbG1sUHJUSjlzMzRUUjV2aHg0MnZadVM3emY4ZUZGRUQxVE9tRzI0bHg5RVU1S2J6bWdvZmY4T3VNY28?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-06 [Tesla Robotaxi Las Vegas: Musk Gives 0 Launch Dates](https://news.google.com/rss/articles/CBMijwFBVV95cUxOaHEyeWxLQ2dtaUhUTEg4cHJVOTJSdFRTSWQtUzZtZjhnbWh5Z2MzU2c4cVE1ZlRMSGZKc0YteVBWWHZiNzdJTU53QjFjLU96eG9EY0pUT3EtSnBlR1RyLVExR09nWXd5ZjFpWGxFY3Zpbzk3S1ZFSjdoTTFmeldQeFJTcThoQWsyTGY4NWNjVQ?oc=5) <sub>shattered.io</sub>

</details>

<details><summary><b>NVIDIA</b> (215)</summary>

- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 💻 2026-12-03 [NVlabs/alpamayo2-edge-robotics](https://github.com/NVlabs/alpamayo2-edge-robotics) <sub>GitHub</sub>
- 📰 2026-12-06 [NVIDIA reports a Cosmos training catch: better motion, then a wildly overgrown stalk](https://news.google.com/rss/articles/CBMiQkFVX3lxTFBzVGRGM1JqWkZXM1Q4MVpKM2NlQWZoaDZ6ZkZuLUlEMVA5MEJ3aVZDZXNnNzNoREl3M1BlS09mbFRFdw?oc=5) <sub>Digg</sub>
- 📰 2026-12-06 [Open-Source NVIDIA Windows Driver: 100% Rust, 0 Builds](https://news.google.com/rss/articles/CBMitwFBVV95cUxQejAwTldlVGU4UXFHUThuT05vUEVCYkR0bGFWeGVTSG1kTEtRRDhOQVIxRV8wTzlaMXhtTUNQS3c2elNVdmNVNjFud2xLcW1IUjhiNUtya0ZyTGN6amFneUE0Y010eGxCdDNrUHI2UkVJMWhreWdESFFfT0J2dlkzS0ZDNlR5UTEwZkNnbHotcTVkVjIwbWNaVk45b3hHY2JiMms4SzdjMkM2Skx1NzNpcHg1Tk51QmM?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-05 [Jensen Huang left many questions unanswered when lawmakers queried Nvidia CEO](https://news.google.com/rss/articles/CBMirwFBVV95cUxOUUR6LWUyUWdiOE5oem1teTBoazNOSXUteHJUNThCSzZ6VDZBaUlDTWZMdXVEZ19ySjl0eFpDWkFwQmlFR3BHMEM2blRiMDBFeXNEWnl5SFdYZjZ2S1VDa1J6bW9sWlNuOVA0Y3laOUVhR0lBRzl3Yk0tU3EtM1QzMUVxWHFsc3U5MVlEZEFaUHctZmFzTU1pdkowSlV3ZF9SUW5JMldFendtUVZKSng0?oc=5) <sub>93.3 The Drive</sub>

</details>

<details><summary><b>Wayve</b> (22)</summary>

- 📰 2026-12-06 [Major countries build robotaxi ecosystems as Korea faces calls to act](https://news.google.com/rss/articles/CBMilgFBVV95cUxQaG0wNVZTZmt1T1ljNUQ4TjVQXzd4alg2VlJrbTMtN0RiNElFc1lQMFIyb2VXZUJqZmxaRkhXSlhxd0xiRlc0NXQ5UVE0SzRabXRLQVk4OTNiaVNpMGg2SExBYkUyM3BPUlRJektWOFdtTXo3cDZxQ0lVUTQxczFyUjcxMjcyam15TEZ6UndUT0dlNWhsRHfSAZYBQVVfeXFMUGhtMDVWU2ZrdU9ZYzVEOE41UF83eGpYNlZSa20zLTdEYjRJRXNZUDBSMm9lV2VCamZsWkZIV0pYcXdMYkZXNDV0OVFRNEs0Wm10S0FZODkzYmlTaTBoNkhMQWJFMjNwT1JUSXpLVjhXbU16N3A2cUNJVVE0MXMxclI3MTI3MmpteUxGelJ3VE9HZTVobER3?oc=5) <sub>Chosunbiz</sub>
- 📰 2026-12-06 [South Korea Needs Homegrown Robotaxi Ecosystem as U.S. and China Race Ahead](https://news.google.com/rss/articles/CBMiWEFVX3lxTE9vekx0LTJhMm0zLTI5Wno1UEt3dWo3Mm5zM1ZySkszT1BndlRhUzlWTTJKLUdXN3pYaWdydnZfeVZOMXAwV3djVVZDck5wVVpIWlNiR0xPZ2c?oc=5) <sub>파이낸셜뉴스</sub>
- 📰 2026-12-06 [KAMA: "Now Is the Time to Design a Robotaxi Ecosystem... Korean Model Should Be Expanded"](https://news.google.com/rss/articles/CBMiZEFVX3lxTE50b3VZYS1rM1dmOWtzSzVtbEVvX2kwbGhnYVd0V09nQkV4RVlabVUyUHM4Q3ZYN01BcG82bTZZWXhQU2s2SUhjaFNQQWxZQm02c05UM0tYeEYwYWFrTWxuWHJrTEw?oc=5) <sub>아시아경제</sub>
- 📰 2026-12-06 [Automotive industry: "Robo-taxi adoption requires expanded participation of the domestic industrial ecosystem"](https://news.google.com/rss/articles/CBMicEFVX3lxTE83b1N0T0RfYmdHTkV1Tl9GaGJ2dFljWWotWVVucWFvTXNneFAzc3UyTnhNQi1fbS1QWFZRNlVtRVF2MnZrTlFjQ1czQ2tHMDlFUmlseUtrREJNamEybkEtTnBYNzdaM1VWdmsyN2VOb2I?oc=5) <sub>머니투데이</sub>
- 📰 2026-12-05 [KAMA Urges Korea to Act as 5 Nations Build Robotaxis](https://news.google.com/rss/articles/CBMihwFBVV95cUxPVWFMZzQwQmR6bFY4VHYyeGJUaFRZSWlyU1VBeWpLUEFFQTNScUp4dlU0VUwyUXVKVDl1Z2wzMmcwTmFTckNzVmI0a0NWb2FWRWlqdTgwdnpBeEQyM3gxMngtVUlQOHMxMUtKcF9fa2xHZ1RNVlNGNENoTFpQVVdXZm5VdTdoaFk?oc=5) <sub>shattered.io</sub>

</details>

<details><summary><b>Momenta</b> (153)</summary>

- 📰 2026-12-06 [凯迪拉克XT5插混版智驾值得买吗？25万级带激光雷达的SUV，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBiUkhpTWxwbVROR2t5WWw4bUlPNEFMRFlGVnp1blo0d3V2dlN5ZnZybkZTWUFqb3duTEJrX3VWWmRUWUltVFFjQWx6d2tkcElBOUNEQ1VKUzlHVlpfWlNv?oc=5) <sub>新浪网</sub>
- 📰 2026-12-06 [把尾箱变成吧台，这台十万级车让高阶智驾触手可及\|Momenta\|铂智3X\|科大讯飞\|禾赛_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE9Sc3ZuZ2hTR1ZqcVdqRzBuZldaWURaYncwSnBlNHdObmFrQTlHdzQ4ZlFWZ09hbDBpbU9VYmg4bkZTZ2tOU0h3VHV1SlVreDMtWGpwSS11TEtJdDN3dXM0Q3B2Zw?oc=5) <sub>新浪网</sub>
- 📰 2026-12-06 [【视频】日产沙发厂再升级，NX7用11层座椅和83%降颠簸挑战舒适极限](https://news.google.com/rss/articles/CBMiW0FVX3lxTFAzX1paNU9jaDJNeUoycnBuX0NpUktSekwxcWxuWkU3MWFQQlR4TDh5bVpYRy00NGZuR0pmTUxrMHh6aG1ubzc4bXJfZ2RyZEMzT3BYWV83dnpMb2c?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-06 [MG 07T PHEV值得等吗？245km纯电续航+激光雷达，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5HQ2N0YnQ4bWt1eER3VEJpY0c5Xzhac2FKOTZwNl9ua3N5NzNxOGUyV0xHQ3hGcUNZcDNpZ0tFOGtzVXpmRmVUdnFrVnNna1dzb0dRSFphZ0gwRWZBOUU0?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [【视频】插混中型SUV价格屠夫？实拍日产NX7](https://news.google.com/rss/articles/CBMia0FVX3lxTE5DdU45TTNoNndmS3BqQ1RWS1N6dlN0b1hHTmdiQlZSbnN1Rmh6cmhrNWc2Y1dlZkwxRF9RY2xTRWYzNnc1bXVtTy1HS2wtWlg2RTIzY25pTW5OdW9VWmVfMVhfdUFaQUFmUHJB?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>XPeng</b> (314)</summary>

- 📰 2026-12-06 [XPeng IRON humanoid robot: price and profit forecast](https://news.google.com/rss/articles/CBMivgFBVV95cUxQRDdGV19KWVBES0ZWcW5tX3RxTTk3TnNMa1p5RmNEMml4aThlUF9yMFBTZlNBdTNrOUtXYnBqZ0lVZ3E4d0dwVmV2b3N6elVfakstcWtqeW9PdWlmQmZXa3AzTW4xSVAtNUJOMFVJdVFqSTN0am84YTlabmx1Z2lTLUxBNTdkSlJJOUdkOGRoNHhxWDY4bFRZRG5HZkUwLWpHeWxLcHpqaW1lR1FvbDVzcVg5RlpOZUc0SXhRLWdn?oc=5) <sub>KarloBag.eu</sub>
- 📰 2026-12-06 [Chinese regions roll out policies to accelerate advanced autonomous driving](https://news.google.com/rss/articles/CBMisgFBVV95cUxPY2dPeHFHU1d2U1ExMTg2SjFCSVFEbXpJYnZCMXhzWlM2WEpSamFpV3lFTWY1MWZJcXMzRm9vZjJ0MlY4RjZLV0ZsdFh3enhnckUxTTRyQjgzbk9FWW1GZk55N0FxbVpoY250cGZWU2VxbzZia2FqbENZRW5wSnh6bnY3aGZibWdtS3dldWV2M0plYTR2WFdDNmpSM1U2eEdWNzhfY2l3blIzYW9CX3o2SW1R?oc=5) <sub>联合早报</sub>
- 📰 2026-12-06 [Musk Is “99% Confident” FSD Will Work Everywhere on Earth. China Just Gave Only a Partial Nod](https://news.google.com/rss/articles/CBMitgFBVV95cUxPOGlJQTV4eGJ5b251X2FjLXR2TkJRazZqUmQ5azVBTzVBSjFyMUpNN1hRZ0N4UkRlOE5lbm4zaFYyQ0FWS2traC1VWjFDQ1hNUEZicmI3ZFhsVGV6TThGeWN3VWt5NE5MYzR3YUNHUVV6cmJIRGljRF9jalNqRFBiaFNBRTZaRGJMSjVRZExwT1A5aGZnNU1za0IxdHZXa1NzUUN6cjZnWF9tMGM4T0pZNlB1OWFBZw?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-06 [13.98万起的小鹏MONA L05对比零跑C11、深蓝S07，2026大五座SUV选谁更合适？+FAQ](https://news.google.com/rss/articles/CBMidEFVX3lxTFBsVDZoM21WNmp3ZWY3LURLbHktZXNkQlVUbXF6ckd0U1VSTWhOc1FJY2R2M0t0TU1Hc1hfUWRHZXNELTMta1FZaTd4aUowbWM4U3psRmxWeHRwN3dqamZJVlBHSWNnMjRfbXRGQzZ3Q0Fyb2kw?oc=5) <sub>新浪汽车</sub>
- 📰 2026-12-06 [不止国内走量，L03要做年轻人的全球SUV](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9XeXZJeGZsbk1lYU9FRXh3YUQ0c3VpRGNWajgwcWtLWWlqQzJPNHBaZGVCOWpBTmpaOEZVTzJ2T3U3X3BCWHplZnA1M195M0R3MW1WT3AzUk1aNmc?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Li Auto</b> (169)</summary>

- 📰 2026-12-05 [3款大五座SUV座椅放平横评：小鹏MONA L05、荣威家越07、理想i6谁更适合当床车+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE5QdmZ2NnUwbnIzSjh2UkRrRmhLVUFOdEJybmN1ckQ0UTU0ZHhCemt6c1o0MGs5aUhsTGNyeWFILW9weEhpTHFESUo2aTMzOGxaQ0s1TlN1dWtLLTVOTEtZMjBNa0djeVkxQjJHeTVpZk51dw?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [理想MEGA 2025新款值得买吗？3个维度说清55万级纯电MPV怎么选+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9hRjhBS3piQ1YwR2kxRVctaTVkZUhxN1ZTeHVMYUI2bmRCbUI4SnUzSEtfS2lJcnBLNjVHMEFhRVpUTlJlY29MZXhuVXJqcmtFOXllZFdjakFwbjlIalUw?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [理想L6 Pro智驾值得买吗？3个维度说清城区NOA脱胎换骨+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1OenRIMWhJemFQXzdaYkxDMjNEc0hSTkNoLTdGeWlrdnNOUlNfaXhDV2U5Rk9QeklHcEs0RUtZVkRWN1JsWF9hV2pxaG0wM2E4NUxuNlBkTUpRTHdWcUJV?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [理想L6 Ultra 24.98万值吗？三组硬核数据说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1rTHpmUGNqZ0NhMzBaV0p1STJzMjhQaEtkMlVXdXZXaWZpMEZJeElzZnUyMEJpT2ItSDNPUzJTRmdzUWdsVlR5WDNmZUZKNThWc2RlMC1HSmVRUFBNbHZV?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [Tesla rolls out assisted-driving upgrade in China in regulatory breakthrough, China News](https://news.google.com/rss/articles/CBMiogFBVV95cUxQMDJWOXFzYnNPbks2WEkwNHRfRHpkQWxFQ1EtSWVIcnFHTzVQaFpUWDNhTWw3WFEzaTNJcTNTNEtQbXc2TkZEN2sxUndoTHpHYmFDclhaVm84UmZSU2c3STFHU19IRFZHTUJ0a1duX25JUnE4R2QzandtbTRLQjAweDlSZ2lkS3BBSzNFdlhDZXpxTWgwX0dqYmhmZ0cybEZCbVE?oc=5) <sub>AsiaOne.com</sub>

</details>

<details><summary><b>NIO</b> (230)</summary>

- 📰 2026-12-06 [CATL, BYD lead ex-China EV battery market as Chinese suppliers' share jumps to 57.1% in January-October](https://news.google.com/rss/articles/CBMihAFBVV95cUxPSkY2S0tTWnc4X2pyaWQwQWNxV09YTFFVcDMwWWtjVThfT24zdWEtcUYwRmhFbDA2RGctT3lsenZ2X3JfRXdrSWJxUGhQZUd1SGxsMTNZVTFOeXc0QnNlTVc5UG40b1NYMTkzMlNIQTZoQVhQRXM4M0lIVm1vQ05XMENFOGQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-06 [【视频】蔚来ES6 2022款 100kWh 运动版](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1Uc0t0eTc2Mkh2S1c0ejNzUlZJVno2OVAweV9DNVNmZVpUd19FYUJSVVFkUjZ0eDgyTWF5amJJdzltU3pFSXhnWkZtSDRJR1EwRFBUMWFEWlRyUUk?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-06 [蔚来ES9值得买吗？52.8万到62.8万，3个维度说清谁该冲+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFAxOE85RWlaSnpxZk9OT1R6bFk3SjdSQ0lINnA4T0pnX1lxZTlJQjVxenJLbmhLQ09kM1dXdTZySXpQbE5mN2NwNlJMaEdfS3BSdXpUT2pWaFdTdTB2c2dF?oc=5) <sub>新浪网</sub>
- 📰 2026-12-06 [【视频】新到21年蔚来ES6 75度租电一手8.9万公里](https://news.google.com/rss/articles/CBMia0FVX3lxTE5aQ3pqWVhsWmhaa291V0JZRC1Wdl9jSTM4YmRXQ1FsTXIwTkZzU1pLWWZ5TEJHQVpzRnhIVVJDMW5xRmZnVHIxTjc0S0llVkhaWE1EdnhtdnYwUDV3bnlDZTRybXM4RUN3a1Vv?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-06 [【视频】蔚来ET5T 2024款 75 kWh Touring 租电](https://news.google.com/rss/articles/CBMia0FVX3lxTE5Nc2c4T0lieWZwSERhd0t5cTBidmhfMzF2MHN3VGM5VnB1WEVpeXBFYkZWN0pQUnF4Y1VmVGUwUUNrQlhFbWhBRFFpOHhHMkZrMkRZRWdrM0ROeFpvVU9wZ1o4RzJfYXV0NGpr?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Huawei</b> (327)</summary>

- 📰 2026-12-06 [CATL, BYD lead ex-China EV battery market as Chinese suppliers' share jumps to 57.1% in January-October](https://news.google.com/rss/articles/CBMihAFBVV95cUxPSkY2S0tTWnc4X2pyaWQwQWNxV09YTFFVcDMwWWtjVThfT24zdWEtcUYwRmhFbDA2RGctT3lsenZ2X3JfRXdrSWJxUGhQZUd1SGxsMTNZVTFOeXc0QnNlTVc5UG40b1NYMTkzMlNIQTZoQVhQRXM4M0lIVm1vQ05XMENFOGQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-06 [华境5座SUV值得买吗？20万级唯一华为乾崑大五座，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMidEFVX3lxTE1ibGQ1WWJHbWg1YTJETVZDNGE0TzJHNVMwS1BSRWFnb0gzeTY0Q3JpNlhvWXRnYWJpOWFiUnpnRmhVM1RRMTFKTEJSeklHdmhiN29XUW1nNWxYbXN2RkhWWWI0R0c3X1hNRTgteDFMdEl4Sk1u?oc=5) <sub>新浪汽车</sub>
- 📰 2026-12-06 [岚图FREE+智驾值得买吗？3个维度拆解华为乾崑ADS真实实力+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9mcU1MbklKd2NEWkgxV1djSGhUcVBEd2hQNXU4bWZudDJscVA0RUQ2VU8tQnBaRGFjTW8zb3lwYnJHOU4yUWI3ekM2dHNUcG9CV2syVjN4YVh6SUFncFZJ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-06 [捷途旅行者7对比3款硬派方盒：猎鹰500与华为乾崑ADS 5上车，15万级智驾SUV怎么挑？+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5iZmhiNUVWdnVnWk0yQmlIdUc2RWZtNWhwcDN5SW5aeTRDQ051ZEdldHF6aWpxZ1cybzFVRy14ckpyOEtLN3VsZjRCTU4wZnZraWJITDAxM0J6VERKNnZz?oc=5) <sub>新浪网</sub>
- 📰 2026-12-06 [【视频】华为智驾门槛再降？岚图知音不到20万带乾崑ADS](https://news.google.com/rss/articles/CBMia0FVX3lxTE03SzNaaFUtTXQ4akxsUE9KRG1fc2xXZWNCTWtTS3lyVDJ1U3dGWGFNNXJTOXVWM3hXUkQ5cU4xSEtlUkhFSWRTcHFIMzhwWUM4Y1pxZUNUajdVNVREcWhpS1Bwb19uTmNBaTFB?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Baidu Apollo</b> (31)</summary>

- 📰 2026-12-05 [全球L4自动驾驶行业深度：技术路线、产业链、商业化进展及相关公司解析](https://news.google.com/rss/articles/CBMia0FVX3lxTE1PakJHbFNLNnZ4YmxsQTFjajFOR0U0d2RhTTJFQzFCdTlONHkyZzRQSnBVNVF2aWpqa1FfTXZKUEFNSVhiVlNXQWtjeGJYMHFaS1U0bGtwVEh4QW10M1ZlbmJEX0lSWmxjYWpN?oc=5) <sub>财富号</sub>
- 📰 2026-12-04 [AI该不该抢人饭碗？李斌替司机喊停，雷军让机器人进厂连干8小时](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1hU3hrNkVCb2tISjFtZnNtRWpxZFBFdTlBWWxySXR1cTlJVEIzcEtueFhiV2k3cGxSRm1qYTI0cnlyUVktR01ob3N1czRkejR3LXBBMTZiVi1tRmM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-04 [奔驰、标致、雷诺等，密集赶来武汉！有品牌16个月至少来了13趟寻求合作，“放在30年前没人敢想”](https://news.google.com/rss/articles/CBMicEFVX3lxTFBac19uX2phazhkd1hrZXM5YVVKclU2WnNPMzhidFJxdGNsa3VfeUJJZ29fZ29OZXd4bXltNlJzOTk2UV9vdDNnU3JYRS1fRXBjamhlZUt1dDlsTC1vUTJiOHZxdG00Y2hkdEhqUkVwM3Y?oc=5) <sub>新浪网</sub>
- 📰 2026-12-03 [Uber & Motional Launch Las Vegas Autonomous Rides: A New Milestone](https://news.google.com/rss/articles/CBMi4gFBVV95cUxQSmRrZV84eEt5UmdXcXd5ZE0wODhDZW1ld3hMS3MtWnFKZUpZMi1sTkQ5djV2ajJIQ2ZQWUZTZXJaRnJjWHBBcGRvNV9wSGk0Yzl2Rk5CZUc5WFYyclVRX0lxdktRWVJLZURFNFY2MXNoaDdGamtQU2swdE9uSGdjZkpVU0p5aS1FS01TX0pXNmJjRTBVSGhIVUZuMFVHT2t6Ny1ST3NoNy0tNU9vektVS1BiYVVGNHlNZGFLRXA5U1AyanZFV2VsVVJJNXlsNk5RZXlxOWFtLVBYZlV1dE5ZeWxn?oc=5) <sub>The Globe and Mail</sub>
- 📰 2026-12-03 [China’s robotaxi push puts its business models to a new test](https://news.google.com/rss/articles/CBMilwFBVV95cUxPcHpSOURsSUFDLWw2aGd1emIxWHJIaUd3T3JWa3hYcEYzZ2p1UlRvUDh4UGpXM0p5SFhoc3pNNXZfUGRkYkg1SmtRSzhvbW9ZSy03TnBYRFlpLXliakpvWW9BNnVtYXQ4c29IQllONDc2bldNeVFEZVZaRHRJWlI0bmFUdlRBRjhkbFVKazZmUHlOTjdYRlRR?oc=5) <sub>TechNode</sub>

</details>

<details><summary><b>Pony.ai</b> (138)</summary>

- 📰 2026-12-06 [Seoul Mayor Oh Se-hoon Tours China's Tech Hub, Rides Driverless Taxi and Greets Robots](https://news.google.com/rss/articles/CBMibkFVX3lxTE5sTXgxZ05QVTJtS2lFN2Y3WTRVc0tDNWlRMlNtU1hrUk1MRTlhMnVKd3dKZ2NwcjlVcHN3bWRKTUtsOXp0elN2OGtxS2lNeW1hQzNub2VTUHBXcUVETWw1WUIyRk5RdFpqR2ltV3Vn?oc=5) <sub>news.sbs.co.kr</sub>
- 📰 2026-12-06 [加州5:0全票放行机场自动驾驶：美国监管提速](https://news.google.com/rss/articles/CBMigwFBVV95cUxPY2FXOWE3ZURGOWd5RUZlTnJKZnczeDk5VXNGcEdmSGROcXZQd2U4Wi0xNFJoZFYtVXY3NDJGZFZWV19VTGF0VVBINW9CeDhJc0U3TVg2MXdQMFQ1YXlFR2JYTHJGeTdDTmFPanIyWHFFTGEyUHRVenNvY3NoSTd1NUpYVQ?oc=5) <sub>微博</sub>
- 📰 2026-12-06 [吴世勋：“2028年将在汉江试运行旅游用途UAM” : 政治 : 财经日报](https://news.google.com/rss/articles/CBMiYkFVX3lxTFBTRnNhX0NjQWh3MmxkUWRYVUdpSjdsdzV5R1o0UDFVbGZOUk9oQV9DTVd5Nl8zdGlxX3RtX3lBbDI4dzhaYnZxTV9YQ1J0R3hUS2dvbHM4TFdacDc4bWY1T1h3?oc=5) <sub>재경일보</sub>
- 📰 2026-12-05 [运营面积追平Waymo与特斯拉，Robotaxi在广州跑1000平方公里到底有多难？](https://news.google.com/rss/articles/CBMijAFBVV95cUxOQ0xqTUtWeS1OcnpZbEp2YUdQdUt5WFBwRzFETjFlMk9QQmUybTJPZEVvZWs2bUZocEFkZldpNGRiT0hEZmw1MWJ6WVhielN3M3VFaG5CSG91bTVXRzBveW1KQ1piZlc2YnNWdkJhZmtvMHdWNmVIaFdCdV9JUktudVllMk12U1dZNTRIaw?oc=5) <sub>Sohu</sub>
- 📰 2026-12-05 [Chinese self-driving taxi companies are increasing their fleet size:](https://news.google.com/rss/articles/CBMiiwFBVV95cUxOeGQtVnhscVJEMExjQ2JnM01LR0VfaXV5cXBtTGhOblFFZ3hSU0YzQ2t5aDRSUENyMW8zbUFYYUJ5dXI3blhpdkhZR0VpNmtNdW84eE0xb0ZITGtQcmhLVjVMMVZwcTQxLTl5NF96amo3MGh2UXVFME4tRXFRY3M2cWFxVncxUmtzQ0lv?oc=5) <sub>Vietnam.vn</sub>

</details>

<details><summary><b>WeRide</b> (156)</summary>

- 📰 2026-12-06 [Tesla FSD China: RMB 64,000 Price, Cheaper Tier Gone](https://news.google.com/rss/articles/CBMihwFBVV95cUxPa1lnWXpnZEc3dmVrd29nSFpNbTFwVkFjUEVIdHRwdmZaTUk1cENNd290Sm9oUlRzeElyX1owZHN4bm41RzZHdy0wbm5xbG1sUHJUSjlzMzRUUjV2aHg0MnZadVM3emY4ZUZGRUQxVE9tRzI0bHg5RVU1S2J6bWdvZmY4T3VNY28?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-06 [Chinese regions roll out policies to accelerate advanced autonomous driving](https://news.google.com/rss/articles/CBMisgFBVV95cUxPY2dPeHFHU1d2U1ExMTg2SjFCSVFEbXpJYnZCMXhzWlM2WEpSamFpV3lFTWY1MWZJcXMzRm9vZjJ0MlY4RjZLV0ZsdFh3enhnckUxTTRyQjgzbk9FWW1GZk55N0FxbVpoY250cGZWU2VxbzZia2FqbENZRW5wSnh6bnY3aGZibWdtS3dldWV2M0plYTR2WFdDNmpSM1U2eEdWNzhfY2l3blIzYW9CX3o2SW1R?oc=5) <sub>联合早报</sub>
- 📰 2026-12-06 [文远知行CEO韩旭2025年薪酬9314.3万元 2024年更高达2.679亿](https://news.google.com/rss/articles/CBMieEFVX3lxTFBIWmVIRGUxS1RUWl9nSm9aM2NJb1N5bU8wR3NKV1g1VWlxaHNZOVpCLTItc0dlNGlWdXFaYXhBc3paWE5YYXBOdFBrbkpoZGdWNXdvNHBiYjBQMWk0LXR3dGdfNktzeWFpWWNpeWNreE5JaGxKdE5CdQ?oc=5) <sub>新浪财经</sub>
- 📰 2026-12-06 [多地发布智能汽车新政 加码L3、L4级自动驾驶](https://news.google.com/rss/articles/CBMiiAFBVV95cUxONm9GMnJVcmpQWW1yZ2NvMVpGaWl4V2VTMkpiS1hwcEZxZVlQSGQ4ZHN3RGp6U2JTWmFTX1k0emhVRlYxOTRRTEpiRFZ2T0dmVmFuYk5fcGZNQ0pHcXl5dVhyZzhBNFRKVlRINTNnTkhMbER3NTNINE1Ud3hLNVZkLXpzeVFkYWQy?oc=5) <sub>Sohu</sub>
- 📰 2026-12-06 [稳是稳，但是这也开得太慢了！2 分钟解读埃安 N60 智驾表现 #42mark##埃安# ​](https://news.google.com/rss/articles/CBMigAFBVV95cUxPRTZfQjVKQUY0a1I2MFBsOGtFLS1Tbkg4RmdOWGdkR3BwM0o3cmotR2I3RXhqcTdBRkJjT1RhRTZsUEF3aFZ5ZVM3N0JBMXZ2TXdtZUdQdVlJdTFpcW1pdnNQc3VJUUp5WmhGMGJnOXNtSFMtOEh2UzVfLTVUaUNIdg?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Horizon Robotics</b> (123)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 💻 2026-11-22 [HorizonRobotics/holobrain-0.5-homepage](https://github.com/HorizonRobotics/holobrain-0.5-homepage) <sub>GitHub</sub>
- 📰 2026-12-06 [MG4 530智趣版智驾到底值不值？5000元差价3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1UYzJ1QTBqQVYyeVBZZnFOMjJveUZTMFpSakluMTlNdjQ5TWQweTB4ang0NnhwQnR0Y21paEwtVWZIRVR4RXlVWS1xb2xGSXROU0JnVm5OYjZfbWR2aExN?oc=5) <sub>新浪网</sub>
- 📰 2026-12-06 [方盒子四车智驾横评：从高速领航到城区NCA，谁把日常通勤接住了](https://news.google.com/rss/articles/CBMiX0FVX3lxTE42TWZ6eGFiTmVpZ2J1bGg3S1puSzRVSjlCSDhidnpMQ0g4cFF0REttNGFGMFNNczJfOXFiNGdYeEYxelBBZWRHd0YzdXRJZzBoam5hd1Q2cjBoQ19icVJN?oc=5) <sub>新浪网</sub>
- 📰 2026-12-06 [方盒子智驾横评：旅行者7、猛龙、V23、G318谁把高速NOA与城区NCA做透了？](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBMNzJBQ3ZoT2N1TWdxY092dmMybEFPSXZzM2Z6VjVMc1hLcDZ3NEh1QWdQdWEzd2w3T2lwdWgxYmZsb3RjclJwcDZHdEV1R1dZMnNQUGxLUllNNVl6bDVz?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (16)</summary>

- 📰 2026-12-04 [DeepRoute.ai Forecasts Driverless Vehicles Within Three Years](https://news.google.com/rss/articles/CBMimAFBVV95cUxPenRQV0l6VHYxa2RfVWVkY29OTjJhX05tN2tYNnUtbkdCM2piNk9jSklILTRhVjN4MUxtWXhHX2JEY05PVGR6MXJsMEhsMWlSbDB0Umgxc3FGV21icmM3VjBhd0wyUDdaYWM1VDh1Y3FIc0lyNkd6cmV4aTlzMzZZbnhCcUZ6bWFwQ1lFYjMwdG5pTFAtZ3NjSA?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-04 [城区NOA渗透率23%，智能汽车跨过分水岭](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNSHJoRUg3bl9TdHVna1RSWGNlSFZRdV9kS2hnN3Y2eHpTWWxoc3U3LVZBclVKaThMa0JSNFloWnUxWkVLTkxSSjdaZDVjbDhwcGg3VE1zQkZDMXFYTVk0dnduempSWkpPdGF5MXYzdjA3dU1sQzZITjh4VlNCcWk0cEJSSHN4NU5J?oc=5) <sub>Sohu</sub>
- 📰 2026-12-04 [Autonomous vehicles at scale will come within three years, says VP of Chinese robotaxi firm DeepRoute.ai](https://news.google.com/rss/articles/CBMiigFBVV95cUxPRml5STBpZ0RHdkpsVWUwZm1vOUNHbnQ1bEFCb05XY2dwN3drbHZ3OHdaT3NtWV9EUnA1Rm9xQkJ1NVFDbkItYmFEa0RHRG55Q2RRcWJNdXRNZm1SSFU0RVI1dHFvblB4aWNJTU8yXzVoQ196MVRjeWhEcXVMQkhINU9YOEMxdjJycWc?oc=5) <sub>Fortune</sub>
- 📰 2026-11-30 [高阶智驾的下一场仗，在15万元以内](https://news.google.com/rss/articles/CBMifkFVX3lxTE03MGVsNFM4WWJhTGlxOTN3WWYtbXduU2FwdEJzUmFETzFyOWQ2TWdRT0w4ZWlVOGtUM1NpYXBPc0NVMzdpV19UZ1ozU2dSWXNiNUJiYzBMMUlJQURnNU5NYnVtaHdFUHAzWm5WUDdMU2tzWnpQdVJ6TUdZTUtxdw?oc=5) <sub>车行杭州</sub>
- 📰 2026-11-30 [【视频】算清三笔账，奥迪E7X和特斯拉Model YL到底买谁？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1XUU04YTBWc0tvMWRWQ0NTRUVXcWdLT2xJRzYwejBPN1Juc1ZDMk8wdWdGVXRoOW5OUmlrNUt4bzZ3RUdoWHlXUlBVQWJZRUZqSGoxNlVPVWdnLVU?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (18)</summary>

- 📰 2026-12-05 [Hamburg autonomous electric shuttle trials start in 2027](https://news.google.com/rss/articles/CBMivgFBVV95cUxPdFZ0cllvMFl0QVdqZmRRandxdno4ZFAybkJCNW1CQlc4akxlVkdRNTVyZk5aLWctTk9UVVZwa2p2VHpkaHd6enFENUtXN0ZuOXM4ZTJ4UFBLTWFKYkppVV9RYWJIcXBfb2tnRENOU1NpRG5Ma2dWVHRBQmx5UGtXUkFxVG5FX1lJNXhaUElxM3h5WTRjMlQ3REl1OTFpNlZrUlBJZFVVdno3dFB6b2dndEM4OU9jTjBLRnh6XzhR?oc=5) <sub>KarloBag.eu</sub>
- 📰 2026-12-03 [Ford's $28K Fathom to feature new, in-house built hands-free driving system](https://news.google.com/rss/articles/CBMi0gFBVV95cUxOT3c4Rnh5SVhlM3NIZzhKa3lvTGF0VEdyX0Z1b25hVlUzZG1EU1pnWm5CYUMtUTNHeTVKU1llSmlyUWEwb0J5aWRFaHNadExCcXBQamIyVHZyU1VtWTNDMkNOUmN5SU9TWWxwREFrUzV6Vm9qYTJGZjVYelpwY3RMWW9aM2lNVEt2WVBtTHFOa3dIRDhOQUI3akZJbC1VX1RVUXh2RE1PZlRjbjFIbjItMjhZS0ktc0ZfNXhveS0zN3lXSV9pc1JKdmk1VkJJV3Vma2c?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-02 [AMD Soars 9% on Multiyear Waymo Chip Deal in One of Physical AI’s “Most Transformative Applications”](https://news.google.com/rss/articles/CBMivwFBVV95cUxOTmFpVGswTWhJLXZaZmc2bklvOG9SRTljaE90c1BDMnNQbFk1QnIwblZWM0RDWU1uQWd4R2Iza0wxbDIzckdxdnA5XzRoXzMydjlCNURDSThCX3ozU2RzUmpWOG5Wd1NVR2RyMEx6enBBV1BqU1NfNC14akN5blZCemwxR2RCMzBnREhVR2VoUkVyeGhqalFtejBhRW1LRm5MWUNfOVpoa2s1R3owdGthSHU1SlFXWGpxQ3JrbmdkNA?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-01 [Waymo Taps AMD Chips to Power Its Autonomous Driving System](https://news.google.com/rss/articles/CBMirwFBVV95cUxQX09iUUdEV256cl9FRndXZjlsZzk4UGxQRWpSU3BjYkUybC16R1JxYVhVQVZMM0NmR2JhWVhYWHhQblNlaDBmcGE5dHFlY240UFhlZGQtZjRUOTFmZ1FrcTgxeUljdFhBdkNQdENiS3BhTFNvRndTWUZIZzRreko5dnFWZ1lzenRaWHU5QWxiWnVlYkRyaGItbXVfLU91NXBaNDBaZ0NrRE14bnUyakJz?oc=5) <sub>Bloomberg.com</sub>
- 📰 2026-12-01 [AMD's Waymo Deal Is Bigger Than It Looks](https://news.google.com/rss/articles/CBMiwgFBVV95cUxPMzc2bHVVTnFOTzNCUEc1RXVLYnpxOFI4YVg0ZnVPdkhtcVRRbTJubUJkWU15QmlEZjZtMzdtOUo4aHNHQmtaVFpyeV9Gd2pqMmxCc2hUTnVFRjYwX0dKZUZkU0VLYzBfUFlPNjhJYTNkYTNOYjhidXdSWHlYbF9jTTJMTFdWMGtocnBRMXlydkUtdkh2R0xEbF8wSzN4UlRBN1JpQmRSd200aHYtaFA3YThqLXEwb2dIRWlwdWhseWxFQQ?oc=5) <sub>The Globe and Mail</sub>

</details>

<details><summary><b>Aurora</b> (29)</summary>

- 📰 2026-12-05 [Samsara adds autonomous trucks to its safety and ELD tools](https://news.google.com/rss/articles/CBMicEFVX3lxTE1tSEN0WVJiTTlhM2RCajFVTGduQmVDa1lCTmpIUjVtZjd0cEtRVkhFNjNWQ2tCdXl0TWRCWXpWaHd3REVTeURBcGtvOWRPeDVVbXU3RTVWSVNMYlhKeWhBQVdkanVPZXI1NXJMTk5rUHY?oc=5) <sub>FreightWaves</sub>
- 📰 2026-12-05 [Samsara Extends Safety and ELD Tools to Driverless Trucks](https://news.google.com/rss/articles/CBMiogFBVV95cUxNWkx4VlVOODBwRlI3R0JQdmI1YU45S283TW9Wc2xsTU9XRTZsRkcxY0F6MFhLQUphNXNCeTZQdFh3SWM1Z2k3SVFkN3RZVHVCaVVVX2Z6M3hPeWIzQzAtS0NrR3F3SWswcldYc0Q4T2tYeVpMMjBybEIyWXQwbG9YNFhxbXJTd29UUUlGVGZQVFJTYy02OS1wYk1ENzBFWnZBRWc?oc=5) <sub>Dosya Haber</sub>
- 📰 2026-12-04 [How Is Samsara (IOT) Turning Autonomous Trucks Into A Bigger Fleet Software Play?](https://news.google.com/rss/articles/CBMixgFBVV95cUxPclFXdlhBcllrR0V3Qm9vaXp3U1BnTFRwaGEwWFFqWGJMX3pEMUFONHJZX2hMM1V4Qno3RHJVN2R1ZWpvNkVqdklETlBLS18xZTlyZGRkVnpWbjd5bV9xcDFvbG5zMXBRU185ZWRmdk5lMUpFMDhEWV9sWVk2alZUOFlzcGhEOUY4Y21iV3N5V01Ua2RfbWU3VTlfaGFURHpxMWcwRXV2WG5mNnpya1BEUmtVUENyM2ZIaWZwbDM5emh4NUpZa1HSAcYBQVVfeXFMT3JRV3ZYQXJZa0dFd0Jvb2l6d1NQZ0xUcGhhMFhRalhiTF96RDFBTjRyWV9oTDNVeEJ6N0RyVTdkdWVqbzZFanZJRE5QS0tfMWU5cmRkZFZ6Vm43eW1fcXAxb2xuczFwUVNfOWVkZnZOZTFKRTA4RFlfbFlZNmpWVDhZc3BoRDlGOGNtYldzeVdNVGtkX21lN1U5X2hhVER6cTFnMEV1dlhuZjZ6cmtQRFJrVVBDcjNmSGlmcGwzOXpoeDVKWWtR?oc=5) <sub>Simply Wall St</sub>
- 📰 2026-12-04 [Aurora's truck production delays pushed commerc...](https://news.google.com/rss/articles/CBMihwFBVV95cUxOUWc1NGduR1M1T0Y1UGJUaVhJQnJaRURpc0RLTHFQX0ZES25xdGpaN3hwem9RVl9CWmtYSlBBcS1rSk45MzdTYWJ1ZktIRU42N1ZCRDQ3VXJFZHRrOV9MUUt2bkhyWDdHU2tIR2pZaHBSUDNRWkdDMi1RMDhIWlowQU1JNkt0MDA?oc=5) <sub>Pluang</sub>
- 📰 2026-12-04 [Samsara Extends Fleet Software to Autonomous Trucks](https://news.google.com/rss/articles/CBMiigFBVV95cUxNMGZGLVNKRU5nalJMZFR6SkJQVEVZcy1yVUtJd3RrTVRVNWljWVlmWjdnbUdmYlJFbWRIcEdNZGMwN0hKSUNRNlljYS1ndGNxYVlHbHUwSmJkSTRkR1dydkhmN3p4N2stdnJiWmFUcUJxUjhsdmxQaURlMDNxeG9QUWJlajRzN3ZEVEE?oc=5) <sub>Wisevoter</sub>

</details>

<details><summary><b>Zoox</b> (77)</summary>

- 📰 2026-12-05 [There’s a new way to get around Las Vegas: Zoox via Uber. Next stop? Los Angeles](https://news.google.com/rss/articles/CBMirwFBVV95cUxPMXVQcE5MYXR0alkxOC1RUkI5VG81RXgwVWxEeVlXcU9fRmFNMWFmWU5JZG12VWVCWFFhOWpoWE16UjF5Z21aamdzNWhSdzZxbHhyUkh0YWdWMHZBU2dGQXdSUVg0YWs1NGFhcGEzYUNRdTZpa09HcFZwR0pGbmU3S25zREtfQ29XcHV0eEVFMC11Y2hpWTJTUHZTX3E0XzdxTkRsZnVLR21HRjhIaWU0?oc=5) <sub>The Manual</sub>
- 📰 2026-12-05 [Tesla, Zoox, Waymo get clear path for robotaxi airport pickups in California after CPUC vote](https://news.google.com/rss/articles/CBMiuAFBVV95cUxOZ3ZacVkxQnAzcWxQc3NFZE9FMmozUUdHLVJEUFVfZ2pERS0weGF6a09DRGF0a1JIRnd6RmUxaDIxNnRXU2ZiaHhKT0NUUExCQ3QtYWJxbmhtY1REWTRBbGNlWXVGcDBqekhvUXJ3VXUyVXUydGU0N0tnZ2NxWkNNbUNSeUhMSXJJclcxVjBJYTRFdkpjeGEwRDZTMlUwOFdOckdBZ2RyVnJJR0tzeEVnbHZGakpqY1M0?oc=5) <sub>Teslarati</sub>
- 📰 2026-12-05 [Motional launches its first robotaxi service in Las Vegas with Uber](https://news.google.com/rss/articles/CBMilwFBVV95cUxPX1drbFVZQW5ZeTFWcnBJa3FGSERoaEFELTdMWkExSmpqTjBlSVQxRTBVUDNSRlczNHl1c2xUeC1neFBtTzkxMjF2ZUhyRi1ubmdlYjJfeGtJZlJ5N0NIYjY2dHE3ZlNqYWEwUjJGN2MxMDF5ZnlTMnNKUzJDTnNLZzF2aWx5VDlrNUtaaTJYZmQxNUYycVdr?oc=5) <sub>Las Vegas Sun</sub>
- 📰 2026-12-04 [Zoox learns from robotaxi rivals' growing pains](https://news.google.com/rss/articles/CBMidEFVX3lxTE9zMnRCd3pPalRma2daUE5CWUVBN20zdmUxY3Y0dkVBNUFVekhqWjVmVXJ6V2xHa2dZNVFZRUhkVjlYYVpwUHNmQ3hYQm8tZHBqaFh4d1Bwak00ZUpOSkhVRkJQbmFDa0ktQTFtTldoTXpyZmFX?oc=5) <sub>Axios</sub>
- 📰 2026-12-04 [Uber now offers two driverless robotaxi fleets in Las Vegas without charging riders extra](https://news.google.com/rss/articles/CBMitAFBVV95cUxQbHptSTNyQ2lYZm5PRVVMaGJIODhVeTMtdDN6ZkJySWxwN1FnbC1VZFNMSTdzZW95X25uYng0YVV3UzV2akpra1NOYVBPS05kU1l6MVM2RF9GWFlRb0FVMjV3SnNnNTV4VDd0Sjd6ZjRWRjAtcng3SURPZlJJd0toS29GRFhjVHFjd3A1d054Y3pEZjd6bVFTcTlJVWhLbmRkSkVrM0JrWVNKZUk4UldjakNoWHQ?oc=5) <sub>CryptoSlate</sub>

</details>

<details><summary><b>Motional</b> (84)</summary>

- 📰 2026-12-06 [KAMA: "The decisive factor in the robotaxi race is the 'operational ecosystem'… A Korea-style participation structure must be designed before legislation is finalized"](https://news.google.com/rss/articles/CBMigwFBVV95cUxPM3I4SEhIamRaSkdORFd0YlZzTllCT0JWWTlSTk54RXUtX2hPdDRheHJRVUxnMXl5dUU1MG40b1htTzRHZVlCWEh2eVJhdnBqMUtMZEhPQ3pVdHZTakRBWVZtdUFiclJBUjlVd2RrckhxUGRyaF9JSGtFQmphZ2tkWmY5UQ?oc=5) <sub>스타뉴스</sub>
- 📰 2026-12-06 [Major countries build robotaxi ecosystems as Korea faces calls to act](https://news.google.com/rss/articles/CBMiggFBVV95cUxQZjFiVnU1clNSN3N1dWtDZC1VUG9mcVUzbzRnZ2NrNzBPT1JId1pCOFRZdVRyb1dobzZqeEhvdFVQSnlEMXdHRkMyZzAzeW9IVVpZcTZFQmdhWklPeU9IRERvbkNlM0RiNnNjaW96TlViOEpwSk91LU1MS1I5NUJXanVB0gGWAUFVX3lxTFBobTA1VlNma3VPWWM1RDhONVBfN3hqWDZWUmttMy03RGI0SUVzWVAwUjJvZVdlQmpmbFpGSFdKWHF3TGJGVzQ1dDlRUTRLNFptdEtBWTg5M2JpU2kwaDZITEFiRTIzcE9SVEl6S1Y4V21NejdwNnFDSVVRNDFzMXJSNzEyNzJqbXlMRnpSd1RPR2U1aGxEdw?oc=5) <sub>Chosunbiz</sub>
- 📰 2026-12-06 [Automotive industry: "Robo-taxi adoption requires expanded participation of the domestic industrial ecosystem"](https://news.google.com/rss/articles/CBMicEFVX3lxTE83b1N0T0RfYmdHTkV1Tl9GaGJ2dFljWWotWVVucWFvTXNneFAzc3UyTnhNQi1fbS1QWFZRNlVtRVF2MnZrTlFjQ1czQ2tHMDlFUmlseUtrREJNamEybkEtTnBYNzdaM1VWdmsyN2VOb2I?oc=5) <sub>머니투데이</sub>
- 📰 2026-12-05 [Uber riders can now get a Motional robotaxi with nobody behind the wheel, and at no extra cost](https://news.google.com/rss/articles/CBMiiwFBVV95cUxOR2lPT25DZmttUDBFVEVLS2lwdjZuVHVlaDhZQVdjYkROenktU3N0Y0VaRW5IeUFZWHJob0ZrVHlweU15UGpfTnVXNk1YYkdJOE55b1JhR2Y3Y1pOMi02eVg0cEloN29DdkNrY2xoWTVLcEN5aWthVjJoSFRJdTZLX2gxWTFTekVHVWY4?oc=5) <sub>The Cool Down</sub>
- 📰 2026-12-05 [Motional Robotaxis Now Fully Driverless on Uber in Las Vegas](https://news.google.com/rss/articles/CBMinwFBVV95cUxOZzFxSDIzZDJTblJhSHdSMTdzNkIxUGR4SGlyOWVvTnBoNUY1Vm82RWlzd1BRTXdma1NwaDZvaUdZdXBRa3pjZXd1WlFwV1JMRkNybnVicTd4eWtyVE1wSUxCdEpfT3JmQjQxZXBtVXl5U1dWbW42NF9aakhpUkY1d2NvTDZKMFFqVDhaNVlnMk5TeHlOTUJQeWRwcFRCRkk?oc=5) <sub>CleanTechnica</sub>

</details>

<details><summary><b>comma.ai</b> (9)</summary>

- 📝 2026-12-05 [balltoss](https://blog.comma.ai/balltoss/) <sub>official blog</sub>
- 📰 2026-12-02 [Teen Hacker Who Cracked iPhone at 17 Changes Tune: AI Has Surpassed Me, Liang Wenfeng Is the Hero of This Era](https://news.google.com/rss/articles/CBMidkFVX3lxTFB5aDBPbnNqMjgwSGxsWnRLM0NZR2Z5RGpXcnpidlk3c0F4YmZEd1hsckpKUkN2LWtGLUtMdmNNcXQ0MFhESDhpUXBpaFZ0OURTQkV5M25MaEpYQTZNTFpLWVdJXzRwamdjX3ZzcGU1RW81eEh5WEE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-01 [George Hotz Says AI Now Beats Him at Code and His Plateau Call Was Wrong](https://news.google.com/rss/articles/CBMiogFBVV95cUxQdmZZU25fRUNCdUFFeUtmaWFaVF80TGtmc1dPYzNZOFBkV1BJRTRFY1J5NFJKQTdNbTRySmFOM2owVDJrQ0dvTTlfUmljYVk3SnczODVkVUFKNFJCcEJYYUZ4bVloeFVMTlNtbjNpdmptM1ZMYnJ0WGZ5YXJodi1EMHJUNm9BUDE3ZWZkbGttRmhteXJmc0RuQi1pZzYzX3drQkE?oc=5) <sub>Startup Fortune</sub>
- 📰 2026-12-01 [George Hotz: AI Models Now Surpass Human Programmers at Micro-Tasks](https://news.google.com/rss/articles/CBMimwFBVV95cUxNb0Q4Qm5nMlpLX3dsRGVQcTZrTk9wbnkyb2pCbWZ1MmdmR3czWGQtQlhLUER5cnRPcnp6ZFRqZDJlYlRRbV9ac01tckp1ZzFuMGZ4d29QRnhHRGJ1U3BFNTBpTTVDc1VqSTRmYjBnWmhkMEgxUnVQcUl5TTFQRWY5N0lCOVhyekdoLXZ5YmRaNUMyZDl0Z0dZV0k2cw?oc=5) <sub>news.lavx.hu</sub>
- 📰 2026-12-01 [geohot Dec 1: Safety, GPUs, and Building AI](https://news.google.com/rss/articles/CBMie0FVX3lxTE9BdmZ1Q0dsT2hjd2VZaGJSRnB1dVB6OWZlaWh3RmZwZExkU0cxaThLb2hwTnl5M2kwYmRXdDdqQzc4bGxBaWFGTmpmT2R6X1d0elItZnJDLU1XeGpkWUZUQnMyNU5pQjUtZGNpY05PS0NXc0tibFJPLWNRRQ?oc=5) <sub>explainx.ai</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
