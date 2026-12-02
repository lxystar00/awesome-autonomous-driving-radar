# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-02 · 1,309 papers tracked · 40 curated.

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
| [Teaching Vision-Language-Action Models What to See and Where to Look](https://arxiv.org/abs/2607.01658)<br><sub>Yuguang Yang, Canyu Chen, Zhewen Tan et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 38](https://github.com/ShivaTeam/DriveTeach-VLA) | Vision-Language-Action (VLA) models have emerged as a promising paradigm for end-to-end autonomous driving |
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 47](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 5](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 1 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 3](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 2 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 28 | [⭐ 581](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 5 | [⭐ 452](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 487](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 3 | [⭐ 32](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
| [FrozenDrive: Zero-Shot Text-Guided Driving Scene Generation and Data Augmentation with Parameter-Free Frozen Diffusion Model](https://arxiv.org/abs/2606.20110)<br><sub>Yuhwan Jeong, Hyeonseong Kim, Daehyun We et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 10](https://github.com/daehyunwe/FrozenDrive) | Synthetic data for autonomous driving is surging, powered by diffusion models that promise scalable scene generation |
| [MESSENGER: Memory-Enhanced Sequential Scene Flow Estimation via Autoregressive Next-Frame Forecasting](https://arxiv.org/abs/2610.10759)<br><sub>Jiuming Liu, Jianing Li, Mengmeng Liu et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 0](https://github.com/liujiuming123/Messenger) | Scene flow can capture low-level 3D motion displacements in dynamic scenarios |
| [ASTAD: Asymmetric Style Transfer for Synthetic-to-Real Adaptation in Autonomous Driving](https://arxiv.org/abs/2606.29286)<br><sub>Dingyi Yao, Xinqi Zhang, Lihui Peng et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 2](https://github.com/Dingyi-Yao/ASTAD) | Synthetic data mitigates the data scarcity problem in autonomous driving perception |

## End-to-End Driving & Planning

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [UNIVERSE: Unified Video Action Models for Autonomous Driving with Flexible Mask-Modulated Modality Generation](https://arxiv.org/abs/2607.05133)<br><sub>Mengmeng Liu, Diankun Zhang, Jiuming Liu et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 18 | [⭐ 6](https://github.com/xiaomi-mlab/UNIVERSE) | World Action Models (WAMs) can improve action generalization in autonomous driving by learning scene dynamics through dense future-video supervision |
| [MOJITO: Modal Joint Learning for Unified End-to-End Autonomous Driving](https://arxiv.org/abs/2607.23511)<br><sub>Zhijing Cheng, Xuancheng Zhang, Donglin Di et al.</sub> | ECCV 2026<br>2026-07 | [⭐ 31](https://github.com/mumucc01/MOJITO) | End-to-end autonomous driving systems commonly follow a cascaded two-stage pipeline where a perception stage compresses multi-modal sensor inputs into a compact context and a downstream planner predicts trajectories cond… |
| [DreamStream: Towards Policy-Oriented Generative Simulation for End-to-End Driving](https://arxiv.org/abs/2609.26792)<br><sub>Ziyang Leng, Sicheng Mo, Seth Z. Zhao et al.</sub> | CoRL 2026<br>2026-09<br>📑 2 | [⭐ 18](https://github.com/VAIL-UCLA/DreamStream) | Faithfully evaluating end-to-end driving policies in simulation requires observations that are not merely photo-realistic, but preserve the scene features a policy relies on to make decisions |
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 6](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 32](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 14 | [⭐ 151](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 27 | [⭐ 216](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 1 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 13 | [⭐ 91](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 7 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 242](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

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
| [DRS-VPT: Directly Relocalizing in a Scan with Vision Point Transformers](https://arxiv.org/abs/2609.12557)<br><sub>Lanke Frank Tarimo Fu, Maurice Fallon</sub> | ECCV 2026<br>2026-09 | [⭐ 33](https://github.com/ori-drs/drs-vpt) | We present DRS-VPT, a feed-forward transformer architecture for foundational image-to-scan registration |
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
| [CCFM: Collision-Constrained Flow Matching for Safety-Critical Scenario Generation](https://arxiv.org/abs/2607.04451)<br><sub>Ke Li, Kaidi Liang, Yuxin Ding et al.</sub> | ECCV 2026<br>2026-07<br>📑 1 | [⭐ 3](https://github.com/KELISBU/CCFM) | Evaluation of autonomous vehicle (AV) planners in safety-critical closed-loop simulation is essential for real-world deployment |

## 🏢 Industry Tracker

Latest 14 days of news, official blog posts and new open-source repos from tracked companies. Full daily feed in [`daily/`](daily/).

<details><summary><b>Waymo</b> (254)</summary>

- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-02 [Waymo is opening its robotaxi services to teens in six more cities](https://news.google.com/rss/articles/CBMiowFBVV95cUxNbWJHZWpKYXc1dEIyd3NjdDBYSEFTakgwa3N4Z0JaQkNzbXBZQjVlSkliQmZMaXI2NmlkcVE2SW9GcnhJVjFPbExQb0tfMWtvWFRsazZvLWQxQnZqaEY1dHZfanlNSFVwbmxPYzI4cVk3RXBTbExEYWF4T2pIYkhQMEhYdFhWYS03cDRyc2d3SG9JbF95ZEd5Tlh4Ylh4MzF1T1I4?oc=5) <sub>TechCrunch</sub>
- 📰 2026-12-02 [Waymo signs multiyear AMD deal for autonomous driving compute](https://news.google.com/rss/articles/CBMimgFBVV95cUxPQmdBMGlxVHQ2RjI0QUEzUVJFc3puRVhLWXZxZ1NueFpNQlltUWktVlhoNHB5TEJtYUlRZGU1OGt4WFFEbzZRczlGTmktTHFjbkZKX2lsb2dZaS1OaTNNRm45QjhNNFJ5bk9vLVhQT21DYThWSjFqb1FIWFRKSy1vQUhjaDl6ZDh0LUlXc0JyYWE3RXZKcWVyYV9B?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-02 [Motional Is Waymo’s Newest Robotaxi Rival In Las Vegas](https://news.google.com/rss/articles/CBMiqgFBVV95cUxOWUs0RWI2VEtoak1UekIzZmpEcFlNS2kwSjZGR0VObU9nY3pOeXJsY3hoN0ZyTEpjTGVOdUZLSTYwb0VReHdQZ3BJdGNCUGNWYXBWaHZMemZscnNqd25JbkZGZlNXQTVTT3o0WEVScTI5VkJZNVA5WVJHdE45eFFZUkNObGxWLVprWVJQRmpyejI3NUY2S2VGN0EwU01pUDgwb2ZWZzJKMk1adw?oc=5) <sub>Forbes</sub>
- 📰 2026-12-02 [Waymo's Robotaxi Service Repeatedly Marred by California Storms](https://news.google.com/rss/articles/CBMiswFBVV95cUxQbjJfWTE1WE1uRG02S1lPTDcwaHk2R19PWUtoLVl4X3pGby1yaWpROGgzYXcwZXNBNU5adVNVaFpob21kRWd2ZWxOcnpFRFlselM2RGo0U3Q3eklfZk9vbGd0YlVZZ3IwYWhlZFRRcEhmZi13cm1YeFFWLVpEN1ZmM3o4NWJ1cGV1MTN0dXVwN1FhSGt1RW01b1VmRnRkMmRVRXBOQVZyV25IOTZ6Rlc4dTRUSQ?oc=5) <sub>Business Insider</sub>

</details>

<details><summary><b>Tesla</b> (380)</summary>

- 📰 2026-12-02 [Tesla FSD could let you pick your parking spot as soon as this weekend](https://news.google.com/rss/articles/CBMifEFVX3lxTE43ZFpIZy16dnlBMDZNRGpkNmtKYnQzTXAtdUF2Vmo0X0pUZjFwMzVIVmxaeDZhbmE3S2lwc1pubGVVQUtxQnl4OGFaLVdkcmx6WE1CbkVJSmtZYTNXaEZ2eExQNE0wN0RwUkY0aHZSZW50UHFpZnlLelc2Yks?oc=5) <sub>Teslarati</sub>
- 📰 2026-12-02 [Tesla Expands Austin Robotaxi Zone 56% to 690 Square Miles](https://news.google.com/rss/articles/CBMilwFBVV95cUxPN3VwUWF6T2Z4akZDalZzZ3l4RTZ2Mk9lZE52TGhqQTVIWnRqWXNCRmVnS1RncktsWlVPZzlhUlAxWmZxdTVjYmNJeDZERXcwZHJMVDBDcGVCNDdiZHpyNmk0TjV1X0FjamllT0Q5cEkzeFpfSmlLUmlqZDItSU5RNTIyYmpXMmtPTUhSVncxSERjZW9hSHln?oc=5) <sub>BASENOR - Tesla Accessories</sub>
- 📰 2026-12-02 [Tesla, Hyundai and rivals take different paths to cash in on robotaxis — and avoid getting left behind](https://news.google.com/rss/articles/CBMijAFBVV95cUxQdnBUX0l1cDNYTVFiZVpBb0dZNnVaZTdUTjFTUmFKclZNYTlWSVl5STZfYjhlLURjMUVaU0xsZjNwenJMbGZ5X1NHR3J4ckJ2SUpkemZ3ckhhMk1tSU1ON1JrNTVRNHpaTjVjUG51R0J0eTZ5d0ZkeEw4cjA4R2xPQkV4aWRza2RDYjdaVQ?oc=5) <sub>Automotive News</sub>
- 📰 2026-12-02 [Europe-wide Tesla FSD/Assisted Driving (TAD) approval expected in TCMV's December meeting](https://news.google.com/rss/articles/CBMixAFBVV95cUxQSGlGTjFMamt6aVhZLVprWDlrQlJ5aW5wTXhZc2NHaTAzTGNBNWxCR21nV3dWbnVTYWxjU1V6WGtaSzJ0ZVEteHR4TnR5WkxqaWcyRUl4T3JGNmhLdkRNUG1RU3FPRVE2VmNqZW8xS25FSllmdHR2b0hsQTJ0NTkyTjVHVC1IbHphaUhtdzVuMFBKdGExV3ZRQnBJWW1TSzBsejB4RDY1ZnUtMDhFZEJ1RDdOaGN1ZnQ3REVTRGFSbTkzX1A4?oc=5) <sub>Tesla Oracle</sub>
- 📰 2026-12-02 [SpaceX and Tesla Investors Are Getting Another Business That Will Surpass Robotaxi](https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVm90Z2stWWE0VWdjZXEycnp4Vl9oYUl1cGZHVWt1RjRHY3dvRHZOXzY5T3EwMUxGYWQyU05VYUlCcUtHbXBSbGFpQ2laYVpudFZFOWlubnl3YjRhZVVOWVBSNS1WVmRxcmI3WXhqZEs5V3h5am85aUNnWWxtRkdSOU12SjJRRUdGNjRIM3ViVFBWVnNLLTNLbmxRVkVCWEM4TEJJNzdSZXlPekFKcVdYajhObF9hdDNtTUZVc0Q4OHNNRGc?oc=5) <sub>NextBigFuture.com</sub>

</details>

<details><summary><b>NVIDIA</b> (251)</summary>

- 💻 2026-12-01 [nv-tlabs/Rover — Rover: Interaction-Preserving Video Reshooting](https://github.com/nv-tlabs/Rover) <sub>GitHub</sub>
- 💻 2026-11-29 [NVIDIA/model-risk-bench — Companion repository to Risk Management for Open-Weight Models in Enterprise. Hosted in the NVIDIA org.](https://github.com/NVIDIA/model-risk-bench) <sub>GitHub</sub>
- 📰 2026-12-02 [Jensen Huang attends Nvidia GTC conference, Fox Business reports](https://news.google.com/rss/articles/CBMipgFBVV95cUxOdTNFb2c1aUxDWWxHalRJbTZFX190WUxuZXFQS3I0amN3dzhnNXZZN2VLQjlwYzRYbENOVjBzQTltVzhJTG16ZUFkcDVoejRPY1oxZ2xKMTI4NUxod1gzRVFsQVZvbkdhWWY5SUtZMEdKOUNwVFpXaElfN1kyU3VoUGJuV2NQRHA5ck9LMTFUeGd2eExySGxTQzhwUEE4M1hnMlVmMnRn?oc=5) <sub>93.3 The Drive</sub>
- 📰 2026-12-02 [Gene Munster Says Open AI Models Could Favor Nvidia Over Custom Chips as Agents Drive Vera Rubin Demand](https://news.google.com/rss/articles/CBMi8gFBVV95cUxOU0dHMGJOOXNKMkpjZlFJSjZrYmJ5b3BQcnd4MXozMUk0c3hJVmxsdHgzaDdmVUR4MjR6QUhSbE1lLXlnUms0TXdaaEttVlE4bm14M1ZBRVV0UGJxeG02dGd0ZWNqdXJyQUROVXlPLUE1cmd0M0gxTS1PNUlGenY4Yjc2TUlFR014aWNyNE5fZUNTR2ZlbWlxaEY4N05jUEFKeUREM0xTZ2NuVGFlVndEcXJEcVJldmp6TWlMZHRWNW9HM01YRlNrdHRtRkJ0UzdMMnZNS3duZmJseWQyQWJwRVZRZmtYUGlEXzZGc3JDVjFOQQ?oc=5) <sub>Benzinga</sub>
- 📰 2026-12-02 [Dane Technologies Launches Dane AiR™ DC 2.0, a Next-generation Autonomous Inventory Robot Powered by NVIDIA, Improving Inventory Efficiency by 25x](https://news.google.com/rss/articles/CBMirAJBVV95cUxPYmQ4Y1pkR2VZU1NlM3lyT3NXc2Q0ZUl3c3c2ZEd2bG9sZS1fbzdQMEdwNDhGX014dGJLNjlPUnFpUmJsSkJHcDhRXzFYcGlhM2x1ODRIQmktV3M1QkMxWU1BNEJEN1RqOXItQnVNSW1UUEZobkE5YnRPNVFnU3RPdldrY3hPektPOEQ3bkd1dGZiZ1BiRUdlaE5xY3hYMmltTzVEdm90Wk01ZkZ3clA4dDV0YnY5eDYzU3cwMVV2a1UtejBWTTlxdG5Pck53ZGdaVHdLWDJaekxjQWhkQ1pISXFDQ183dkVOX3ZWc0V5OTM5bkV1aUsxbmhYSjRnYmd3czFJMDRsQjB1VTVlQi1XZi1sWXl0V1hWQ1JveDRUMWJ6aGNxOWtxS1dXMnE?oc=5) <sub>TradingView</sub>

</details>

<details><summary><b>Wayve</b> (25)</summary>

- 📰 2026-12-02 [VCA ready to certify self-driving pilots on UK roads by March 2027](https://news.google.com/rss/articles/CBMioAFBVV95cUxPNWFpSEowVWNKUHZuMzVGUHk5WGx6UUJOM0tQNEMxQnZzLVY0UXlEVGQ3R184VnZUTG1rSWtPVUVZR3hsRHNuYTVIcU95V01Md0dSYk9Xamd6dWg1YjltTU9idEVnRHl0bEFrY0I2aU5wcTd3Y1Q1UXRjTzlEVHphRER3bnBDaEE1R2J4N2lLMkotbFNMMWI0TkRqdEJiMWd3?oc=5) <sub>Fleet News</sub>
- 📰 2026-12-02 [Motional Driverless Vegas Uber: How Matching Works](https://news.google.com/rss/articles/CBMifkFVX3lxTE1YOE9SVFJYaWxYTWsxQ1ZYVnRLVi04TEtOdDJLNDJrbWlYZTBlTThxWXN6RXdaQlFfNmhEWUU3M0NiRkg1NjY5MUZHYjZCR0J0N3dFbVowVHhoUFRaWXZfaGJjQ3NqTFNuN3phUXhIeVNuXzA3aHdDUnAyeEhsdw?oc=5) <sub>explainx.ai</sub>
- 📰 2026-12-02 [Uber Adds Fully Driverless Motional IONIQ 5 Rides in Las Vegas](https://news.google.com/rss/articles/CBMif0FVX3lxTFBXbHJNTGQ0YXpCdmp1eEs3V2F6UTQzUHhhbHY3Z0lWbVF6UTg3aWJUdEtIa2JuWktDZVFDVmt0c1ZPbGZJVGt4RTczNFZkcUZYMVRLMTlmaHhGTEE4MWt6b1JLNVdMQ3dtVTBJRV9zSlN3RGdkOTBGZGhjR1NPY1U?oc=5) <sub>Technobezz</sub>
- 📰 2026-11-30 [Top AI And Machine Learning Startups In The UK To Watch In 2027](https://news.google.com/rss/articles/CBMimAFBVV95cUxPaFp2WnJIU1VZTjI5UnplMTRkLUtaUEM5SWhzSEpTLTFMNy1mSVYxM1JGSjdsVGZZbXkwX0VuemJSTndUWTdtNFJMM0kxQnJsZHhtWXpCa0FqcnJEdDB0OUgyODBjUlJUR2N3VThONHFzeEpWaDBBWC1FYmkwa1BiZzBQVEU0Q1hidm5tODdKNjJxVV9DSV9SRg?oc=5) <sub>TechRound</sub>
- 📰 2026-11-30 [Will robotaxis replace taxi drivers in the US and UK?](https://news.google.com/rss/articles/CBMikAFBVV95cUxPYUd6NDNYVDNxSmdEVVVYbU9uWG1nVFEyNGZtOWZpN1JZT2VKSEtVYVlHWG9rYTB1ZUxXVXBrNGJ0emlmSzBOOW9qZjd6bi1FVkpod0N3LWItQWZnSkVtOVRVYS1YZjY1YlFjTm05TndDSFNhdWN3ZV9MVTVVQTNIVzdiSEVxQm9zRTFOd0F4Rnc?oc=5) <sub>Pasquale Pillitteri</sub>

</details>

<details><summary><b>Momenta</b> (153)</summary>

- 📰 2026-12-02 [Motional Uber Las Vegas Robotaxi: 4 Ride Types](https://news.google.com/rss/articles/CBMikAFBVV95cUxQS3pTdG1kaVV2VHlKSzI2c2x5dkpHYV9VelE0TFFKU1VreGNyYTFxUTVEVTFzOXlUYmRoQ3FMMmlHY2RtdUIta0t6M1Y4ZlB0bFA2WnZYcVIzNGxxcENsVmNKOVBubjl0VEYtUTRjYmIyTDN2OHphakdhWnRRdUhtV3k2REl3RHAzdDk1bWZDekY?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-02 [Mercedes splits driver assistance between Nvidia and Momenta](https://news.google.com/rss/articles/CBMiqAFBVV95cUxOUjRHMThGcmtiSUdkcFNUSWI5RExXRlVuMnRfalZBcEd3cjNYWHFJXzgxZWV2T0h3RzJEQ3Y5TjB6aUtDX3lUWVV3YVhwV3B2WUg2cENyd2pPRTJHRUxycVpORWxDbWowTXV3cW54aWVvWXNqZmpuTmpHTU5JWG9QOGVTdkVaM2VOQmVyZHZ1T1VZbDRfRzNrUHBscFVuRHFxN2xaRTNGTmM?oc=5) <sub>Notebookcheck</sub>
- 📰 2026-12-02 [In Depth: China’s Robotaxi Firms Race to Scale Up Again After a Regulatory Chill](https://news.google.com/rss/articles/CBMizgFBVV95cUxPbXpuQ3FWN0xLSU44VUNlcmhtV3lkeHk3T0RuWmZIS3hJamswcXQ3bElLTW9IdXl2alRMM2NRSF9va2tFZWRqVGJRbml2eEU1RFR3bDZzWGZ1Y2lMckl3aU85dUhLS2l3Vk9UZ3dCVGllUmRocTFZOGRseEJWN3U4YnJoZkc3SThzTG1xSzhGUjg1VE93ck9kUFBJQWhpSnBaaEo4S3B5UUZWVW02VkF4RjYxSU53V0xoekRWOVBQeEYtQVVfMjdoVVJvYkZNdw?oc=5) <sub>Caixin Global</sub>
- 📰 2026-12-02 [宝马iX3与i3登场 Momenta共研R7模型一车一调](https://news.google.com/rss/articles/CBMic0FVX3lxTE9qbXh0VkJwQ2R1MlRvLW5TN1QxN1RXMTBnOTg2aU9tQ09Gck1sZ0ExRWE3Z1F3NHc2ZXpVNXg4bjhlTF8tTHU3cFdWNmNISG9Sb2Iya2V5ajI0V2w5Q1ZRV2hHZkgtbndqX0Z1S3JQUEZkbTA?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-02 [智己 LS9 把激光雷达藏进后视镜，成了Momenta 首个采用该方案的车型](https://news.google.com/rss/articles/CBMiY0FVX3lxTE80Nk9neVpnX1hSZUNCTkotWXUwRkZxZmc5bmVJRTdkcDJxRFRpb2V5aGpjTWVndVZQMi1HYWx6b2lkRkcyT3Ytd0FuTGFKeGpkU01oeVFlODd0VGJzR0ZWWGhIRQ?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>XPeng</b> (270)</summary>

- 📰 2026-12-02 [We tested Xpeng’s VLA 2.0 driver assist on narrow Guangzhou streets and rode its GX robotaxi](https://news.google.com/rss/articles/CBMixwFBVV95cUxNWmZ0Vy1KR3QyM253YmJYQUtFZDhXNWJ5VEVtOGRZalY2cjR6ZFpFRFNVeUx3TlZvcUtPNnJEOXhSODFGZjNmbGtTTUF1Wl8zSE9YRjBybDR3Z1N6dXk0bzhTaDFadlZybnhsNEFWSXRDTGtyOTJodFNDWWEzek5qUHJfSmgyWk85Z2JuMngzUVdHeUtqNlBsQVhybTY3TUlEN056emR0SFh3SWs0MFhKZzl4ZE84VmU0dllxeDF5elNCcUwwYUQ4?oc=5) <sub>CarNewsChina.com</sub>
- 📰 2026-12-02 [XPENG Humanoid Robot IRON Reportedly Gets Rid of LiDAR, Shifts to Pure Vision Solution](https://news.google.com/rss/articles/CBMi2gFBVV95cUxOLTFUVUl3a3RTSDhhdXY5R3d0VWtVNm1JZkh1d2pZUzVTU2Z1WTRGVHJoLUtDRFVxeXZmME1LMDBXaVZFNUMwVnNIV1A4X0R3TkRMdUNPVjlGYTNxUDN3YlJfSTM0ZWttTmtiWFQ2YUxyRjl0SjlMaGRiM3lGZjNPSnE4dHNfN3ZDRExDNTd5TGJJVzhNQjVVMEZfcmhaQXBYLXVsVXlPanZDYlE1UGtic1g2dFRDdVA0SWJVa0ZlWjIzT08wQmVzTDBnVm5iRHpZdkphdW5Ic19aZw?oc=5) <sub>TradingView</sub>
- 📰 2026-12-02 [Xpeng says its Turing chip now runs every car it sells, eyes robot makers](https://news.google.com/rss/articles/CBMimAFBVV95cUxQd0lOdVN1RGY1YW9YMDAzRFBOdmV5TmprSXdjRkJOYVRKWGExNUh0T0dhOWlXcEtVQmlKeWVOZF9WeEY5R3ltTFFlU04yQ29vd3B3LW1fbElvOFdtdlpJV1FoUGw2SmRBNF9wMF9Td3ZSVm9xdm85MUxuQ0JKVkV1ZkViUkNLN21XcURyYmc4Y2F4NTBpU2ZnYg?oc=5) <sub>MLQ.ai</sub>
- 📰 2026-12-02 [Xpeng fits in-house chips across lineup in bid to break from Nvidia](https://news.google.com/rss/articles/CBMiswFBVV95cUxQXzE3UzRtY0FmNUF4V25USEJsNEtlcjVtbnpObkI0VXZYeVI2VmwtVTd6eG9aUUVUVFZwZE4tSGh6R3N5Si1mX2dCY3hZMENXbFRZcXV2ZHJabGZYa3paQTdVRTZPY2pzNEVBQWR4dDlhZ3FMcVA4ekxxTzRNX3BROUZXZ2ZtdU5fTmJPdDVDeXd3RERScHIwZDN5cFVGbElldVJUR3J6X0htRUNkU2J4dG1Ubw?oc=5) <sub>디지털투데이</sub>
- 📰 2026-12-02 [XPeng’s Humanoid Robot Drops LiDAR and Depth Cameras for Vision Only: Report](https://news.google.com/rss/articles/CBMirwFBVV95cUxPSzJSdTVjTmpMSmp2ZG9KemllcUxaZUo3Q25GOWhNT0tyZElERDM4RjMtX1llNk51Q3lUV0s3cjZFVnlWWG8tZjJ2b0tzUGtlSGh1X2JBWU1fWTFEbTg5REJrZFVhX3YwWkx5WmJEWE5Sb1FnMC1HNm1rcDk2NFFwd1FXc0Jhd3p3SnFJd0xHcVh2TFp5XzZndDJHa1Z3WS00b05qSmNsWDlDN2UzUlJN?oc=5) <sub>Electric Vehicles</sub>

</details>

<details><summary><b>Li Auto</b> (180)</summary>

- 📰 2026-12-02 [Automechanika Shanghai Opens, Expanding into EV Servicing, Humanoid Robots and Drones](https://news.google.com/rss/articles/CBMidkFVX3lxTE84UEllVk9OUXU2eGc4aUVxUGVieENLZmNkclRpdEJyQk1jWnIzSnNaT1dLeGl5OVhGeVNKUGNGcWh0cGxNSDBFNzV5T281Z1MxcUZ5WTh3NEZtVXJ2X3RZWEgydE5USkVHSy1iSzY4QTBseE1Ecnc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-02 [Li Auto debuts right-hand-drive Mega at Thailand Auto Show, expects overseas deliveries to begin in Q1 2027](https://news.google.com/rss/articles/CBMihAFBVV95cUxOdXRrd2pKTDdCSDV3UnN3MDY2UWhYeUlrSl8zMk96alZ6dmF3RzFLcEVwaVB3a0xsSmJuUDdEZU9VQWQ5eTZIZTI0MXNpa19QTEVwXzl0bURzSzNYd1luX281WUpJcHpzTG9peXp6VnJ6R2JpYS1vWGZKNTRsNzd0UUhELXg?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-02 [Shanghai auto aftermarket show highlights EVs, robots and drones](https://news.google.com/rss/articles/CBMiggFBVV95cUxQbEM0M2VWV2RPWkc0NFpIZm9MZHFJejNXMjAxN0hsbGExZHJJUVZvSVgzTTkxbEdkbUlNcFA0MU9xSUFuQ0ZhRFRodm9sbS1WR2x3dGdzM1VRZ2JRaEFUdUlRTjFSLTRkVm5YeUVxbWNmU1NYUEFPdDQ3aElmSlpqV2FR0gGWAUFVX3lxTE9CUGdDN1B1MlJKQ3dxSTdaXzdIU19DWmNXRUtfU1JwVE9zZ2Nmc2pwY1JCM0NkMkhKcUVqSFZucDhnX0Yyc2FxQVlkalJzV3BhbXU1akU4Wmd0cVN1Tm5zWkpseWtsS1FpWTAyQ3hXYWN0S0k5M0tZc0piQUozUlRlN0xHQWxRUFBGVW9RSjVIZzlWQXlFUQ?oc=5) <sub>Chosunbiz</sub>
- 📰 2026-12-02 [女子买理想新车仅2天，要求换车被拒；客服回应：事故属辅助驾驶问题，将升级优化](https://news.google.com/rss/articles/CBMijAFBVV95cUxQWUdTSHNqSzB2Z0FMS3p2c0NnNDVZMmtJWE5NVDZ3MXZkTi1QQXRXMXRJLTktREkzUlRaSU91OVg5MGUwalNSRU5JNmZ4UjJOZ0R3VGVmUDdqR3FMaXNoTkRpQmp0UGI1UDNrT0NWdlotMWlXdFhCcVU4a25hSURkb3gteTV4LTRjX0pxVA?oc=5) <sub>Sohu</sub>
- 📰 2026-12-02 [理想ONE 2021款还值得买吗？3个维度说透+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBEWHZiSW1nQnhHWDBkTElIVE5HV2pNRTJQa0Z4eE9MOThFbWF4bjVJNzQ4UEJaUXI0OFpNVFkxdXJDRzBTeFJIc0dXUEwxYUc0aERHbFBndWNvSnlHQURN?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>NIO</b> (235)</summary>

- 📰 2026-12-02 [Nio Says U.S. Ruled on Its Driving Chip Days After Foundry Curbs Tightened](https://news.google.com/rss/articles/CBMiqwFBVV95cUxNM01HTWdOQ3ZjWWljQUFYeUV1RzJoNFpVUWh0bGxOSzBiLUZGTUlaQmlMbUlIbEpBcWxpV0RhUmo1bUIxQXJqUjM1ZUdodXA1NjVxTGJtRU1zOUh2WmRjcDkzZ01GYXRtd19HZVhURnRLMUcyMVBPVDh1Xy1LdkRoVEp0Sm8tck5FVk1RWU1BTzUtRE1hbVVIUDR6S0hORUwyUjAxQW9yZ2ozLTQ?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-02 [Nio plunges 10% in Hong Kong as weak Q4 guidance and cost pressures weigh](https://news.google.com/rss/articles/CBMihgFBVV95cUxONUVyRFhna0pIQXFhN09ubFcyZEd5M2JNSXgwYXIxM25yT21LU0NodmZMY25BaktnNlBuUjNZREJ3TFJibWw1NFNNY0k5SDlWTnVOb2I2VzEwR25LT2tCcS1tLWJIRXQ1RWF3ZWtFNlJpTFMzS19qbmc2cE43M3pSSFBtSUtMQQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-02 [Once-Bestselling NIO Products Lose Momentum: Is NIO Trapped in Another Deep Performance Slump?](https://news.google.com/rss/articles/CBMiU0FVX3lxTE1SNjFwZUtqNWk1QzFpX0dxR0h2X0lPb05sS09fX01TX3FGNkM5R3NCVHMtdGFJVlFtNDdwSjdTWUpvSlBlRl91bGozdVdza21oQVpR?oc=5) <sub>eu.36kr.com</sub>
- 📰 2026-12-02 [Xpeng exec says China's legged robot export controls won't affect Iron, H2 2027 global deliveries intact](https://news.google.com/rss/articles/CBMilAFBVV95cUxQODNMeHc0SmdOQWJad3pPZ1ZQYkJ6cFJja2xnMkp5ZElES0lEajNDVm5zVTZlWHEyb1F0Y3lrei1WcTdBaHFtWHJnYm1HckwtRWktNkFvRldWcDFVVm5yV0dkazZ0VXJVUmFUTW1sUURqNC1BcmR0SS1ZaWREYm9HT3hCYWNKUHlJZVBXVlhTRWFhWkxQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-02 [BYD mourns Warren Buffett, credits early backing for fueling its NEV push](https://news.google.com/rss/articles/CBMiakFVX3lxTE43a0pDNXJzdXRCQno3a1Z0Q1FpSTJlR0tUZTNGVzl3eGh2MUt5Q1ZjV0pHNWlMY1JVUDhONWl4UjZfTkc4S1V6ZzBad3lkTkludlVZVmItZWo0M1BianFBX3BYZHRVMVA2ZXc?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (375)</summary>

- 📰 2026-12-02 [Chery Group November sales edge up 0.85%, NEV sales top 100,000 for eighth straight month](https://news.google.com/rss/articles/CBMia0FVX3lxTFBRbUpKek9RVW1hTzAxTFMzWUdBSF9kX3hJTi1QdFUteExzWjYwQVRYQ1pYMThwMWlRR0JjdGN6WWtzWUx1ZThHRERuWjVIaGxZdHltd0FPU0t2RkJqbXQyTEw0NjZKbFpLbG0w?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-02 [SGMW’s Huajing joins CATL’s EV battery swap ecosystem, first model due in Q2 2027](https://news.google.com/rss/articles/CBMitgFBVV95cUxNUzZ2Rk1mZm9kYzcxM0pJVnNwWEs5YVpZMC16amJxZTRQM3drYVBGSWNtaFJOaEtyQTkzSnN1M1ZhZDdfdmY1RG50d0gwSmE4b21SR2Y1RmlCa1k4OW1aSVlLeE91UktxTEJrNTNfcXJzeS1tOUFwdHQzN1FGUFgtUjhqc3FGRmZQQ0dDODV2dmRlMmhpVWducnZNcXNzbmczWGoyS3gyekdiMm92UURVSmdGVVFyZw?oc=5) <sub>CarNewsChina.com</sub>
- 📰 2026-12-02 [Waymo selects AMD embedded processors to support autonomous driving expansion](https://news.google.com/rss/articles/CBMinwFBVV95cUxQYjd3bEhWVmxOZWNjaFJKVjZ0R0x6UlJSMHBqMDBKdVRaVlpzaDUyN0Z2R1N2alFoVk9oT1JHVVIzQWYyZlZieXhoTGlNS2tCLXBlRnR5NmxpOFVXemhoMHhSMXFaMTNKbVV5TktrUG5QU204WHZkZTZfUVV1NGZjSGRFc2ZrSzR5ZFZLZ2Jnakx0WmFuUFppMWxaeDFCV0E?oc=5) <sub>digitimes</sub>
- 📰 2026-12-02 [AITO Unveils Upgraded AITO 7 with Seven Key Enhancements at Auto Guangzhou 2026](https://news.google.com/rss/articles/CBMisgFBVV95cUxOQVNrVENjWlpTWk80VlBGMXZlS3R6VEEyZ1h4bmQ0a0E3bVpfRkJyYTBoRGdaVllLQmRfaU1nYUU4LTRhc1VVX3hZaHN5YldwZ0RuSkdjcGZnUTlJN1VGNlNobVhCVFM5UlpfdDEtQ0FHc0tsRnJ6LTJPcjlaemEyN2E4UWU2a2wxejNXZXNPTm9tZmRPU0RPX01aYmViTFJ0TDhhZ1FpaFpnMndOMjZUZ2ZR?oc=5) <sub>Market.us</sub>
- 📰 2026-12-02 [Tesla China November wholesale sales edge down 1.12% YoY to 85,729 as 11-month total tops full-year 2025](https://news.google.com/rss/articles/CBMieEFVX3lxTFBMZ1ZiWjdBTUlsdWlqMTB4WUtOSExOR3FDVnZvRjkwcVp4UjlpZ19KVmpFcGxHYzFHVVdaMXl2RUZ2ZE1pb0c3bGo0d1dVRk9WVVdrMUFHYm9XSEFUWVdFQXBmVGVMSlRCMldJS19laUxuSHMwOXNrRA?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Baidu Apollo</b> (41)</summary>

- 📰 2026-12-02 [In Depth: China’s Robotaxi Firms Race to Scale Up Again After a Regulatory Chill](https://news.google.com/rss/articles/CBMizgFBVV95cUxPbXpuQ3FWN0xLSU44VUNlcmhtV3lkeHk3T0RuWmZIS3hJamswcXQ3bElLTW9IdXl2alRMM2NRSF9va2tFZWRqVGJRbml2eEU1RFR3bDZzWGZ1Y2lMckl3aU85dUhLS2l3Vk9UZ3dCVGllUmRocTFZOGRseEJWN3U4YnJoZkc3SThzTG1xSzhGUjg1VE93ck9kUFBJQWhpSnBaaEo4S3B5UUZWVW02VkF4RjYxSU53V0xoekRWOVBQeEYtQVVfMjdoVVJvYkZNdw?oc=5) <sub>Caixin Global</sub>
- 📰 2026-12-02 [Tesla, Hyundai and rivals take different paths to cash in on robotaxis — and avoid getting left behind](https://news.google.com/rss/articles/CBMijAFBVV95cUxQdnBUX0l1cDNYTVFiZVpBb0dZNnVaZTdUTjFTUmFKclZNYTlWSVl5STZfYjhlLURjMUVaU0xsZjNwenJMbGZ5X1NHR3J4ckJ2SUpkemZ3ckhhMk1tSU1ON1JrNTVRNHpaTjVjUG51R0J0eTZ5d0ZkeEw4cjA4R2xPQkV4aWRza2RDYjdaVQ?oc=5) <sub>Automotive News</sub>
- 📰 2026-12-02 [Hyundai’s Motional robotaxis go driverless on Uber in Vegas as Waymo goes solo](https://news.google.com/rss/articles/CBMimwFBVV95cUxNNHB4Y1lyZmtVVjI2bDA4cGNZbFJDSm9BbHcwamtPcVY5Y3QyVGktNnpULXpmRWFnSWQzdS1sU2tuRHdqUEdxU0ViSTMtakRma2RGeExXd290ZVpPWERPUnQ4d3RmaVpYakNWcHlnRGE5ck52cEpLZU9iQ1pwMXpOX0xYLXltcUxYcjNpdkJ0X1BVVERoUzFnemg4Yw?oc=5) <sub>Electrek</sub>
- 📰 2026-12-02 [Gary Black Warns Self-Driving Is Becoming “More of a Commodity.” That’s a Problem for Tesla’s 194x P/E](https://news.google.com/rss/articles/CBMiwAFBVV95cUxOX1pPTGhlbW90czNWWjMyZVFLM2NLdW5ENFQ2RXVhZmw5QmJrRldoLTRQUDhUU0VEV0NvQkd0Y2xidGhXT0RIb2VNZ1FDeGpJREN3Y01CcmNZMWhQVlVueDI1S1Q5azFYbGtvSU9Ubkp4dGxuZFhpVmROWFlFM1psTjJ0TnlDbUUxal9jUk1sUlNUeVhGZUNZcXhCVXdwSjA2M1FtdzFaVU1JZWFYVE5ra1BQYVFKa0RqME5USHc1eDU?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-02 [Kakao Mobility launches AI smart parking app in Saudi Arabia’s Diriyah](https://news.google.com/rss/articles/CBMivwFBVV95cUxQMEtOVC1HNWxlZWtYY3FqUHJTYU51Vi1WSmVjaUxQRWlTeVE5cml6OGZzTHl2ejcyNTdPb25udFRxWGxHaTJpX0VxRThMWVJUX0ZQeTYtMEhWdzY3dmphdUdVb0RZck5aUXlDaXhWZUVYU1lMX3F6WmxTSmFCS2ZrOTZEaUZvNlNBUmp2UThKQmxpdTlGQmxaZWR4Uy1rbU1Qbm1XVmhNcE5idXJVY1NRcnkxQ08tcDhYYUhUWk15Yw?oc=5) <sub>Korea JoongAng Daily</sub>

</details>

<details><summary><b>Pony.ai</b> (166)</summary>

- 📰 2026-12-02 [Gasgoo Daily: Chery Sells 274,851 Vehicles in November; Pony.ai Gets Changsha Robotaxi Test Plate; Joyson Debuts TeleHand Pro P21 Dexterous Hand](https://news.google.com/rss/articles/CBMiqAJBVV95cUxPRjFEV1NFSnRjZENNQVV6UnVTUUtzS2o0ZV9SVEs2aWtvc3pPMEtRZllCcFE0Sm1NWV80Qi1TRUg5SGFZWmpsaVBReXF0ZTNMQURlai0zMHptM1ZxX0RaN0pzS2RINW1FSU5PU2trdzF0aEtYRWp2eWEwVlhGQWVyZmdrdnJzVEktR1JKOVJ6SHdKbGFCMVRZS0l1WXNBSWFCOG4yRU1jWWE4OGh0YURKaW1SdWJNbTVCNVNGbDFKX2FISkpxZE83VUtuOWJmSTBqeE5LYnlkQmNNTjR3QV94ZjI2VFVVNXBWbE1VR0lxQTF2bHpxdmRGRGtsbUQwTzF5NC1rZ3ZnSVlsQU1uSTRQWm1GSFlpRVRxcUtmeDJlWVVtQUVmNlZFRw?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-02 [Pony AI: Spotlight On Regulatory Progress And Peer's Disclosures](https://news.google.com/rss/articles/CBMirgFBVV95cUxPdHFmQ1dReEhhNkV6SmRjeFhkTWZCeDFnTU1TUkhvaTBtblhoaFhWVmpMWkhiMjVkM1prYmg3TnhPbFpaYzZIS0c3dWRWNW9FcU1KcFY4UGZvdEt5dWhzckdxbTB6NFROWllfYjYyc0ctZHE5ZWxic045MXZ6QU9uR2FXN0MxeDlGZ3J3SWdVY3FxNUNVRG12Q3M2YUFuVnV5Z3QxalhzdEtGX2ZncHc?oc=5) <sub>Seeking Alpha</sub>
- 📰 2026-12-02 [20 个城市4 万辆车小马智行的下一关在哪](https://news.google.com/rss/articles/CBMijAFBVV95cUxPV21IZVF3TGNOQjQ2STJMTnhxN2xYdzU0RUx2MzBHdkFoQVU3SWJ5eWZoSE1KYWpZVVlJdWtsZzNsMDlVbmU3LWtnUkV0NHpjRXlJWkxZbnk0aDNqTXRZRUxRWEs5b3VIMkhsMzFtZ0JCTXhWeGlsMDNjUF9UeWlmUWowaG9IZ1J6eGRJRQ?oc=5) <sub>Sohu</sub>
- 📰 2026-12-02 [小马智行长沙获L4路测牌，广州覆盖超1000平方公里](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5UTm9QYUFqMlNNMlhST0RTM0p0UVY3NXhaSTh4aW9iX3prRnFTNE4xQmRTWnNfWTNyelhEZmk0NVR6d0g3SzdrbGhyV2xNdU52MUhTeFh0S0xtRGM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-02 [都在测L3，敢对120km/h 兜底的车企才真正入场\|小马智行\|百度萝卜\|比亚迪\|文远\|L3 自动驾驶\|无人驾驶_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE82c21SeTdyVGEwVjRFeHZHcF9saHM2SHBOLWUyZF9OeHdlZEJIc2ZmMzFSR1RkckZqclZNNDdKVGMzamZUUWR1YUsxMjE0LU5HRFV1UlhZTmdGYjBYWmMxTEJJUQ?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>WeRide</b> (151)</summary>

- 📰 2026-12-02 [Gary Black Warns Self-Driving Is Becoming “More of a Commodity.” That’s a Problem for Tesla’s 194x P/E](https://news.google.com/rss/articles/CBMiwAFBVV95cUxOX1pPTGhlbW90czNWWjMyZVFLM2NLdW5ENFQ2RXVhZmw5QmJrRldoLTRQUDhUU0VEV0NvQkd0Y2xidGhXT0RIb2VNZ1FDeGpJREN3Y01CcmNZMWhQVlVueDI1S1Q5azFYbGtvSU9Ubkp4dGxuZFhpVmROWFlFM1psTjJ0TnlDbUUxal9jUk1sUlNUeVhGZUNZcXhCVXdwSjA2M1FtdzFaVU1JZWFYVE5ra1BQYVFKa0RqME5USHc1eDU?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-02 [Hyundai’s Motional robotaxis go driverless on Uber in Vegas as Waymo goes solo](https://news.google.com/rss/articles/CBMigAFBVV95cUxQUzI4bnFOX3JoeVV4bGEwbmh0UHI3MTB2aDJvT0prS2hLVmpRWjl6cjFPZFdfQUVjUDltbHdid1RZbThOYzJ6eWVKOUxhN3hRZUJMMktHRWdON21HWHBkN3NLSlRYWENBNlZMcm9RNnVGTEQ0SmdhWkNIc1RJdjE3Mw?oc=5) <sub>Electrek</sub>
- 📰 2026-12-02 [In Depth: China’s Robotaxi Firms Race to Scale Up Again After a Regulatory Chill](https://news.google.com/rss/articles/CBMizgFBVV95cUxPbXpuQ3FWN0xLSU44VUNlcmhtV3lkeHk3T0RuWmZIS3hJamswcXQ3bElLTW9IdXl2alRMM2NRSF9va2tFZWRqVGJRbml2eEU1RFR3bDZzWGZ1Y2lMckl3aU85dUhLS2l3Vk9UZ3dCVGllUmRocTFZOGRseEJWN3U4YnJoZkc3SThzTG1xSzhGUjg1VE93ck9kUFBJQWhpSnBaaEo4S3B5UUZWVW02VkF4RjYxSU53V0xoekRWOVBQeEYtQVVfMjdoVVJvYkZNdw?oc=5) <sub>Caixin Global</sub>
- 📰 2026-12-02 [文远知行-W(00800)授出967.35万份受限制股份单位_经济时评_财经](https://news.google.com/rss/articles/CBMiYEFVX3lxTE9mcFpYcTNKN0dlaU5xUTloOFJmQnZyS1h0SDBBczZDaXFDZzhqSkYwSmpWYzg2ZDNVOTJGN05TZ2cyYTkydG9tcTZXWjJRai13WHg1cVhZNUJWTmkzbzlJVA?oc=5) <sub>证券之星</sub>
- 📰 2026-12-02 [文远知行-W(00800.HK)授出967.35万份受限制股份单位](https://news.google.com/rss/articles/CBMijAFBVV95cUxPdks5cy1sVUF5MEVBY19zZFA3RUV1bHRCdEtFakVBck01WjNoWTU2eE5LR080UHM5aGxocmJDeEVrZ2hZYk9MX3VPMEJoVDFYaTY2RmZLTFVtbk5mN1g1VE9nUFRKVTRVeDRPVzRPUlpYcFF1bFBPOFd1ZENMNXVrU3NGWkhLWmVBZS1kaQ?oc=5) <sub>Sohu</sub>

</details>

<details><summary><b>Horizon Robotics</b> (131)</summary>

- 💻 2026-11-22 [HorizonRobotics/holobrain-0.5-homepage](https://github.com/HorizonRobotics/holobrain-0.5-homepage) <sub>GitHub</sub>
- 💻 2026-11-22 [HorizonRobotics/HoloBrain](https://github.com/HorizonRobotics/HoloBrain) <sub>GitHub</sub>
- 📰 2026-12-01 [美国BIS新规冲击中国芯片业：地平线余凯回应备货可撑4至6个月](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBucW0xNkdDMXdrc3ZNMnRQdVk3MjBXbTVkeDlkM1JDVnN3LTg1UHZPTTJkZ2UwY2xvdU95anJQQk9UR05JZTJ0dndaY1dLWW5yMXhjSjNLMGM0MkJr?oc=5) <sub>电子工程专辑EE Times China</sub>
- 📰 2026-12-01 [Haval Dargo, H6L Launch with Journey 6M, Enabling Urban NOA](https://news.google.com/rss/articles/CBMiuwFBVV95cUxNa3ltbUtMeTdpXzRSS0JIV1VSeXlyX0VsalUtSVdBdzRYNlpteGNudlhHcDl1eVlkTGYwUnlCT1UzbjJRUFFQWnpsLTFsc3EyZXZUNjFHX1BqUUwxTG96WUpFRWNPZk95cWlqdUZjWkY0Z2QtMGp2c3AwSl9jbE00UEFaWTY2dFdYeGJlU21COXgxUUFDcEZiOW9taUVFay1Jdk9pNnJPeS0xbVplU0JyZmlhRFFUa2Y0NkFj?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-01 [The Next Battle for High-End Intelligent Driving Lies Below RMB 150,000](https://news.google.com/rss/articles/CBMizAFBVV95cUxQWTdsOXg0QzJ6SDJ4YUJJdDNDazRzZ3loUkxtYzJjWFhLejVUUkhhMXFuSW9QZDdKMW5PVlhldHR2RGN0ZGl3SnF0U3pFYUY3UzJidndmenhFNnV2TnptSE5KVVBpRlpjdVJ4NDFsTk9aOVNhU2JiN0xTRHd6TVEyd0poR0lBWkpyNDlfQW5ZVWZFREpZN241X2Y1RkxWU1ZmV2hOWkVpZVZjdlA5WDRSbkJDT21oN0ZvNTJNb3RiSkRrR2h4M0M1ZXNTOWc?oc=5) <sub>Gasgoo</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (15)</summary>

- 📰 2026-11-30 [高阶智驾的下一场仗，在15万元以内](https://news.google.com/rss/articles/CBMifkFVX3lxTE03MGVsNFM4WWJhTGlxOTN3WWYtbXduU2FwdEJzUmFETzFyOWQ2TWdRT0w4ZWlVOGtUM1NpYXBPc0NVMzdpV19UZ1ozU2dSWXNiNUJiYzBMMUlJQURnNU5NYnVtaHdFUHAzWm5WUDdMU2tzWnpQdVJ6TUdZTUtxdw?oc=5) <sub>车行杭州</sub>
- 📰 2026-11-30 [【视频】算清三笔账，奥迪E7X和特斯拉Model YL到底买谁？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1XUU04YTBWc0tvMWRWQ0NTRUVXcWdLT2xJRzYwejBPN1Juc1ZDMk8wdWdGVXRoOW5OUmlrNUt4bzZ3RUdoWHlXUlBVQWJZRUZqSGoxNlVPVWdnLVU?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-28 [顶尖澳门彩098258联名空调亮相：以冠军品质定义智能温控新标杆](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBXWkNXS0UxcFBzX2pVV3dBcGVURVpmVUk1RlVKYkZtWUkwVTRvSDdaSmxTdUVFcE9TaW4waFE3SFpSeHdSWEkxWU1FeENLYXFrUVNZ?oc=5) <sub>集微网</sub>
- 📰 2026-11-27 [元戎启行的这个RV方案感觉已经很接近特斯拉FSD V15了[哆啦A梦吃惊]猜猜看哪个车型会首批搭载？ ​](https://news.google.com/rss/articles/CBMigAFBVV95cUxNU2l1S0NlMGl5NTZ0VTFfbFpmdVd4VlVndU82YkFrRnZYeFR5dmxSakc3OWJqalM3Z21mX2x0Y2xoNzBRRXJpeG55SXlNUU5NTFZBNDNzRDYtelRLY1NqT3ZZdFE0Zi02aWJ6U0lvU0xuLVBIc0k1WktCamd6dnEzTQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-26 [特斯拉Reality View引关注，元戎启行发布深圳街景渲染视频](https://news.google.com/rss/articles/CBMigAFBVV95cUxOWXVweWkyU3RMMW1URnhrSHJBWkdfLWtVbEdUUkRjd0tPZUM2WDFybUVmRjcta3MwWHRWYjA5Z052dG1DTDFrdFJMRURXdE9KeGM0NWF3UUNNTDl6STZnbkRaZjdFRTJ4cS1mZE9EemxUd01kOERvaVUtS3VYWjdraQ?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Mobileye</b> (18)</summary>

- 📰 2026-12-01 [Waymo Taps AMD Chips to Power Its Autonomous Driving System](https://news.google.com/rss/articles/CBMirwFBVV95cUxQX09iUUdEV256cl9FRndXZjlsZzk4UGxQRWpSU3BjYkUybC16R1JxYVhVQVZMM0NmR2JhWVhYWHhQblNlaDBmcGE5dHFlY240UFhlZGQtZjRUOTFmZ1FrcTgxeUljdFhBdkNQdENiS3BhTFNvRndTWUZIZzRreko5dnFWZ1lzenRaWHU5QWxiWnVlYkRyaGItbXVfLU91NXBaNDBaZ0NrRE14bnUyakJz?oc=5) <sub>Bloomberg.com</sub>
- 📰 2026-12-01 [Israeli billionaire Amnon Shashua in talks to sell One Zero bank to Isracard](https://news.google.com/rss/articles/CBMivAFBVV95cUxPaGxyVk05OGJNUXFFaS15NVVINUhiQnJlbF9YbHl2VEhDRVJ3ME9XTEtaVkpxUVBpQ1FjUWk1amR4OW9XUWFXd3d0YXd1TWJiWmUwTUpzeXdCSDBFeld1alN4VnhVSEFmamxRcUpNSUYtSERnLWY5WkVzaGUyT3luNE04bExfUG91aVhqdldQajBNNmZfbTBwMExjblZBb18xTHRkbnFaM19MMVh0TUxqSmQyRURrNTZhY2MtRA?oc=5) <sub>Billionaires.Africa</sub>
- 📰 2026-12-01 [Xpeng says its own chip now powers every car it sells — and eyes sales to rival robot, EV makers](https://news.google.com/rss/articles/CBMidkFVX3lxTE1VTUNCNC05YjBNd0NKSEZwTGZPYWhSMXFjbVhkVkh5WU9IbGNrbEl4WXY0dWsxT29ZWDJiWjg5S3N1LV9RY1VnUGJxSGlMd203dnI2MFI1RkVSX2xGMEJqcXJvR2ZFMjVRRFpCZzhJQzMxOThPM2fSAXZBVV95cUxNVU1DQjQtOWIwTXdDSkhGcExmT2FoUjFxY21YZFZIeVlPSGxja2xJeFl2NHVrMU9vWVgyYlo4OUtzdS1fUWNVZ1BicUhpTHdtN3ZyNjBSNUZFUl9sRjBCanFyb0dmRTI1UURaQmc4SUMzMTk4TzNn?oc=5) <sub>CNBC</sub>
- 📰 2026-12-01 [AMD's Waymo Deal Is Bigger Than It Looks](https://news.google.com/rss/articles/CBMiwgFBVV95cUxPMzc2bHVVTnFOTzNCUEc1RXVLYnpxOFI4YVg0ZnVPdkhtcVRRbTJubUJkWU15QmlEZjZtMzdtOUo4aHNHQmtaVFpyeV9Gd2pqMmxCc2hUTnVFRjYwX0dKZUZkU0VLYzBfUFlPNjhJYTNkYTNOYjhidXdSWHlYbF9jTTJMTFdWMGtocnBRMXlydkUtdkh2R0xEbF8wSzN4UlRBN1JpQmRSd200aHYtaFA3YThqLXEwb2dIRWlwdWhseWxFQQ?oc=5) <sub>The Globe and Mail</sub>
- 📰 2026-11-30 [Beyond Tesla: 2 Analysts Bet on These Small Humanoid Robot Stocks](https://news.google.com/rss/articles/CBMipAFBVV95cUxPOWlLUElUc3p0ZW9YZVBLVmZCSW9HZFl5enlXeUpoYVhiY1cyS1lkcXk2Xzd5RmJPTDVQV0JPMlRUekNDeUZFREdHd2V1MFc1ZWJIdVFwQjZOYnJqd2VOYkRNNDVhUzVaeDFVdXVJVFRQTVNMWmFnX1Qwbm1Kb3NzTXU4dzZHamhUbkpYVHRnUnlKVnhBOFJWQnJrREVXYXEtMm5BeA?oc=5) <sub>TipRanks</sub>

</details>

<details><summary><b>Aurora</b> (31)</summary>

- 📰 2026-12-02 [Kodiak Publishes First Safety Report Since 2020 as Highway Launch Nears](https://news.google.com/rss/articles/CBMipAFBVV95cUxQSmttdERMbVhyUm5SRzZPMVVINVR0T2w3RkpiYkVEMW1FLS13dTlhanJnV1BEMndtZ0lwcC1ZaF9nMGN6RHBPaVBiV3ZtWEpMWHNOMGxjbkRhYTdGOE5paUx0TFRRczNNcG1ITHRrNEhFVTYyRVlUa3l3M3pwbzVXczlGMFRQV2p2V3ZqRWJ4cjdzWmxZcWt3djU0cGhUanc4Z1g3Sg?oc=5) <sub>Advanced Clean Tech (ACT) News</sub>
- 📰 2026-12-02 [AUR Investigation Notification: Kessler Topaz Meltzer & Check, LLP Encourages Aurora Innovation, Inc. (AUR) Investors to Contact the Firm](https://news.google.com/rss/articles/CBMilAJBVV95cUxQYVl3Yklld0NFTWNNazlfN1ZaZzVOZWFYY3N1UUhKYWdiRGx3ZzB4ektzcy1reXRfYjJiZHo2bXJFUTN2TmMzWTJWT0VBWE10ZFBEZnNZeUlaN245R3hSdk9Udno1anFwX2JMLUZZOHUwcUU5UkVEblVaWmR5TGFMaWRYWmQ0QkZDcHFHN0VXQU44MXhNZG5YQ280c25VbFJkMTYyU3h1WktrNUpCTzhKY3ZHVkFYWkhvQUZyZnYzdXFiekczbGZpQ2w5ZFdqbUI4bWRwVmg4cG0wbWlIRlB5a18zbTBHMWlaYWR0NklCbzdDajNSOWlvUk00aHVNVE92WkpVQWxEVjVFZ3I2NHFUbjJnV2Q?oc=5) <sub>PR Newswire</sub>
- 📰 2026-12-01 [Kodiak releases safety report ahead of driverless highway launch](https://news.google.com/rss/articles/CBMiswFBVV95cUxNLWRMOE92XzltNVRrN2t2a0R6YWU1a1NyanVUUktGMkhHN1JrekxlYnk4a21RWVM4c2p5Wk55blZxaFh1b1FkNFVDWFIyRWxZNHlpZVVJczgycjRqbWdVXzVDT1AzUXF1Q2dNeF85SXZ0VWpjQndPTGVJVmx6cm95cjROTXZMQ1hneDZSNFNuNWk0RjJwVHNfWDU3REpfZHNHYmRPdkdTYTI4R0haOWlvTWhfSQ?oc=5) <sub>Truck News</sub>
- 📰 2026-12-01 [AUR Shareholder Notice: Aurora Investors that Suffered Losses are Reminded of BFA Law's Ongoing Securities Fraud Investigation](https://news.google.com/rss/articles/CBMijAJBVV95cUxNWkloZ1hXNVhuejVfaHI5aXFyaGdoXzNhOFFlanJRRXFuNUxQbWtXOUJnSnVXb3FvOGkwVGZ5VEtMaGdUN3hlSWJRMWJraFN6T05wd3k3M3RMdU8tWDBfSXhEQ2tkTENSS1NQRnZWU3IzVDBORnd0Q1MxSHFqRmlubjVEQl9QTm5zQ2pEeTlaN211endtQmgxaXhwM3pDMjFYZDBBaDhqN3ZGdm9MWWFaSlVDQ2RUazJEWU9sbnZzU0VuTC1nc3U1MlpKOVhPMWxWQXNGaFd1R0hBcXQzYUtQd3Rla0JLNm1vVm9WOTZNNFdwZ0h4VmlrelhuNDc3SUp6VEEwUWtKaHZ0bU85?oc=5) <sub>PR Newswire</sub>
- 📰 2026-12-01 [Kodiak rolls out updated driverless safety report ahead of IKEA launch](https://news.google.com/rss/articles/CBMifEFVX3lxTE1vVmNrSV9waVhHcGRiNG1wZEhqOG14dTlObHp2SU1HanlpRE9aMGgxZllaaUV6MTBFS0RsbVU0aHhZX2JoR1lyemxuR1FobENqcFJTTzM0aUg3NEx6REFLNFRMeHlJLUhWd1hyNmpoUjRwYThBeWpsWUg1TDc?oc=5) <sub>FreightWaves</sub>

</details>

<details><summary><b>Zoox</b> (94)</summary>

- 📰 2026-12-02 [Zoox Extends Robotaxi Rides to Nearly All of San Francisco](https://news.google.com/rss/articles/CBMiogFBVV95cUxQd3NhWkFucTFvRzFGeW5XVU1mYlZnZEhZSzVmZi1YZmtSRW9RS1Y5MmZmOWdVc05MOHhNTzFuWjFJcjcyZUtfcGdzVFdRaGtMMGMxOEp2NUlOU1RGV0tJb2paWWZPTjN0NXowQ0E0ZUhNdVloMUswcUhHMzdxZzNHRXJLY0JYN0ozbkUwb1Znbko2d2ZsT2dFdFpUMDN5U1lMTHc?oc=5) <sub>The Defiant</sub>
- 📰 2026-12-02 [Zoox is expanding throughout San Francisco. Here’s where the robotaxis can take you](https://news.google.com/rss/articles/CBMilAFBVV95cUxNTEUtZTFvY1REQnJTWTM3X1p1X0tmREVDSEJucjRkRllRcU50cVY5SElEU1FTNHJ3MXNkRUVlMHFxaDdLQ050VzVRSU1yTmo0Znpibzd3cGxyTzdYc1l2cUM4aW5BRjg1NGpEekQ2UkNCZGR0NVZvNzJkRnFVbHpvQ2h1cUNvMWFobEh4VmIydU9ReHVy?oc=5) <sub>San Francisco Chronicle</sub>
- 📰 2026-12-02 [Motional starts fully driverless Uber robotaxi rides in Las Vegas](https://news.google.com/rss/articles/CBMiiwFBVV95cUxQY1p1M1R1cENVUWRIdXBHYUQ4VWUySWg2MUlwRlVJZWI2OFBtd2g0TXlzMHRkdWYxXzFDb0VYanlVUTVOVVRaN2RKTUZHYUw5Y2dUdEE3UXhwbDU2WGt4cnRpRTQtOEVZcXNkTGt2TDV4MEd3VnFYcEZWVC1HYWlSY25CVGRwWFY0VGs4?oc=5) <sub>Drive Tesla Canada</sub>
- 📰 2026-12-02 [Motional Sets Las Vegas Launch for Driverless Uber Rides](https://news.google.com/rss/articles/CBMinwFBVV95cUxNbkNjVjNQbkhsamEzV1Nqc2JObTg3cWRwMVBUeW1uTkQ4b2JpeURjSmgxTDJIWWtqcVpMbGFrdExweXNqSHdJaFNCWHUxM0ZsaUJBbGoyNE12S0hiZHRKUkEwZVBKd1NJWmVsaXVMMHVrUzdLM3drYUw1endCdnpYT2dDOFNyQ3pndHZ6SUpnUVpCcUVzVmlXY1RuZHM5TnM?oc=5) <sub>The Defiant</sub>
- 📰 2026-12-02 [Even Amazon’s Zoox Is Turning to Uber, a Move an Ex-Cruise Exec Calls “a Desperation.” That’s Great News for Uber](https://news.google.com/rss/articles/CBMizgFBVV95cUxQUk13X0EzWVpIbGhZc3VjMTAtcGhJaUJPYnVhTWtkMnRLTFJmajRmVkRSdzU5TUtsY0pRZk5CY0lXeVRpMlM0WjdvLThrSEZBTkFxNkFlRVR4U0hLaVdiUXRiNGVYNzVvQU54UzVaY1d0Vlh0d3pTT2lZSWppUVJvanZwVWNxOEZrVWFQZEtULW9WU1l2R0NYSFFVdFlmUUEtTGhfSlhXRmw3bkJNZ0VvdVJIc3gzZ0gtR0ZDS3hDcUVhb0hZeFlNekFsekQ4dw?oc=5) <sub>TIKR.com</sub>

</details>

<details><summary><b>Motional</b> (55)</summary>

- 📰 2026-12-02 [Uber launches fully driverless Motional robotaxi rides in Las Vegas](https://news.google.com/rss/articles/CBMinwFBVV95cUxOQWd6TWxyRUwyeV9QNUVuWi1zV3RPbU5UVHZzcmtucDFiWFRsOGxPdkJLT2xLQ0VDaVhuMjYzczU2dGg1ekl2T19kNkNXUE9BMkZidW1DU3dtaHJ1VS14R19fX2VqdkN3TlhSZmUteUlZbTU1UlJSUWJpVGNtVTBURkROOW8zU3JKMUw4QkstUzA4N2tJcDFuMjVUZjFucjQ?oc=5) <sub>KSNV</sub>
- 📰 2026-12-02 [Uber, Motional launch fully driverless robotaxi service in Las Vegas](https://news.google.com/rss/articles/CBMisgFBVV95cUxQS2NCbkhIWHNUS0RUa25ETkZ6SWpJRXVsc2VsNm5VbXFqRExaZ29YdXZSZUxRWkNKR0kzT2tEdl9vZVV1aGlSR2s1VThqODd1bkk0TTRYYWh0MnVaYkF1X2ZkclBiSjdEbnp5eUczZ21vbmgzRWVSbUpiWVNiZDBmQTEyVlhNUExqLURFb21yTk5mMXZQc3JDYU40QVQ1ZFB0RmkxN3gxcFFiYm5Tdk1NbjNn?oc=5) <sub>Scripps News</sub>
- 📰 2026-12-02 [Ioniq 5 Robotaxis Are Now Loose in Vegas. Here’s How to Catch One](https://news.google.com/rss/articles/CBMilgFBVV95cUxNd1p2VnlxaHR0UldHWF8xdWJmU0l0ZVpQZEVpRTFjZk1JY0N3aFpWelZDYURiaURkSjdwQ3hSYTlxWDltVTJMUlgzZ3E3eDQ4aEk1eXpkV1BhS1VKRmVSUWxMUkl6UkRvWm5tWTFJdXdNZEtQUHRMdzhveDZqRzh1bmtaNDRVb0dub0NZRnFwYWtiY0NnWWc?oc=5) <sub>MotorTrend</sub>
- 📰 2026-12-02 [Motional, Uber launch latest Las Vegas robotaxi service](https://news.google.com/rss/articles/CBMiqwFBVV95cUxQTmgyNDEwVjNHc0pEbDRMSV9HR1VXWWtXTFhhQkdJd1ZnY3g3Zlc1Yk9EMEgyNDBibWVSN1JrWUl4eTVoeWtzbzNldGtzV0JTY3JlUEFuaU1seDhmdjNDa3c1ZEdzZzZtWjVPX1AwbHNHZnlFczEybEotcHZ5SjBBSGNhQ0U2RFIza040YkRDWnNuM0ExT0lrQWR5eFpKOHJqTkJyQ3E4cnUxOEU?oc=5) <sub>Las Vegas Review-Journal</sub>
- 📰 2026-12-02 [Motional Is Waymo’s Newest Robotaxi Rival In Las Vegas](https://news.google.com/rss/articles/CBMiqgFBVV95cUxOWUs0RWI2VEtoak1UekIzZmpEcFlNS2kwSjZGR0VObU9nY3pOeXJsY3hoN0ZyTEpjTGVOdUZLSTYwb0VReHdQZ3BJdGNCUGNWYXBWaHZMemZscnNqd25JbkZGZlNXQTVTT3o0WEVScTI5VkJZNVA5WVJHdE45eFFZUkNObGxWLVprWVJQRmpyejI3NUY2S2VGN0EwU01pUDgwb2ZWZzJKMk1adw?oc=5) <sub>Forbes</sub>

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
