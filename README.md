# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-09 · 1,368 papers tracked · 44 curated.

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
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (14)
- [3DGS / NeRF Reconstruction & Sensor Sim](#3dgs--nerf-reconstruction--sensor-sim) (4)
- [Perception: BEV, Occupancy, 3D Detection, Mapping](#perception-bev-occupancy-3d-detection-mapping) (7)
- [Motion Prediction & Behavior Modeling](#motion-prediction--behavior-modeling) (1)
- [Safety, Robustness & Evaluation](#safety-robustness--evaluation) (1)
- [Industry Tracker](#-industry-tracker)

## VLA / VLM for Driving

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Teaching Vision-Language-Action Models What to See and Where to Look](https://arxiv.org/abs/2607.01658)<br><sub>Yuguang Yang, Canyu Chen, Zhewen Tan et al.</sub> | ECCV 2026<br>2026-07<br>📑 5 | [⭐ 38](https://github.com/ShivaTeam/DriveTeach-VLA) | Vision-Language-Action (VLA) models have emerged as a promising paradigm for end-to-end autonomous driving |
| [SafeDriveVLA: Navigation-Conditioned World Model Dreaming for Conflict-Aware End-to-End Autonomous Driving](https://arxiv.org/abs/2610.20609)<br><sub>Shaoyuan Xie, Zihan Zhang, Jingxuan Wang et al.</sub> | CoRL 2026<br>2026-10<br>📑 3 | [⭐ 38](https://github.com/ASGuard-UCI/safedrive-vla) | Vision-Language-Action (VLA) models are gaining attention in autonomous driving, inheriting commonsense priors from large language models (LLMs) and widening the navigation interface from a fixed command set to free-form… |
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 49](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 5](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 11 | [⭐ 456](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 40 | [⭐ 589](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 487](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 6 | [⭐ 33](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
| [FrozenDrive: Zero-Shot Text-Guided Driving Scene Generation and Data Augmentation with Parameter-Free Frozen Diffusion Model](https://arxiv.org/abs/2606.20110)<br><sub>Yuhwan Jeong, Hyeonseong Kim, Daehyun We et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 10](https://github.com/daehyunwe/FrozenDrive) | Synthetic data for autonomous driving is surging, powered by diffusion models that promise scalable scene generation |
| [MESSENGER: Memory-Enhanced Sequential Scene Flow Estimation via Autoregressive Next-Frame Forecasting](https://arxiv.org/abs/2610.10759)<br><sub>Jiuming Liu, Jianing Li, Mengmeng Liu et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 0](https://github.com/liujiuming123/Messenger) | Scene flow can capture low-level 3D motion displacements in dynamic scenarios |
| [ASTAD: Asymmetric Style Transfer for Synthetic-to-Real Adaptation in Autonomous Driving](https://arxiv.org/abs/2606.29286)<br><sub>Dingyi Yao, Xinqi Zhang, Lihui Peng et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 2](https://github.com/Dingyi-Yao/ASTAD) | Synthetic data mitigates the data scarcity problem in autonomous driving perception |

## End-to-End Driving & Planning

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [UNIVERSE: Unified Video Action Models for Autonomous Driving with Flexible Mask-Modulated Modality Generation](https://arxiv.org/abs/2607.05133)<br><sub>Mengmeng Liu, Diankun Zhang, Jiuming Liu et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 21 | [⭐ 6](https://github.com/xiaomi-mlab/UNIVERSE) | World Action Models (WAMs) can improve action generalization in autonomous driving by learning scene dynamics through dense future-video supervision |
| [MOJITO: Modal Joint Learning for Unified End-to-End Autonomous Driving](https://arxiv.org/abs/2607.23511)<br><sub>Zhijing Cheng, Xuancheng Zhang, Donglin Di et al.</sub> | ECCV 2026<br>2026-07 | [⭐ 32](https://github.com/mumucc01/MOJITO) | End-to-end autonomous driving systems commonly follow a cascaded two-stage pipeline where a perception stage compresses multi-modal sensor inputs into a compact context and a downstream planner predicts trajectories cond… |
| [DreamStream: Towards Policy-Oriented Generative Simulation for End-to-End Driving](https://arxiv.org/abs/2609.26792)<br><sub>Ziyang Leng, Sicheng Mo, Seth Z. Zhao et al.</sub> | CoRL 2026<br>2026-09<br>📑 3 | [⭐ 18](https://github.com/VAIL-UCLA/DreamStream) | Faithfully evaluating end-to-end driving policies in simulation requires observations that are not merely photo-realistic, but preserve the scene features a policy relies on to make decisions |
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 7](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 33](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 15 | [⭐ 153](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 35 | [⭐ 217](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting](https://arxiv.org/abs/2608.22449)<br><sub>Wen Wang, Ruibing Hou, Hong Chang et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 3](https://github.com/wangwen-banban/EMPIRE) | Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [SUV: Future Scene Understanding as Video Generation for End-to-End Driving](https://arxiv.org/abs/2608.03084)<br><sub>Yibo Yuan, Jiacheng Fu, Jiangtong Zhu et al.</sub> | arXiv<br>2026-08<br>📑 14 | [⭐ 23](https://github.com/ASH-2046/SUV) | End-to-end driving requires a coherent understanding of future scenes, yet existing methods model these scenes using task-specific heads and output formats, with limited scalability |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 1 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 17 | [⭐ 91](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 7 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 246](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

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
| [LExUS: LiDAR Outlier Exposure for 3D Unknown Segmentation in Autonomous Driving](https://arxiv.org/abs/2612.07716)<br><sub>Alessandro Marinai, Shyam Nandan Rai, Carlo Masone et al.</sub> | RA-L 2026<br>2026-12 | [⭐ 1](https://github.com/vandal-lab/LExUS) | LiDAR panoptic segmentation for driving scenes is challenged by the presence of instances of unknown classes |
| [X-MOS: A Heterogeneous Cross-LiDAR Generalization Framework for Moving Object Segmentation](https://arxiv.org/abs/2612.10540)<br><sub>Minjae Lee, Ilhwan Ha, Sang-Min Choi et al.</sub> | ICRA<br>2026-12 | [⭐ 2](https://github.com/MinChoi0129/X-MOS) | Moving object segmentation (MOS) is foundational for autonomous vehicle safety |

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

<details><summary><b>Waymo</b> (220)</summary>

- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-09 [Waymo Announces Huge Robotaxi Expansion](https://news.google.com/rss/articles/CBMigwFBVV95cUxOalF4N29pUmpwejBoT010czIyOFV1Q3Y3ZWp2dmsta2ViYno3WXl4ZXlhOVctWi1hYTd0WlAydGZ1YjU2NXRISDNpblNGZXZRTldfTjE4ZUpqWThkeW5oRDEtQ1VjdHVqTlhyS0V3bndQay03X0JtOUFEalZodW41a0xNNA?oc=5) <sub>CleanTechnica</sub>
- 📰 2026-12-09 [Waymo expands Orlando self-driving car service by 61 square miles](https://news.google.com/rss/articles/CBMiwwFBVV95cUxOTmRXSVVsUUktSWFwdzIxdHNwWmYwOGpmb1oyR0duS2dYRlJ0WXdRZ21aOVZmYnRXbXRJZVBCeTRBWWd1YWNJZ3pJMDhaR0MybERjbUJTamxXUGpob3dBLWdfWDVRb2pkckJCdWRodEVEcmxiNHpvdkNkT3otb0pZRV9BMHZ2THhyYmVXMmZjWUExZXBITTNwejJpeTBLd3ZRM2Y4U09LLUJheWpBU3FZVThselpmRHZVMUhleFVPQWdTNW_SAdcBQVVfeXFMT01XTlpHLV94Z3ptbnNvdjVheWwtRXBER3l2RWhTWGcxTlJ2NFBfVTVJTS1JSmhzUGpicloyZy1Fb255X1NnRVpzeXFVaTVFbVRWaUlzTTE0bFJDd2hTTExGc3JJSWh4eGtZOV94ajlEOUdkNTA1U0FoWGZiQnpKcUlBd3E4d0RrVVRsck9GVUN2bi1tdnNJYVpyVHppY0xsckdRTzNZeTkxUE84XzNOeFNIRm82U0tZUTkxcE5mYWJNZDJHVXF4ZXBhbTh2Y2VHZ1hkdWE4NkU?oc=5) <sub>WFTV</sub>
- 📰 2026-12-09 [Waymo Apologizes After Over 20 Robotaxis Line Up on Miami Street, Block Driveways](https://news.google.com/rss/articles/CBMitwFBVV95cUxQcUN4T0wyMnRpb0FxWjlqQVg0c0xObmpNcVg5czBaOUhrSTlnWW92bU1zN3JYVFlsMUtqRU9aejB5TWZIZlNsNzVPZFhKSDhSNEt0T0pkWnZqeXExTmVreHZvU29yOEp0Z2FTcDBQQ0xtWVJsRXQySDZvdjRJWUpMM1VwNWFFRHRKSTVRVFdpOUp0UkFhTC1pU3BFVHV5SEVXUkhwcTZ1OGpxbGpMYjMxNFpoa3hSNmc?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-09 [Waymo is increasingly driving around with no passengers](https://news.google.com/rss/articles/CBMie0FVX3lxTE44LWtwekFmNm9wNGJOalQ5U09reUEzMDljNVI2elVRc2VKbW9WQVE0WmhMSHNNUFI0ZXhvUllabUtSNDFiT0NHQ1Z2VFNBMDJmeEMxblgyR1VQZTBjc3RUV1gxNXlDRkFWYkc5ZURjaHI4emZjYXBLQlVtMA?oc=5) <sub>SFGATE</sub>

</details>

<details><summary><b>Tesla</b> (345)</summary>

- 📰 2026-12-09 [Feature-packed 2026 Tesla Holiday Update with FSD v15 and Roadster Stunt Arena is here (Official Release Notes)](https://news.google.com/rss/articles/CBMiwgFBVV95cUxNRlhjamhjQlFwZWJjWU5KT0QyV0kzV2JzZ3pRNl9CSmtyVWJQMlIzakN4UW9jUVgtSjEwd05NLVhsWW1nYms4SDJ5TEdDWE04dS1WYWxkZzZlYTRDLXZxS0V3Zl9Hd0laUF9TNnhuTFdXZFBla3BCalRQTmNXTC1XS212TVQ3QW80NkNsb1cyeVVUQTJSWVJSOE1WYVFsQzBCQTFRWW1US0kwZFdqZDE3NzNHMUVObUNWUkViQWRfM2JuQQ?oc=5) <sub>Tesla Oracle</sub>
- 📰 2026-12-09 [Tesla’s $1.44T Cap: 77% Rides on Robotaxi, Optimus Bets](https://news.google.com/rss/articles/CBMinwFBVV95cUxPc1NyVGwyR3d3VWhnRHYtTy13VFpqWFI5bE1IZ2FOQUVaeks0bVc2ZnN5NWhyb2t1a1p0RHlHVWRQRFNqdXFOSzlfaWpIU2I3LXU1ZUNRQVhpZWdsZXl2Q05mTkRmNW1pU3d6WDBncjJNTGVhZmFIZkI2OGJKcEVrTDFGZW51eFJsZjhFQzl6RUMweWlZa3lEUTdPbjhaTm8?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-09 [Tesla’s latest FSD release will ride-hail you ‘with superhuman safety’: Elon Musk](https://news.google.com/rss/articles/CBMioAFBVV95cUxOQk14ZHRISGkzWDVEMGoxLUVXRDNobzdVUFpDOWR1alpJV3ZHdUJxVzY4OWhJclRLbDRPTm5vVFBrUV9EYUtpQnVIVFlCSjBFamJESmdQR0tzY013dFNnQVN1RzI5bVF6RlJqNmhRNWRLdGhJQjZwZElBam5kVi1nNzM0WnRyZENsTHRGZFlSdlBJbzdLejRNZE42RE5kWTBG?oc=5) <sub>Teslarati</sub>
- 📰 2026-12-09 [Suit Blames Tesla Autopilot, Faulty Doors For Fiery Ga. Crash](https://news.google.com/rss/articles/CBMiVkFVX3lxTE9maWZreHZVeDB3N3pQdnpsU1N6MDQ5dmlRX0llQ0xZV0EtVjlyRExSQmlGYkR5LW0yYUljbUZwbVFqRkNNODJyQTg3YUozNTZHUUl3b1NR0gFWQVVfeXFMT2ZpZmt4dlV4MHc3elB2emxTU3owNDl2aVFfSWVDTFlXQS1WOXJETFJCaUZiRHktbTJhSWNtRnBtUWpGQ004MnJBODdhSjM1NkdRSXdvU1E?oc=5) <sub>Law360</sub>
- 📰 2026-12-09 [Tesla 2026 Holiday Update adds many new requested features and functions](https://news.google.com/rss/articles/CBMimwFBVV95cUxOMGxPM2VNX3VlRzZZbE11bUt0N3IwTnMxRGNXUlRLNFRYa28wbGN6QmdPUk4tVjlWaWFUTnJoMXdJN1lWMFNvMjRpOFpMTUxhWWQySnlDaXNSNzNjRVdfMTUxUG40MEtIbEJ6dGZsa3dXMHNvcTNLWFY2cXJTSWJHR1lpcUhaR0hyNmg1cENhV09EMmdxUG1uNzhlTQ?oc=5) <sub>Teslarati</sub>

</details>

<details><summary><b>NVIDIA</b> (228)</summary>

- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 💻 2026-12-03 [NVlabs/alpamayo2-edge-robotics](https://github.com/NVlabs/alpamayo2-edge-robotics) <sub>GitHub</sub>
- 📰 2026-12-09 [NVIDIA GeForce 621.47 Driver Reduces 1% Low FPS by 18% in Games](https://news.google.com/rss/articles/CBMirgFBVV95cUxOLTNGcklsM1NIQmw5OEhtZlRRc2o0SlNIaVBLU1NHamE5QXg5LWdTcWFpd3pzS0tkMEd0WEdiSXRNdDlheHVOcWNxX0lQeEdwT1o4ZEJzWGFzRUdHdTR0OUI5OE80Y0VzYnlIY3BjZjVLZWRSa281QmxPZXN0ZXlxUXFETURPX01vQ3FhajVZZ29teFBLUkxmRktUbFpoMHlETUZCc294dW03bHQzX2c?oc=5) <sub>GameGPU</sub>
- 📰 2026-12-09 [Akamai Sees Cloud Demand for GPUs and Real-Time Logs](https://news.google.com/rss/articles/CBMikgFBVV95cUxOLW9pY3E4bUxhdDE1YnBDZGY4SzRjc3VPanNISUFJV0xFcWNLeGhuckJ3WUZreDA2MnFwcXczZkZTU1dMcVpyaVFjbW45YUl3TUcxZ2d1UkEycUM3b29XTDRWV1ktZTd0M2RBcHhVVWVucnZrUWl4MVA0TFh6aExmLWVYUnBHTndJZkNVeEtXYi1iZw?oc=5) <sub>Briefs Finance</sub>
- 📰 2026-12-09 [NVIDIA advances U.S. innovation across AI and computing](https://news.google.com/rss/articles/CBMiiwFBVV95cUxOVE84QkJYdlJRTVlibmVsM29xcmxiUm0tSk9sQW03aGxob2tnMUdMR2tWMEJxM2plU1M2dVBRVFhGaHVLd0gzc1VGM0p1NkwwR2hUNGJhT1VycnQ3X3lwcHlELW53bjljT3ZZS2NQTjNXOTQ4TTlLaXY3LTJ4d2YtSHdrOUpfS2RuNlI0?oc=5) <sub>Engineering.com</sub>

</details>

<details><summary><b>Wayve</b> (22)</summary>

- 📰 2026-12-07 [UK, UAE, Germany and Japan Fast-Track Autonomous Vehicle Testing](https://news.google.com/rss/articles/CBMingFBVV95cUxNMG5IMEZqY2NWMW5EUGgtT0VlZ0REajhJYU1kQ25ocEU0aXhpMFlFdHNmX0htbDA0YktPMEIzTWxOSkVaVkMxd2JRMlp2RHZEc1Z1ZkpGZzI1dFkwNUI4dERhYXBmZ3BMcEt0M0NSZXF3ME93S2dJcEs4V3V4bGVubTlfZFRQNjkwc2JNNlZZMnNwa2x5WFExMm1pZUx6QQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-07 [FILE PHOTO: Wayve demo highlights UK push as countries vie for autonomous vehicle industry gains](https://news.google.com/rss/articles/CBMingJBVV95cUxQLVdQejAybWRHTURHT2RHMU81dkx2YUVqemxuT1pqWVd1dXR4cTdSalpyLWdVQ3NaWGlkdG1aaU4wUjJpQzN3NF9mUEkzSHlTU2szUENxZmVGMmNsVVZaaUVMMTJBNTFaUTl6RllFcEJvaHlwdDg0Mk9QS0VrdXVFTFlsSURjZzRFb0xzSER6WEhEVzBQN0xrTkNjQnJQUjhRLXY3eGZSUXF2N0xycENPMS10WUs3YzFMLVlDTXJqMnZXcFMzRmg5MThYVFFCakVxcF9ROGlqUmZ1LTVHaWRDclNJZUd5QnBRR2lmNE4tZlpTMEQyUlNPOXdSQUw3THV0MGgyclBCMUFqVWJ1WlNwVDFjLVU4aGlmWXRGVjZR?oc=5) <sub>The Lufkin Daily News</sub>
- 📰 2026-12-07 [Small club of nations chases a piece of the self-driving industry as US, Chinese giants expand](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBPc1BuRkxib1VvSTdmREg4eFhUOEtLOGFyTGIxN0NkSkNIeGlMZFV1eXpVOGlQM2I3UU1qTXYtWTAyZVJEamlxa2R1cUV3MDUyYVVzTVlCa09EaldWNUVqVUpXR0tCaUxG?oc=5) <sub>Macon Telegraph</sub>
- 📰 2026-12-07 [Revealed: Fractile and Wayve among Britain’s 100 fastest-growing startups](https://news.google.com/rss/articles/CBMimwFBVV95cUxNaHFYSzBKQUJnMWJsNjFsUGtLUGljVUs2TXVUV1IzTnBudlQxY1ZQNERTcHcyU0swNXBWNXEzbGhtUk9rUE10ZTE3SU15N0dueU0teXlkQnplYnc3djRwYkN1bzNDZzM1bXZDaDBQZW5udV9XWW9ISmVCME1XdmotRS12cXgwM09WcE80b1BLRG5Zam5zM21uN1ZaYw?oc=5) <sub>City AM</sub>
- 📰 2026-12-06 [Major countries build robotaxi ecosystems as Korea faces calls to act](https://news.google.com/rss/articles/CBMilgFBVV95cUxQaG0wNVZTZmt1T1ljNUQ4TjVQXzd4alg2VlJrbTMtN0RiNElFc1lQMFIyb2VXZUJqZmxaRkhXSlhxd0xiRlc0NXQ5UVE0SzRabXRLQVk4OTNiaVNpMGg2SExBYkUyM3BPUlRJektWOFdtTXo3cDZxQ0lVUTQxczFyUjcxMjcyam15TEZ6UndUT0dlNWhsRHfSAZYBQVVfeXFMUGhtMDVWU2ZrdU9ZYzVEOE41UF83eGpYNlZSa20zLTdEYjRJRXNZUDBSMm9lV2VCamZsWkZIV0pYcXdMYkZXNDV0OVFRNEs0Wm10S0FZODkzYmlTaTBoNkhMQWJFMjNwT1JUSXpLVjhXbU16N3A2cUNJVVE0MXMxclI3MTI3MmpteUxGelJ3VE9HZTVobER3?oc=5) <sub>Chosunbiz</sub>

</details>

<details><summary><b>Momenta</b> (175)</summary>

- 📰 2026-12-09 [Tesla’s $1.44T Cap: 77% Rides on Robotaxi, Optimus Bets](https://news.google.com/rss/articles/CBMinwFBVV95cUxPc1NyVGwyR3d3VWhnRHYtTy13VFpqWFI5bE1IZ2FOQUVaeks0bVc2ZnN5NWhyb2t1a1p0RHlHVWRQRFNqdXFOSzlfaWpIU2I3LXU1ZUNRQVhpZWdsZXl2Q05mTkRmNW1pU3d6WDBncjJNTGVhZmFIZkI2OGJKcEVrTDFGZW51eFJsZjhFQzl6RUMweWlZa3lEUTdPbjhaTm8?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-09 [【视频】上海→杭州跨城提车Vlog，东风日产NX7](https://news.google.com/rss/articles/CBMia0FVX3lxTFBCU08xRXp2QWNrSVgtQ2tpREJweWRMYlZYUFF5b1IzUS1GOG1rbDRYd0tjZ1E2SUxSWFV6Rk45VWlDZHV3bFdKTVhqT0Q5RkV0VG1ad012aGtQQ2hPQUlPRXFHc0Y3S1dqWkRj?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-09 [合资插混SUV，长续航加大沙发，高配带激光雷达智驾，仅售11.99万](https://news.google.com/rss/articles/CBMia0FVX3lxTFBLZTFJeV83TzRYYURJXzFtWVpXclZIUjIwTmpiX3hXNExnNkRWamFxRjhpRzUwcl9vZHlMVVdrQmoxT1ZESXBydDhsSGE5MU0wNVdlNFlxUkJGSHFlMkJWcldvc1k0ZTFod29n?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-09 [传祺E8 PHEV 2026款值得买吗？18.98万起+281km续航，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1zUHR0MDEwNHhxaV8xRnAtVHFpWldBYU5LVlhVbTFmNmljT1Vyb1NXeVJmUGVNdG85dHI3aDZucWgtNzhPODRDZ3daNzQ0RUFZT3A3eG1VZW5iSXU5M3E4?oc=5) <sub>新浪网</sub>
- 📰 2026-12-09 [MG 07 EV 2026款值得买吗？845km续航+激光雷达，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBsZHRmUjRjcTVJU1hxdTVGc0RMVTdZZ3FOTHJHZjBhb2lzM2l3MDZpTC1uSVV1OTA0ZjdfanZISW1OanFIVzFVNHJJRW5yampxdEM1djhYQjVxLTRtWWJj?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>XPeng</b> (345)</summary>

- 📰 2026-12-09 [VW leaders split over bringing Xpeng-developed architecture to Europe](https://news.google.com/rss/articles/CBMijAFBVV95cUxNMXdsczVwVUh0clpMRWdPLXY1X2d6NVFlWkVkT1ZxQUtneDZUMnNpNnk2RTlhMVlMM3lpR0F0N2hTazZnNHB6OWdjYmJDZk5yUzhXZWpJOVFaaXVCSDJWeVV3cl93UGZiS2pXUUg4Y0phWXJZY0RaOFN5NlNMMVNsUlFFdmtIVU45M25SeA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-09 [In the second half of the automobile manufacturing race, what does Guangdong rely on to compete for the "first place"?](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9RWFBCSDBaa3Yybk96ejlIS3c0ZnNDUFJieEpJMzFScnlUU1JsenY0ek52c1RZak5saWRSRXFnN1llYmhVMzRBcDZ4bVB0Z1lkanpN?oc=5) <sub>36Kr</sub>
- 📰 2026-12-09 [The 22nd Changsha International Auto Expo Opens on December 9-](https://news.google.com/rss/articles/CBMiYkFVX3lxTE1ZR1prYUJVMkRDQXNaclp3NWI0NFJVR1liWS1zeFNqTEpjTjdKMTdhUmZiU0Noc1pyT09zMGNtRnRDQ216Y3BLcVlOUi1jTWhhZUswSlo1MWRjVC12YXp2SWxn?oc=5) <sub>网通社</sub>
- 📰 2026-12-09 [Geely Galaxy M8 Launched, Limited-Time Early Bird Price 169,800-215,800 Yuan-](https://news.google.com/rss/articles/CBMiYkFVX3lxTE8zV21NX01XRWlxM0pZRnd3NGNZSTJCdWw3VmxlZFJyV2hiQ0lCVEZmRWVrWEtwaHJOX3dRYWc3VFpJRnVJSUJLdE4xdkV6VGQ1cTRXNG9NazdPcU5meWM1SXZR?oc=5) <sub>网通社</sub>
- 📰 2026-12-09 [VinFast Plans EV Assembly Plant in New Clark City, Philippines by Early 2027-](https://news.google.com/rss/articles/CBMiYkFVX3lxTE9OMVNKb215QXhEdzU3ak11ZWdvUmE4MEhjQ1czX0JUak5QZXlWS1lKenoxTkVqNXpMR1JxQlQzVklPQ1VqQTJkV1h1RDNCcmhfd0xiRW8yRVhCLUw2UnBMVUF3?oc=5) <sub>网通社</sub>

</details>

<details><summary><b>Li Auto</b> (184)</summary>

- 📰 2026-12-09 [Li Auto says its M100 driving chip holds a US CCATS ruling and ships normally, and its next M200 has one too](https://news.google.com/rss/articles/CBMi2gFBVV95cUxOOFFod2NxNFBJMFk1eHZuNVE3THBjVElIMEtQaU9RbWstOVFHUU9CTHhDYUhtNkZUUEdKbGRnVmF6a0k2SGYwRG1ZTmZycW1Fb3pvZFp3cmVSXy03Ri1pRkFDa2RHMURhc0g3eFl6QVhiVENEclk4dWU0TE5lTnNKUjVzXzNtaU41bll2Yk92OXA5MU5ST1JKa3pHOHE1Ujk2N1dzQ09pSExjMlNZdnVMOHdZMzJmQ01xZ0NHOGtIYUl3dE9tVklxNlhpb1pfSWowbkw2VVIxcHhjdw?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-09 [Li Auto reportedly weighs making AI glasses business independent, with funding possible in early 2027](https://news.google.com/rss/articles/CBMinwFBVV95cUxNRkRTTk1WYm1ZTUtwLU1zUy1qWmpjTnFpLXFRdThNa0E4RnpkSXJXZ1FCYnFzczhBYmlNZ2ZOTlBDVkdNVDZmQTNlVEx4S2ZBaVhNZ0taSVAzNjduMWs1eHBIOTBjYTZyZHpaWFZfYTNwQWIyM21kcndVa2lFX2ZZVkV0OERUdDlHN0p3TjdXS1RpQzAwV2Q2bzFtTzNDdkE?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-09 [Li Auto enters Hong Kong with right-hand-drive Mega MPV, eyes Singapore, Australia, and New Zealand next](https://news.google.com/rss/articles/CBMia0FVX3lxTFBma0dmT1RCNnZET3pjUE5tOVFOQUx2Uy1hV1JyalRESXZSZkVfUUEzaHgyS0dncmM1T19PNmhzZjd4UEM1NktpRVVueXVGY3VhUmp0MWd1dnRSNkFFLUdmcVpKcXhSdDFaWXdZ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-09 [Veteran practitioners in the intelligent driving field pivot to the embodied intelligence track.](https://news.google.com/rss/articles/CBMiU0FVX3lxTE56dVVId1Z1ZjV3dTRWcFdCc002WGRQb2owNk1wcFc5ekx1YTQ2S294Y2QyN05aUmJreFItQTF6aW1LQzBBdFZDRTVhUjVzQXhxekl3?oc=5) <sub>36Kr</sub>
- 📰 2026-12-09 [Li Auto Responds to Chip Restriction Rumors: M100 "Shipping Normally Every Month," Over 250,000 Units Installed to Date](https://news.google.com/rss/articles/CBMidkFVX3lxTE4zaXFzcmpCSm03MUNKNUxHVk41TlBiTmtjOU5vX0xLTVppZm1ISHlzem9NZmNpTklWeXFsVkhucDhsQVBpS1BIa3hEeEVCcUFGNmxIbkI4Vlp5VU1EVFItMmprd0pjd290QU11eEx4NURzd0xEVXc?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>NIO</b> (251)</summary>

- 📰 2026-12-09 [Intelligent driving services are now chargeable, and automakers are finally set to collect fees from vehicle owners.](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9laUk0cDEya25JTW9PeWFXTW9VeU05Snk5RXBqS1AwbG1VUWtad3VmWVk4Z3ZDbzNiRHJzSjdaSnZOUDh4SFJJWDRLU0RiVU1YRnow?oc=5) <sub>36Kr</sub>
- 📰 2026-12-09 [Will Intelligent Driving Services Start Charging? Only One Company Has Reversed Its Previous Stance](https://news.google.com/rss/articles/CBMiU0FVX3lxTE0yWFZNN3dZUlNnVURrc3hUTXJlTnVWanZHMWN5OWZiUFR1aWw4SFZlV1E4dm5lR0xMUVZrU3VfNG9OUFUtMmk0a0xVUnVsbFNlSjJF?oc=5) <sub>36Kr</sub>
- 📰 2026-12-09 [Automakers' share in China's NEV market in November: BYD leads with 22%, Tesla returns to top 10](https://news.google.com/rss/articles/CBMigAFBVV95cUxNaTdjRGI2bUFrR2NVVi1yVnpIOTB6VWFleVExYlR3VXhtbFVQaF9zSjdVRE5oTnMyWFBaZDVudW9QcVhZUE80WmxLZGdPSUZsMDdOS0FNcmpqVkp2QmJjN3pUQTVoM1MxOGZNUWFMcG5GLTNwZHlwSHhlN2JLbXA0RA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-09 [Zeekr to launch refreshed 009 Grand on December 17, updating ultra-luxury 4-seat flagship MPV](https://news.google.com/rss/articles/CBMigAFBVV95cUxQSWJhYUJnU0U2VTVnRXRiRERTWjRZTFNodUJwXzRsVXljWDIzekUxRU82WnFndEg1WkpzNEVfR1JXNkQ4Tnh5cm5aaE9uaUp6XzRsejk3MlNNNlZ3aEF2d2JGV0RJNVVKMkozOFNldWFEVF9JVHR2cHhLTlZSejR5eQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-09 [Li Auto reportedly weighs making AI glasses business independent, with funding possible in early 2027](https://news.google.com/rss/articles/CBMinwFBVV95cUxNRkRTTk1WYm1ZTUtwLU1zUy1qWmpjTnFpLXFRdThNa0E4RnpkSXJXZ1FCYnFzczhBYmlNZ2ZOTlBDVkdNVDZmQTNlVEx4S2ZBaVhNZ0taSVAzNjduMWs1eHBIOTBjYTZyZHpaWFZfYTNwQWIyM21kcndVa2lFX2ZZVkV0OERUdDlHN0p3TjdXS1RpQzAwV2Q2bzFtTzNDdkE?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (346)</summary>

- 📰 2026-12-09 [Huawei Enters the Lower-Tier Market: Where Will Mid-to-Low Price Segment Intelligent Driving Players Go?](https://news.google.com/rss/articles/CBMiU0FVX3lxTE5udWdycXQ5bTBKak1FWVQteWd6aVQxNXp2aUJNYUczTEtoQmp1WkVQQ2pRTHJpOGN3ZG1meXZXMDFUa0xSWUN4SUJsRkJPRUxEenVV?oc=5) <sub>36Kr</sub>
- 📰 2026-12-09 [EPICLAND X9 accelerates deliveries after launch, 7,600 units delivered in 6 weeks](https://news.google.com/rss/articles/CBMi1gFBVV95cUxPR0VialBUYzNQTE5FUUs4RFlrN1VPX3NrR1JDU056R0kzOUphbnUzaW04Tl9tR0dHWDdlSjI4VmNJUWJRc3k1bHR0OWNrNkdoai0zT05BZ1RtMGRaZ25uZTBLOFlSOVc2TmtSR295RkJHWndQTTZyV0FFOTF0MGdLUEdDNFhORG43QXEyTTNuNjV4a0hWOUhKMkZkOFM1Nl9vYU9fSmdRQmp3V2dpTHNPTWoyY1VSRkpDNGI5VDd3TFd2RDYwRmZKNUpZX0xjeEdYV0U1OWVn?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-09 [10 Charts: Can Autonomous Driving Support Tesla's Valuation? Part 2](https://news.google.com/rss/articles/CBMiuAFBVV95cUxNcTlVZ05NcXdpZ3p5QXN2SHh4bXBRVlRoYTFMOHYwYWppazltTFBzWGZLQ2ZtZU1BTW5sSFA3RjB1VGU4ZFBqNUh0MmROOVJkcnFFVjR4aEh1bjA1R1plb0VRWThqaXpORF9RdU1SMHdxN0NITlpyaWs2U250SV9kRVpwOWpYRlozekZKSFhZRDVzRHNxVTJUTlVDNHhFMms5SUR1R1BjWmNtbVNlTDBGNlRZZ1FPTEVF?oc=5) <sub>Moomoo</sub>
- 📰 2026-12-09 [Automakers' share in China's NEV market in November: BYD leads with 22%, Tesla returns to top 10](https://news.google.com/rss/articles/CBMigAFBVV95cUxNaTdjRGI2bUFrR2NVVi1yVnpIOTB6VWFleVExYlR3VXhtbFVQaF9zSjdVRE5oTnMyWFBaZDVudW9QcVhZUE80WmxLZGdPSUZsMDdOS0FNcmpqVkp2QmJjN3pUQTVoM1MxOGZNUWFMcG5GLTNwZHlwSHhlN2JLbXA0RA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-09 [Aito To Launch Updated M7 SUV On December 15](https://news.google.com/rss/articles/CBMid0FVX3lxTFAtclNsdTYwZ3RkdmFFRlIxeEg5dFFHSTR3Ui1JYlhDeUVWaUFkSGk2ZjItNnQxX29mVVU3SmVIQWtyM0NxcWNidkkwaTJnaGx5M29RY2dPdTJNa0I4UDJsZ0xIWF9ld3NLYTJYOG9oQ0dLcVVhYURN?oc=5) <sub>Retail News Asia</sub>

</details>

<details><summary><b>Baidu Apollo</b> (25)</summary>

- 📰 2026-12-08 [NEWSLETTER: Self-driving nations’ club](https://news.google.com/rss/articles/CBMilgFBVV95cUxNNkRLbGM1a0pGMjlwV0tzVVcxUk82Y1RYSlZxTGlSZFZKSERDYUd2a2dnOC12TFA5VkxrSDllamloenE4V0dVX0NoekI2ZTl3Q3pDZTJadVlSTWZ5Ynh1MVAySHZ1b3dLRFVUMU5WbzJYSVhFbTdwUmV1T1ZtSm1lS2M1T0dfTFBZOU9UbE5tVHc3TnhtVUE?oc=5) <sub>Reuters</sub>
- 📰 2026-12-08 [Uber's AV Bet Is the Meter, Not the Robotaxi](https://news.google.com/rss/articles/CBMimAFBVV95cUxOWjhnN2VCSy1aLVdiWDhWdUdaNmJlSzluVEVzVkdWNW12MzRFMllMc1pIWW40YWl1TUFMM3hKV2RyejlkRHZiWkxlUnh2VzdoU0hneFp2SF9Wa2I2SDU1NzRlWDhpT3poZ3c4cko1MmRleWRwRWVOS1lYRFp0Y01kY29hUVhCajBhNFBwNTlXTzlOb3Y3U0lTeA?oc=5) <sub>StartupHub.ai</sub>
- 📰 2026-12-07 [Small club of nations chases a piece of the self-driving industry as US, Chinese giants expand](https://news.google.com/rss/articles/CBMiwgFBVV95cUxNcVZZa1NwR3F5ckZNMm5fZGdWTngtMW11d3RqUDlBa2tZN1p3N3J4SkZIX29Dd0hqeW5tMGdhY2NKZ2pWVkJicVdPZW4wSVM0ekVqWU4yVGJheHBKaVJCOG43TTNETTVLd1JNbGx2M1JjNGlqcEUtQ0RncjRwUTMta2dxWEhTSXdoaDAyYmdOQ2RRRWpBUmxwa3hZalRhY1pyd2VlRFI2UUtQczVVQ3F0OXp6Slg2dnJHNGoxN2VERGRXUQ?oc=5) <sub>WTVB</sub>
- 📰 2026-12-05 [全球L4自动驾驶行业深度：技术路线、产业链、商业化进展及相关公司解析](https://news.google.com/rss/articles/CBMia0FVX3lxTE1PakJHbFNLNnZ4YmxsQTFjajFOR0U0d2RhTTJFQzFCdTlONHkyZzRQSnBVNVF2aWpqa1FfTXZKUEFNSVhiVlNXQWtjeGJYMHFaS1U0bGtwVEh4QW10M1ZlbmJEX0lSWmxjYWpN?oc=5) <sub>财富号</sub>
- 📰 2026-12-04 [AI该不该抢人饭碗？李斌替司机喊停，雷军让机器人进厂连干8小时](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1hU3hrNkVCb2tISjFtZnNtRWpxZFBFdTlBWWxySXR1cTlJVEIzcEtueFhiV2k3cGxSRm1qYTI0cnlyUVktR01ob3N1czRkejR3LXBBMTZiVi1tRmM?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Pony.ai</b> (140)</summary>

- 📰 2026-12-09 [Waymo IPO: Everything You Need to Know About Waymo](https://news.google.com/rss/articles/CBMingFBVV95cUxPWEQ0NXEzTUlQNWQ5R3Exejh2YW1JNjdHY1B0Tjk1R0NaZVljeHExOWNHWUxadnVjNHYxeE5WSlBuNWttdTJscXJrSkJLa3AyeXEtSEo0bGYzeGtSMXVSQ1pKOEpQZEJYY0RvbDM3ajVnRmdDdlNSS2w2bWZKdlA2X2xaU1ZrZVpTX1RzRV8tN1JXTGE5VXhKU19WQnZQdw?oc=5) <sub>StoneX</sub>
- 📰 2026-12-09 [[Exclusive] SOCAR Plans Car-Sharing Service That Turns Rental Drives Into Autonomous-Driving Data... With Discounts for Users](https://news.google.com/rss/articles/CBMiS0FVX3lxTE9UQzNmblVBNlJlakh1cEYzb3NzVWJiRWhCZGhmNUhUSUFMYnpfcXBsVm9CX2FkUVZjWmVVaU9WdWR0UHZScEg2VUZUWQ?oc=5) <sub>매일경제</sub>
- 📰 2026-12-09 [Veteran practitioners in the intelligent driving field pivot to the embodied intelligence track.](https://news.google.com/rss/articles/CBMiU0FVX3lxTE56dVVId1Z1ZjV3dTRWcFdCc002WGRQb2owNk1wcFc5ekx1YTQ2S294Y2QyN05aUmJreFItQTF6aW1LQzBBdFZDRTVhUjVzQXhxekl3?oc=5) <sub>36Kr</sub>
- 📰 2026-12-09 [WeRide Unveils GENESIS 2.0, Advancing World Models from Reconstructing Reality to Generating New Experiences](https://news.google.com/rss/articles/CBMitgFBVV95cUxQU3BWcTVBXzRobzl2M3VGRE1pWTcwUXk4NXFIeEdxUzZmQ2kxQ1Y1dzYycHRWcE93c0JMMG40UnduX2lpYmU4bVBRMEM2bXdqNW10RFJLTFhaU3BnVnZZMDZtYlB5S2c3R3ZDblpfNG9mcTZUTjZ5M1lOaTRoZFhmVkc3NnVpSFptSVJBc3dKTlp5cW90QXhzWUJUUE1IVTBjTEw1V3FHcXBWSzNOUDNPekRpU0h5QQ?oc=5) <sub>Quantisnow</sub>
- 📰 2026-12-09 [In the second half of the automobile manufacturing race, what does Guangdong rely on to compete for the "first place"?](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9RWFBCSDBaa3Yybk96ejlIS3c0ZnNDUFJieEpJMzFScnlUU1JsenY0ek52c1RZak5saWRSRXFnN1llYmhVMzRBcDZ4bVB0Z1lkanpN?oc=5) <sub>36Kr</sub>

</details>

<details><summary><b>WeRide</b> (149)</summary>

- 📰 2026-12-09 [WeRide unveils GENESIS 2.0 world model, cuts robotaxi deployment time in new cities](https://news.google.com/rss/articles/CBMi2gFBVV95cUxQdXd0OXQzaTVXaXNJQ3FhNXFScHBxU095WEpSbWhHVnhudjJiY1l2amJQY09NRFRTSEJVQW8ySFcwUjJhXzNpUk82MklwbzZYTnM4UjlWMG9CNW56eE1WVTg4SktMTGdRN3o4RWtxdjJiSkNsRkZ3bm9ud2VXX2JNX0oxbC16WjNUaFBUV001aHlVN20wcUlWREl5RnN1OW04VlBkVlFweklQQU9wVlRNRDBKOGVsRnpsV1k4cU1EN3k2Z1hlNU9MX0UzTDFfdl9zT2dDRU9iVXdtQQ?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-09 [WeRide launches Genesis 2.0 world model for autonomous driving](https://news.google.com/rss/articles/CBMivgFBVV95cUxNczdlalhyeGE2bmRVRVlMbHNtYVRYOHFwU05fUUp5bzN5a055TjVScDBEWmpLT01qUnJnQ3BhZnVLZjVlWUUtVFBGZm9iaS0xU3JQSE9yQzFjM2NLNEpuSEJZeFlnZDhFM29Kb1ZvUkV4RExGOHhQZVJWam5DQ2Fja3JJSWlQYzFycnNNanVvQ3NxYVVnMm9CeHE0NWV4N3JoSmVQMEc4YndUM3ppZWN4SGQtNW4wdmgydWhaRkhR?oc=5) <sub>StreetInsider</sub>
- 📰 2026-12-09 [WeRide Unveils GENESIS 2.0 World Model to Advance Physical AI Simulation for Autonomous Driving](https://news.google.com/rss/articles/CBMixwFBVV95cUxONVZjTmtjc3VjS2EyUUNIV2NyV1pMaVhZTWV3S1A1MEw5dVpnNEE1UDNSaEZJU0VGNFRkdWhTMTRsR3dOMmF3S1JoUUIzMkZDQmgwZHFqQ2lzNGJFekFvWVRwSi05YXNGVGZpTHg2cjYzc2pSN0UzMWM3dEhtaG5ucndxQ1UwVVhWOFRkVTVKOGxjZGdvcFBnTjRoVXJEeXZfRDdjMkZjdm9xRkFUbmd0WEUyRTRJeXFHb0NkaldmZzdfYnYwX2JF?oc=5) <sub>Quiver Quantitative</sub>
- 📰 2026-12-09 [WeRide unveiled GENESIS 2.0, a simulation platf...](https://news.google.com/rss/articles/CBMigwFBVV95cUxQcHZza2xaOWZXaUdvTUljRElZa3ZQdlQzYy1tdFVhOGlIbllSRzlYbEdKYTBleWc4UHNNQWE2M3hkQXlNWTJLUmJzTDl5c19FZGhqMWNva3RCaVFETnUyaWFlWW8xZWFPZHRRY1JKY2d1Y0Y3MThYdVdZbjRLcjFOb2xQUQ?oc=5) <sub>Pluang</sub>
- 📰 2026-12-09 [文远知行正式发布新一代世界模型WeRide GENESIS 2.0](https://news.google.com/rss/articles/CBMib0FVX3lxTE1FdzdlNDkybnRnQ193WkRQUTJjbjZ6MTZSNXJ6VEthNEtQYmYzTHhGd2ExekRSUzJwNjlJSmFBSHpsVmE5ZURfVVB1V1FCTkR4MHJ5Ynp6Wi1Sb0VKRUd6N213MzFoUHh0dk5LTTRHZw?oc=5) <sub>证券日报</sub>

</details>

<details><summary><b>Horizon Robotics</b> (128)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 📰 2026-12-09 [Veteran practitioners in the intelligent driving field pivot to the embodied intelligence track.](https://news.google.com/rss/articles/CBMiU0FVX3lxTE56dVVId1Z1ZjV3dTRWcFdCc002WGRQb2owNk1wcFc5ekx1YTQ2S294Y2QyN05aUmJreFItQTF6aW1LQzBBdFZDRTVhUjVzQXhxekl3?oc=5) <sub>36Kr</sub>
- 📰 2026-12-09 [FAW-Volkswagen Sets December 17 Launch For ID. AURA L5 Sedan](https://news.google.com/rss/articles/CBMikAFBVV95cUxPc04zRjZvMHJOTDNmUS1yS0pxUUM0Mk94TmdDa0lEY0tkZXV5ZWRudjVwQl9IcW5sUGVmTGRENWlpOTdoLUxuUXZuek9sek1WckFPMUtpY0Nzb3FNVzFBdE9tVUttYjdSbGVuRDhFa21XaU9ncldUcTdqdlQyZzhxLTlncmlfM01BNTRlU0hSQ18?oc=5) <sub>Retail News Asia</sub>
- 📰 2026-12-09 [Li Auto says its M100 driving chip holds a US CCATS ruling and ships normally, and its next M200 has one too](https://news.google.com/rss/articles/CBMi2gFBVV95cUxOOFFod2NxNFBJMFk1eHZuNVE3THBjVElIMEtQaU9RbWstOVFHUU9CTHhDYUhtNkZUUEdKbGRnVmF6a0k2SGYwRG1ZTmZycW1Fb3pvZFp3cmVSXy03Ri1pRkFDa2RHMURhc0g3eFl6QVhiVENEclk4dWU0TE5lTnNKUjVzXzNtaU41bll2Yk92OXA5MU5ST1JKa3pHOHE1Ujk2N1dzQ09pSExjMlNZdnVMOHdZMzJmQ01xZ0NHOGtIYUl3dE9tVklxNlhpb1pfSWowbkw2VVIxcHhjdw?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-09 [横向对比华为、小鹏、地平线，特斯拉FSD V14到底啥水平？ \| Xauto智驾榜](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5KR2w1SEFFc3JpWUx2Q09LQzZxdUcxRnI5YV9CNTlhQkVIcU5zSUxNWU9RYnlBX3BpdmpZTDBlbm85dVg2MHJPM2ZMdW92NGdmeVE?oc=5) <sub>维科号</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (20)</summary>

- 📰 2026-12-08 [【视频】一文看懂ID.ERA 8X四款配置差异](https://news.google.com/rss/articles/CBMia0FVX3lxTFBQTkRqWERia2lkSERvelU4XzkwclZwdE14UTdTeERlSlFwVjVkRU1HMkZibzNBZWJ5X0tITndDV2tJRHVndHY0VnVSTnQ3WWR2Z1V6eHNYLUc3RlQwSkdkZkY3YmFrOXItZENz?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-08 [【视频】2020款魏牌VV7 8万公里选买指南](https://news.google.com/rss/articles/CBMia0FVX3lxTFBjWlJyMWZQY01iNmNZQTY3bTdFUFFPVEJFX2p4SUkwWVZvZWtJTER2TWRoRWJpclVucGtyU1RqVlA5ZWZ1bFlUVUZheXBWNUhOZnNYdXltOHI5UU85c0Y4SHd3Wl9hSlVZVllN?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-08 [【视频】一个多月的等待，给北京大佬定的碳素灰猛禽大R，终于到港拆箱啦](https://news.google.com/rss/articles/CBMia0FVX3lxTE5WeFRxSWY5QW1Md0tqbWFCMVVaVFQwY1d2cXZrYy0zNTJ0b09ERU1rXzNYZGVqWTh0akk4a0hfNVJ4ci02Vng2Z2c5OVFpQzJDbVBkck5MVXByMm9QSmlkWTdYMlMwc0dHVEtN?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-08 [【视频】极氪001 2021款 001 长续航双电机WE版](https://news.google.com/rss/articles/CBMia0FVX3lxTE1xQVR3NHhLcnpUVHY5NjFJUXdrbmJkS29oaElFUEFlMGYzbG9RcDJndHEwTnRycklTVHJIM1RubVdvMjh0LXNEVmozRFd1N3RKMzlNS3ZjWDh1WnBvS1gxdkhkcUVxQmNGeFJ3?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-08 [China's Smart-Driving Race Shifts to Training Loops: Three Tech Routes Converge as Data Scale Stops Being the Only Barrier](https://news.google.com/rss/articles/CBMidkFVX3lxTE8xdHNFRGx0aHBMVXZGTlhBZEQ2Q19ORDBCNHBMREt6Yk85LTQ3SlkzT0lXNlV4eXNaMV9Zb0ZJLXZIcFdTS3gtc2RlRHlSdWxMa0hMMll1cTNWYW9TUWtCbVRnYmhSei1IeDdQUXlLUWN6eXRkT3c?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>Mobileye</b> (17)</summary>

- 📰 2026-12-07 [Musk Says Tesla’s Hardest FSD Training Job Is Finding “Anything That It Does That’s Wrong”](https://news.google.com/rss/articles/CBMisgFBVV95cUxPQml0YmR4eUlzSUttVl94WkRPM0pkLVhNTjZWRDk4WlVQck42bXlNLXM0LVIwaXFaV3pJaFZpbTM5M3p0UERLWFVFbXNUY2p6WFFwWVVtREluQU1tZFBncmlPSlowcC1wY0M5UDI1ajJ3YW9jWTI0WFczT0lWME5hQ3BpWm1JaFlnRmpUV1p0VTd6UUNjT2VaN2tCVnpVNmxaZV9LQ1NKcEthdnp4ZHMteTRR?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-06 [Enabling Drones to Navigate and Land Safely Without GPS](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNS2R6WjFNLVNEYi1tNzkzUHdxV1plbC1VMWxHN1VOTFMxTU9YZmQzZ0MwNV80UlFHRlZaai1DZUZic0FIY1BIQzNNLTNmb1pyTEQ3WDV2Mko2YnBYVXE5VnZ5MnFodmpNR3hDeDdFRF9odVotRnlZSGFNcVprXzdGMWZkZ0dldHI3bnVCM0NweDZFMnRETjdCdl9jLXpoTnhXSE1lOXlzMVQxN3JYZU55S3dEUG92alB6cGk5dGswaEpBUERFRzh3bHZOM2hvZTEtMWxVYkxGMFhWVkpWOENIZVdKVkpwQWh6eFhxVWgyeDRnQQ?oc=5) <sub>Haaretz</sub>
- 📰 2026-12-06 [Musk Says EU-Wide and China FSD Approval Could Come “This Month.” That’s a New Front Against BYD](https://news.google.com/rss/articles/CBMiugFBVV95cUxPVHBhUlRKSTRYMDdneklnRlhrREZLWW55NU1pVzF6aFdhX21PUEo3ZXZpRjFDWnNDOWpFdGt2NlNGLTg4bE90Ri1CcEVDYjdvbWppZ3g4THlBMkNaSjc2dTBEckx1TVBTSVJWdU8xb3Z4aHdIYndSQk04OWItZ3hCY01ST3FiVFV6ZEZfYlBudEthUVJvRm10dnFOeGppb3B1N1hPNVB3MGpCTFk0Q1Q2eVJkcU83OFB5Smc?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-05 [Hamburg autonomous electric shuttle trials start in 2027](https://news.google.com/rss/articles/CBMivgFBVV95cUxPdFZ0cllvMFl0QVdqZmRRandxdno4ZFAybkJCNW1CQlc4akxlVkdRNTVyZk5aLWctTk9UVVZwa2p2VHpkaHd6enFENUtXN0ZuOXM4ZTJ4UFBLTWFKYkppVV9RYWJIcXBfb2tnRENOU1NpRG5Ma2dWVHRBQmx5UGtXUkFxVG5FX1lJNXhaUElxM3h5WTRjMlQ3REl1OTFpNlZrUlBJZFVVdno3dFB6b2dndEM4OU9jTjBLRnh6XzhR?oc=5) <sub>KarloBag.eu</sub>
- 📰 2026-12-03 [Ford's $28K Fathom to feature new, in-house built hands-free driving system](https://news.google.com/rss/articles/CBMi0gFBVV95cUxOT3c4Rnh5SVhlM3NIZzhKa3lvTGF0VEdyX0Z1b25hVlUzZG1EU1pnWm5CYUMtUTNHeTVKU1llSmlyUWEwb0J5aWRFaHNadExCcXBQamIyVHZyU1VtWTNDMkNOUmN5SU9TWWxwREFrUzV6Vm9qYTJGZjVYelpwY3RMWW9aM2lNVEt2WVBtTHFOa3dIRDhOQUI3akZJbC1VX1RVUXh2RE1PZlRjbjFIbjItMjhZS0ktc0ZfNXhveS0zN3lXSV9pc1JKdmk1VkJJV3Vma2c?oc=5) <sub>Yahoo Finance</sub>

</details>

<details><summary><b>Aurora</b> (33)</summary>

- 📰 2026-12-09 [AUR Investigation Reminder: Aurora Investors Notified of](https://news.google.com/rss/articles/CBMipwJBVV95cUxPUERzUEJpX00zWHg3b1MteW5pSEgxeURObEx3MDhmLWk0QWpNYTF2MUNRYnVoUVAyUXo3VDhTaFR4M0RwR2N3eU9pZjFvY0NFUUp5QzRKbnNkYUJVYjVUUGJTRklPamdEdFNZWGxIbmlWbGVTS0hPSVR5VVlhay1LeHVGSzFGRnNXU3ByZUZtSWw3eUg3SGhXVllaVTVab3I1S2wtMDZaZ3FyLU5KeklsWHRYQjlIZXJYMm8yWFpkSjFoTEZfQnJ2dV9EV3M3ZnliSGR2YU1MU3oxZlRrUDJFeDlUN2hFMWNuSTVmU0FGOC1BLWFOMXFSbkJDMkRqSTJtQzVjR0k5RGkwclJ5aU94cWNGUmhadmZkQlhFRER1MXZsOVRyb2ZF?oc=5) <sub>GlobeNewswire</sub>
- 📰 2026-12-09 [A law firm is investigating whether Aurora misled investors about delays in driverless-truck production.](https://news.google.com/rss/articles/CBMilwFBVV95cUxNZEl6TXpFSnBoSF9vX2Q3X3VtS3FuMmxrVW85ZEtkYWwzRXdZQXBhdGVmWkxDTjNYdXJCSEpWQnBaSWQ5MDFLUjdObUdHXzgzTFo4c3dwWGF4RW5IdVdOekJpVGdYX0MzanJkMnh6YVJ1T05oSlFhalNfR1pJNEY3VDBZdUhTZDZLVHpaQUd2N213X3RIdTJR?oc=5) <sub>Pluang</sub>
- 📰 2026-12-09 [Pomerantz is investigating possible securities fraud at Aurora after the company cut 2026 revenue guidance by 40%.](https://news.google.com/rss/articles/CBMikAFBVV95cUxOT3NXb2JwcE5mOFNxT3JuTG5ISnB2Tng1dEQyWVhrVDRaUXNnR2hVeFMybjByZ1dfMTJFUHNoWFJZVlNfX1ZGajNLTWFaMXFkWjRUV2FlZmJyVFJXQnprbjc2ZDhfcGxPUTczNTVIYjdYX3J3YzNQamxOSWhYdkFxWVViSmNGY0xsVFNOWDNJMV8?oc=5) <sub>Pluang</sub>
- 📰 2026-12-08 [Samsara enters autonomous truck space](https://news.google.com/rss/articles/CBMiaEFVX3lxTE1Za3J4aFNBSk1wSjJuZUh6enhpWXE1eER5ODBFNXpqWTFpemR1ZmN2WElXOHhkS0JoeDgwRHNUdDJPTWFiZEtLeVNqZVhyS2o4R1VmX19CWG1CNkRneDQwdVRjbnFfM2Fi?oc=5) <sub>Transport Topics</sub>
- 📰 2026-12-08 [The Road to Autonomy presses truck developers on driverless runs](https://news.google.com/rss/articles/CBMiigFBVV95cUxQa2pESnAtRlZfWTZYcHMzNWtqd3BHazV4ZlBSZkpLSGZZUFNEQ3ZwdlR6R2x2ODdBTERrRm9ZYTNod0tKWmxxOG51cDZLVE1kak9mUDdzel9rWk5GbGVOV3lNelJGS0dJejkxWTI3cUhuNFdwMjkwRUk1eGVYSmFSUDU3Wmw1RkxNSmc?oc=5) <sub>FreightWaves</sub>

</details>

<details><summary><b>Zoox</b> (74)</summary>

- 📰 2026-12-08 [Zoox expands robotaxi service into more areas of San Francisco](https://news.google.com/rss/articles/CBMingFBVV95cUxQZDNjaWJrNWhnMVpQRHp4Tk55RUJSMGRtTl9GNzhScGt2QkhCaXItRmlEdnZRRmF4a25tano1SDZhTlVzMkIxNjFXb2hMYlNHQTRrajBNdTNrZkFaY0ZHQVBDQmhiY2tPbzlwcmhEelZna0xZMmJUal9rXy13U195UTFCYlNPSHA2SkNEaFFLWmRGZ1lBNmxEeE0ycmhpQQ?oc=5) <sub>CBS News</sub>
- 📰 2026-12-08 [Singapore Launches Report to Track Autonomous Vehicle Safety](https://news.google.com/rss/articles/CBMimgFBVV95cUxPVk8wdGk0cnJHQ2JoSzdSbnUwdTF6V2tsSF9BblFYVXdkUEVUaDB3NTNHR1NGcHFHMzRPLVpfWm0yeWFBaGVqMGE4cE9yY1hTU3BIX0NkUHNxdzBpaDJhZXJ5cHNWTkM4YklKc1g3dkU2c0tuQjRhQ0VSd3lRSnZxRWpUb255NjdZT2Y5ZzliR0Q0U1FlWi14aFdn?oc=5) <sub>Future Transport-News</sub>
- 📰 2026-12-08 [NEWSLETTER: Self-driving nations’ club](https://news.google.com/rss/articles/CBMilgFBVV95cUxNNkRLbGM1a0pGMjlwV0tzVVcxUk82Y1RYSlZxTGlSZFZKSERDYUd2a2dnOC12TFA5VkxrSDllamloenE4V0dVX0NoekI2ZTl3Q3pDZTJadVlSTWZ5Ynh1MVAySHZ1b3dLRFVUMU5WbzJYSVhFbTdwUmV1T1ZtSm1lS2M1T0dfTFBZOU9UbE5tVHc3TnhtVUE?oc=5) <sub>Reuters</sub>
- 📰 2026-12-08 [Uber's AV Bet Is the Meter, Not the Robotaxi](https://news.google.com/rss/articles/CBMimAFBVV95cUxOWjhnN2VCSy1aLVdiWDhWdUdaNmJlSzluVEVzVkdWNW12MzRFMllMc1pIWW40YWl1TUFMM3hKV2RyejlkRHZiWkxlUnh2VzdoU0hneFp2SF9Wa2I2SDU1NzRlWDhpT3poZ3c4cko1MmRleWRwRWVOS1lYRFp0Y01kY29hUVhCajBhNFBwNTlXTzlOb3Y3U0lTeA?oc=5) <sub>StartupHub.ai</sub>
- 📰 2026-12-08 [Robot Row Emerges East of Silicon Valley](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPVlBjUzVhMkVHVXZmRHItWDdmOEhSWmNhdC1qTmJveGRHMEZKUkVYWE82bFhFRXVkdEQ2Qm92S29IN2dyUERTOTA5b3pvM1VMR0d3eXA4XzhLYW9sbjJBVXRKX1NacWNOSmVuaHM4RzZKWGZsV0gwdzM1eEcwSDFCZkVhcWZKMTQt?oc=5) <sub>조선일보</sub>

</details>

<details><summary><b>Motional</b> (100)</summary>

- 📰 2026-12-09 [Motional’s Las Vegas launch marks key commercial test – GlobalData](https://news.google.com/rss/articles/CBMimwFBVV95cUxOLXNKdlZic2hxYjZkQzAzZnFnNnhZSjVkMW1UMkhucDNlaDlod2pvWjM1djVaNGVyc1ZFSGpxTWo4ZkN3NEp3NWdLU3NuV0ZBbFp4YUU1TjlhQ0YyR2pEZXB0NnNjSXhCellaV0xEaFhqVVE1Y19yNHU0NUFyY2VVZTl6eUI1WEhrdUNoRjVGSWNVOF9CWEVrbTFaSQ?oc=5) <sub>Just Auto</sub>
- 📰 2026-12-08 [Motional goes driverless on Uber in Las Vegas](https://news.google.com/rss/articles/CBMinwFBVV95cUxORGh6dF9CLWpBODRfdkFWWTc1VXpFM2pWa3c4Nk1OUUFMUkxzX0h6T0NvU0VrbE56Q0g4endTZW5VbVhOTWFZY08td2NPbjMyS1RTRFM4ZEg0VWdBNmtiWXc4VHlWU2ptM05LSERreU5WWDhLd2l0MnRqRXc1WGV6dlRzSUVXbVpSUXpna1Vhc1FLWV9na1BHbUpoU1N6NE0?oc=5) <sub>Transportation and Logistics International</sub>
- 📰 2026-12-08 [Motional goes driverless as Uber’s Las Vegas robotaxi bet takes shape](https://news.google.com/rss/articles/CBMinwFBVV95cUxORGh6dF9CLWpBODRfdkFWWTc1VXpFM2pWa3c4Nk1OUUFMUkxzX0h6T0NvU0VrbE56Q0g4endTZW5VbVhOTWFZY08td2NPbjMyS1RTRFM4ZEg0VWdBNmtiWXc4VHlWU2ptM05LSERreU5WWDhLd2l0MnRqRXc1WGV6dlRzSUVXbVpSUXpna1Vhc1FLWV9na1BHbUpoU1N6NE0?oc=5) <sub>Transportation and Logistics International</sub>
- 📰 2026-12-08 [Tesla faces new rival in autonomous taxis](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNRWRoa2Z1clBKZ0dYUnktZEFPODM1ejloZXdJODhWY1J6Szc2M1h1MDJyQm02c2FEaFdOa3V2ajh1UGJ4N2lmbDQ4MXd2WlJwaGxXemx4cDNaZm81R1ZjYmVKVGxockgyV1RVc2NJTnVRaTNTWU9UMVFtSGRxMFZ4Mm81R3NfWnNk?oc=5) <sub>Drive</sub>
- 📰 2026-12-08 [Uber Trades at 16 Times Forward Earnings as Valuation Falls](https://news.google.com/rss/articles/CBMid0FVX3lxTE9WcU5DVHE0R2s4SEloRjZrQmFPYzcyT2VKaWFkejRwZHN1Y0sxUzJEbEFfOVVlME8yVHVfdzJrYkk1bmlhWmQwcVhJMzQ3V0NoVi1oa1ZmZzloTTVIYk9TRlJDZWhxNVc1cHdTZWlGZFZuWFdBZU5J?oc=5) <sub>Demokratis.co.id</sub>

</details>

<details><summary><b>comma.ai</b> (9)</summary>

- 📝 2026-12-05 [balltoss](https://blog.comma.ai/balltoss/) <sub>official blog</sub>
- 📰 2026-12-05 [George Hotz Says AI Is Now Smarter Than Him](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBIWDdodWhjT3RpejRkOGFEWHdEb1ZDa3JKSk1HLTN0WjNxOVJzeFhLRl9Wb0Y2Z09OU1lLZ0tJSEFuSF9tUXZWcEJhQ2hjbGtobjB5d2xuZnZyWlp0NUVnUGtBdkFFS3Vx?oc=5) <sub>ShiftDelete.Net</sub>
- 📰 2026-12-02 [Teen Hacker Who Cracked iPhone at 17 Changes Tune: AI Has Surpassed Me, Liang Wenfeng Is the Hero of This Era](https://news.google.com/rss/articles/CBMidkFVX3lxTFB5aDBPbnNqMjgwSGxsWnRLM0NZR2Z5RGpXcnpidlk3c0F4YmZEd1hsckpKUkN2LWtGLUtMdmNNcXQ0MFhESDhpUXBpaFZ0OURTQkV5M25MaEpYQTZNTFpLWVdJXzRwamdjX3ZzcGU1RW81eEh5WEE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-01 [George Hotz Says AI Now Beats Him at Code and His Plateau Call Was Wrong](https://news.google.com/rss/articles/CBMiogFBVV95cUxQdmZZU25fRUNCdUFFeUtmaWFaVF80TGtmc1dPYzNZOFBkV1BJRTRFY1J5NFJKQTdNbTRySmFOM2owVDJrQ0dvTTlfUmljYVk3SnczODVkVUFKNFJCcEJYYUZ4bVloeFVMTlNtbjNpdmptM1ZMYnJ0WGZ5YXJodi1EMHJUNm9BUDE3ZWZkbGttRmhteXJmc0RuQi1pZzYzX3drQkE?oc=5) <sub>Startup Fortune</sub>
- 📰 2026-12-01 [George Hotz: AI Models Now Surpass Human Programmers at Micro-Tasks](https://news.google.com/rss/articles/CBMimwFBVV95cUxNb0Q4Qm5nMlpLX3dsRGVQcTZrTk9wbnkyb2pCbWZ1MmdmR3czWGQtQlhLUER5cnRPcnp6ZFRqZDJlYlRRbV9ac01tckp1ZzFuMGZ4d29QRnhHRGJ1U3BFNTBpTTVDc1VqSTRmYjBnWmhkMEgxUnVQcUl5TTFQRWY5N0lCOVhyekdoLXZ5YmRaNUMyZDl0Z0dZV0k2cw?oc=5) <sub>news.lavx.hu</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
