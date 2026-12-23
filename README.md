# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-23 · 1,434 papers tracked · 47 curated.

**Selection rule.** A paper is listed only if it (1) is primarily about autonomous driving,
(2) has public code, and (3) shows at least one strong signal: accepted at a top venue
(CVPR / ICCV / ECCV / NeurIPS / ICLR / ICML / CoRL / RSS / TPAMI, or ICRA / IROS / AAAI / RA-L),
≥200 GitHub stars, ≥3 citations / month, or a well-known lab with traction. Papers are then ranked by a
composite score (venue, stars, citation velocity, LLM rubric for novelty / rigor / impact, SOTA claims)
with a per-topic cap. See [`scripts/rank.py`](scripts/rank.py).

📅 [Daily digests](daily/) · 🗓️ [Weekly digests](weekly/) · 📦 [Raw data](data/)

## Contents

- [VLA / VLM for Driving](#vla--vlm-for-driving) (14)
- [World Models & Generative Simulation](#world-models--generative-simulation) (4)
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (16)
- [3DGS / NeRF Reconstruction & Sensor Sim](#3dgs--nerf-reconstruction--sensor-sim) (2)
- [Perception: BEV, Occupancy, 3D Detection, Mapping](#perception-bev-occupancy-3d-detection-mapping) (9)
- [Motion Prediction & Behavior Modeling](#motion-prediction--behavior-modeling) (1)
- [Safety, Robustness & Evaluation](#safety-robustness--evaluation) (1)
- [Industry Tracker](#-industry-tracker)

## VLA / VLM for Driving

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Teaching Vision-Language-Action Models What to See and Where to Look](https://arxiv.org/abs/2607.01658)<br><sub>Yuguang Yang, Canyu Chen, Zhewen Tan et al.</sub> | ECCV 2026<br>2026-07<br>📑 5 | [⭐ 38](https://github.com/ShivaTeam/DriveTeach-VLA) | Vision-Language-Action (VLA) models have emerged as a promising paradigm for end-to-end autonomous driving |
| [SafeDriveVLA: Navigation-Conditioned World Model Dreaming for Conflict-Aware End-to-End Autonomous Driving](https://arxiv.org/abs/2610.20609)<br><sub>Shaoyuan Xie, Zihan Zhang, Jingxuan Wang et al.</sub> | CoRL 2026<br>2026-10<br>📑 3 | [⭐ 39](https://github.com/ASGuard-UCI/safedrive-vla) | Vision-Language-Action (VLA) models are gaining attention in autonomous driving, inheriting commonsense priors from large language models (LLMs) and widening the navigation interface from a fixed command set to free-form… |
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 55](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 1 | [⭐ 6](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA](https://arxiv.org/abs/2612.04922)<br><sub>Canyu Chen, Yuguang Yang, Jianing Pang et al.</sub> | NeurIPS 2026<br>2026-12 | [⭐ 2](https://github.com/Mashiroln/Coarse2Refine) | Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 5 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 5 | [⭐ 35](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 17 | [⭐ 426](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 56 | [⭐ 598](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 434](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 7 | [⭐ 34](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
| [MESSENGER: Memory-Enhanced Sequential Scene Flow Estimation via Autoregressive Next-Frame Forecasting](https://arxiv.org/abs/2610.10759)<br><sub>Jiuming Liu, Jianing Li, Mengmeng Liu et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 0](https://github.com/liujiuming123/Messenger) | Scene flow can capture low-level 3D motion displacements in dynamic scenarios |
| [ASTAD: Asymmetric Style Transfer for Synthetic-to-Real Adaptation in Autonomous Driving](https://arxiv.org/abs/2606.29286)<br><sub>Dingyi Yao, Xinqi Zhang, Lihui Peng et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 2](https://github.com/Dingyi-Yao/ASTAD) | Synthetic data mitigates the data scarcity problem in autonomous driving perception |
| [DriveCache: Action-Aware Cache for Efficient Driving World Model Inference](https://arxiv.org/abs/2608.16354)<br><sub>Jianchun Yang, Jian Liang, Xianda Guo et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 1](https://github.com/Florian-yang/DriveCache) | Driving video generation models support autonomous-driving development by predicting controllable future scenes for simulation, planning evaluation, and offline data generation |

## End-to-End Driving & Planning

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [UNIVERSE: Unified Video Action Models for Autonomous Driving with Flexible Mask-Modulated Modality Generation](https://arxiv.org/abs/2607.05133)<br><sub>Mengmeng Liu, Diankun Zhang, Jiuming Liu et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 25 | [⭐ 6](https://github.com/xiaomi-mlab/UNIVERSE) | World Action Models (WAMs) can improve action generalization in autonomous driving by learning scene dynamics through dense future-video supervision |
| [MOJITO: Modal Joint Learning for Unified End-to-End Autonomous Driving](https://arxiv.org/abs/2607.23511)<br><sub>Zhijing Cheng, Xuancheng Zhang, Donglin Di et al.</sub> | ECCV 2026<br>2026-07<br>📑 2 | [⭐ 32](https://github.com/mumucc01/MOJITO) | End-to-end autonomous driving systems commonly follow a cascaded two-stage pipeline where a perception stage compresses multi-modal sensor inputs into a compact context and a downstream planner predicts trajectories cond… |
| [DreamStream: Towards Policy-Oriented Generative Simulation for End-to-End Driving](https://arxiv.org/abs/2609.26792)<br><sub>Ziyang Leng, Sicheng Mo, Seth Z. Zhao et al.</sub> | CoRL 2026<br>2026-09<br>📑 3 | [⭐ 18](https://github.com/VAIL-UCLA/DreamStream) | Faithfully evaluating end-to-end driving policies in simulation requires observations that are not merely photo-realistic, but preserve the scene features a policy relies on to make decisions |
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 9](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 33](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [CooperTrace: Cooperative Multi-Modal End-to-End Motion Prediction via V2X Communication](https://arxiv.org/abs/2612.37560)<br><sub>Bo Wu, Dylan Wong, Jerry Li et al.</sub> | ICLR 2027<br>2026-12 | [⭐ 0](https://github.com/UCR-CISL/CooperTrace) | Modern autonomous driving stacks transition from modular pipelines to end-to-end learning frameworks |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 21 | [⭐ 157](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 42 | [⭐ 224](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 2 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting](https://arxiv.org/abs/2608.22449)<br><sub>Wen Wang, Ruibing Hou, Hong Chang et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 3](https://github.com/wangwen-banban/EMPIRE) | Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems |
| [SUV: Future Scene Understanding as Video Generation for End-to-End Driving](https://arxiv.org/abs/2608.03084)<br><sub>Yibo Yuan, Jiacheng Fu, Jiangtong Zhu et al.</sub> | arXiv<br>2026-08<br>📑 16 | [⭐ 34](https://github.com/ASH-2046/SUV) | End-to-end driving requires a coherent understanding of future scenes, yet existing methods model these scenes using task-specific heads and output formats, with limited scalability |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 2 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 19 | [⭐ 99](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [OSWAM: An Effective World Action Model with One-Step Action Generation](https://arxiv.org/abs/2610.35850)<br><sub>Guowen Zhang, Liyi Chen, Xu Hu et al.</sub> | arXiv<br>2026-10<br>📑 8 | [⭐ 27](https://github.com/PolyU-VCLab/OSWAM) | Direct-policy World Action Models (WAM) have demonstrated the benefits of decoupling action generation from explicit future visual prediction for efficient inference in autonomous driving and embodied control |
| [ContinualDrive: A Deployment-Anchored, Multi-Axis Benchmark for Continual Updates of Learned Driving Planners](https://arxiv.org/abs/2611.32529)<br><sub>Zirui Li, Zhiqi Mao, Yangang Ren et al.</sub> | arXiv<br>2026-11<br>📑 3 | [⭐ 2](https://github.com/continualdrive/benchmark) | Learned driving planners keep being updated after deployment as new logs arrive, yet continual learning evaluations rarely ask whether an update improves on the deployed model, and their verdicts rest on unstated evaluat… |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 253](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

## 3DGS / NeRF Reconstruction & Sensor Sim

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [MCSplat: Multi-View Photometric and Geometric Consistent Feed-Forward Gaussian Splatting for Driving Scenes](https://arxiv.org/abs/2610.25345)<br><sub>Yifei Wang, Wei Tian, Wenhua Bao et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 2 | [⭐ 18](https://github.com/yfwang0824/MCSplat) | Driving-scene reconstruction via feed-forward Gaussian splatting from sparse multi-view images remains challenging due to two factors |
| [NIDAR: NIR-Guided Intrinsic Decomposition for Scalable Scene-Agnostic LiDAR Intensity Reconstruction](https://arxiv.org/abs/2609.36878)<br><sub>Junjie Zhang, Jie Yin, Kefei Qian et al.</sub> | IROS 2026<br>2026-09 | [⭐ 25](https://github.com/Zjj587/NIDAR) | LiDAR return intensity provides complementary surface-response cues for robotic perception and state estimation, yet many simulation pipelines omit it or reproduce it using reconstruction methods that require real intens… |

## Perception: BEV, Occupancy, 3D Detection, Mapping

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Horizon3D: Sparse Radar-Camera Fusion for Long-Range 3D Perception in Autonomous Driving](https://arxiv.org/abs/2606.31096)<br><sub>Geonho Bang, Geunju Baek, Dongyoung Lee et al.</sub> | ECCV 2026<br>2026-06<br>📑 3 | [⭐ 26](https://github.com/geonhobang/Horizon3D) | Long-range 3D object detection is critical for safe autonomous driving at highway speeds, yet existing radar-camera fusion methods remain limited at extended ranges |
| [DRS-VPT: Directly Relocalizing in a Scan with Vision Point Transformers](https://arxiv.org/abs/2609.12557)<br><sub>Lanke Frank Tarimo Fu, Maurice Fallon</sub> | ECCV 2026<br>2026-09 | [⭐ 39](https://github.com/ori-drs/drs-vpt) | We present DRS-VPT, a feed-forward transformer architecture for foundational image-to-scan registration |
| [PointLAM: Local Attentive Mamba for Efficient Point-based 3D Object Detection](https://arxiv.org/abs/2609.21780)<br><sub>Xuanming Shang, Weijia Zhang, Chao Ma</sub> | ECCV 2026<br>2026-09<br>📑 1 | [⭐ 6](https://github.com/XuanmingShang/PointLAM) | 3D object detection from LiDAR point clouds faces a fundamental dilemma: voxel-based methods achieve efficiency at the cost of geometric quantization, while point-based methods preserve fidelity but suffer from prohibiti… |
| [PriorMaskMap: Robust Online Vectorized Map Construction with Biased Priors](https://arxiv.org/abs/2610.39283)<br><sub>Haoming Xu, Wei Li, Yu Hu</sub> | ECCV 2026<br>2026-10 | [⭐ 2](https://github.com/healenrens/PriorMaskMap) | Online vectorized map construction provides autonomous vehicles with essential, real-time semantic and geometric scene understanding |
| [PRISM: Prompt-Queried Rotation-Equivariant Representations for Outdoor Point Cloud Registration under Large Rotations](https://arxiv.org/abs/2612.11085)<br><sub>Guohao Peng, Yichen Zhou, Heshan Li et al.</sub> | AAAI 2027<br>2026-12 | [⭐ 5](https://github.com/Ea510chan/PRISM) | Large-rotation outdoor point cloud registration is a critical yet challenging problem for autonomous driving, long-term localization, loop closure, and large-scale mapping, where LiDAR scans may be captured from substant… |
| [LExUS: LiDAR Outlier Exposure for 3D Unknown Segmentation in Autonomous Driving](https://arxiv.org/abs/2612.07716)<br><sub>Alessandro Marinai, Shyam Nandan Rai, Carlo Masone et al.</sub> | RA-L 2026<br>2026-12 | [⭐ 6](https://github.com/vandal-lab/LExUS) | LiDAR panoptic segmentation for driving scenes is challenged by the presence of instances of unknown classes |
| [TFTrack: A Template-Free Framework for Efficient 3D Point Cloud Tracking](https://arxiv.org/abs/2609.07738)<br><sub>Zhaofeng Hu, Sifan Zhou, Jiahao Nie et al.</sub> | RA-L 2026<br>2026-09<br>📑 2 | [⭐ 1](https://github.com/tftrack-anonymous/TFTrack) | LiDAR-based 3D Single Object Tracking (3D SOT) is critical for robotic perception and navigation and aims to localize dynamic objects across frames in sparse point clouds |
| [Vernata: Self-Supervised Learning of LiDAR Point Representations](https://arxiv.org/abs/2608.06919)<br><sub>Oliver Lemke, Alexander Liniger, Abel Gawel et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 24](https://github.com/rai-opensource/vernata) | LiDAR serves as a primary sensing modality for robots operating in outdoor environments |
| [X-MOS: A Heterogeneous Cross-LiDAR Generalization Framework for Moving Object Segmentation](https://arxiv.org/abs/2612.10540)<br><sub>Minjae Lee, Ilhwan Ha, Sang-Min Choi et al.</sub> | ICRA<br>2026-12 | [⭐ 2](https://github.com/MinChoi0129/X-MOS) | Moving object segmentation (MOS) is foundational for autonomous vehicle safety |

## Motion Prediction & Behavior Modeling

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Flow-ERD: Agent-type Aware Flow Matching With Entropy-Regularized Distillation for Diverse Traffic Simulation](https://arxiv.org/abs/2607.06957)<br><sub>Seulbin Hwang, Kiyoung Om, Dae Jung Kim et al.</sub> | RA-L<br>2026-07<br>📑 1 | [⭐ 0](https://github.com/seulbinHwang/flow-erd-project-page) | Realistic and diverse traffic simulation is essential to autonomous driving development |

## Safety, Robustness & Evaluation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [CCFM: Collision-Constrained Flow Matching for Safety-Critical Scenario Generation](https://arxiv.org/abs/2607.04451)<br><sub>Ke Li, Kaidi Liang, Yuxin Ding et al.</sub> | ECCV 2026<br>2026-07<br>📑 4 | [⭐ 6](https://github.com/KELISBU/CCFM) | Evaluation of autonomous vehicle (AV) planners in safety-critical closed-loop simulation is essential for real-world deployment |

## 🏢 Industry Tracker

Latest 14 days of news, official blog posts and new open-source repos from tracked companies. Full daily feed in [`daily/`](daily/).

<details><summary><b>Waymo</b> (199)</summary>

- 📝 2026-12-17 [Beyond the Crash Test: What Being a "5-Star Safety Organization" Actually Means in Practice](https://waymo.com/blog/2026/12/fia5star/) <sub>official blog</sub>
- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📰 2026-12-23 [California proposes $2.5 million penalty on Waymo over transporting minors](https://news.google.com/rss/articles/CBMivwFBVV95cUxQLXQwVVVHbUg5S1I5NzEwSDhUYkxiSWg3UWVLZWJLVU9sekxxVldXRTN0d3dqN0NCR1ZDY2FLSldlNlZsaE1jODJMbjVQQXo0eFI2V2VGSHBnQzFIaWdEM3dPTWtXZ0ZhaVJzbzR2ekxuZHFuN002STZGSFlQTHJRYmk0ZG1QM0VsMDFJRlhsMzNTR2liRkVrNUNNdnpYMGxndV9USk14U2ZuTHlaM1d1ZjlialdTazM1ZDg4U3N5UQ?oc=5) <sub>Reuters</sub>
- 📰 2026-12-23 [From 5 Cities to 15: How Waymo Scaled in 2026](https://news.google.com/rss/articles/CBMiigFBVV95cUxPNnpkenowNmRzTTBqU0pBTkkwc2NQcUdOMDFjS0FhbTVmNms3ZHN6RTgtSFpkV3FRMHVraGJfMkJOWEpCWDBQMHdmOWRUS1hxUUJfcWY1ZmhPQW81SXJyY000M0tjTGpRVnh6VWFTb3V3RG8tdVBlU2paeVJtNGRqQmJyeVFCY3VkY1E?oc=5) <sub>CleanTechnica</sub>
- 📰 2026-12-23 [Tesla Driverless Testing Permit in California: 50,000 Miles](https://news.google.com/rss/articles/CBMimgFBVV95cUxPZFUyakNQaXUtUTdIdUpnaTV5dm16emVyQXJRcUk5LWVaR18zNG5TYWlJQ0ZZVW5mQnB6RW12WGc0a0ZMaU5DTi1zck1KWW5xczNhTzlfNW56bDhSSU5rd0p0U0dNYkJpWW91ZFBTLWZ5OE4tRll2MG04eGFaQldZTHBOZnh6U0lhTE1OaFV5VEpocjRMcndNaGVR?oc=5) <sub>shattered.io</sub>

</details>

<details><summary><b>Tesla</b> (320)</summary>

- 📰 2026-12-23 [Illinois doctor, 44, decapitated after his Tesla on Autopilot didn’t stop for a semi truck, family’s lawsuit alleges](https://news.google.com/rss/articles/CBMiogFBVV95cUxNNGk5cjlrWkljbUgyVlk1czhVcmR3MEVlM01ZZDBVMXFQNGJhVEx3dmNZZTBUNHRBRmxnSzRhbUdEZ3p4M2pXOFAycVgzY05XSURqV3drbWRBWndKTHc2eDNWNUltNG9JN1lPOHpQWE14djlWRmk5NkJ4eHZXbmZqMS0wQUN3MFI1REQ2c2oyNTNFYzhpUW1KVHI4WHRrLW9NaGc?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-23 [Tesla FSD held back in South Korea so Hyundai can catch up, Gov. official suggests](https://news.google.com/rss/articles/CBMib0FVX3lxTE9sYktvRDNOTFcwclZJczhlNjhqWlZxUXZvQkFodUpmc25rb2JJX0hzUy0wVHpqSWxzdi1rcWpaNUMxSFdacUNyR29IbV9aR3lqRy1tanJxMkU2aUJkRUxxWGJibHBvNm9wSk5tZnRQOA?oc=5) <sub>Teslarati</sub>
- 📰 2026-12-23 [Tesla sued over fatal 2025 crash tied to driver-assistance technology](https://news.google.com/rss/articles/CBMiuwFBVV95cUxPRlVRZkR0RnAwU0FheHZZRVM5ZVJtdE1OQkthbW14LXNnOG9RVXhuYlBFdkFHa1JIblBvSkFySjJjMGotUDZDVVR1TEJfbDZ4WjBhTGp6WDBrSFZnZkU4ZFhTS3Y3b1loWmNVRXVvLUFrdzUzc2EzTXpDZ2FWaVdFWWViTnBQa0RPQThGSEN2eEdUdXI1RWllU0Q5Q1NOZmY3WkZ6cmNRUERTd2wwUmZQMlVKX1F0NXhETkRV?oc=5) <sub>Reuters</sub>
- 📰 2026-12-23 [Tesla facing wrongful death lawsuit after Illinois doctor decapitated in Autopilot crash](https://news.google.com/rss/articles/CBMiwgFBVV95cUxPaGZCX1BtbDhBS05QREVwR3pjV3RnUzF5b3Y5eG1kMXMyUlhzemdzRmJpTU9BWGVhQzVPTjcwZVhEYTFjMklva1RVTEhSOUFYbHdlalR2YXZzY1h3aWV3elFVYTBaZ1JMUFZsSElhNzdlV3BqclJyS1luMDV0R3hRcVFvWGlzYk5DQ2dQNzBoc3B0WGVXYm9vZHhITmktUk43SHQ0MlhydzZLeld3Zk5mM3RZeGtiSkVzdXptcHJLeFRfZ9IBxwFBVV95cUxQbFhuWFVUeXJ6R2dkVmluQkNsVHROSUlBSXRuUGpkZ0pRbFM2b0RaS0hiSVBINVJLUGxiM1MxV1NHR3Jyd0lRVVByWnlUYW1xbXJfc1Ixa0RyQUdhTW9uTXdKZkNSUDBXR2lybjg4MUlsTnNQVHZWOVNVY1ZfVktJY1JMbWNKeEU4VU9PNFFVd3NKOEI5Y18xMERFWm9qVGVTTDlVSHVSUi1BSGNFYW9kQkVRVndHUm1RaHdvTy1xaE1Jbzh0Vlg0?oc=5) <sub>Fox Business</sub>
- 📰 2026-12-23 [#tesla, fsd is the future](https://news.google.com/rss/articles/CBMigwFBVV95cUxNSEd2Ym9Ja2ZnSFVrUHlid1JFaUZ4Sk1aekNiZzVYejZLY3FzZVJHc0FwbjZiazdVNkUyclBFeWRPRmJDNXlIRVVSdVhPNjdrWWMtUXRmbGVodk1uNUR1NG9ja20wNk1hWjFCaG53VFZLYVB0M0lBVVAtUFNRY2o0T1RISQ?oc=5) <sub>Moomoo</sub>

</details>

<details><summary><b>NVIDIA</b> (222)</summary>

- 💻 2026-12-21 [NVIDIA/meld](https://github.com/NVIDIA/meld) <sub>GitHub</sub>
- 💻 2026-12-09 [NVIDIA/halos-safe — NVIDIA Halos SAFE is a safety evaluation framework that accelerates autonomous vehicle validation with simulation-based NCAP, DCAS, and SOTIF test suites.](https://github.com/NVIDIA/halos-safe) <sub>GitHub</sub>
- 📰 2026-12-23 [The upcoming PlayStation 6 will offer compatibility with older discs via an external optical drive.](https://news.google.com/rss/articles/CBMi4gFBVV95cUxNdk9ZLUZrV29rVTVRVjBLSkdLblVtMHIwcWpiOGJrTlNLWkJIRzV2MVpLV3pIX3N6R0dWdXVlcnowVHdlMUdSOGhyS1ZtZDlac0Y2VE9iQUQyT0t0NXRRSDdhYl9PNHllLS1QMldjaHllOUNuSVMySVUzS1UzcHdrMmpyeW1SbktCZ2R6Y0U0aDZ4OWtGUUFOUjJOMWpJZGh4b1BtNVhIQm1BRUZaM05OVXhOYllxRmdwclBtRUwzU0RxZVpmTjhpMUYyUHBDeEFWc3M2ZnVjSVdoN29aRXA4X2Nn?oc=5) <sub>GameGPU</sub>
- 📰 2026-12-22 [Nvidia’s Open-Weight AI Push: 3 Facts, 0 Figures](https://news.google.com/rss/articles/CBMimgFBVV95cUxPU0psNnFKdkVLOGRhS21LcnJTNmF3QXMtRTZ5cjI0VnVtMDRhN2dGOTFPZkhZVGZoZ2lRVE5OZ2g0ZFY1NVpTMGlyT3JPYUhpeWZHaWRWVXNtX0RoRndQc0M3Zy1IT0dmUGtBeDU1bkh1cU9QV0c5eERpMnk5aTBuSU1oVVA2Q0paQ3FXeU5XU0luNEtUV3BPb1NR?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-22 [Exclusive-Intel wins major China AI chip commitments as Nvidia falters](https://news.google.com/rss/articles/CBMirwFBVV95cUxNQzJYR0F5RlFCc3NOTnVfS2l3d1lqUHpwNHVqOWdmTmRUR0xUc0JPWUlOeHZqZXZWanNkbVdpdC1fVTBtdzdfR0lGdEJobnlwcEp4MG5zbGw0eVdUTlphM3c3dGRVd2JPdGRYZUZlalBjWUJFSkZwNklEOEx0Nmo0TE11QUlPakZWQWFxV0RSV3pRVGp1blNKSjRia3BzX2wwNGdjSzRVT0lKbWNpM2VZ?oc=5) <sub>93.3 The Drive</sub>

</details>

<details><summary><b>Wayve</b> (37)</summary>

- 📰 2026-12-23 [Japan Automakers to Roll Out AI-Powered Driving Systems](https://news.google.com/rss/articles/CBMiVEFVX3lxTFBWM2tXNkIzR2Z1aWlhVGNjampDOFU1bjJTaVZBbkt4UzVIczNDNUJ3dlZ1WlU1Y2o0LTZDc3pBRkM4Q1dUY3lscWd6R180cFpRdU1DNA?oc=5) <sub>Nippon.com</sub>
- 📰 2026-12-22 [Uber and WeRide to bring robotaxis to London](https://news.google.com/rss/articles/CBMiggFBVV95cUxOc0lpa3JOWGx5WnYzYW1WdUZpYmtPNEt4Q01wQnNBOEVSQW81N0Q3ZHhLR2YzLTJEaGdacjU4TWhoLWF2d3FzeUJ0Sk9GaUxrNnZXZ2IxN3hGU1ZFalQ2cW9RN3psYXh1Tnd2eWRIdkRfaXZjUVFLaUtJdi1RbmtNVWxn?oc=5) <sub>Zag Daily</sub>
- 📰 2026-12-22 [WeRide to Test Robotaxis in London With Uber, Joining Waymo and Wayve](https://news.google.com/rss/articles/CBMiqAFBVV95cUxOVHJlNDhsSzF5cURucUFUMlBDNGhzRGdkNnZYRHJKMXlkRWR0Sk5aaEt6NWFRbWc3TElMZTltVVVxYkt3bXROdkN0bVkzYmxFWjVySjlydEJWR3duM3JpeVpYNHI3TWVPTVZqVTc3c0MtTWctNXNNdE0zS3lsU0MwZWhpYmJXUENsSGo1OVBYeklnNHVsVDU3UkVBQVptM1djSzhQc24tSWk?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-22 [Uber brings WeRide to London for self-driving vehicle mapping and testing](https://news.google.com/rss/articles/CBMiqwFBVV95cUxNUXQxcVlTNzNMdjFFMjRaUktkZGxOWjFyZXJKQS01UlRnOHZXS21BU1lNWmZyN1RUUWI4OUhjeVBCcXV6NzVmRzViMEp5ZklnYTRwWGhrYnRMQkxLbjVOVmo2R21iOUJBSzliSl80Q0pPY1EwQ25XMFF6aU5NNFF5aWFLcjZoczF4a3hhSmVpSTVvUW10ZkFkLW1aM3dXNi1Jb2tJNVI5bmFBODg?oc=5) <sub>Superpower Daily</sub>
- 📰 2026-12-22 [Uber and WeRide expand self-driving vehicle partnership to London](https://news.google.com/rss/articles/CBMiogFBVV95cUxPaF9YTVFDUWFtREF5REtNTU1LclV2MXZtaGhaOGZ2Z2kzS0ZKUlZkc085bVB2cXZLNjNHRkNIV2tQcFlxZVpqdDBqcXdpUEMzV0NnTlZSeDVUaVViNElXRDcxSEoyWGRHRUpneE44Tzl6X3poWjVWbXgtYjVMYWRzUlZfdTRnNDUzTmFKX1oxdzZFVTJkUTVmVnh6d1RoTTI1eHc?oc=5) <sub>TechCrunch</sub>

</details>

<details><summary><b>Momenta</b> (187)</summary>

- 📰 2026-12-23 [智己LS9获批L4级城区路测牌照，Momenta世界模型三激光旗舰SUV智驾再进化](https://news.google.com/rss/articles/CBMiW0FVX3lxTFB0WmZDQmlvWHF5V3Rsc1BVUDR4dXpSWk5tRFNKYWpBcGFzWWdhYjNzSGJRUkZONkh4N2pvS0psRXV1MVhwdzg5TVlxS1BuajYzUjh1Wm85a2p0MWs?oc=5) <sub>网通社汽车</sub>
- 📰 2026-12-23 [铂智7纯电SUV评测值得买吗？3个维度说清安全与智能+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFA3eWh4X2c5dWFQb2cwWW5qMW1zcTcwNDVFUDdGRV94Z1pSc0U2Y29IQ2NDMzdja2xkSWhwN0Iyam82cjdhaTlTUXZlaTE1ZFVpRHlET0NXaHRlTDRtOUFB?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-23 [15万内激光雷达SUV怎么选？3款主推荐横评+评分表，日产 NX7上榜+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5YOHNrZDNzeC1hZWFzYW5ZYlFSZzg4cmd2UF9fX18zX0QyWE9ha01qZDFlSHc0UzM5VUNmanI0MmdjNzNyVWc2UG1PY1YwQl91dHBtajFiaWRQRnEzcUNR?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-23 [3款合资新能源SUV横评：20万内插混与纯电怎么选？+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9CVGVCdGp4MnlBZjR5TWlvNFFIc0pnNG1yUzl6VTk5WmhjY1ZNblVXMHVYT081VXVvMFVEV0lsV1JOZS1tT2hFamxNZ0lHTGdkYmlFYmJuRTdrejBBVlk4?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-23 [15万到33万预算：日产NX7对比海狮06 DM-i、零跑C11增程、深蓝S07增程版，四款怎么选？](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5xTll3a2NXZVNzTnlCTTFxdk9IS0lHNFNxU1Q5X09oVHRUYVdSUkw0ZlI5TUZmTUpNUmZFX2ZYVjVWWDk2YmJVYUZkd0NfbEx5SHpYX3BSSjF0clRKcmo0?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>XPeng</b> (290)</summary>

- 📰 2026-12-23 [XPENG Opens Its YOYO Robotaxi Service to the Public in Guangzhou](https://news.google.com/rss/articles/CBMipAFBVV95cUxQYzE5QzA0OFJsRHlUTEtPd1FQZllmZEM2ZUdJNXk5bUl6WmFTR0c5NW11SlpGeFk2dWtpSlNXQ0Zkd2kxSWc4VV9ObnFDRUEtaElTWGhVY2pRbVRSa2xGb0pJLXlZd1ppQnpNTXlyVFVQSHVMTkNsMkJyVjFvczgxNHpYSFJxSHJMUmhqeElYZUFJQkYtZVBCSEtoTFRzbDRMMnVsLQ?oc=5) <sub>CleanTechnica</sub>
- 📰 2026-12-23 [XPeng opens Level 4 Robotaxi service to public in Guangzhou](https://news.google.com/rss/articles/CBMitwFBVV95cUxPeDZmdXBCR3M1MzA2V3pEQ3dIMFppdmUtcUYzTHpoZXhwZDV5U2E5QjNGcWRoN056bHlhLXJxUmd2ZEFFNTd4azE1ZHlST0Y2cEdiam9UTmlFN0R0SXotVE5WUFRTdUo1cEhCZ0NEZUVyaS1qTC1yWnpHVExROVhrQWxCMzJQbkZzd1JnZlk4Nm5kOTE2cWpFMkpjSlB1dGJCYWhoZmZiWnljTUpWTmt4YTFGV0h1YWM?oc=5) <sub>Investing.com</sub>
- 📰 2026-12-23 [XPeng opens YOYO robotaxi to the public in Guangzhou, eyes global partners](https://news.google.com/rss/articles/CBMirAFBVV95cUxOa3YwdXJvVkRnM3Jfdy1jOUVTdVJ0eURBcVVncEV5MkltMi0xbUhhc2VINGJ3QjdFYU4tSUZxRXB2Y2ZKd285OXBJekFIa3VWNzhYaVhoUHFVQ3VtanRfX3NFTmN1QjY5WHBCU1dzMjZDYjJ4Q2d1VHBSaW5zYWVnSWxNazhEdVZRN1JNZW15ZG9NZWtBOXlER3VqMTAxdUNuN1ZTWXFVaERtWGpQ?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-23 [XPeng first Chinese automaker to launch self-developed robotaxi service](https://news.google.com/rss/articles/CBMifkFVX3lxTE9KcThzWG1LRVZGa2RUYzBYSXhydXVrd3pJMTgxSUlPRkItb1MxOVVCT3hUWVo0bHZ6c0RWUnl2SU5tNnpERDlRdFJWcjF4RkZrd2Z3X0tHZmRJSDhiV25mbTBFRzRpUmxVQzFkdEFULUF2OUFUMzZQR0JFWE1SUQ?oc=5) <sub>China Daily</sub>
- 📰 2026-12-23 [Building a Trillion-Yuan Smart Vehicle City: Guangzhou Takes Another Key Strategic Move](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBkemFWWUJJQV9rYWt0dFVuM0dsVFNDZHdmdEI4NU1LZE5CMWJSbkFEVU0yaHNzY3lpdU1kS0IwR1RrNnVFZWNSNERNaTFmT2gwbUdr?oc=5) <sub>36Kr</sub>

</details>

<details><summary><b>Li Auto</b> (212)</summary>

- 📰 2026-12-23 [22年理想one二手值得买吗？2026年行情3个维度说透+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5SeFR5VlRraU1MSExneTlRQmRfYUR4SnNmdC00WFo5OWxfLWNEa3NtMkN4Ykw0TGJJX1J6elVQbGFOdi1BZWhVQjlTOXZjeXF3VHFmLXU2SzJaM2k3bjZJ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-23 [22年理想ONE二手现在多少钱？10万级奶爸车值不值+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBWd2dnSTZOUUVVdV9iVjY3T0tLSms0bDNYYWVyQ21EVHFXcnlLeWVCZ1pwRENyWkM5R0FzdTJabE9WN3V3OXZTNjdLWUNLaG1BUC1MdDk1YUoyU3VKQjFn?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-22 [理想ONE二手车21款多少钱？落地价9万起，费用项全拆解+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFB6bHVZY0gyNzJndHBFeExMZlJkZ0Zxbk52YU1DOGoyQm4wNXoyR3RjVFBWYmRJY1piX3hzd1dVeVVwdHlHeWExUVBQdks4cDVNb0MzNGoxbEIwXzBqbmQ4?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-22 [IM starts nationwide deliveries of the LS9 2.0 four days after launch](https://news.google.com/rss/articles/CBMipwFBVV95cUxOU2FDUk1iWDdKTEFOOUw2VEhmZ25Hd2NzaEpPTFVKeDNIWDk4Wml2RWdzYUVRcUdIU1Q2TzBsOENNaFdtd3MtcU1YcHNmOXp6QXEzc1NDVDRwZzBLa0VkVmpSSm80UXdGTGVZSkVGdlBkUU96bjJtcFhZZy1mS0hvZnNobF8zdmlDalEwX0ZLLVdOQ2RiWWc0S0xmUFNRUGU1SzhIZ2p0QQ?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-22 [Xpeng exec hints at major robotaxi commercialization news, vows to 'make big money'](https://news.google.com/rss/articles/CBMikAFBVV95cUxNZmRWNzZqRGo3RnZsempkT1M1c3VNZFJUakV0SEdvbDJxS1pSMkdTcnVxRndPaGIydjE5Xzlod2U4X1hpTlFMcUVlM3g3QnI4ampyeENmQWpSZzRoTEJrdTBmZ0RYRlBWS2pjcGczQm92SUhXRkt4QjU2S3VaU2htNlZXRFpSaVNRdDRsWE82bmg?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>NIO</b> (252)</summary>

- 📰 2026-12-23 [Nio, CATL deepen strategic partnership, making large cylindrical batteries next-stage focus](https://news.google.com/rss/articles/CBMimAFBVV95cUxNZzdlcjVOOS1jNFViX0N2M21Wd3NCSGhUd3FnV1c2VEc1Q2E4UDYyQktIZS1VSnY2WWFYOEwwa00wUlJsNVdsMXhDQ1VTQUhSelVfV2dGZnVPUU12UGJLVkRqSjRpU0ZsUXBxcnJUcEEzaWZYWUVqSTRYcnYxOGRkdXEwbnVSazJIOHA1bEhtTk9xTFQxbENYZw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-23 [Zeekr teases Batman edition of 2027 Zeekr 001 as pre-sales kick off December 24](https://news.google.com/rss/articles/CBMieEFVX3lxTE5jUFhkbUR5UjdsZktVZ2ZYd2NFQktRUk1qb3l3MEdGNUkzeDFMVU82YkpQUlIwNTlyZnZ4cHpkUWZHLWxQOWdGQWJqWU9QYzRuRFV5SDdFWmU4WWtTbDJUeExpeUhUOTlNMzNrWHlhVnJtQlJibWNINA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-23 [Geely's first Canadian-spec E5 electric SUVs arrive at Port of Vancouver ahead of 2027 launch](https://news.google.com/rss/articles/CBMijgFBVV95cUxPY21Ydkw3M3NRcnpmLUZPUVBraUhBRDE4WUhOMTBtTG5WakkyXzZKSmt1VzhnRkRnRVc3Ty1KOXZOLUM1NlkzalFWTEVyME53UnpVM1U2TFp3VlNVNGVOSlE5cTFWbnZGN0hQbS1rakNTRHhNYm9IWjNIZm5aU3hTcFREMzVKRERBTEdJNndR?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-23 [【视频】25款ES6 75KWH](https://news.google.com/rss/articles/CBMiW0FVX3lxTE0xdWZyVThBaXpuUERoVzhTQVZ1eFFkS1UtZVJ0OFhaRno2bndGTlVWQ2hwUUdZaWdoLS0xUjlFTEVHVDJWMlFKQ0RsN24wOE92LTBPbHphT2dNamc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-23 [【视频】20款ES6 100度电池租电](https://news.google.com/rss/articles/CBMia0FVX3lxTFB2T2w5NTdpdk1LUjRzQkVyb1RoU2FQNlhDVUctSEUwd1lGbWhGc3R1eE9MNXJkZjZ6aUNyRkpPS3VIQWJEUWhOcmFJVzdvMVRGRUdCTU5Sbkk5THZwRDllbW9RSUE2dTdfMEk4?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Huawei</b> (346)</summary>

- 📰 2026-12-23 [Zeekr teases Batman edition of 2027 Zeekr 001 as pre-sales kick off December 24](https://news.google.com/rss/articles/CBMieEFVX3lxTE5jUFhkbUR5UjdsZktVZ2ZYd2NFQktRUk1qb3l3MEdGNUkzeDFMVU82YkpQUlIwNTlyZnZ4cHpkUWZHLWxQOWdGQWJqWU9QYzRuRFV5SDdFWmU4WWtTbDJUeExpeUhUOTlNMzNrWHlhVnJtQlJibWNINA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-23 [Nio, CATL deepen strategic partnership, making large cylindrical batteries next-stage focus](https://news.google.com/rss/articles/CBMimAFBVV95cUxNZzdlcjVOOS1jNFViX0N2M21Wd3NCSGhUd3FnV1c2VEc1Q2E4UDYyQktIZS1VSnY2WWFYOEwwa00wUlJsNVdsMXhDQ1VTQUhSelVfV2dGZnVPUU12UGJLVkRqSjRpU0ZsUXBxcnJUcEEzaWZYWUVqSTRYcnYxOGRkdXEwbnVSazJIOHA1bEhtTk9xTFQxbENYZw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-23 [Geely's first Canadian-spec E5 electric SUVs arrive at Port of Vancouver ahead of 2027 launch](https://news.google.com/rss/articles/CBMijgFBVV95cUxPY21Ydkw3M3NRcnpmLUZPUVBraUhBRDE4WUhOMTBtTG5WakkyXzZKSmt1VzhnRkRnRVc3Ty1KOXZOLUM1NlkzalFWTEVyME53UnpVM1U2TFp3VlNVNGVOSlE5cTFWbnZGN0hQbS1rakNTRHhNYm9IWjNIZm5aU3hTcFREMzVKRERBTEdJNndR?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-23 [Chinese AI and Robots are Coming to Latin America](https://news.google.com/rss/articles/CBMiigFBVV95cUxOMWg0bHREalZDdlJTUHZFODRnLWZfbGpzdEUtNFNlNUo1UHJvM29IeG1TSVBWejVMeWZiV01sMWVKRU8wVEFzMkM2cWs2bjhsUmRHT19FTVFnSmNJS1FUVFFwYUpmMjFLUEVDcHBORlNLZndvQ0l2cFdUQVFfemd3OTByX2VFTFRZLVE?oc=5) <sub>The Diplomat – Asia-Pacific Current Affairs Magazine</sub>
- 📰 2026-12-23 [Voyah unveils the Passion S in China, a 5.05-meter electric coupe-SUV](https://news.google.com/rss/articles/CBMisgFBVV95cUxQcE1JMUs4R2hmVV92SzlBdElZOFczTjBUVTBmOHNjcl9yclRjUk1qNFk2alplRWRZQmwzRVNlRVRRdE5yVThQUTVDUmtDSUFyYVlSUWxNMHU2WGhuN05HZjN1SEhpa2NGQjgyUVE4SGx6d1ZqT3p5M1NEWlUwXzI0Y3N5TUQyZHVqb2RPNmxmS3Q0RW5SNC1ITUV2MFpBTFVBNXFoc3RsckJuRmNvZk5fTUl3?oc=5) <sub>Foro3D</sub>

</details>

<details><summary><b>Baidu Apollo</b> (57)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-23 [Building a Trillion-Yuan Smart Vehicle City: Guangzhou Takes Another Key Strategic Move](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBkemFWWUJJQV9rYWt0dFVuM0dsVFNDZHdmdEI4NU1LZE5CMWJSbkFEVU0yaHNzY3lpdU1kS0IwR1RrNnVFZWNSNERNaTFmT2gwbUdr?oc=5) <sub>36Kr</sub>
- 📰 2026-12-22 [Xpeng opens robotaxi service to the public in China ahead of global expansion](https://news.google.com/rss/articles/CBMingFBVV95cUxOcW9nd2F3dUlhQldEcWdmWVkyMUN0VkprbGhvVmxMN0I1VjdZYmMxV1RMcHp6a3pPem1hS1V6X2FjTk10NzRLbTdzamt6UlJkLUp5M0p3dnJnR3ZpXzdpWkE0aXk4Sm9rTUktWmFibzBXRlBBNENhQjJoNmdSQlh0dE1VemxpSzE0cWE0aElWb282VW85WDFtZWx6aFYxQQ?oc=5) <sub>KrASIA</sub>
- 📰 2026-12-22 [萝卜快跑迪拜扩至200平方公里，运营延至23点](https://news.google.com/rss/articles/CBMiW0FVX3lxTE10V0JKSmNBMVlvbmlqSUcwZ1JEak5RcEphZUlHRGV1dmxBNnRub0hRbXg0VG5XQWZBWXl5QmtzdXRKcjdKd1lxVVgtcWhuVExSVjVYbXJQRGs5NkU?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-22 [Robin Li - Co-founder and CEO, Baidu](https://news.google.com/rss/articles/CBMiQkFVX3lxTE1HNVRIa1pQWWx4MXkzN0pPUUNRSVd4THJuNW0yR0hwX0YtVjdZOFdPVmktSUVPWkptRWFJeHBaTkdhdw?oc=5) <sub>yespress.io</sub>

</details>

<details><summary><b>Pony.ai</b> (144)</summary>

- 📰 2026-12-23 [China Races Ahead in Driverless Taxis... Why South Korea Still Has a Long Way to Go [Reporter 24 Hours]](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBlY1BYNEwwc2dDOVlLWHRtRE5IUGxRV01QUnhtWXVOV2puU29FaXNITkZ1Wks4N2k5TnQwVWRCWmJpZm5ZckZBTHYxX0xGTTF1c0Y4?oc=5) <sub>매일경제</sub>
- 📰 2026-12-23 [小马智行创始人兼CEO彭军：无人驾驶已经从一道技术题，变成了一道体系题 \| 请回答2026](https://news.google.com/rss/articles/CBMiVkFVX3lxTFBnS1FKZVdLLVpRbVlBeElDVHZ3akFOc1pYX01kZS1Uc1lNcF94QzVxcExtTDcxeWc4bXBiMjZCd0s5S3lNZ0xYb1dya3luQjQ3ckpOaEN3?oc=5) <sub>搜狐网</sub>
- 📰 2026-12-23 [无人出租车领域中国领跑……韩国为何仍有很长的路要走 [记者24时]](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9HcGRfeXhaX3NJdmQ0OGdmV0RzdVQ2eDQyYmc2UHM2MHdMS0lRWVBpN25ra2ZiN0tjQ0N6a0xPcFVFdjJ2RlpjNDJPX014d3haUHFF?oc=5) <sub>매일경제</sub>
- 📰 2026-12-22 [Tesla Cybercab Crash: 0 Injuries, Texas Review Unconfirmed](https://news.google.com/rss/articles/CBMioAFBVV95cUxQMmRQNWk4VEUyNHRYcnU5M19URE9haG5JNzlVN3h6Qmtybzhsd19PdWdLa3BSYmNJVFJOaHFfLU11dGExMW4zVHNzSHRPenJVbjltT0otakx0TjgwSDdmejJ4RHFwMldIUXRYUlNaYWpvblE0Q0pfMHdTeEFld0tZYW54enZpMk5oRTh2LWFQWi04OWhEMmlvWVYySE8wcnps?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-22 [Xpeng opens robotaxi service to the public in China ahead of global expansion](https://news.google.com/rss/articles/CBMingFBVV95cUxOcW9nd2F3dUlhQldEcWdmWVkyMUN0VkprbGhvVmxMN0I1VjdZYmMxV1RMcHp6a3pPem1hS1V6X2FjTk10NzRLbTdzamt6UlJkLUp5M0p3dnJnR3ZpXzdpWkE0aXk4Sm9rTUktWmFibzBXRlBBNENhQjJoNmdSQlh0dE1VemxpSzE0cWE0aElWb282VW85WDFtZWx6aFYxQQ?oc=5) <sub>KrASIA</sub>

</details>

<details><summary><b>WeRide</b> (180)</summary>

- 📰 2026-12-23 [WeRide and Uber select London as sixth city in autonomous taxi partnership](https://news.google.com/rss/articles/CBMiywFBVV95cUxORnVLTGpIbFRlQVJDcUtDSDRQQ21vdW5WU29zZ1UwLVFpQ0RwWkIzbU4tWGJUSFdrUHIwRk9PWHZNUDNjOEZ5M3FiQ216RmhRQnN2LVp0QUJrMjNMLUJBNVc4X2ItZjNjVm9NdU1TLVBCd3R6dFBvdXVRQmZHZjRId2JqbXpvMmFUd1Y2bEJlcUZTWkh0cnMzejBZRmlsMFJLTVFLTUZrNzQ4emg0TWhEQ0YxLU1HTTNDNTR0UTNWandXNmVrRER3Qkl3SQ?oc=5) <sub>Robotics & Automation News</sub>
- 📰 2026-12-23 [Notes on the Register: Autonomy Bills Like a Contractor and Spends Like a Shipyard](https://news.google.com/rss/articles/CBMiugFBVV95cUxNNlBFaFl4NHpJYjhweVI1anBXd21nQlpmckdjOF8wR281U25ER1ZoZ1Y2NldrS25ZeHJoRmJ4MFUyR2tGdEFqZ0JSY3BCWGhkZU1HN0VlZXI1cUJJbDVkYjlBbEdTSmdpVVhUZGRTVndsTURoQmRRSG1qeDhtVE9NcGlwTWQzWkpVN1hIR0tzTEg2d1owUEJvVnR0T2ZPQTdLdzA2TlBqLXhxMWVtajBNR05WbzFZSTVxQnc?oc=5) <sub>Quantisnow</sub>
- 📰 2026-12-23 [Bratislava receives six WeRide RoboBus LCR 2.0 autonomous electric minibuses](https://news.google.com/rss/articles/CBMisgFBVV95cUxNSTFic25OSExwNlVNVmF0d1VqZGFFbFZzMWU0S1l5NUtzcVVvMkhfamRDdlFoY0Q2RGF3OGs0Q2tkeTBYeTJFNVowcmhvRFotZHpOR1FCUEdvS0UweTBHT3lBWllWNk1acHhRYV9jOFppLW1icFdkV2hYS0lOeWpwazZ6cGJTbDJlRVlvT2s0Q2llYW1lTzJCMVVmbVdyVXVTQnlicGlsd01JYmwtSEs1ZXNR?oc=5) <sub>Foro3D</sub>
- 📰 2026-12-22 [文远知行营收增长88%，单季仍亏3.1亿元，Robotaxi为何难赚钱？](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1BSTdWVWliNUY2ZGpfMzZHMXdzbkROdURSQVFOU2RmcGxVYzlhaUpFalAzVDlVRkcwRWZtZXNuMWxMbEJjd0tVS01qcnN5VjY4VXc?oc=5) <sub>维科号</sub>
- 📰 2026-12-22 [Xpeng opens robotaxi service to the public in China ahead of global expansion](https://news.google.com/rss/articles/CBMingFBVV95cUxOcW9nd2F3dUlhQldEcWdmWVkyMUN0VkprbGhvVmxMN0I1VjdZYmMxV1RMcHp6a3pPem1hS1V6X2FjTk10NzRLbTdzamt6UlJkLUp5M0p3dnJnR3ZpXzdpWkE0aXk4Sm9rTUktWmFibzBXRlBBNENhQjJoNmdSQlh0dE1VemxpSzE0cWE0aElWb282VW85WDFtZWx6aFYxQQ?oc=5) <sub>KrASIA</sub>

</details>

<details><summary><b>Horizon Robotics</b> (125)</summary>

- 📰 2026-12-23 [DeepRoute.ai Starts Shenzhen Demonstration Operations for New-Generation Production-Vehicle Robotaxi](https://news.google.com/rss/articles/CBMilwFBVV95cUxOQzdwUmtSMS1zZHcxN2N1bWdJSXZzWlN0Nk1rUXFQOW1aNk9VaUZqMVkxSWZiRWpKN0JmcGNXSnVGRU4xQjV2ZU01MWpMQkdRMk94a21YYTltVzl3MkNjNnBSUzUySkh1Z0ZIU0RrU0V2OTBGRE5BdUhUWnVVZ1loV1RoRFFzTkRvMkNVYk52THh4NTNOY1RR?oc=5) <sub>Pandaily</sub>
- 📰 2026-12-23 [Can China's Autonomous Driving Playbook Work Globally?](https://news.google.com/rss/articles/CBMiswFBVV95cUxPTTBINGZkNjAybTdDX1ppRUJ0ZWRYcXRXcFN6NUxwNjQxRTV0dm9zSzRUYlFJMDFhZVNhVlo4cVRkbHBUQXdTRVNKTS1FQ0FXaUlBTzA4ZDRTX2cwRkoyd2U5Y3VVWnFpZzFzVkFxRXJWTFV6WDFwMnhyaFRCelZlTjNiSEVWckhlYWFXZS1MRHBBSjlYc2ZGcXRkc3VBM2N0Y2ROdGpRZDNhMXBjM1Z2Zm9ZOA?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-23 [智能驾驶分工拐点将至？地平线用AA模式做成底座生意](https://news.google.com/rss/articles/CBMickFVX3lxTFBObzR5WkV0SjBxOENTZGxVSkFmT2lQRVZrdk1PMGhENjFFaDFoRHFUZWo1X1VOLWVSMUtZVjFMdEN1aThXMnZFYVIxLUNwSE5hM2JidXVfMHNwcjlNRmdyNEpacUdaOFNQRlVUMWhTcDFiUQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-23 [2700万套芯片之后，地平线仍需一场盈利跃迁](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBWY21Hd3pfT3RDX2N0WDU2UEdKU2RoWjZxZG9aNGtzZVptNDU2TkhLRy0wakVGWTZHdUd0MnBGcWUwdEhaa1dLVzlFNDhGT3hfclpfRjVHazNfcGM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-23 [智驾规模化之后，迈向L3需要物理AI重构整车智能](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9ad2JOcjFXeGw4dG9HczBmNTBaSDZzYlhQRVlZMWliNGR5a2ZjbmdpMkdKNF9la2lTQXpiRFYzYU5TRjJ2dFUtSkMzTUd4UFY0Zy13QWFqRVVCUWc?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (24)</summary>

- 📰 2026-12-23 [DeepRoute.ai Starts Shenzhen Demonstration Operations for New-Generation Production-Vehicle Robotaxi](https://news.google.com/rss/articles/CBMilwFBVV95cUxOQzdwUmtSMS1zZHcxN2N1bWdJSXZzWlN0Nk1rUXFQOW1aNk9VaUZqMVkxSWZiRWpKN0JmcGNXSnVGRU4xQjV2ZU01MWpMQkdRMk94a21YYTltVzl3MkNjNnBSUzUySkh1Z0ZIU0RrU0V2OTBGRE5BdUhUWnVVZ1loV1RoRFFzTkRvMkNVYk52THh4NTNOY1RR?oc=5) <sub>Pandaily</sub>
- 📰 2026-12-23 [质疑元戎，解剖元戎，押注元戎](https://news.google.com/rss/articles/CBMickFVX3lxTE1TM1N5VGFidVN1Ri1pRDFlTkRtd1ZOYnUtZG01WkJXVC1WSVNlX2ZCbG9JTlVRNVNHWlU5X0VTMW9ZbVhKSVRTRGdpTnFxSXdCbndRM3R2WFZHRWlDVVYyZXVud2ZNUElqbVdmbkVfSUVoQQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-23 [元戎启行：融资超30亿、新增国资定点 Robotaxi加速全球化](https://news.google.com/rss/articles/CBMiWEFVX3lxTE15dHkxV05mQWZPMnY4a2NuRk1sMHRGOTd6MEVLeFJGaGhBTVpUbEZVeU5sWEp0akl0UU1Rd3kwbXNEX1ByN3VCaXBsMEdEbmxEYXMwcGxGZVE?oc=5) <sub>驱动之家</sub>
- 📰 2026-12-23 [质疑、解剖、押注：元戎启行的30亿智驾豪赌- 科技商业](https://news.google.com/rss/articles/CBMiXEFVX3lxTE9BdE5nbkN2WEdRbjlMS2dtUmpqMUNrZzNjN0w2MlhnVDUtSzZQQWZydlp6dW9ianVxRS1Galo3WW5kZkRzS3VQYW1mSWJpVEdNSG40MmRmbWc1dk9p?oc=5) <sub>BT财经</sub>
- 📰 2026-12-21 [元戎启行基于量产车打造新一代Robotaxi，在深圳正式启动示范运营](https://news.google.com/rss/articles/CBMiW0FVX3lxTE85Z0VycGRpXzRnQXBiajRSMHhkQTV3QWtUd0hFNlgxNGZkUTVIaWpIMkgxVE9tXy1nbjY1S2dFUU1mUkNjeXhpVEh4RldqWC1lMzA0ZkRJNUZLX00?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (22)</summary>

- 📰 2026-12-19 [All-New Nio ET5T — Rally Film](https://news.google.com/rss/articles/CBMigwFBVV95cUxOdGxRQ0lRQWtjUkVvVE1OUWVXNEYzLXZ5OHp3SGxNcEZ1Vk5Zb2xBanpISUpqTFhmaHd5SFpRWnJrNTV4a2xOVW9QdjRCMFRHWEgydXEwdTNDSTRJUVF0U3VMckFIc2U3QlpSbzQ0SE02NHcweFJ5a0I3VGZMRXhEc2h1bw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-18 [CRN Exclusive: Intel VP Poulin On Partner Opportunities For AI In The Data Center And Optane's Multibillion-Dollar Potential](https://news.google.com/rss/articles/CBMimgJBVV95cUxPc0lVY3IxUVBBUDZMQVBtM0FLZS1DVlRDSGFfWTRxZXdBd1FzTE4zQS1hZmJEVUlPVWI2Um5zOVN5WFl3Tm5NaWRoVnJ2MFl6TncyRG9UXzRZeEhDMzVleVJFdG5LcGFmMVBkc0ptUHU3YlB1RGxSQ1pXMDdabUh6S2dWaGNDZDZpenFFbEdiNGwwbjFNNXl6NGhJaTY1NjZ2Ukk0WFppN1BvYkdRUFdOTldyemNBcXhZNzJhWjFlbkV6NHZZTlRReGVwOVRJSFNlVHpDcWhhckRtcWlPaGVmRWJjck1vNzFVdXhzSmg5dWQzZHJIOUR0b0V6VmtDTzBoSmc0Z2lPTnhJRXczekx4WXdDT2tRWGFoaEE?oc=5) <sub>crn.com</sub>
- 📰 2026-12-18 [Raiders Quarterback Fernando Mendoza Rides With Waymo](https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZHlra0FielJ6dUdsYUNLNXZhX2JHcEtLTHhMQkNzMjFSVlh1WXhzVEMtRE11UDBzZW1CNzB5MTA4MHc1V2I3Q0xSLWdpM2s4WGJHUzJORVRjdlZIRU5sWV9TZjY1R0lRTzI4Z3RNMzA2eWE2RnROd244dXlheWdhdjRnSEJSTkgwbmlSMVVjT2tITzNjb2RVMGhpMGNudEQ1TlBwOXpseU8?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [Inside The Ride — How a Zoox Robotaxi Sees the World](https://news.google.com/rss/articles/CBMiowFBVV95cUxQelA0MkswUTEtYUMtOUtRZ0pSbjZIcEdUTnZ5bmxMTTluYTFRS3JPZHJ5eTlCcF9hdC1WNDlPZFFlMmlPX1psNDR1UHBGY3FYNTJZVWFweVpQYkFRR0hfYjU4eC1nNWpuZkhmYnlqUWRpQmlBVS1Yd1BkV3pDUGdaX2ZQYklLaE5yMWVfZmprZmtXMldGTnV6Z0hIcmpOa3RBVFlR?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [BYD Seal U DM-i — UK TV Advert](https://news.google.com/rss/articles/CBMihAFBVV95cUxPLUV3QXB3S3lPb1Z5ODFvX3RzT0ExYUg3NFVmV2swam9hLTB0RDhSMEsxQVZZaHZpbjFiWTFubG1JNEtuRFd0NVhTUXd1Sl80QzBOdW1TRUZGeU5JTW5FX1drNU4wajlQbldhWFE1VllDdFltLVJlWF9GWjdFRzFUTU9kdXo?oc=5) <sub>Electric Vehicles</sub>

</details>

<details><summary><b>Aurora</b> (47)</summary>

- 📰 2026-12-22 [Pomerantz investigates Aurora investor claims a...](https://news.google.com/rss/articles/CBMihAFBVV95cUxOYlFIbVgwbFQtQ1A3TWZQUDZUZXcxXzh1dkZ2ckFTVFhxMUNkQW9hMmtIbm51UVIxU2dHTjR5S3N1SExyWklHcGhVX21rOW5LN0pLQ2pLWTladkkxdWZQRDMyMjFGX1hCTlIyTEVHS2hfdktCSG85VUNsNU83dzY5TS1WRkg?oc=5) <sub>Pluang</sub>
- 📰 2026-12-22 [Autonomous Freight & Logistics Market to Reach US$290.87](https://news.google.com/rss/articles/CBMilAFBVV95cUxQWGNJM1lxSjM4dXR3S1h0R2ZFekJzR3pqSUJ2eE5vNnB4M2RaM3JwNmdZWEk4MGdsNzNoUGZKN2xEQkREN25QdWItUHV5VDc2T253dTRsd2dlRlE1Z29zd0E4Skt5c0dxdEp0V2psOEZrWS00TnRXbmRsNF9UdmVYRDZWdkNmdG4teDA5bm5DaEs2NTBf?oc=5) <sub>openPR.com</sub>
- 📰 2026-12-21 [Kodiak vs. Aurora: Two Driverless Trucking Companies, Two Very Different $3 Million Quarters](https://news.google.com/rss/articles/CBMicEFVX3lxTE56b19hdHZKZUtPX19WYnNPN21DVGh0Z3d6TmN4empZQmt1MXYwanZqc3F3dFhBeDY1X25WWmdrNjdJTmJNWXNTMWZXVjc1RlpqcVE2QTRfOF9UdFc2X2tfQTlwV0h1Z2p5UFoycC1UZ1c?oc=5) <sub>Securities.io</sub>
- 📰 2026-12-21 [Aurora’s production delays cut its 2026 revenue guidance; a law firm is investigating potential securities-law violations.](https://news.google.com/rss/articles/CBMikgFBVV95cUxQTVJBeDJLbnJYOUJfNnpTN3FUaXZ1Q3NtN2o4Q0NIWnoxZlNINDFxcnlZcm84UEJKcnl4TC1ydDBqbUZqTFYteVVnX0N4SW1ETXJCbTM0Wms4OTNfWGpLMlcxNWg0STlXb3hycUUwcHJQcmtsZmtGUF9fS0gtMXhua2twUDF0ZTNMaTZSVVJzTFdJUQ?oc=5) <sub>Pluang</sub>
- 📰 2026-12-20 [Trucker watches self-driving semis in Texas: 'Where are these people gonna go to work?'](https://news.google.com/rss/articles/CBMilAFBVV95cUxPMFcxaTJBZmRNYkFsYXI1Rms0ZlZWaXNnbFotRDFTVTA4OTlHSC13Mjl1VXZEUTczN1E3bHFnOTA0MkU2VldBTG5XeHBUSFc2Rk1fMDJRZXU3am1TcV9FRFh1c1NodWVtTGh6ZWtweUdYY09YYXlZeldDc2pNdENRdDZ3YXhFX1FaT3hvN0xwNHV1MFNy?oc=5) <sub>The Cool Down</sub>

</details>

<details><summary><b>Zoox</b> (112)</summary>

- 📰 2026-12-23 [Tesla Driverless Testing Permit in California: 50,000 Miles](https://news.google.com/rss/articles/CBMimgFBVV95cUxPZFUyakNQaXUtUTdIdUpnaTV5dm16emVyQXJRcUk5LWVaR18zNG5TYWlJQ0ZZVW5mQnB6RW12WGc0a0ZMaU5DTi1zck1KWW5xczNhTzlfNW56bDhSSU5rd0p0U0dNYkJpWW91ZFBTLWZ5OE4tRll2MG04eGFaQldZTHBOZnh6U0lhTE1OaFV5VEpocjRMcndNaGVR?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-23 [Zoox San Francisco Robotaxi Permit: The CPUC Request](https://news.google.com/rss/articles/CBMimgFBVV95cUxQa0ViUGQ4RFgyZGtubmZPSkljeFQ5MkpMSDVVNkFQY0NZNWtEaWpSbWtReWx3UGtoLTJtbXdEOVd5bHdFX2h2blBWQVB2VEVEc3g5WU9IWTZjeEIxaklxSnBkUGhWWHEzazkwWkZSS204YmI4a1RtZzkyVUlGODh6MXpyQlNwQjdBZG1pNUhhcW5MUFJIekxvXzZR?oc=5) <sub>NeoTeo</sub>
- 📰 2026-12-23 [Tesla Cybercab First Delivery: Dec. 23 Plan, 0 Specs](https://news.google.com/rss/articles/CBMijwFBVV95cUxNLVhFWUN3bG5pczZMdEVRU0dneFdPSTlRc1ktTDd2dEZ4RlR2c01uNGFsaVhZOEJfektOT0Z6SWJNa2ZHT1NwNlhTN3hPSDhEOE5UNDV0REx0X2xMd2YxQmZhVHJZTVdKOEtZN2Y2aWtkaElRVlVQaHpxQ3FRNUVEbTNTMllZODgtaU9QLU1POA?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-22 [Tesla applies for a permit to test its autonomous vehicles in California. Can it compete with Waymo and Zoox?](https://news.google.com/rss/articles/CBMivAFBVV95cUxPZzFHOHdmUHB0R2dTbGZWZXBsejBVdjFpeHNXU1JUTXdWaHAtbGpFTXMydUwxOWxSSVI1cWJid0wwLWtMTlRQSU9aTmVkdFNsSFdzVkZKM0stS216cXl4ZnNpbFFFWHRHMUItbDBPQ0hVRTg2TDBtNG1yWHNtWnVtMWYwalg1Q3FJWkNnNXk2c1hUSmVOcVdTSmZfVUVtOVYyYUtMQ0V4QTBMcGRyenYxNE85RjdIYnhLN2dYUA?oc=5) <sub>Los Angeles Times</sub>
- 📰 2026-12-22 [Zoox applies to charge for driverless robotaxi rides in San Francisco, ahead of Tesla](https://news.google.com/rss/articles/CBMihgFBVV95cUxOS2hLdGpZOFI3aFdOUkdNSTBfNFVoWDZIcnNUQnN1YnpKZVliaEhCUlBYYWJzQ2Fpd29EVWRfekZwQkJkR0tvWWxIamphdzM1VGVRWU00QXRNdDFTYnJvSEUwUW8wNE1KLXhIT1A2eng2LUhjUUx5QTVXU1J5QTJ6RVo5dG9FQQ?oc=5) <sub>Drive Tesla Canada</sub>

</details>

<details><summary><b>Motional</b> (56)</summary>

- 📰 2026-12-23 [Teaser l Motional-The Most Wanted Ride l Robot Meets Robotaxi](https://news.google.com/rss/articles/CBMimgFBVV95cUxPdzZTbjBjQ0d4czNvc3QwZW5tM3o4UWtwMjUwXzRVQUozMmFGc1ZWRDJsdVlVUVZmTUhMQkgyUW95ejN3a2RCajdEV3p3VVdZZ0FMUHE4N2xCMkkxeVlsbEhobk9qblpzcXpoM3NaejZOSGYtQm1aZy1tc1B5blN3RnY4TDdweXVIX0dFOFR2LWREQmFWZUlXcll3?oc=5) <sub>Hyundai Motor Group</sub>
- 📰 2026-12-23 [It takes a robot to know a robotaxi](https://news.google.com/rss/articles/CBMiV0FVX3lxTFBhY1hONmk1VWROaS11UnJHV2cyRFhuOEdhVjJuQ0dCZzhRcXBtcHNoWEhJZDJ5U210UVZVbDZIRHVJM2RKZzRHWmhHamRjU25NbFp5S2pNYw?oc=5) <sub>The Korea Herald</sub>
- 📰 2026-12-23 [Robot Meets Robotaxi: Hyundai Motor Group Teases Campaign Celebrating Motional Driverless Operations in Las Vegas](https://news.google.com/rss/articles/CBMi_wFBVV95cUxPRXJLeXhVQVlTWWEzZkxMMTRQTi1uUGhXaHZQdWU5RFg2eVBnNnFNTFlfbU03Nm9OUDRXbC11em1VS0tpbDhZanBIdDJVVGc3eVRrSmV0OXpkWnFsOW4yd1kzV0RMSFJROF92RGFZR0xtaU1SY2F3Smo0aVJHdDlhVEhmS3QxeF9MVndMSEg4elpkNTY4UDZIRmxVUUxxcFh5bC1VSU1fZl9KUGJBWW1kdnFpR05PWXg4bWYzWDhIbTZpd1Zpc1lLYUlYUTBhWnk0QWNoQ3AwX0JvdGRfQnVIOEw4XzdQLW9mVjEzV2I0SzA4WVF6b3ktSmNWbXRTMWM?oc=5) <sub>StreetInsider</sub>
- 📰 2026-12-23 [Hyundai Motor Group robotaxi — Atlas Featured in CES 2027 Teaser](https://news.google.com/rss/articles/CBMickFVX3lxTE5JN21kbTV2eV9teEsxSm8wSzlFU05KOWktOExhcDl0NW9uaEFRTjMxWnNpTVJJNWVLNGdxNEFfTkFDRnB6Q1FGczdJakZ4OV9zQy1LV1NaVElhSmtuVU1vTzhRT1R5dU9oSFhRM01ZdWwxdw?oc=5) <sub>The Korea Daily</sub>
- 📰 2026-12-23 [Hyundai Motor Pairs Atlas Humanoid With Motional’s Driverless Robotaxi in New Video](https://news.google.com/rss/articles/CBMidEFVX3lxTFBzNVI5ZDdvTm0tUlZjM0d5Y21uY183TWdlMWZLb1JuVkYtaVRrSFpEMllmUENwODdvak9lNDFCc3RiWDQtV3o3V19EZUdLd21kMlZNU2g4ZWc0THRsRy1EcDhZTVVaWnBkZjVGZ3RXbGhrOHdG?oc=5) <sub>Businesskorea</sub>

</details>

<details><summary><b>comma.ai</b> (24)</summary>

- 📝 2026-12-15 [openpilot 1.0](https://blog.comma.ai/1.0release/) <sub>official blog</sub>
- 📝 2026-12-15 [openpilot 1.0: Model Card](https://blog.comma.ai/1.0release-model-card/) <sub>official blog</sub>
- 📰 2026-12-22 [Comma.ai founder George Hotz welcomes you to AI's 'perpetual underclass'](https://news.google.com/rss/articles/CBMikwFBVV95cUxOUERxM2l6RWZuaXltMGRPelFOeVVfdU9Id2sybEdVVnpyQlFHRkRQd3VQN0hQUG1vWVZwUW53Q0YtLWFtanZ2a1VuM3FWbWFFQVJEUlNYVVhxVHkzUkxoOEdEY0FMTm9LdVNnb0ZPcjB6UGtSNWFGRUZVVjc5eVp3QTZNejJPcGEwMENkM2xvSTZRWkU?oc=5) <sub>Business Insider</sub>
- 📰 2026-12-22 [George Hotz of Comma.ai invites you to AI’s ‘perpetual underclass’](https://news.google.com/rss/articles/CBMikwFBVV95cUxOUVZ3MGxZbjlWeTJacnVnSHdaczdibzR1ak5iblV2U18tSWJSaTU0UE5LdExLeUZsTkpFN3AzN1FjOXctSktveV9pWTF3MUNSc2x5cWR4SEZidmEyMTJhTXZFcUF0bi1pRzVDeHBURUc5aVliRFdOVjI4ODlQWTZNQ1lCZDJkRmlyNlRoT1hGdmZ3NU0?oc=5) <sub>FlipItMoney</sub>
- 📰 2026-12-19 [Kris Kringle LIVE, Season Finale, The Business of Christmas｜TBPN](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5Sd3k5SEVZbVpWMlp5dFpjclpsVzlZODdRWVB0eTUzWVhmNlU0MEhfWk1zS1J0NUZmLVh6d2p1U0pNUnlHdWMyVmdDMVp1NGEzS3BQWnlvTllNejl6bm9F?oc=5) <sub>finance.biggo.com</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
