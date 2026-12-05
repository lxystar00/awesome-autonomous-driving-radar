# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-05 · 1,330 papers tracked · 41 curated.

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
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (13)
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
| [OSWAM: An Effective World Action Model with One-Step Action Generation](https://arxiv.org/abs/2610.35850)<br><sub>Guowen Zhang, Liyi Chen, Xu Hu et al.</sub> | arXiv<br>2026-10<br>📑 4 | [⭐ 26](https://github.com/PolyU-VCLab/OSWAM) | Direct-policy World Action Models (WAM) have demonstrated the benefits of decoupling action generation from explicit future visual prediction for efficient inference in autonomous driving and embodied control |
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

<details><summary><b>Waymo</b> (215)</summary>

- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-05 [As Waymo tests continue in STL, lawmakers and researchers weigh potential benefits and risks for self-driving cars](https://news.google.com/rss/articles/CBMi0AFBVV95cUxQRDJiZUQ0dkY5bTI2WW1DbFp6RnlwbjhRWWtBZFpJQ1Y3UXlydVlWQW45UUZmdzMwdlZVU3JURWhrZXFhNFJLblhVZXoxX3RXeFh5Tk00NERPZWJ4Z0FhckR2dFpWMVlKdU5wVzM4c3Z6dFg5RDdBd3AtczU2Q2x3UWMzUEhvRVZBYXE1emVxZHZzaDRlUmJIU0lnZWtyOFAtYnhmNlQxMnB2LTFXNV9Sb1IwU25JNTVoUmUtY19VOXJXbGQwdGMtS21NYW5vdWpU0gHkAUFVX3lxTE1CcU9oRnYxSE56WlZQbVA5NV9jM1RVOUtaYzhXelFvd2MxVlN5OG13TUVjOXpWa2c0VFY4MkU1MDVhQlNoeUw0UjVZSGhXQ01uRzRmV2s5MTlWRjlPbnNFQ0ZLc0duczNDTTFvMU00SHQ5OWhYQWRwVzVZS3p6UWFPdGxCQ3RNaHphc2Y4XzJrbk9WeXJjaDRoVk9rMEtKOVpuNDl0Wng2UmliWXZDS1FiM3NjWnVvd1BhWWJ3eVZHSlBzU0VPeVZkTUl5RUxoaW5SYnVlUHM3LVhkaC1XMFdpTG1vMQ?oc=5) <sub>KMOV</sub>
- 📰 2026-12-05 [Are self-driving cars the future?](https://news.google.com/rss/articles/CBMihwFBVV95cUxNYU50andCWnNPYV92ZUlELUtpS3V3QVdwb3Z3TnN3V3NBeGhmZkJrRVMzc21QSUpkcHM2bU9GMDV3a1BVVmxDQ2c1NUJzU05nVWVkY25RWmswTldUelJOQVhoMk1CUThUU1ZMM3lrZWYzeDhoRklkeW9TX05YUGdiQnNBeXZpb0E?oc=5) <sub>The Guilfordian</sub>
- 📰 2026-12-04 [AMD and Waymo robotaxi chips: the intended role](https://news.google.com/rss/articles/CBMieEFVX3lxTE1WRnpmbnRqdjJxSE9UQU5xY3VNaVA0TkJueDc0X3ZFVW5IQ0wwUGpkTGh6dGphUDdrMXVDN084Zkt4N01PeXZJcjhvNGx0bWRUT2VWOEpnUERHZ2dFa3hkWXhxSXZiaDVITnZXSWhhTnE0WWhockVCZg?oc=5) <sub>NeoTeo</sub>
- 📰 2026-12-04 [Zoox learns from robotaxi rivals' growing pains](https://news.google.com/rss/articles/CBMidEFVX3lxTE9zMnRCd3pPalRma2daUE5CWUVBN20zdmUxY3Y0dkVBNUFVekhqWjVmVXJ6V2xHa2dZNVFZRUhkVjlYYVpwUHNmQ3hYQm8tZHBqaFh4d1Bwak00ZUpOSkhVRkJQbmFDa0ktQTFtTldoTXpyZmFX?oc=5) <sub>Axios</sub>

</details>

<details><summary><b>Tesla</b> (358)</summary>

- 📰 2026-12-05 [Tesla's Robotaxi expansion in WilCo positively impacts blind teen in Round Rock](https://news.google.com/rss/articles/CBMipwFBVV95cUxOYS1tRUxpU2stSE9CaWNZOVlXMFk3clBrTlVuR0RsUE5QWDRUWjJSMmFzSUxNSnlpeTNQWDh6cHhHSDZ3cDFic0VSMlF6Mzhxb3VlYzNSNVhjbU8tMkRzclpGZi1WN3RlTng1UXlpZGJWSzhGS2JQU0FZTFhCZ0V5TkFQOGdrdGszdVdGNnEtclNpbGxsXzlIT2swNGdDOVFtazlaV3dsRQ?oc=5) <sub>FOX 7 Austin</sub>
- 📰 2026-12-05 [Tesla's Robotaxi geofence expands into north Austin suburbs](https://news.google.com/rss/articles/CBMitAFBVV95cUxPNU5GRk1jQ19ETVl1T21CeW9uRl9JS1JSWllIc3RKNXlzZ2xiai1IZWR5akN5a0xUVXc3SmpBQUkzTHRmU1NOcFdUMkdxdm9kTWk2Z3lHajcxSndKWVoxT2VyZXF0RTVRMWF0NWgtbHUwbmFEQThFb2pJM1FMaTUzTHY0d3E0d0pIMnNaLVZrRW5HLUR0QkRzOW01aEhoMFl6SmhjVGdydk1CQUs3MFBFRmpoalE?oc=5) <sub>Community Impact Newspaper</sub>
- 📰 2026-12-05 [Tesla's ROBOTAXI just added nearly 250 SQUARE MILES to its territory in Austin. That's a 56% jump, taking its service area to roughly 690 square miles, with Round Rock, Cedar Park, Leander and Pflugerville now on the map. It all started with a tiny 20-squar](https://news.google.com/rss/articles/CBMibEFVX3lxTE8wanZfM2xrMnpwY0dKcE1mallTNlRhWDVUbmRRVndjZkxiTndaV3c1V0E1RlZ2aFNaMy1Xak12eVk3ZmVzcC1sOHRJSVctNVVLMHlWWjJpd0VPdHgyQm5aQ3Z1NU9pMlpVaFRqLQ?oc=5) <sub>X</sub>
- 📰 2026-12-05 [Tesla Robotaxi expansion positively impacts blind teen](https://news.google.com/rss/articles/CBMiY0FVX3lxTE41VmlFdW9qMVZNN1AwVS0zSFRRWnEwTVg5NGs5YnNhRG54cmVhN1dST0Y0V1dtTEpVV0N4TThTQWpGWGI0R2ZXSXYxMDRUb290dzFuRGRvVFVVMnRRaEVuRzZwUdIBaEFVX3lxTE1Hdm55al9RS1hqQWR4Tzh4by1URmtJbTlQb1QyNFk4cGU5ZVN3VnhMOVNMbE42R2Npc3pkbTNMRnA4Y1pYbjRaY2xtTUhaREVmYnhpUVAzdmExeV9UWWpoY0ZUc3I4aWlV?oc=5) <sub>FOX 7 Austin</sub>
- 📰 2026-12-05 [Tesla Full Self-Driving (FSD) Officially Launched: Key Realities You Must Know Before Chasing the Hype](https://news.google.com/rss/articles/CBMiU0FVX3lxTE11TTlFcjdHYXhqZkVzWmF1aDZFdVpsdXJSOXlBcnpfa3FSdXpYMHB6eDFfb2c3X28wMGQ3UnJXTzVVaWp4d3FrM2hpSy04UVRUQmxn?oc=5) <sub>36氪</sub>

</details>

<details><summary><b>NVIDIA</b> (219)</summary>

- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 💻 2026-12-03 [NVlabs/alpamayo2-edge-robotics](https://github.com/NVlabs/alpamayo2-edge-robotics) <sub>GitHub</sub>
- 📰 2026-12-05 [Takeaways from Nvidia CEO Huang’s US House testimony](https://news.google.com/rss/articles/CBMilgFBVV95cUxQcGJUTmNqdFV2MEFxb2pIbUhQdjJVWGRHbGdjRERWd2QwY3ZlYl9kMDg1a0NGbjhoREg4OC0zc2xPeXMzdmhrYXM3bnBlT25hMFlUQTFqcVYtV2VONmpha21lRDBuQnZ5aTd2QWZBcXJKT29GUktXbFF6SVNoNDFCNXE1blZMbVlaVDZWTUVyMkUzYWRCekE?oc=5) <sub>93.3 The Drive</sub>
- 📰 2026-12-05 [Nvidia CEO Huang said he did not know or could not recall more than 200 times in private interview](https://news.google.com/rss/articles/CBMiswFBVV95cUxQcndUMi1iRl9XMlMzZ1VUWDNXN0NSTHlidy1pV3AxTGlxbEZtQTFBUUVDVEN6c20xV2tjdGM0OFRVSlhoeFA0c0FnSEdzdjZiY200SDEzN3pwSXZWV3JuWmdiX05lNnQyU2JaSm5BTkNDQmRrc1ZWc3k3OVVWd0EwVGtLNmVrT3NjSVRKZ0s2WUF1aVNVZUJlZHdDQl9zb0VrMTJTaXl0dkpVZHlYOHBWUnBqZw?oc=5) <sub>Audacy</sub>
- 📰 2026-12-05 [Jensen Huang left many questions unanswered when lawmakers queried Nvidia CEO](https://news.google.com/rss/articles/CBMirwFBVV95cUxOUUR6LWUyUWdiOE5oem1teTBoazNOSXUteHJUNThCSzZ6VDZBaUlDTWZMdXVEZ19ySjl0eFpDWkFwQmlFR3BHMEM2blRiMDBFeXNEWnl5SFdYZjZ2S1VDa1J6bW9sWlNuOVA0Y3laOUVhR0lBRzl3Yk0tU3EtM1QzMUVxWHFsc3U5MVlEZEFaUHctZmFzTU1pdkowSlV3ZF9SUW5JMldFendtUVZKSng0?oc=5) <sub>93.3 The Drive</sub>

</details>

<details><summary><b>Wayve</b> (18)</summary>

- 📰 2026-12-04 [Spain’s autonomous-car tests: reported totals and DGT rules](https://news.google.com/rss/articles/CBMiiwFBVV95cUxOcTVEblVsSjcxaGo5RlUtSmV3enhyUmU1bjBOS2tZSlJRNVJPY0ppNzdHSWQ5WlgwMUpDUFZzYzdKT1BSVXRSU1RkVXAzVGhITEtuU2tqZGtSMi1Ba3U2VDdVTm1abmFGcW1nb3NmNkFoUkhGQnRxVHdGeHhWaFpZeTg4NGpPYktaNC1v?oc=5) <sub>NeoTeo</sub>
- 📰 2026-12-03 [Richard Coates: The ‘science-fact’ of self driving cars can also drive growth](https://news.google.com/rss/articles/CBMitgFBVV95cUxNTEdZQURURmdBdjRJUkY4Rl9ja2tuX1J2ZzR1WGZRWl9RaG5lOGpkbDBEanRaUFI0bFNtZFNuV044V2QxVVNrZUVJcHM3Rks1aXVkSmh0WWJZUzJEV3J3QzZCdVduZDZ2ZS1POHVHbXJaQzVVdkpnSEJoM3dFNGtMZmJOSU5kcEVmcllDZGdUb2dGNmRycEM4NFNRSGNZWm9Ic1VLN2NsSmpfZzllWVRwdHZNUFFXUQ?oc=5) <sub>Conservative Home</sub>
- 📰 2026-12-03 [Driverless cars could help with rural mobility](https://news.google.com/rss/articles/CBMioAFBVV95cUxObTEtZkhiOXRvazhPeVM5eVBtUnFQRXRzMGxMQVRmV05DQlY0eDlBN0xYZUVDcTI5VHpHNlhSVDRLSjNaUnpNSmQwWkFlUG5heFRnMjd1Y0wwd244ODI3S0IxWFlqTE9ISXpESGc5TVJDcUcxOWVYaVhLTWdEMUZ6Z1k4VWFscW5pd0JIZDNMSkhUSHFvYlUxNmRwRXpsWkFE?oc=5) <sub>westernpeople.ie</sub>
- 📰 2026-12-02 [Uber Adds Fully Driverless Motional IONIQ 5 Rides in Las Vegas](https://news.google.com/rss/articles/CBMif0FVX3lxTFBXbHJNTGQ0YXpCdmp1eEs3V2F6UTQzUHhhbHY3Z0lWbVF6UTg3aWJUdEtIa2JuWktDZVFDVmt0c1ZPbGZJVGt4RTczNFZkcUZYMVRLMTlmaHhGTEE4MWt6b1JLNVdMQ3dtVTBJRV9zSlN3RGdkOTBGZGhjR1NPY1U?oc=5) <sub>Technobezz</sub>
- 📰 2026-12-02 [Motional Driverless Vegas Uber: How Matching Works](https://news.google.com/rss/articles/CBMifkFVX3lxTE1YOE9SVFJYaWxYTWsxQ1ZYVnRLVi04TEtOdDJLNDJrbWlYZTBlTThxWXN6RXdaQlFfNmhEWUU3M0NiRkg1NjY5MUZHYjZCR0J0N3dFbVowVHhoUFRaWXZfaGJjQ3NqTFNuN3phUXhIeVNuXzA3aHdDUnAyeEhsdw?oc=5) <sub>explainx.ai</sub>

</details>

<details><summary><b>Momenta</b> (151)</summary>

- 📰 2026-12-05 [【视频】插混中型SUV价格屠夫？实拍日产NX7](https://news.google.com/rss/articles/CBMia0FVX3lxTE5DdU45TTNoNndmS3BqQ1RWS1N6dlN0b1hHTmdiQlZSbnN1Rmh6cmhrNWc2Y1dlZkwxRF9RY2xTRWYzNnc1bXVtTy1HS2wtWlg2RTIzY25pTW5OdW9VWmVfMVhfdUFaQUFmUHJB?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-04 [Momenta secures autonomous driving road testing permit in Changsha](https://news.google.com/rss/articles/CBMixgFBVV95cUxQaVk0clk0X2ZLNXlmajFmX3NKcDlHcWwxR3c5blFRWk1Ob3lvem0tNTdESE53anYyT0U5cE9vV00wa3VRaFkxNFhBY3d0bXhLMnREdkxRcm9mTUpzREcyM1ZsWndhQ1FBWXBraEJvTzJ4MzU4TlVQNEdUSEczeWFDUE9oNU5IT01Sckg5b041cGFKWkxPTlBlU2FjTmszendheE5SZEdhVi1hOUtjdGJMRE1LcUFtUjFlQVdicy00dm5RcE8xZHc?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-04 [Gasgoo Daily: NEV wholesale hits 1.85M in Nov, NIO ET5T sets Dec 19 debut, Momenta Robotaxi reaches 7 cities](https://news.google.com/rss/articles/CBMi-gFBVV95cUxPTFBBcGVFSlg0WDF0VVNaWl9iR1VUaks4d1ZQd0pJRlRITjJDTjdCNFlSOWxUZ3h4T3JUUTV4TUpaYjcwSG1nS0FOWERZRFEzc1NTb1I5Vm1wRTFPcXdqWGtsbHJGckt4VkRUUzhydnVZdGFyQnE1Q2xLcGdyY2o4cGtaWWZZRVlUc3ZZZmo4b24zcHBHVEtDWkp4SHNCSFdTc2JBR05VNzE5bGJRM3hfZ1JfR2ZDdmxZNFlLTHZzUnBSdnduSFRjUVZiMl9xRlhpZ1dwR1NEZTkwaElHQVZQdDBsR1ZtZWUyZlhObnlwWEdtNS1DRzVFblVB?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-04 [Momenta Secures License in Changsha, Robotaxi Testing Business Expands to Seven Cities](https://news.google.com/rss/articles/CBMi4AFBVV95cUxQSWlWX3l1OE9OQl9GSGhjLWFHRkJ6bGpvUnV6YXBxTzNjc3I2MjB4aEJwMHJSM25NcmlHRmd4SjVYM0VHT1lHTWpFXzhJM01sb3p1SnJQLTE5YXdmMm9TYzlfTU1pNlIySng2ZWQ1dlp1U0I5dlZRd0dpWFFpb3dEb24tUVVaU3VwNktueVRkb0JQT21XMTBUOTdoWmEtdUxaenJoQ1FpWEpfMXBCcTBIRjFhbnFyWDFQWTI2ZV9QVWthaTRhc0hTcEM5MkNBWnBOZnZCZTBldHhnU0Nfci02Tg?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-04 [MOMENTA-W Obtains Autonomous Vehicle Test License in Changsha](https://news.google.com/rss/articles/CBMifEFVX3lxTE1zdlJwdXpYTm4xbzBIMFppbUZvc2dUN0FENElzYVI0TGxCRjF5a3pWNFVNdC1KZXRiNVFkX1YtckVCSHBVbkQ3NDdwakFmOWRWTjlfU2Y3RHhFelVBQTVmLV9vT09ZdVFtX2dDSzdZYXJBZG4tV01SanNVTGU?oc=5) <sub>AAstocks</sub>

</details>

<details><summary><b>XPeng</b> (305)</summary>

- 📰 2026-12-05 [Chinese self-driving taxi companies are increasing their fleet size:](https://news.google.com/rss/articles/CBMiiwFBVV95cUxOeGQtVnhscVJEMExjQ2JnM01LR0VfaXV5cXBtTGhOblFFZ3hSU0YzQ2t5aDRSUENyMW8zbUFYYUJ5dXI3blhpdkhZR0VpNmtNdW84eE0xb0ZITGtQcmhLVjVMMVZwcTQxLTl5NF96amo3MGh2UXVFME4tRXFRY3M2cWFxVncxUmtzQ0lv?oc=5) <sub>Vietnam.vn</sub>
- 📰 2026-12-05 [15万预算全家出行怎么选？小鹏MONA L05与3款大五座新能源SUV横向实测，空间/续航/智驾谁更懂家庭+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5zOHhGN1UwTHpzaXhwLUZLaHJmdlJJbzFfMjFLT1hDM1NSeGYxSDNHMHBwWEExVlhRUDBTUmg4bjRveWFPYnZxZE5jT2VtRXJHSEx4WGpIdmtzS243bk1n?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [【视频】小鹏P7+ 2024款长续航Max](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5IWk95REVoNURUWmMwN21NaENtd1JjdXdQUmRUaXlYb1NfZ3BQdmdqRTVTNW45QjVmc2pSZnJRYmhweHhiWWIwU3hCWDczS1RxZ1JnZmc1VkRfQXc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-05 [快充0.26h vs 0.4h，周末跑400km谁更省时间？](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBQUFo0QTVLQjQ5b0FJUXdXZExvWXRnWUp6S3kwSDYtakNTRDRLYlNWcXB4dDdBYTdpWDc3M1YyVDZyUE45OHBrdnp6UVBjQTJqVnVCZ0ZacGJPUWc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-05 [14万级新能源大五座怎么挑？小鹏MONA L05对比零跑C11、深蓝S07、比亚迪海狮06的4车空间续航智驾答案+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBIQUVQd1ByLXFBTjE5WXo3Z0dtZnp4WjRBbGxaWEV6X3QtSmxWQmdVN1ZGZXViSWljREI2R3pCSnFiY1BwbFFqN29FV240dm01SGVHbURwVWdzNW9VNGww?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Li Auto</b> (172)</summary>

- 📰 2026-12-05 [Tesla rolls out assisted-driving upgrade in China in regulatory breakthrough, China News](https://news.google.com/rss/articles/CBMiogFBVV95cUxQMDJWOXFzYnNPbks2WEkwNHRfRHpkQWxFQ1EtSWVIcnFHTzVQaFpUWDNhTWw3WFEzaTNJcTNTNEtQbXc2TkZEN2sxUndoTHpHYmFDclhaVm84UmZSU2c3STFHU19IRFZHTUJ0a1duX25JUnE4R2QzandtbTRLQjAweDlSZ2lkS3BBSzNFdlhDZXpxTWgwX0dqYmhmZ0cybEZCbVE?oc=5) <sub>AsiaOne.com</sub>
- 📰 2026-12-05 [理想L6 Pro智驾值得买吗？3个维度说清城区NOA脱胎换骨+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1OenRIMWhJemFQXzdaYkxDMjNEc0hSTkNoLTdGeWlrdnNOUlNfaXhDV2U5Rk9QeklHcEs0RUtZVkRWN1JsWF9hV2pxaG0wM2E4NUxuNlBkTUpRTHdWcUJV?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [理想L6 Ultra 24.98万值吗？三组硬核数据说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1rTHpmUGNqZ0NhMzBaV0p1STJzMjhQaEtkMlVXdXZXaWZpMEZJeElzZnUyMEJpT2ItSDNPUzJTRmdzUWdsVlR5WDNmZUZKNThWc2RlMC1HSmVRUFBNbHZV?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [理想MEGA 2025新款值得买吗？3个维度说清55万级纯电MPV怎么选+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9hRjhBS3piQ1YwR2kxRVctaTVkZUhxN1ZTeHVMYUI2bmRCbUI4SnUzSEtfS2lJcnBLNjVHMEFhRVpUTlJlY29MZXhuVXJqcmtFOXllZFdjakFwbjlIalUw?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [3款大五座SUV座椅放平横评：小鹏MONA L05、荣威家越07、理想i6谁更适合当床车+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE5QdmZ2NnUwbnIzSjh2UkRrRmhLVUFOdEJybmN1ckQ0UTU0ZHhCemt6c1o0MGs5aUhsTGNyeWFILW9weEhpTHFESUo2aTMzOGxaQ0s1TlN1dWtLLTVOTEtZMjBNa0djeVkxQjJHeTVpZk51dw?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>NIO</b> (230)</summary>

- 📰 2026-12-05 [【视频】8年30万台考验，蔚来ES6凭什么能打？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1MejQ1V1VkZ1A3V3JtNkZJZlkzNnFieVRUcUNiX1pVS2NzVXBoZy1ZQ21tdWdwb1lzMzQ3Ul8wRFFucm83VUpTMXJ0Vjd6eVEwUkNtYkMyLWplMDg?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-04 [Freedom Broker Upgrades NIO Inc. - Depositary Receipt to Buy from Hold](https://news.google.com/rss/articles/CBMilgFBVV95cUxQMjFiek1XR2Y5bmdHd3FrRUFOd1dGR2N4UkhSbmVSOE9wUTdQWFZaUlhCVnB6UDdKNW9FcUZyNEYxNGZ5OEh5QmFISXNzenlTMXh5OEFKUjRUU3p2czY4R05OWjV0VnJLUnhtTlJyZGhrUGNPUjc5TGxzbXJIRk5oSGdTdV9XTXpwUVF5eWRERkJJNGJjMUE?oc=5) <sub>Nasdaq</sub>
- 📰 2026-12-04 [Gasgoo Daily: NEV wholesale hits 1.85M in Nov, NIO ET5T sets Dec 19 debut, Momenta Robotaxi reaches 7 cities](https://news.google.com/rss/articles/CBMi-gFBVV95cUxPTFBBcGVFSlg0WDF0VVNaWl9iR1VUaks4d1ZQd0pJRlRITjJDTjdCNFlSOWxUZ3h4T3JUUTV4TUpaYjcwSG1nS0FOWERZRFEzc1NTb1I5Vm1wRTFPcXdqWGtsbHJGckt4VkRUUzhydnVZdGFyQnE1Q2xLcGdyY2o4cGtaWWZZRVlUc3ZZZmo4b24zcHBHVEtDWkp4SHNCSFdTc2JBR05VNzE5bGJRM3hfZ1JfR2ZDdmxZNFlLTHZzUnBSdnduSFRjUVZiMl9xRlhpZ1dwR1NEZTkwaElHQVZQdDBsR1ZtZWUyZlhObnlwWEdtNS1DRzVFblVB?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-04 [BYD's Brazil plant surpasses 10,000 employees, with cumulative NEV production reaching 160,000 units](https://news.google.com/rss/articles/CBMimgFBVV95cUxNclJNRjFlZTFYM0QwX0gwSmI4WEVDenZuZGxfbGtnRGJETXZtZnFfU1gxOVFtSlJOLV9jRjZkSzlmd3RyQnlMVFMtbnUwZTlsTjZYUFU1bjA4eVZtM0ZWb3BpQ0x0a2Q2NVpxV29sTFRQVVVXNW1CTW1TNWNqVzZYTnFVTkVPeHZ4Rzh5T1QwNy05M3BxYTRWR0lB?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-04 [Elon Musk says Tesla FSD could win China and EU-wide approval this month](https://news.google.com/rss/articles/CBMihgFBVV95cUxQT1c0T1FtalozZGx1cXJiUFRuckc3SkRSNURnUTFjTG0yeGVHNVhsT2R3WHJtbnpucWxDalYxTkZrSUpmSFB6X0lpUmk3dk5GR2xjU0l3endBcFZSVU0tNmdNR01Mb0dwX0k3RTJqZjJXOWdpc1FmZVltVnY4NHUzWHdUZ0F2UQ?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (338)</summary>

- 📰 2026-12-05 [Avatr National Quality Award Film](https://news.google.com/rss/articles/CBMijgFBVV95cUxNWVJMSGdiLWl4cXZQVTZlTktDN2liWWc3eS1LSUNPNlJMMWowcVJpUEYxUkwwUlJoa3F2YndISDh1V1MzM2xFRlVJN0x6ejB4b2htSHBFN2p4d1pFU2QxcUxrV2ZfY1d3Q3NLWnRDdzF6QUcxVlBINVk4czNMQzVwc3Vlc3ZHNFptYVVxZ2ln?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-05 [GAC Showcases Flagship Models at 1000 Miglia Experience China 2026, Honoring a Century of Automotive Heritage with Chinese Intelligent Manufacturing](https://news.google.com/rss/articles/CBMixgJBVV95cUxPTnNiRm8xenJTNGVyWjQ3UzZSdXJab0hETS1BZllLajV6ZC1leVNfSGxjLWRJLTdXSW4tNmIxN2RDaUxlMENGRmJZd2FpRXJxTmxab0VCM3Iyd3c0RDBXV3ZsSzF1MS13d19hY0dpeWI0TU50Qm9XTFZKbElwa29iV2lkLVI4U0xUZVR0REJ6SlZJOHNDZEMyQXBzS3pzUmZfUVQ4VTRqNzlTcjFqeWY3ZFRDNmd1eXZxRS1mdElfU3BPeExILTIyZ21FSWJvOC0yeGhQRkgwRnNaX3Fndm4tRng0UWxpTnNMUC1RbU9MZXJuSWVsanZKaThOTTNUOVdiSUtKcWt6M3lCbTNfNno3QmRKajBSeEVUQm0yVF94TGVMRHh1YUs3RWpMUXh0b0ZXWHRKamJYbmd0cUJWSFlRX1VTV2pad9IBxgJBVV95cUxPTnNiRm8xenJTNGVyWjQ3UzZSdXJab0hETS1BZllLajV6ZC1leVNfSGxjLWRJLTdXSW4tNmIxN2RDaUxlMENGRmJZd2FpRXJxTmxab0VCM3Iyd3c0RDBXV3ZsSzF1MS13d19hY0dpeWI0TU50Qm9XTFZKbElwa29iV2lkLVI4U0xUZVR0REJ6SlZJOHNDZEMyQXBzS3pzUmZfUVQ4VTRqNzlTcjFqeWY3ZFRDNmd1eXZxRS1mdElfU3BPeExILTIyZ21FSWJvOC0yeGhQRkgwRnNaX3Fndm4tRng0UWxpTnNMUC1RbU9MZXJuSWVsanZKaThOTTNUOVdiSUtKcWt6M3lCbTNfNno3QmRKajBSeEVUQm0yVF94TGVMRHh1YUs3RWpMUXh0b0ZXWHRKamJYbmd0cUJWSFlRX1VTV2padw?oc=5) <sub>The Manila Times</sub>
- 📰 2026-12-05 [HarmonyOS passes 103 million devices](https://news.google.com/rss/articles/CBMijwFBVV95cUxOUkxNVFdQZ2hUVnJCRHFTOTZjcU5wSFR2U2VTQUVOVGlzdGxJM0lHWmhlMHJqTDFQMHc2MXZ0eGp0QVBzMFhUNW1NMEYzRS0xMWJLU2NQWHllcnl6UTRfeGZvdmM5ZDJVQXlBazk0X1k1MTNiT1BaR2ZtcjBqMnU2QnVFaUJaVGc0Q3NUbEFtTQ?oc=5) <sub>ProductNation Malaysia</sub>
- 📰 2026-12-05 [【视频】实拍奕派EP7：华为乾崑技术加宁德时代换电，奕派EP7实车还挺好看](https://news.google.com/rss/articles/CBMia0FVX3lxTE4yeG93cUttUURrYWdYSWlRUkNxX3h0N1pqUkZnS2dJY2VlVExkVWVrZkpIS3Rka1QxckJ2YXJmTm9zSEx1V1I2Y2pIMjZyT3dEVzQxUTFRb1Q4bldCSDQzbzlfNzRVeGhqS3ZZ?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-05 [四款方正SUV激光雷达横评：旅行者7用华为乾崑ADS 5与城区NCA破题](https://news.google.com/rss/articles/CBMiX0FVX3lxTE94b29sVi1JOUl5X0ZmSGFfOXByakx2dC1OczVBNzlUbEZhN2pQdHV2NDVDSFUzRDZCNFpvS2NlM3c4c0NjVGtpSmlVbGt5cE1HN0RSRWJpcWs3T1JPaVFv?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Baidu Apollo</b> (32)</summary>

- 📰 2026-12-04 [奔驰、标致、雷诺等，密集赶来武汉！有品牌16个月至少来了13趟寻求合作，“放在30年前没人敢想”](https://news.google.com/rss/articles/CBMicEFVX3lxTFBac19uX2phazhkd1hrZXM5YVVKclU2WnNPMzhidFJxdGNsa3VfeUJJZ29fZ29OZXd4bXltNlJzOTk2UV9vdDNnU3JYRS1fRXBjamhlZUt1dDlsTC1vUTJiOHZxdG00Y2hkdEhqUkVwM3Y?oc=5) <sub>新浪网</sub>
- 📰 2026-12-04 [AI该不该抢人饭碗？李斌替司机喊停，雷军让机器人进厂连干8小时](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1hU3hrNkVCb2tISjFtZnNtRWpxZFBFdTlBWWxySXR1cTlJVEIzcEtueFhiV2k3cGxSRm1qYTI0cnlyUVktR01ob3N1czRkejR3LXBBMTZiVi1tRmM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-03 [China’s robotaxi push puts its business models to a new test](https://news.google.com/rss/articles/CBMilwFBVV95cUxPcHpSOURsSUFDLWw2aGd1emIxWHJIaUd3T3JWa3hYcEYzZ2p1UlRvUDh4UGpXM0p5SFhoc3pNNXZfUGRkYkg1SmtRSzhvbW9ZSy03TnBYRFlpLXliakpvWW9BNnVtYXQ4c29IQllONDc2bldNeVFEZVZaRHRJWlI0bmFUdlRBRjhkbFVKazZmUHlOTjdYRlRR?oc=5) <sub>TechNode</sub>
- 📰 2026-12-03 [Uber & Motional Launch Las Vegas Autonomous Rides: A New Milestone](https://news.google.com/rss/articles/CBMi4gFBVV95cUxQSmRrZV84eEt5UmdXcXd5ZE0wODhDZW1ld3hMS3MtWnFKZUpZMi1sTkQ5djV2ajJIQ2ZQWUZTZXJaRnJjWHBBcGRvNV9wSGk0Yzl2Rk5CZUc5WFYyclVRX0lxdktRWVJLZURFNFY2MXNoaDdGamtQU2swdE9uSGdjZkpVU0p5aS1FS01TX0pXNmJjRTBVSGhIVUZuMFVHT2t6Ny1ST3NoNy0tNU9vektVS1BiYVVGNHlNZGFLRXA5U1AyanZFV2VsVVJJNXlsNk5RZXlxOWFtLVBYZlV1dE5ZeWxn?oc=5) <sub>The Globe and Mail</sub>
- 📰 2026-12-02 [Gary Black Warns Self-Driving Is Becoming “More of a Commodity.” That’s a Problem for Tesla’s 194x P/E](https://news.google.com/rss/articles/CBMiwAFBVV95cUxOX1pPTGhlbW90czNWWjMyZVFLM2NLdW5ENFQ2RXVhZmw5QmJrRldoLTRQUDhUU0VEV0NvQkd0Y2xidGhXT0RIb2VNZ1FDeGpJREN3Y01CcmNZMWhQVlVueDI1S1Q5azFYbGtvSU9Ubkp4dGxuZFhpVmROWFlFM1psTjJ0TnlDbUUxal9jUk1sUlNUeVhGZUNZcXhCVXdwSjA2M1FtdzFaVU1JZWFYVE5ra1BQYVFKa0RqME5USHc1eDU?oc=5) <sub>TIKR.com</sub>

</details>

<details><summary><b>Pony.ai</b> (128)</summary>

- 📰 2026-12-05 [Chinese self-driving taxi companies are increasing their fleet size:](https://news.google.com/rss/articles/CBMiiwFBVV95cUxOeGQtVnhscVJEMExjQ2JnM01LR0VfaXV5cXBtTGhOblFFZ3hSU0YzQ2t5aDRSUENyMW8zbUFYYUJ5dXI3blhpdkhZR0VpNmtNdW84eE0xb0ZITGtQcmhLVjVMMVZwcTQxLTl5NF96amo3MGh2UXVFME4tRXFRY3M2cWFxVncxUmtzQ0lv?oc=5) <sub>Vietnam.vn</sub>
- 📰 2026-12-05 [运营面积追平Waymo与特斯拉，Robotaxi在广州跑1000平方公里到底有多难？](https://news.google.com/rss/articles/CBMijAFBVV95cUxOQ0xqTUtWeS1OcnpZbEp2YUdQdUt5WFBwRzFETjFlMk9QQmUybTJPZEVvZWs2bUZocEFkZldpNGRiT0hEZmw1MWJ6WVhielN3M3VFaG5CSG91bTVXRzBveW1KQ1piZlc2YnNWdkJhZmtvMHdWNmVIaFdCdV9JUktudVllMk12U1dZNTRIaw?oc=5) <sub>Sohu</sub>
- 📰 2026-12-04 [3个月浮盈8.4亿，蔚来李斌押中长鑫科技，车圈大佬集体做VC](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPU3Y2NHhvY1VCdkRHM0liaU1lSEJTMWFmNnZCOTg3LV9hczlkRUhwLVpGWTM5RllvWmE3bGtFYk9EbUdBWHdLTlNNdUNEd3RSVEhYRXZXMWUxT2xTTHVTOC1pdE5uaWhvcDFCRUhjUjJQS09mQ2NFTWlraDY5VVFKemtvQkZ1Rjlm?oc=5) <sub>Sohu</sub>
- 📰 2026-12-04 [Bolt and Pony.ai plan driverless rides in Málaga for 2027](https://news.google.com/rss/articles/CBMimwFBVV95cUxQaF93R3AxLW1SVVpDdFZLYVdEWHdFdG1TOWJ6OXdSX0pyRHhMb25QbnR5WGtmbDdMTXdaXzRQWnlLT3RuMmFxS19LWE9RSnNpbUlreFc4UkhEeDI0WnFkNUVxVTVVX0lzM0Z4am43aFpBMWt6SkFuaXA2YjJNSFVLdTFnc1JaVHNmUWlLR1Aybkc3dTJkWUY5T1loaw?oc=5) <sub>Automotive World</sub>
- 📰 2026-12-04 [Bolt Launches Level 4 Autonomous Driving Operations in Luxembourg](https://news.google.com/rss/articles/CBMiqAFBVV95cUxQNlRwVDU5Q3E5eV85b19YcndEWDlrRWRWNkwycl84OHZNdzFRY1JBWnZBNnlRSE1DX1B6NDJNUjd4MTdGY0VNajQyYkEzSHgzVWRzLTZkbGczQXY0UDlMM0FPWGhyZ0NFblYzRUhPdUs1eGdhNFFXVkJBVjRHcVdUX0w5WUVzV2ZKVjdoYkVfazVaZUMtU0JndlpZOEs4bW5jZzdVWThfTFA?oc=5) <sub>Electric Cars Report</sub>

</details>

<details><summary><b>WeRide</b> (151)</summary>

- 📰 2026-12-05 [AION i60二手车值得买吗？9.89万准新车与AION Y怎么选？3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9qU2FxczR6VEtaRjJ1S2pBQjdoN19xdTFkTkgtUy1TeE53N0paeE5tVDFUWWUzdjVPaTE3S0tuTE5pYzBidExPMHVZd3I0d2FsUTZmc3JLZWNaLWFDMl8w?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [13万买智驾SUV，700km续航vs大空间，你选哪台？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9pbFN4ZTFrdVlYT1NUSjJkOE1IZk9fMDFnTmZTcEU5U0NHUDh1OGxiUnVWWEtsNzV1NHV0NnYyaWdPQTJUSmpicWFjdFhKNlFZOW1fdkgwT0VZbmc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-04 [Singapore autonomous vehicles complete 35,600 rides accident-free in 9M 2026: LTA](https://news.google.com/rss/articles/CBMiuwFBVV95cUxQemhwZkczdEZWS2FXellfU2xWRzI5c3dsYzcyZ29tVV9SR25fMWFHQ2JKNmZtd0ZFa2VRY3NmSXFTOFlUZjZLTVJ1N2RuWkNyVmptOVRkZGdOOXo2SlhOamNGZkhrbHZaNUpBY1A0dEdFY3JEZk1YQzd3Y3A2aDljckNDRUt6ZWxyd2Q0THdKNnI1V2ZjVXppSmdwQktRMk4wWU9neFlGU3J3aFpHbzFqblV6U1d2NXVHOVNN?oc=5) <sub>The Business Times</sub>
- 📰 2026-12-04 [Robotaxis Are Already Routine in China: An 18-km Ride in Guangzhou Costs approximately $5.6, While South Korea Is Still in the Pilot Stage](https://news.google.com/rss/articles/CBMidkFVX3lxTE82UC11ZEEtNVEwQnREd3ZVMWNxVlZEbmJDNUFmVEpuOTVGRUF6SkdVSUJ6dUx5Z0FyOXgxUWc3TkFaX3lvQm1ReE02bDNXV1dIWVI2aG1pekM2YkF5LUdpMHNhSTdyMVRPXzRHNW9KQ2x2U0s2emc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-04 [Keolis and Renault open autonomous shuttle route in France](https://news.google.com/rss/articles/CBMinAFBVV95cUxQUnFpRVktSlJuQVNXUDFSNjVzZzlnYzg4bnEyZzVWWF9LUXhxLWgwUEp0OUNsSGhieDBxTjhyci1iM2tKLXRBc256WU9VNDR2WkIyMDllcV9VTTVoSFlBUTBMTUxXRUhXMjhSd0VYdC1nZk5oUVA1aFZIQWlyQzIySlJ5bjRsYTJFdVowWENXRERNZGlpNDR6V3Vfdjc?oc=5) <sub>Automotive World</sub>

</details>

<details><summary><b>Horizon Robotics</b> (125)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 💻 2026-11-22 [HorizonRobotics/holobrain-0.5-homepage](https://github.com/HorizonRobotics/holobrain-0.5-homepage) <sub>GitHub</sub>
- 📰 2026-12-05 [理想L6 Pro智驾值得买吗？3个维度说清城区NOA脱胎换骨+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1OenRIMWhJemFQXzdaYkxDMjNEc0hSTkNoLTdGeWlrdnNOUlNfaXhDV2U5Rk9QeklHcEs0RUtZVkRWN1JsWF9hV2pxaG0wM2E4NUxuNlBkTUpRTHdWcUJV?oc=5) <sub>新浪网</sub>
- 📰 2026-12-05 [iCAR V27 将于2027年初首登陆欧洲！](https://news.google.com/rss/articles/CBMia0FVX3lxTE1ubWdmZUdPRmtLVF9ZWEVmUU1SdEhvXzRYcGQ1ZlE5Z2FrTGwxdEsxTFBleU5ZSFo1ZFRPT2pIV2NVUnIxNWFQVDNLaHlpZHR0SmxYTG1WYldnS2xGazhtYXA0ZGNZVG4wS0l3?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-05 [四款方盒子SUV横评：造型够方正、智驾能跑城区NCA的，为什么是旅行者7](https://news.google.com/rss/articles/CBMiX0FVX3lxTE00aldaTW9pVVlNa0dUS1U1elNGdXNySGNtV05SSGdmbmNtNW83RXp0dVFURFE1YzR2VnhCNmtibk0zbFFTbGNEY1FKSVhDNDVBckZNQWtBbzZHYS1Janpj?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (18)</summary>

- 📰 2026-12-04 [Autonomous vehicles at scale will come within three years, says VP of Chinese robotaxi firm DeepRoute.ai](https://news.google.com/rss/articles/CBMiigFBVV95cUxPRml5STBpZ0RHdkpsVWUwZm1vOUNHbnQ1bEFCb05XY2dwN3drbHZ3OHdaT3NtWV9EUnA1Rm9xQkJ1NVFDbkItYmFEa0RHRG55Q2RRcWJNdXRNZm1SSFU0RVI1dHFvblB4aWNJTU8yXzVoQ196MVRjeWhEcXVMQkhINU9YOEMxdjJycWc?oc=5) <sub>Fortune</sub>
- 📰 2026-12-04 [DeepRoute.ai Forecasts Driverless Vehicles Within Three Years](https://news.google.com/rss/articles/CBMimAFBVV95cUxPenRQV0l6VHYxa2RfVWVkY29OTjJhX05tN2tYNnUtbkdCM2piNk9jSklILTRhVjN4MUxtWXhHX2JEY05PVGR6MXJsMEhsMWlSbDB0Umgxc3FGV21icmM3VjBhd0wyUDdaYWM1VDh1Y3FIc0lyNkd6cmV4aTlzMzZZbnhCcUZ6bWFwQ1lFYjMwdG5pTFAtZ3NjSA?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-04 [城区NOA渗透率23%，智能汽车跨过分水岭](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNSHJoRUg3bl9TdHVna1RSWGNlSFZRdV9kS2hnN3Y2eHpTWWxoc3U3LVZBclVKaThMa0JSNFloWnUxWkVLTkxSSjdaZDVjbDhwcGg3VE1zQkZDMXFYTVk0dnduempSWkpPdGF5MXYzdjA3dU1sQzZITjh4VlNCcWk0cEJSSHN4NU5J?oc=5) <sub>Sohu</sub>
- 📰 2026-11-30 [高阶智驾的下一场仗，在15万元以内](https://news.google.com/rss/articles/CBMifkFVX3lxTE03MGVsNFM4WWJhTGlxOTN3WWYtbXduU2FwdEJzUmFETzFyOWQ2TWdRT0w4ZWlVOGtUM1NpYXBPc0NVMzdpV19UZ1ozU2dSWXNiNUJiYzBMMUlJQURnNU5NYnVtaHdFUHAzWm5WUDdMU2tzWnpQdVJ6TUdZTUtxdw?oc=5) <sub>车行杭州</sub>
- 📰 2026-11-30 [【视频】算清三笔账，奥迪E7X和特斯拉Model YL到底买谁？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1XUU04YTBWc0tvMWRWQ0NTRUVXcWdLT2xJRzYwejBPN1Juc1ZDMk8wdWdGVXRoOW5OUmlrNUt4bzZ3RUdoWHlXUlBVQWJZRUZqSGoxNlVPVWdnLVU?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (18)</summary>

- 📰 2026-12-03 [Ford's $28K Fathom to feature new, in-house built hands-free driving system](https://news.google.com/rss/articles/CBMi0gFBVV95cUxOT3c4Rnh5SVhlM3NIZzhKa3lvTGF0VEdyX0Z1b25hVlUzZG1EU1pnWm5CYUMtUTNHeTVKU1llSmlyUWEwb0J5aWRFaHNadExCcXBQamIyVHZyU1VtWTNDMkNOUmN5SU9TWWxwREFrUzV6Vm9qYTJGZjVYelpwY3RMWW9aM2lNVEt2WVBtTHFOa3dIRDhOQUI3akZJbC1VX1RVUXh2RE1PZlRjbjFIbjItMjhZS0ktc0ZfNXhveS0zN3lXSV9pc1JKdmk1VkJJV3Vma2c?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-02 [AMD Soars 9% on Multiyear Waymo Chip Deal in One of Physical AI’s “Most Transformative Applications”](https://news.google.com/rss/articles/CBMivwFBVV95cUxOTmFpVGswTWhJLXZaZmc2bklvOG9SRTljaE90c1BDMnNQbFk1QnIwblZWM0RDWU1uQWd4R2Iza0wxbDIzckdxdnA5XzRoXzMydjlCNURDSThCX3ozU2RzUmpWOG5Wd1NVR2RyMEx6enBBV1BqU1NfNC14akN5blZCemwxR2RCMzBnREhVR2VoUkVyeGhqalFtejBhRW1LRm5MWUNfOVpoa2s1R3owdGthSHU1SlFXWGpxQ3JrbmdkNA?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-01 [Waymo Taps AMD Chips to Power Its Autonomous Driving System](https://news.google.com/rss/articles/CBMirwFBVV95cUxQX09iUUdEV256cl9FRndXZjlsZzk4UGxQRWpSU3BjYkUybC16R1JxYVhVQVZMM0NmR2JhWVhYWHhQblNlaDBmcGE5dHFlY240UFhlZGQtZjRUOTFmZ1FrcTgxeUljdFhBdkNQdENiS3BhTFNvRndTWUZIZzRreko5dnFWZ1lzenRaWHU5QWxiWnVlYkRyaGItbXVfLU91NXBaNDBaZ0NrRE14bnUyakJz?oc=5) <sub>Bloomberg.com</sub>
- 📰 2026-12-01 [AMD's Waymo Deal Is Bigger Than It Looks](https://news.google.com/rss/articles/CBMiwgFBVV95cUxPMzc2bHVVTnFOTzNCUEc1RXVLYnpxOFI4YVg0ZnVPdkhtcVRRbTJubUJkWU15QmlEZjZtMzdtOUo4aHNHQmtaVFpyeV9Gd2pqMmxCc2hUTnVFRjYwX0dKZUZkU0VLYzBfUFlPNjhJYTNkYTNOYjhidXdSWHlYbF9jTTJMTFdWMGtocnBRMXlydkUtdkh2R0xEbF8wSzN4UlRBN1JpQmRSd200aHYtaFA3YThqLXEwb2dIRWlwdWhseWxFQQ?oc=5) <sub>The Globe and Mail</sub>
- 📰 2026-12-01 [Israeli billionaire Amnon Shashua in talks to sell One Zero bank to Isracard](https://news.google.com/rss/articles/CBMivAFBVV95cUxPaGxyVk05OGJNUXFFaS15NVVINUhiQnJlbF9YbHl2VEhDRVJ3ME9XTEtaVkpxUVBpQ1FjUWk1amR4OW9XUWFXd3d0YXd1TWJiWmUwTUpzeXdCSDBFeld1alN4VnhVSEFmamxRcUpNSUYtSERnLWY5WkVzaGUyT3luNE04bExfUG91aVhqdldQajBNNmZfbTBwMExjblZBb18xTHRkbnFaM19MMVh0TUxqSmQyRURrNTZhY2MtRA?oc=5) <sub>Billionaires.Africa</sub>

</details>

<details><summary><b>Aurora</b> (28)</summary>

- 📰 2026-12-04 [Samsara brings autonomous trucks onto its fleet platform](https://news.google.com/rss/articles/CBMimgFBVV95cUxPSFl0bjJ2MGlOdGRGNFNyaHltYjdwWFVzeWRjejdkb055QlgzNEY4eXRLRnVmUFRGdHhPbGtNNkVUa3ZPMEpGSXpsbUR1UTBhbDR3cFhobzNCdWZyWERodEJudGhWQ19oSDNKWEkxYW5QS2FYTzh1ZTl5UGJlYlNUY3Z3ZHpDY2gzRDBtd0ZLRml4TEhXSzNJeGVB?oc=5) <sub>Automotive World</sub>
- 📰 2026-12-04 [Aurora's truck production delays pushed commerc...](https://news.google.com/rss/articles/CBMihwFBVV95cUxOUWc1NGduR1M1T0Y1UGJUaVhJQnJaRURpc0RLTHFQX0ZES25xdGpaN3hwem9RVl9CWmtYSlBBcS1rSk45MzdTYWJ1ZktIRU42N1ZCRDQ3VXJFZHRrOV9MUUt2bkhyWDdHU2tIR2pZaHBSUDNRWkdDMi1RMDhIWlowQU1JNkt0MDA?oc=5) <sub>Pluang</sub>
- 📰 2026-12-04 [How Is Samsara (IOT) Turning Autonomous Trucks Into A Bigger Fleet Software Play?](https://news.google.com/rss/articles/CBMixgFBVV95cUxPclFXdlhBcllrR0V3Qm9vaXp3U1BnTFRwaGEwWFFqWGJMX3pEMUFONHJZX2hMM1V4Qno3RHJVN2R1ZWpvNkVqdklETlBLS18xZTlyZGRkVnpWbjd5bV9xcDFvbG5zMXBRU185ZWRmdk5lMUpFMDhEWV9sWVk2alZUOFlzcGhEOUY4Y21iV3N5V01Ua2RfbWU3VTlfaGFURHpxMWcwRXV2WG5mNnpya1BEUmtVUENyM2ZIaWZwbDM5emh4NUpZa1HSAcYBQVVfeXFMT3JRV3ZYQXJZa0dFd0Jvb2l6d1NQZ0xUcGhhMFhRalhiTF96RDFBTjRyWV9oTDNVeEJ6N0RyVTdkdWVqbzZFanZJRE5QS0tfMWU5cmRkZFZ6Vm43eW1fcXAxb2xuczFwUVNfOWVkZnZOZTFKRTA4RFlfbFlZNmpWVDhZc3BoRDlGOGNtYldzeVdNVGtkX21lN1U5X2hhVER6cTFnMEV1dlhuZjZ6cmtQRFJrVVBDcjNmSGlmcGwzOXpoeDVKWWtR?oc=5) <sub>Simply Wall St</sub>
- 📰 2026-12-04 [BFA is investigating whether Aurora misled inve...](https://news.google.com/rss/articles/CBMilgFBVV95cUxPbnJGeWNQVnYza3ZaMDdzZkFfMy02LUFtdk14WnlHRHNJWWxudmg2ay1qcmdhNVBjMFloQlpLbE9HWHVZWF9YLUt1VnNmdTNBdDNROVFSTFQ0MXE2b2x4YW1CUEd1NDRCM0w5N1A4QjlLNGwxc0tjTXF4OXV0aW9aODJ1NkFKN20yOU1jYWJ3TnUzWFhJZVE?oc=5) <sub>Pluang</sub>
- 📰 2026-12-04 [Samsara Extends Fleet Software to Autonomous Trucks](https://news.google.com/rss/articles/CBMiigFBVV95cUxNMGZGLVNKRU5nalJMZFR6SkJQVEVZcy1yVUtJd3RrTVRVNWljWVlmWjdnbUdmYlJFbWRIcEdNZGMwN0hKSUNRNlljYS1ndGNxYVlHbHUwSmJkSTRkR1dydkhmN3p4N2stdnJiWmFUcUJxUjhsdmxQaURlMDNxeG9QUWJlajRzN3ZEVEE?oc=5) <sub>Wisevoter</sub>

</details>

<details><summary><b>Zoox</b> (78)</summary>

- 📰 2026-12-05 [There’s a new way to get around Las Vegas: Zoox via Uber. Next stop? Los Angeles](https://news.google.com/rss/articles/CBMirwFBVV95cUxPMXVQcE5MYXR0alkxOC1RUkI5VG81RXgwVWxEeVlXcU9fRmFNMWFmWU5JZG12VWVCWFFhOWpoWE16UjF5Z21aamdzNWhSdzZxbHhyUkh0YWdWMHZBU2dGQXdSUVg0YWs1NGFhcGEzYUNRdTZpa09HcFZwR0pGbmU3S25zREtfQ29XcHV0eEVFMC11Y2hpWTJTUHZTX3E0XzdxTkRsZnVLR21HRjhIaWU0?oc=5) <sub>The Manual</sub>
- 📰 2026-12-04 [Zoox learns from robotaxi rivals' growing pains](https://news.google.com/rss/articles/CBMidEFVX3lxTE9zMnRCd3pPalRma2daUE5CWUVBN20zdmUxY3Y0dkVBNUFVekhqWjVmVXJ6V2xHa2dZNVFZRUhkVjlYYVpwUHNmQ3hYQm8tZHBqaFh4d1Bwak00ZUpOSkhVRkJQbmFDa0ktQTFtTldoTXpyZmFX?oc=5) <sub>Axios</sub>
- 📰 2026-12-04 [Zoox Says First-Mover Edge Is Not Guaranteed](https://news.google.com/rss/articles/CBMiiAFBVV95cUxOQ0dPYlNWWkl2ZVNCS3YxejVfb1NTRl9VdFJ4X3l2LUpYRzMtVkNZMHhjT3FxbXdySVJaNHNQcjFLTXNnUUNBTjBfZG1FdzlkcGhlcW1vcVV6WVlZYTVFaWY4Z2twMDVOODZYSE9jX0d2a0pkRUg2WVNxakc2WG9nZDhWTzBNZzR6?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-04 [Zoox expands robotaxi operations as it applies Waymo lessons in San Francisco](https://news.google.com/rss/articles/CBMilgFBVV95cUxNY2M0Y2FHUFY4Y0FxV1JISUR3MmJBd2d5eEpIN0NHbzBYR21uaGdpZ1hsSF84V3RsZ2Zna1QwS2U3NHRtcmhXdzVlZDl5N0w4d1BQZ0lGQmd0RWVtSTUyX0JUQnBHSHNaVXpNLURMUnRSZWVJdkNCRGoxWm9zbDlJZVZYeHhUNklPaDBRY1pzcmNpRExPZ1E?oc=5) <sub>Traders Union</sub>
- 📰 2026-12-04 [Uber now offers two driverless robotaxi fleets in Las Vegas without charging riders extra](https://news.google.com/rss/articles/CBMitAFBVV95cUxQbHptSTNyQ2lYZm5PRVVMaGJIODhVeTMtdDN6ZkJySWxwN1FnbC1VZFNMSTdzZW95X25uYng0YVV3UzV2akpra1NOYVBPS05kU1l6MVM2RF9GWFlRb0FVMjV3SnNnNTV4VDd0Sjd6ZjRWRjAtcng3SURPZlJJd0toS29GRFhjVHFjd3A1d054Y3pEZjd6bVFTcTlJVWhLbmRkSkVrM0JrWVNKZUk4UldjakNoWHQ?oc=5) <sub>CryptoSlate</sub>

</details>

<details><summary><b>Motional</b> (71)</summary>

- 📰 2026-12-05 [Uber riders can now get a Motional robotaxi with nobody behind the wheel, and at no extra cost](https://news.google.com/rss/articles/CBMiiwFBVV95cUxOR2lPT25DZmttUDBFVEVLS2lwdjZuVHVlaDhZQVdjYkROenktU3N0Y0VaRW5IeUFZWHJob0ZrVHlweU15UGpfTnVXNk1YYkdJOE55b1JhR2Y3Y1pOMi02eVg0cEloN29DdkNrY2xoWTVLcEN5aWthVjJoSFRJdTZLX2gxWTFTekVHVWY4?oc=5) <sub>The Cool Down</sub>
- 📰 2026-12-04 [Hyundai's Motional launches fully driverless robotaxi service in Las Vegas](https://news.google.com/rss/articles/CBMiggFBVV95cUxOcGVGR1pvRW9RSFlDVkNROGs3NnNOdl9PVHJIZzBIQ1YyS05lSW1xZ2JXVXRBcENtWWhkSmN5UkppMzhnbmZJMlFqcUhoOEdXYzdUU25FQi0tLWxRMnJEUGVpVG5DSmlOdmgxTmE5dVdlV29YV0pEQWhsNGRFdmNqcVN30gGWAUFVX3lxTE9MakJNSDJSYTgycjlDVkNYYV9iS0tISjd4OE9nNF9PcnQ1RDhpTGpJUUFfZm9vVndoWk4tWVp4a2RycV9mSDdCRjVraExjNm0zc2hSa1VDMEwwQTZlLUhVbVA1OS10U2ZSTGNDZTFsMDV6Nm5wLXV2aGFHcGZLM250TnZXbXdobkZZRHg0YjhnQ0JuQkwwUQ?oc=5) <sub>Chosunbiz</sub>
- 📰 2026-12-04 [Driverless Ioniq 5 Roams Las Vegas… Robotaxi Commercialization Begins](https://news.google.com/rss/articles/CBMicEFVX3lxTFBKR1ZXd21XNXBzeHlSNHpvWUZVaFZjOHFfSGdIRnBUWmZOdlZfV0MzZTZHRHNybkw0X1hTSVQ4enlReUw5NlAwR1p6S2RuMzRGWGx3Q1JhTUI2LTQzMVpkLWhoSjVRcWRQWmkzUUh6RXU?oc=5) <sub>머니투데이</sub>
- 📰 2026-12-04 [Motional Launches Commercial Robotaxi Service in Las Vegas, U.S., with Full Multilingual Support Including Korean](https://news.google.com/rss/articles/CBMigwFBVV95cUxPSTE5TXUxZktnb2w2S3VKMDdnMUlSTGhwU0c4UHpNb05jaUhFQi0tYTRuVnJiLU4yV2Z4OWY2b1o4eEZWUjB4SE1vWTVlejNPOHRCdlJsWXJyQWhLLURBNGZfQzE0Y0hPbTdlRFh3RkJLSlVYaFdxU18xMlhyVnJaeFRlNA?oc=5) <sub>스타뉴스</sub>
- 📰 2026-12-04 [Motional’s IONIQ 5 Robotaxi Goes Fully Driverless in Las Vegas](https://news.google.com/rss/articles/CBMinwFBVV95cUxNR05IUXk3dWVnZHEtSm1xNndJX3lnWnhBR0VSQXVrdVB6RTlnQ0I0bHpKeG03NENscy1IeUgtd1JLWGdNWUVhUTdlaEdqVlExM3pKcEV2X3pBaU5maVpVckI0a09JeDFaRldnRmJfUUVCbEtEMU1iSG13VmYwOVlSTVZzWjAxYTNmTkxvMy0xeldHSVZtc1hqNkdYaENYckU?oc=5) <sub>Hyundai Motor Group</sub>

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
