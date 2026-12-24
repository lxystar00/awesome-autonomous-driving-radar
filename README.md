# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-24 · 1,440 papers tracked · 49 curated.

**Selection rule.** A paper is listed only if it (1) is primarily about autonomous driving,
(2) has public code, and (3) shows at least one strong signal: accepted at a top venue
(CVPR / ICCV / ECCV / NeurIPS / ICLR / ICML / CoRL / RSS / TPAMI, or ICRA / IROS / AAAI / RA-L),
≥200 GitHub stars, ≥3 citations / month, or a well-known lab with traction. Papers are then ranked by a
composite score (venue, stars, citation velocity, LLM rubric for novelty / rigor / impact, SOTA claims)
with a per-topic cap. See [`scripts/rank.py`](scripts/rank.py).

📅 [Daily digests](daily/) · 🗓️ [Weekly digests](weekly/) · 📦 [Raw data](data/)

## Contents

- [VLA / VLM for Driving](#vla--vlm-for-driving) (15)
- [World Models & Generative Simulation](#world-models--generative-simulation) (4)
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (16)
- [3DGS / NeRF Reconstruction & Sensor Sim](#3dgs--nerf-reconstruction--sensor-sim) (2)
- [Perception: BEV, Occupancy, 3D Detection, Mapping](#perception-bev-occupancy-3d-detection-mapping) (10)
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
| [ReTranDrive: A Reinforced Transition-Aware Framework for Vision-Language-Action Autonomous Driving](https://arxiv.org/abs/2612.38559)<br><sub>Rongjing Wang, Ji Song, Hao Chen et al.</sub> | ICLR 2027<br>2026-12 | [⭐ 2](https://github.com/AFARI-Research/ReTranDrive) | Autonomous driving policies are commonly optimized by evaluating the quality of each predicted plan in isolation, despite being executed through continuous replanning |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 5 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 19 | [⭐ 426](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 5 | [⭐ 35](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 61 | [⭐ 598](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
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
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 23 | [⭐ 157](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 42 | [⭐ 224](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 2 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting](https://arxiv.org/abs/2608.22449)<br><sub>Wen Wang, Ruibing Hou, Hong Chang et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 3](https://github.com/wangwen-banban/EMPIRE) | Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems |
| [SUV: Future Scene Understanding as Video Generation for End-to-End Driving](https://arxiv.org/abs/2608.03084)<br><sub>Yibo Yuan, Jiacheng Fu, Jiangtong Zhu et al.</sub> | arXiv<br>2026-08<br>📑 16 | [⭐ 34](https://github.com/ASH-2046/SUV) | End-to-end driving requires a coherent understanding of future scenes, yet existing methods model these scenes using task-specific heads and output formats, with limited scalability |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 2 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 19 | [⭐ 99](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [OSWAM: An Effective World Action Model with One-Step Action Generation](https://arxiv.org/abs/2610.35850)<br><sub>Guowen Zhang, Liyi Chen, Xu Hu et al.</sub> | arXiv<br>2026-10<br>📑 8 | [⭐ 27](https://github.com/PolyU-VCLab/OSWAM) | Direct-policy World Action Models (WAM) have demonstrated the benefits of decoupling action generation from explicit future visual prediction for efficient inference in autonomous driving and embodied control |
| [ContinualDrive: A Deployment-Anchored, Multi-Axis Benchmark for Continual Updates of Learned Driving Planners](https://arxiv.org/abs/2611.32529)<br><sub>Zirui Li, Zhiqi Mao, Yangang Ren et al.</sub> | arXiv<br>2026-11<br>📑 5 | [⭐ 2](https://github.com/continualdrive/benchmark) | Learned driving planners keep being updated after deployment as new logs arrive, yet continual learning evaluations rarely ask whether an update improves on the deployed model, and their verdicts rest on unstated evaluat… |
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
| [GNFormer: Gaussian Neural Field Transformer for Efficient Camera-based Occupancy Prediction](https://arxiv.org/abs/2610.15522)<br><sub>Guangcheng Chen, Li He, Hong Zhang</sub> | RA-L 2026<br>2026-10 | [⭐ 0](https://github.com/GCChen97/gnformer4occ) | Camera-based occupancy prediction estimates scene geometry and semantics from images for robotic perception |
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

<details><summary><b>Waymo</b> (209)</summary>

- 📝 2026-12-17 [Beyond the Crash Test: What Being a "5-Star Safety Organization" Actually Means in Practice](https://waymo.com/blog/2026/12/fia5star/) <sub>official blog</sub>
- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📰 2026-12-24 [Waymo facing $2.5 million fine for allowing at least 400 minors to ride alone in its driverless cars over 2-year period](https://news.google.com/rss/articles/CBMiywFBVV95cUxNcVY0aGU5WGNqOHllUHlVMWFzS0pMNDZjNUlnMlNsb0FJZVlLUkZWbW03NlhWMWxMZzhIY2FWVEVyZWdLSHY2TlRsTXhRVDh3WkdDZERvdU9tcDZTTW54T0paWkFJdUZySXNETEZsNV9pa3hSNWFOWTZHZGZmZkVLQzBPUDRSMjVTYnNFNkQ5SkQ3N2k5eEZoNVhQZC1mQ2VzVW5vUUFENlJ5MTJSMElLWldCdDd5UmlBTENhWm9qRWJXWVFiaUhEdlFRNNIB0AFBVV95cUxOWUFLNnh4WUJycFMyaDBZWElzRXZwRzVNdnlDeTIyWEtDb1FGVXdwajQ2eEZQNXFWUW94UmQ1ZEdLU0FjeDFjRWhsemwyMHFIRWVVYkplenUwTkFDaFhiMm9SdEhJU3ktc3hYOGNQbzE0M3VJcno0NTc3d2hBSEtpMk5xN1NGV1d0X210SnhFU0kxOXdseVR5WUJIQTVDcll2VjJlc1RWUzN1UXVqUTZuUlFia1ZnM2dNRTRCRWdfU3ZSQk05SC1VcjZ0NFl3dkNq?oc=5) <sub>ABC7 Bay Area</sub>
- 📰 2026-12-24 [Waymo fine — Autonomous Taxi Faces $2.5M Penalty Over Minors](https://news.google.com/rss/articles/CBMibEFVX3lxTE53WGNsYXhsUUQxTERRR1lkbDU4b3VkaUFWcWc0VXo1Q0tRdEZxSWFLVXBrcWg0YV94cThIdUI3dnlEazVmTHRIaGc1MzZ1Y0hmVnUwM1FuWktFOHhQRkFWeHhRMWNGRHc3R3k0SQ?oc=5) <sub>The Korea Daily</sub>
- 📰 2026-12-24 [Waymo faces $2.5 million penalty over alleged rides by unaccompanied minors](https://news.google.com/rss/articles/CBMihgFBVV95cUxNOFAwcFpMeWN4WGV5Z1R1VWJTUHlNTE1ZdlpFR2RYN2FyQkxVQ3RBNTNsUkNjSVA4X25pcS12WVR4Ti15TWx3TWV0ZkRkN1J1Nl90ZHlIV2Noa0d5U2I4LW1YNDg3R2pTaURYRDRsXzQzWjlndUsxTXZoYUU0YVU1Q0w2bElTdw?oc=5) <sub>Drive Tesla Canada</sub>

</details>

<details><summary><b>Tesla</b> (323)</summary>

- 📰 2026-12-24 [What will it take to unlock FSD on Chinese-made Teslas in Korea?](https://news.google.com/rss/articles/CBMiV0FVX3lxTFBZR0tOZHJyUVFKcm5UaWlHdmxrenpqd2VIZVdYTHpNZEJwVk52OGJmNS10aDhPSEJpWE4zTEJGWkVNaEZqcGNsWjRWTjQ4eVJWRXRFb2c3RQ?oc=5) <sub>The Korea Herald</sub>
- 📰 2026-12-24 [WATCH: Tesla Robotaxi Caught on Video Driving Down a Miami Street on a Bare Rear Rim With Sparks Flying](https://news.google.com/rss/articles/CBMic0FVX3lxTFB0LXo5bVM2TEhnRzVraDM1b3BEcnZPckNnb0VVMmhjN2psQWhhdDBJRW5ZckxLbjNJeXRyNTFNbmpIQ0tFNlZkMlZfbFdMajhzbzRheTkzUHJ0bWJYdklBbEl4cGpvOTJITWN5MHJZZFY3WkU?oc=5) <sub>Auto Spies</sub>
- 📰 2026-12-24 [Tesla Robotaxi Fleets Coming to Germany in 2027](https://news.google.com/rss/articles/CBMilAFBVV95cUxNQlR5NGJQZTJfRk1MMEVmaGZLSWVJVDA0Y3NGSHVQRXhOUE1MckhRMGVvVUk5UTlZWEF5a2s2NzZQRHd2aDRaNDdwd3dONmhZR0t1TnAzRF84RnpKZWpvUXRkQlY3RGpJRnd5dkZYTlRTN1AxanZWNkgzTG5MV1l0SWhyRG94aFU0M1JrSzFzTXBFUlcz?oc=5) <sub>NextBigFuture.com</sub>
- 📰 2026-12-24 [Peoria doctor’s family adds Tesla to wrongful death lawsuit](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNZjZDT1J5cFZJVVBScXA4TmVqak1CeTBLSG9ldXJWR3dUR1FmU3IxMVc0Z1g4bGVVTklFSXlhVkVIQ3NlZWc0eDRUZUEyeHVETkJ3UFE2N2RGMklnY0xkWjlDQ3RBUXM0dkpiQjJYUUtqR2wtRFFSMlgzM0R4ekhja1NpSXREazhF0gGOAUFVX3lxTFBTaURaVHh1ZTR6MkJhM1VUT21HWTI0RkcySnZTa2loT3doNzhkdUtVcWFqb1Y1VzlTN0Q2TmhQZDNTcTM0VWdmQkJINGRsV2tQRzY0bXhhR2tMNVF6VlF3VW9xS0w2Q2Q0Z3dwQmxIVktjUTYtV0hiSkdiUlM3eWdPb1NXZW1mOHQ2NGtBYXc?oc=5) <sub>CIProud.com</sub>
- 📰 2026-12-24 [特斯拉FSD辅助驾驶系统登陆瑞士，欧洲覆盖国家增至13个？一文看懂6个关键问题](https://news.google.com/rss/articles/CBMiXEFVX3lxTE94d2pHS3JidkpnYU5WY3BITzVsTUNkNE52ZmpNMFJKZlp4aFFmX3hlRFJpN0ZTbVZMREZZOWVnYUlXLVZGeS1kOXY0SWFGOGJLOEh2SmRQelEyM1R0?oc=5) <sub>网通社汽车</sub>

</details>

<details><summary><b>NVIDIA</b> (227)</summary>

- 💻 2026-12-21 [NVIDIA/meld](https://github.com/NVIDIA/meld) <sub>GitHub</sub>
- 📰 2026-12-24 [NVIDIA App Reportedly Rewrites One 5.3MB File 30,000 Times at Startup, but Your SSD Will Survive](https://news.google.com/rss/articles/CBMivwFBVV95cUxQVEp4OTFkUFd0RG5yLVlXdzNTdFBQVi1XMGdvREJIbVUzc09SeHJFaDJRTzJzQVBrektKWGIycFBLZXg4MUxLZjZfT2M4cWdfLUY5WWVxQmd4T1hKQ01hclJGUkNoMGRweGNtd1d3WEZBZndSYWpxTmFtZ0o4aU00SjE2OXJKMVdBOU9BcDM1R1l2dzZtOFB0MFhhT0tFdUthamozTjFRRkw4akNkSHhVb3I5blJlQmtrQVhXUUlLWQ?oc=5) <sub>Hardware Busters</sub>
- 📰 2026-12-24 [AI Watch: SpaceX's Nvidia chip plans, US export bill, Anthropic and OpenAI in focus](https://news.google.com/rss/articles/CBMi6gFBVV95cUxNaWo3TVBLRko3YlVWMm1VUWN1eTBDV0VzMGRrVE5sRmxfeVdJbTNwdm5YZmswSUxNTVlmaDBsRWdTTkRPVjNxVWlTbmkwc2JvVjNUQzlteFlVZmRPTFdZOVd3dEZ3ZVlYRW9sakhtaDZtZjFXLXZ1RXNfNjRhUXJROERybk04VWNoTk1FU0wwVk1MMXhsNDQ3bVJxc1dXZ29QT2pIejNKQ2RKUTN2bldoV0NqYUhnV1FhMU1DT091TnlMbzdaS05hblEzXzB4TVAwaFBodDJ3LUx2bkd1OEJwWTJhYzczSnliVFHSAe8BQVVfeXFMTXNZVmEydWNaQjNfLXFaTnVXUEpBR3VPWVdNV2dJZFZaR3NBWlBLQVpqXy10N294TVNpazdBRGVyY2ZFWmhvUnB0WE9SdjBabHZkX0ljTHl1Y1hiWi16bFFwVDlENXZLVFc0VDdXRGJ4MVRXVzROWVcybUxYeUIwSHFkUWhwcmszcHcxZDJLa1V1OVFCdzdTRklNelM3YkJmYUdaWE5IUGQ4T1JzZ1RmOTNFRnVmcjJiY3V6NGlxNWZWRWFRbW1sdURSREZCZ3hYOW5sdzd1aWtrUmN0SG5vTGd6b3JLdmxabDVCdXE3MWc?oc=5) <sub>CNBC TV18</sub>
- 📰 2026-12-24 [MediaMarkt's Christmas promotion has raised the price of the regular PS5 Digital Edition to €899.](https://news.google.com/rss/articles/CBMivwFBVV95cUxPQ0lJa0hNaU9vTU1XcERpWUlqUmk4ekFJamhOSmQxWkROQnVJUG9OakNTeFpQQ3hCcVZwNmttMmthVzhKbjdQT294aDZYZjdEalVYLTEyNEk1UC1SaFZfUzlfLW8yMVppQlFjZUhzMmQyRDFxSnR3TVQzMXp1UWdSdjQ2XzYtZFdsYTlZNTZwR2plakpDVFAyYmczUEJQaWVNajM2ZGU4MU1MRklwSFhxcUNrSllOc0lJcFR6UDFLMA?oc=5) <sub>GameGPU</sub>
- 📰 2026-12-24 [Progressive Rep. Ro Khanna is pitching a 21st-century 'New Deal' as he eyes a White House bid](https://news.google.com/rss/articles/CBMitgFBVV95cUxNNmh1RFN2TndBNnN3aDhwR05NSWdCTTIyMHBaLXlpNFhpb1A4TmNETm5tSnhCTlJOX0ZxQWdHdjdRM3dkYURXSnVFZEdydV9HRWpRa1N2M0c2aUtvOHFMMlJZNHBCQnNVVnE4cTY4WTUtek1RWWJ2UnJONjAxdkJNSmEtQlRnVXZkWkVtTG1qZE04T2NxbU1uc0dyd2dJMl92ckVWcllGOWJnaUJJdFYzdzAwNXY0UQ?oc=5) <sub>Audacy</sub>

</details>

<details><summary><b>Wayve</b> (38)</summary>

- 📰 2026-12-23 [Japan Automakers to Roll Out AI-Powered Driving Systems](https://news.google.com/rss/articles/CBMiVEFVX3lxTFBWM2tXNkIzR2Z1aWlhVGNjampDOFU1bjJTaVZBbkt4UzVIczNDNUJ3dlZ1WlU1Y2o0LTZDc3pBRkM4Q1dUY3lscWd6R180cFpRdU1DNA?oc=5) <sub>Nippon.com</sub>
- 📰 2026-12-23 [Pony AI, Uber Expand Robotaxi Partnership To Third European City – Trials Set For Early 2027 In Berlin](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNN1VXQlBBN1JXbUtqZFU3Yk16dVFtTUtkNWFOdThjQmQ0Y3VBODBOQVBjVWpucTd2Zmdudk9hMlA3bm5yVVBQd2xsZTRMa0wxWUNrZHpYaFhWNTE3T01FWlctRVhBVTJzakJJOU5fMTdPWTZtcHUtSG9hQ3RramlUZVU4cjFxRlE0RlphWHZ4UlNaa3VTNjJ0UGdtbldBY1VpS0NYZXhzaktkakZvWlZxeWxQOTQzYjJQUGw2OHZMVjIzNmc1ejRIeWZOdmZTZVBkSHZJUE81UTJhUlJsRWhPQjd2aDkxdWN5aGlmLTZhMWhwZw?oc=5) <sub>TradingView</sub>
- 📰 2026-12-23 [Uber And WeRide To Test Self-driving Cars In London](https://news.google.com/rss/articles/CBMijwFBVV95cUxOWXZ2OWRTN2xoR3ByY3BKMVFWQVJlUmdQQm1YTzRoQmJNV2llUmJiTmFlNEh0aEMwMk5aZUJxZnllbFJBRm8zR1UzdElLVFJWUml6ZUIySG4yaExZb0xIcldyOHlndkVKaHM4anVTTUVCRDVsVjg5bXVkT25wREVwS29TLW44OVdWaV95RVFNdw?oc=5) <sub>Dataconomy</sub>
- 📰 2026-12-22 [Uber and WeRide to bring robotaxis to London](https://news.google.com/rss/articles/CBMiggFBVV95cUxOc0lpa3JOWGx5WnYzYW1WdUZpYmtPNEt4Q01wQnNBOEVSQW81N0Q3ZHhLR2YzLTJEaGdacjU4TWhoLWF2d3FzeUJ0Sk9GaUxrNnZXZ2IxN3hGU1ZFalQ2cW9RN3psYXh1Tnd2eWRIdkRfaXZjUVFLaUtJdi1RbmtNVWxn?oc=5) <sub>Zag Daily</sub>
- 📰 2026-12-22 [WeRide to Test Robotaxis in London With Uber, Joining Waymo and Wayve](https://news.google.com/rss/articles/CBMiqAFBVV95cUxOVHJlNDhsSzF5cURucUFUMlBDNGhzRGdkNnZYRHJKMXlkRWR0Sk5aaEt6NWFRbWc3TElMZTltVVVxYkt3bXROdkN0bVkzYmxFWjVySjlydEJWR3duM3JpeVpYNHI3TWVPTVZqVTc3c0MtTWctNXNNdE0zS3lsU0MwZWhpYmJXUENsSGo1OVBYeklnNHVsVDU3UkVBQVptM1djSzhQc24tSWk?oc=5) <sub>Electric Vehicles</sub>

</details>

<details><summary><b>Momenta</b> (187)</summary>

- 📰 2026-12-24 [【视频】体验风云T11，成年人三排OK，Momenta智驾是亮点](https://news.google.com/rss/articles/CBMia0FVX3lxTE5aaFRfcFN5RTh0aFBocXZrT1BPY1pPVzhORzZXZWl2d1N0a0tTT0ZvdUtacHlxbXZkS0dzRkxkSXRHZFUtQXFRS2VzS1lBOXZUNDhvTnFmWkJOTW1IRHVSbVdkR19IelBMWVlB?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-24 [凯迪拉克XT5插混版智驾落地多少钱？2026年12月购车成本与版本差价全算清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE13aHZrc3pZbUJKRnJqbjktTDZsSm5ZTHBuZ3dLZk11bWlhOGhmMVFiN0NiU05xMWFWRWw0aC0yT25MaTh2MHVfSldqYXFLSnJJSU0zQUpxMlFVbk53M0Zj?oc=5) <sub>新浪网</sub>
- 📰 2026-12-24 [【视频】78%的人第一次买日产，还直接上顶配，他们图什么？](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBjNWJVWS1KMkcwVVZ3Qkdkd0NwVFc3aDc3Wk91TmY2V0lRMFhueDdMU1loSlRzQTNhTGFOaE82QVJUZ1BvYVoxbjhlUXdxOU0wWllpWGI2X0ZaRFU?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-24 [【视频】智驾深度定制的豪华纯电，奥迪A6L e-tron](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5oa1czM3hxUG9VSHZHeHdYYVZtQkJOQXp0cnJrY3hMVlRScVlyTGlwNkFWeDJibkx5enZ4ZmNrS1JIcTh1WUFNaVpDTDhBek9EM1FuZGhjY29uUDg?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-24 [家越07增程版值得买吗？4款配置+220/320km续航说透+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1YeW4wN1hOb2tBUUVxRmFMZUstTXZUck5uWnFKN19LTUUtMWJldmJITkJ4NXAwS3hYbDhWbVdIbWRKbXo4X1hwQ3J1WFBoOVFBWkZtTmVGR0RhUDBZLVNJ?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>XPeng</b> (286)</summary>

- 📰 2026-12-24 [Xpeng Launches Public Robotaxi Service in Guangzhou, Aims for Global Expansion via Vehicle and Technology Export Model](https://news.google.com/rss/articles/CBMidkFVX3lxTE5XQU4wd3BpTXlsUnNhYUUwbVhCRVdtcThGa3c0Qkk4VWxsOEtJbFJaYzhOQmV3RG0wVWRNOXVMRTdvNzF2UHpfLWRSY3prTG05dUNZVFF4cnIyMWpZTF90SVdtcGpEV0tPb18zQXJ4bm5fV21FYlE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-24 [XPeng launches China’s first fully self-developed robotaxi service](https://news.google.com/rss/articles/CBMinAFBVV95cUxNTnR5Ykt1b1hGdG1FdmpJeGNZTVlzamdLOVNtY0I1UjFyM1F3ODNNT2FLNTZuWU0xNGVhS2hqamRka3JYRVg3RGs5QmRlQmt0ZVk5MDZOYk96TkM1T0wwZHZzRFF4Rkt1UW5nYlQtUDl1VG1DSGpLWGRfUW1uRlV0eWNTMlRlZ2VvOTZmR0MtTm15M3NFa1JZZXRST2w?oc=5) <sub>Borneo Bulletin</sub>
- 📰 2026-12-24 [XPeng outlines 2027 Australian plans](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPbFRIaXlSRzNMZnZCUXQ0YW45NEFkX0wwbzFJaXVhem5HaEJXU2lURWZzY3NLaS1HNVpVdWVEVW9qdnphYlNkRG1jT1RlNjJJUzNuWUtuSnowbDZfTkhvWElfcmFfcmRGdFhXX1pEUWZLRUxwVTBPUXY4QnAyTk8tcUt1MXg1MU9Wbm9udzdtLUFRdUxrNmxZX2R2OTdFa01CYWRiQjROdzg?oc=5) <sub>GoAuto.com.au</sub>
- 📰 2026-12-24 [【视频】实测小鹏MONA L03](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBKelp0MUg5NEVUam11X1VzZExYTS15NkhBeWJCNThZS2ljWWt4bndhNzAyc0p1MWRybm1WUzZsTFBiTHpfMUE4RGpGYXV0TndfQld4aFUtd3huSm8?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-24 [四款大五座横评：2940mm轴距、87%得房率、13.98万起，小鹏MONA L05为何值得进试驾清单](https://news.google.com/rss/articles/CBMiX0FVX3lxTE8wVkFVV0NHVF9FSkctcXU5dEtMUXd1SmRoQ3NaenA1aXB4dTZuRUtmcXVLZlRnaHBVcUdPQTdZVUpEMC01b2lnZmExYzdxZlpfY0thU2l6Wk9PNDJXWHQ0?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Li Auto</b> (199)</summary>

- 📰 2026-12-24 [汽车早报｜丰田回应“可能向日产注资”本田结束与通用近30年的现有合作项目](https://news.google.com/rss/articles/CBMiUkFVX3lxTE01SmVQNnNzdDQ5Y0xPdGgtcXZvYmdwaVpGQWJieEtsV2t1QllNaHJ1XzdGMm5yTGc1a0x0elA1OWtNY0g2MjZYZU1GZ3otMG9kZXc?oc=5) <sub>搜狐网</sub>
- 📰 2026-12-23 [22年理想one二手值得买吗？2026年行情3个维度说透+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5SeFR5VlRraU1MSExneTlRQmRfYUR4SnNmdC00WFo5OWxfLWNEa3NtMkN4Ykw0TGJJX1J6elVQbGFOdi1BZWhVQjlTOXZjeXF3VHFmLXU2SzJaM2k3bjZJ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-23 [22年理想ONE二手现在多少钱？10万级奶爸车值不值+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBWd2dnSTZOUUVVdV9iVjY3T0tLSms0bDNYYWVyQ21EVHFXcnlLeWVCZ1pwRENyWkM5R0FzdTJabE9WN3V3OXZTNjdLWUNLaG1BUC1MdDk1YUoyU3VKQjFn?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-23 [Li Auto (LI) Spins Off AI Chip Unit After 1.625 Billion Yuan Investment](https://news.google.com/rss/articles/CBMijAFBVV95cUxQUGplaUp3XzRtenAzUjY5bTVXekhRT0xxRDBjaXRBY3ItbF9JMW9KbWdtTWRoM2gwZERNTWpBTWJPZ2lsZzBHX0c1WmtEM2RKM1JZN1BKR2l0LW4yRjNHd281M085X2VqSEMwNmZWWHVsVGZENEZBY3FTbi1jemh3NnduUmtkOXZpMDl5OQ?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-23 [Electric Vehicles Update - AI Technologies Driving Innovations in Autonomous Driving and Robotics](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPTzNvN3lwTU1ncmNXRVFnelV3R3ZMYkJfOEZFekN0T2Rmb1FzNnpsdUZ5Q19VLWVCQVFTMTVJUnA0M0N0TkhUX0Y5Y2JKZWQyNXU4ZVN2Wm1PMkVLXzlsbmx6YnNxZ09sREJvRE8xektxckFfcDA4cGtlamxPTUR6OVhNckdweExzX0EwLWdIY0gzZWxRTFZNUG1PNmpGaUVzbHRTOHpfanU?oc=5) <sub>Yahoo Finance</sub>

</details>

<details><summary><b>NIO</b> (265)</summary>

- 📰 2026-12-24 [Zeekr starts pre-sales of refreshed 001, with launch and deliveries set for January 8](https://news.google.com/rss/articles/CBMickFVX3lxTE5HRFRnc1EzQmFhZ3dpX2pOVnI4X29iREg0OTRrNzluQTVjbHZMVmpWTG03djF2RDQzUW9Fc1J1R1RSWFJNY1lJRzFLV0U0WWFXT01fSHFUNjFKM3FXN3EwRXBIZFdENWxwVXhubUQxanBCZw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-24 [Xiaomi boosts stake in EV battery maker CALB following Sunwoda deal](https://news.google.com/rss/articles/CBMiaEFVX3lxTE1JRlExZkpRa1E1WHhkTFZXQUplNHYyR1hmdlhQcEhwRHpvY09VaHdJNi1vXzd0clBnaHJFUTdVT0JtV3ItNTVHdzc1WFM2LXFZcFVsc2tiU3NpQ0w4WWxZY0lkUUdfcVZD?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-24 [Chery's iCar refutes viral photos of torn EV, releases icy-road crash data and scene images](https://news.google.com/rss/articles/CBMifEFVX3lxTE5Idkt4MUVISjBjSHZvOE1SZHppWTlYdTJZYWVKSTF5MEpIeUhPaTNOVWZyNGtZU0RzZE9zTlp1VkEzdXVNQW9Va1VTQklBZ2ZOSDhXTU9sTHJWWWsxcVVfbDVlREhJUXl6R29iZmc4RVdTNHJtZWlMT1JHcDU?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-24 [智驾开始收钱了：特斯拉6.4万/蔚来680一个月，你站谁？](https://news.google.com/rss/articles/CBMijAFBVV95cUxNdGR3M2VmWlI2NFNTZFNWVjdXcFV5UmlYaUtINnJkMkhiS1pBQ0Z4cmV0VkVrT3RjN3E4cmJRNER4cC1uVk1mdzJwRkpGcHFLdjJxenJialhveGFyaExuQVdjdG5UNkJVbWhvZ0w0aGx4Ylh6MjNHZkMzRUc1R1NVOEZjTjVQMzZPSEVkQw?oc=5) <sub>搜狐网</sub>
- 📰 2026-12-24 [二手报价11.78万，蔚来ES6，行驶8.7万公里，3次过户](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9LcG9pRnBKVmVLVmtHdlByR0swWklyZ1RWZmpMOEtzcUxjcUlLNkxfeE9OQTZ3R0Z2eDZoU1FHQ3REcDh0WmtHODhXSE9wamZGY1R5RmhIZGMta1U?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Huawei</b> (334)</summary>

- 📰 2026-12-24 [Chery's iCar refutes viral photos of torn EV, releases icy-road crash data and scene images](https://news.google.com/rss/articles/CBMifEFVX3lxTE5Idkt4MUVISjBjSHZvOE1SZHppWTlYdTJZYWVKSTF5MEpIeUhPaTNOVWZyNGtZU0RzZE9zTlp1VkEzdXVNQW9Va1VTQklBZ2ZOSDhXTU9sTHJWWWsxcVVfbDVlREhJUXl6R29iZmc4RVdTNHJtZWlMT1JHcDU?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-24 [Xiaomi boosts stake in EV battery maker CALB following Sunwoda deal](https://news.google.com/rss/articles/CBMiaEFVX3lxTE1JRlExZkpRa1E1WHhkTFZXQUplNHYyR1hmdlhQcEhwRHpvY09VaHdJNi1vXzd0clBnaHJFUTdVT0JtV3ItNTVHdzc1WFM2LXFZcFVsc2tiU3NpQ0w4WWxZY0lkUUdfcVZD?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-24 [Huawei nova 17 View with widescreen display, three rear cameras and 512 GB of storage set for January debut](https://news.google.com/rss/articles/CBMivgFBVV95cUxNNmdjOFNzU0dCcjEyeG9pTTVnZ3JwSXg2R2FET3MzMGRoTTdKMzF0UE5la0UtWGhpSFU1VzdNWWk1RDFEUnBvdnVlQ3huWHVybkgzc2QyMVpwb1ZORkltSF9EYnVhNHJDT0N6RzgwSGRYQlhaX0N3Y05OeDROeVNScmtiZklYNlNxS3l3SzZLekFXcTd0STB2UUw0SFJ4OHo1QmRmMk9JeDVIdjBySng3LTBuWHpWWjdtLXhvb0h3?oc=5) <sub>KarloBag.eu</sub>
- 📰 2026-12-24 [Zeekr starts pre-sales of refreshed 001, with launch and deliveries set for January 8](https://news.google.com/rss/articles/CBMickFVX3lxTE5HRFRnc1EzQmFhZ3dpX2pOVnI4X29iREg0OTRrNzluQTVjbHZMVmpWTG03djF2RDQzUW9Fc1J1R1RSWFJNY1lJRzFLV0U0WWFXT01fSHFUNjFKM3FXN3EwRXBIZFdENWxwVXhubUQxanBCZw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-24 [电厂 \| 辅助驾驶安全的刻度：从每一次提前减速，到超6倍安全行驶里程](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5lMS1pdDlGQWcyMGNUZGwwa2VmbjQtdWJTT2NfSXFmX1ZDM3VQZGNvWjJpTGFNVEJpOUtrWjRUQmNxXzNiS1hMSEhWejZJbVpucXc?oc=5) <sub>搜狐网</sub>

</details>

<details><summary><b>Baidu Apollo</b> (57)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-24 [小鹏Robotaxi向公众开放，从2022年百度萝卜快跑到2026年小鹏悠游，自动驾驶出行这四年经历了什么](https://news.google.com/rss/articles/CBMiXEFVX3lxTE9zZldiSEVzRFpoTkphS0NGcVkyQ3pJMnBKd3JBaWNsRkFIY1ZqUXpCOXh3LVpOY3hUVmgwdDM2aHF6bVU3aFR3dGtySEZKWXlZZTk1VVV5NlE5Szk4?oc=5) <sub>网通社汽车</sub>
- 📰 2026-12-23 [Building a Trillion-Yuan Smart Vehicle City: Guangzhou Takes Another Key Strategic Move](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBkemFWWUJJQV9rYWt0dFVuM0dsVFNDZHdmdEI4NU1LZE5CMWJSbkFEVU0yaHNzY3lpdU1kS0IwR1RrNnVFZWNSNERNaTFmT2gwbUdr?oc=5) <sub>36Kr</sub>
- 📰 2026-12-23 [Pony AI, Uber Expand Robotaxi Partnership To Third European City – Trials Set For Early 2027 In Berlin](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNN1VXQlBBN1JXbUtqZFU3Yk16dVFtTUtkNWFOdThjQmQ0Y3VBODBOQVBjVWpucTd2Zmdudk9hMlA3bm5yVVBQd2xsZTRMa0wxWUNrZHpYaFhWNTE3T01FWlctRVhBVTJzakJJOU5fMTdPWTZtcHUtSG9hQ3RramlUZVU4cjFxRlE0RlphWHZ4UlNaa3VTNjJ0UGdtbldBY1VpS0NYZXhzaktkakZvWlZxeWxQOTQzYjJQUGw2OHZMVjIzNmc1ejRIeWZOdmZTZVBkSHZJUE81UTJhUlJsRWhPQjd2aDkxdWN5aGlmLTZhMWhwZw?oc=5) <sub>TradingView</sub>
- 📰 2026-12-23 [Pony.ai Secures Germany-Wide L4 Testing Permit, Berlin Robotaxi Service Slated for 2027](https://news.google.com/rss/articles/CBMidkFVX3lxTE1XeHhPUGtUXzZQYTVsRkw3YXZMTHBpMkRCUWl5cWE2V2RzN2pBRm40cDNTRnlaQ05TdUZpZnBUM19zZ1RDR0hBMEJ4a3NDbHpzRXFnVzdyQ1FhQ0VYUlRyNmlZOTVsbXV4LTRncVU1UnRWeHVEZ1E?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>Pony.ai</b> (167)</summary>

- 📰 2026-12-24 [Pony.ai, Verne, Uber plan Berlin robotaxi launch in 2027](https://news.google.com/rss/articles/CBMijwFBVV95cUxPd2lIV0tkeTZsemljcmJ0ZUtHMGV2dnBYdi1NT3VKcGRQR2VHQ2g5aDNiaWROYnJPcGhQc0dwSjZZcXdUaDVhUkN2VFVlSmR5X3loVnFJa2d6WVU1ejRoMjh6c3lya0RkZUVCb1ljZkt4eWlYel83V25sRzhoT2VKWG9JQXpZSjgxcVk2VE9MWQ?oc=5) <sub>Tech in Asia</sub>
- 📰 2026-12-24 [中国自动驾驶企业进军德国！小马智行获全境L4测试许可 明年落地柏林](https://news.google.com/rss/articles/CBMiWEFVX3lxTE9mQjVNWVExOXN6SXFIYTd2MWlyb3BTSHBnbEdBTDlBVlFlLXFURS1ZdkpXRDR0ZmdGbjdKLTlQcTg5SlJYbHBxYTZvcGVSeExhMC01VzFpMk4?oc=5) <sub>驱动之家</sub>
- 📰 2026-12-24 [小马智行获德国全境L4级自动驾驶测试许可，计划2027年在柏林推出Robotaxi服务](https://news.google.com/rss/articles/CBMiXEFVX3lxTE5kakNvRzdPYmJlbDh5SldZYVlhS0ZQdDJDME8tZmoxUTU5bDJRYzZTb0tKYV8zd25zelBCWlFmVEg1azJEME9HRDVQenpzS1NfbnA5NG1rTllhcTRM?oc=5) <sub>网通社汽车</sub>
- 📰 2026-12-24 [港股异动 \| 小马智行-W(02026)早盘涨超4% 小马智行携手Verne、Uber在德国柏林部署Robotaxi-证券之星](https://news.google.com/rss/articles/CBMiXkFVX3lxTE05bFBwXzRSWk54RlRueHM3ZjU1eWpHQjdpdmVKZ05reEgzQml2NGh6ZU5HV3VvOTRJQ1ZUSnJydnZlWV9hZ1NYZzFmV3BLdlh3cklpbGxNNV9PampnMGc?oc=5) <sub>证券之星</sub>
- 📰 2026-12-24 [小马智行联手Uber、Verne进军柏林](https://news.google.com/rss/articles/CBMiW0FVX3lxTE93c0o4eVBYUVFybE11QkFLUWVrYlVNZDBwM29mek53azlHNExVS29NWDNVRTNNbk9SXzJ3Z3JYYUhHaTJlUk5iRGtFaXRwaFYxWGJuUHVPbjNrWmM?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>WeRide</b> (174)</summary>

- 📰 2026-12-24 [小鹏Robotaxi向公众开放，从2022年百度萝卜快跑到2026年小鹏悠游，自动驾驶出行这四年经历了什么](https://news.google.com/rss/articles/CBMiXEFVX3lxTE9zZldiSEVzRFpoTkphS0NGcVkyQ3pJMnBKd3JBaWNsRkFIY1ZqUXpCOXh3LVpOY3hUVmgwdDM2aHF6bVU3aFR3dGtySEZKWXlZZTk1VVV5NlE5Szk4?oc=5) <sub>网通社汽车</sub>
- 📰 2026-12-24 [AI跑了200亿英里「假路」，为什么「真路」反而更值钱？](https://news.google.com/rss/articles/CBMif0FVX3lxTE9jRzhaemhCOWxpbmdoRU5mQnZhYkgyUlNCVmdRbWR3SzlTdTlXNDl5TUxzVWw5OEFGM3BPV2FuNUQ2RWcxdmttMjRpMDRUYUNkcDlVZDFqalR2ZFlXR0JpRzJKdXFoeHUtZ0lHaDdPZzQ1aDJuOEdOMXI5RTlzUUk?oc=5) <sub>新浪财经</sub>
- 📰 2026-12-23 [Notes on the Register: Autonomy Bills Like a Contractor and Spends Like a Shipyard](https://news.google.com/rss/articles/CBMiugFBVV95cUxNNlBFaFl4NHpJYjhweVI1anBXd21nQlpmckdjOF8wR281U25ER1ZoZ1Y2NldrS25ZeHJoRmJ4MFUyR2tGdEFqZ0JSY3BCWGhkZU1HN0VlZXI1cUJJbDVkYjlBbEdTSmdpVVhUZGRTVndsTURoQmRRSG1qeDhtVE9NcGlwTWQzWkpVN1hIR0tzTEg2d1owUEJvVnR0T2ZPQTdLdzA2TlBqLXhxMWVtajBNR05WbzFZSTVxQnc?oc=5) <sub>Quantisnow</sub>
- 📰 2026-12-23 [WeRide and Uber select London as sixth city in autonomous taxi partnership](https://news.google.com/rss/articles/CBMiywFBVV95cUxORnVLTGpIbFRlQVJDcUtDSDRQQ21vdW5WU29zZ1UwLVFpQ0RwWkIzbU4tWGJUSFdrUHIwRk9PWHZNUDNjOEZ5M3FiQ216RmhRQnN2LVp0QUJrMjNMLUJBNVc4X2ItZjNjVm9NdU1TLVBCd3R6dFBvdXVRQmZHZjRId2JqbXpvMmFUd1Y2bEJlcUZTWkh0cnMzejBZRmlsMFJLTVFLTUZrNzQ4emg0TWhEQ0YxLU1HTTNDNTR0UTNWandXNmVrRER3Qkl3SQ?oc=5) <sub>Robotics & Automation News</sub>
- 📰 2026-12-23 [Bratislava receives six WeRide RoboBus LCR 2.0 autonomous electric minibuses](https://news.google.com/rss/articles/CBMisgFBVV95cUxNSTFic25OSExwNlVNVmF0d1VqZGFFbFZzMWU0S1l5NUtzcVVvMkhfamRDdlFoY0Q2RGF3OGs0Q2tkeTBYeTJFNVowcmhvRFotZHpOR1FCUEdvS0UweTBHT3lBWllWNk1acHhRYV9jOFppLW1icFdkV2hYS0lOeWpwazZ6cGJTbDJlRVlvT2s0Q2llYW1lTzJCMVVmbVdyVXVTQnlicGlsd01JYmwtSEs1ZXNR?oc=5) <sub>Foro3D</sub>

</details>

<details><summary><b>Horizon Robotics</b> (124)</summary>

- 📰 2026-12-24 [SigmaStar Unveils SSC3108, SSC3010 and 20 TOPS SCM8006 AI SoCs, Upgrades Comake AI Into Comake Agent](https://news.google.com/rss/articles/CBMigAFBVV95cUxPZXAzZHl4N1dSTU9LRVNvSzUyZ3NOdmNIcmVUaVpfWXVpbDVQRlRya3V3NnJHRTMxc2h3dlpmWndZNHdQRGpNcDdkbzQ0YVRzREZ2anBVSEo4bTJvc3Z4b0pOS19Cd0FBMVNnNWVQTEdzYXF1M1dvbVhpSzhzT1c0Zg?oc=5) <sub>Pandaily</sub>
- 📰 2026-12-24 [机器人时代的Wintel，地平线想当，也敢当](https://news.google.com/rss/articles/CBMiTkFVX3lxTE9ZX1Bjc0FGYmJneXJ1bVFXLWRmME9IdWJUSktLdmpmWFNQR2ZMWUFhODJMU2RZbmdDdVVnMkF5NlpEYi0wT2piaFd2RGNEQQ?oc=5) <sub>雷科技</sub>
- 📰 2026-12-23 [Can China's Autonomous Driving Playbook Work Globally?](https://news.google.com/rss/articles/CBMiswFBVV95cUxPTTBINGZkNjAybTdDX1ppRUJ0ZWRYcXRXcFN6NUxwNjQxRTV0dm9zSzRUYlFJMDFhZVNhVlo4cVRkbHBUQXdTRVNKTS1FQ0FXaUlBTzA4ZDRTX2cwRkoyd2U5Y3VVWnFpZzFzVkFxRXJWTFV6WDFwMnhyaFRCelZlTjNiSEVWckhlYWFXZS1MRHBBSjlYc2ZGcXRkc3VBM2N0Y2ROdGpRZDNhMXBjM1Z2Zm9ZOA?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-23 [智能驾驶分工拐点将至？地平线用AA模式做成底座生意](https://news.google.com/rss/articles/CBMickFVX3lxTFBObzR5WkV0SjBxOENTZGxVSkFmT2lQRVZrdk1PMGhENjFFaDFoRHFUZWo1X1VOLWVSMUtZVjFMdEN1aThXMnZFYVIxLUNwSE5hM2JidXVfMHNwcjlNRmdyNEpacUdaOFNQRlVUMWhTcDFiUQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-23 [DeepRoute.ai Starts Shenzhen Demonstration Operations for New-Generation Production-Vehicle Robotaxi](https://news.google.com/rss/articles/CBMilwFBVV95cUxOQzdwUmtSMS1zZHcxN2N1bWdJSXZzWlN0Nk1rUXFQOW1aNk9VaUZqMVkxSWZiRWpKN0JmcGNXSnVGRU4xQjV2ZU01MWpMQkdRMk94a21YYTltVzl3MkNjNnBSUzUySkh1Z0ZIU0RrU0V2OTBGRE5BdUhUWnVVZ1loV1RoRFFzTkRvMkNVYk52THh4NTNOY1RR?oc=5) <sub>Pandaily</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (26)</summary>

- 📰 2026-12-24 [近一年资本下注超 30 亿元，元戎从量产智驾迈向物理 AI](https://news.google.com/rss/articles/CBMiXkFVX3lxTE44UlJhT1hxREd6dTRmRE5RVk5qQmNWamhFcVFPQ1BTTHJqTHJhYkZnTE1kakdBOHNIb0Y3UXZTazZXOURyWl9LS0RkMnI3Ml8wckJsTUc4bmlFeWVMblE?oc=5) <sub>太平洋汽车</sub>
- 📰 2026-12-23 [DeepRoute.ai Starts Shenzhen Demonstration Operations for New-Generation Production-Vehicle Robotaxi](https://news.google.com/rss/articles/CBMilwFBVV95cUxOQzdwUmtSMS1zZHcxN2N1bWdJSXZzWlN0Nk1rUXFQOW1aNk9VaUZqMVkxSWZiRWpKN0JmcGNXSnVGRU4xQjV2ZU01MWpMQkdRMk94a21YYTltVzl3MkNjNnBSUzUySkh1Z0ZIU0RrU0V2OTBGRE5BdUhUWnVVZ1loV1RoRFFzTkRvMkNVYk52THh4NTNOY1RR?oc=5) <sub>Pandaily</sub>
- 📰 2026-12-23 [元戎启行：融资超30亿、新增国资定点 Robotaxi加速全球化](https://news.google.com/rss/articles/CBMiWEFVX3lxTE15dHkxV05mQWZPMnY4a2NuRk1sMHRGOTd6MEVLeFJGaGhBTVpUbEZVeU5sWEp0akl0UU1Rd3kwbXNEX1ByN3VCaXBsMEdEbmxEYXMwcGxGZVE?oc=5) <sub>驱动之家</sub>
- 📰 2026-12-23 [质疑、解剖、押注：元戎启行的30亿智驾豪赌- 科技商业](https://news.google.com/rss/articles/CBMiXEFVX3lxTE9BdE5nbkN2WEdRbjlMS2dtUmpqMUNrZzNjN0w2MlhnVDUtSzZQQWZydlp6dW9ianVxRS1Galo3WW5kZkRzS3VQYW1mSWJpVEdNSG40MmRmbWc1dk9p?oc=5) <sub>BT财经</sub>
- 📰 2026-12-23 [质疑元戎，解剖元戎，押注元戎](https://news.google.com/rss/articles/CBMickFVX3lxTE1TM1N5VGFidVN1Ri1pRDFlTkRtd1ZOYnUtZG01WkJXVC1WSVNlX2ZCbG9JTlVRNVNHWlU5X0VTMW9ZbVhKSVRTRGdpTnFxSXdCbndRM3R2WFZHRWlDVVYyZXVud2ZNUElqbVdmbkVfSUVoQQ?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Mobileye</b> (21)</summary>

- 📰 2026-12-19 [All-New Nio ET5T — Rally Film](https://news.google.com/rss/articles/CBMigwFBVV95cUxOdGxRQ0lRQWtjUkVvVE1OUWVXNEYzLXZ5OHp3SGxNcEZ1Vk5Zb2xBanpISUpqTFhmaHd5SFpRWnJrNTV4a2xOVW9QdjRCMFRHWEgydXEwdTNDSTRJUVF0U3VMckFIc2U3QlpSbzQ0SE02NHcweFJ5a0I3VGZMRXhEc2h1bw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-18 [CRN Exclusive: Intel VP Poulin On Partner Opportunities For AI In The Data Center And Optane's Multibillion-Dollar Potential](https://news.google.com/rss/articles/CBMimgJBVV95cUxPc0lVY3IxUVBBUDZMQVBtM0FLZS1DVlRDSGFfWTRxZXdBd1FzTE4zQS1hZmJEVUlPVWI2Um5zOVN5WFl3Tm5NaWRoVnJ2MFl6TncyRG9UXzRZeEhDMzVleVJFdG5LcGFmMVBkc0ptUHU3YlB1RGxSQ1pXMDdabUh6S2dWaGNDZDZpenFFbEdiNGwwbjFNNXl6NGhJaTY1NjZ2Ukk0WFppN1BvYkdRUFdOTldyemNBcXhZNzJhWjFlbkV6NHZZTlRReGVwOVRJSFNlVHpDcWhhckRtcWlPaGVmRWJjck1vNzFVdXhzSmg5dWQzZHJIOUR0b0V6VmtDTzBoSmc0Z2lPTnhJRXczekx4WXdDT2tRWGFoaEE?oc=5) <sub>crn.com</sub>
- 📰 2026-12-18 [Raiders Quarterback Fernando Mendoza Rides With Waymo](https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZHlra0FielJ6dUdsYUNLNXZhX2JHcEtLTHhMQkNzMjFSVlh1WXhzVEMtRE11UDBzZW1CNzB5MTA4MHc1V2I3Q0xSLWdpM2s4WGJHUzJORVRjdlZIRU5sWV9TZjY1R0lRTzI4Z3RNMzA2eWE2RnROd244dXlheWdhdjRnSEJSTkgwbmlSMVVjT2tITzNjb2RVMGhpMGNudEQ1TlBwOXpseU8?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [Inside The Ride — How a Zoox Robotaxi Sees the World](https://news.google.com/rss/articles/CBMiowFBVV95cUxQelA0MkswUTEtYUMtOUtRZ0pSbjZIcEdUTnZ5bmxMTTluYTFRS3JPZHJ5eTlCcF9hdC1WNDlPZFFlMmlPX1psNDR1UHBGY3FYNTJZVWFweVpQYkFRR0hfYjU4eC1nNWpuZkhmYnlqUWRpQmlBVS1Yd1BkV3pDUGdaX2ZQYklLaE5yMWVfZmprZmtXMldGTnV6Z0hIcmpOa3RBVFlR?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [BYD Seal U DM-i — UK TV Advert](https://news.google.com/rss/articles/CBMihAFBVV95cUxPLUV3QXB3S3lPb1Z5ODFvX3RzT0ExYUg3NFVmV2swam9hLTB0RDhSMEsxQVZZaHZpbjFiWTFubG1JNEtuRFd0NVhTUXd1Sl80QzBOdW1TRUZGeU5JTW5FX1drNU4wajlQbldhWFE1VllDdFltLVJlWF9GWjdFRzFUTU9kdXo?oc=5) <sub>Electric Vehicles</sub>

</details>

<details><summary><b>Aurora</b> (45)</summary>

- 📰 2026-12-23 [2026’s Top 10 Truck Equipment Stories](https://news.google.com/rss/articles/CBMif0FVX3lxTFA0YnVTRzRMT2dzRTVJMTVTR3VkbzhCcTgybnBpTWRKXzdzLXcwQi1vRFhWOWRUVGF3M3RiVXIxWjdSWGZnaTVNc0JUaFY3VXJkSWFYM08zeU5XZGxrb09Pd21tTFZFUWl1WnpVZlM2NVBqTmJVSW1rOURETWpOVEE?oc=5) <sub>Heavy Duty Trucking</sub>
- 📰 2026-12-23 [AUR Legal News: Aurora Production Delays Trigger Securities](https://news.google.com/rss/articles/CBMiqgJBVV95cUxPTDV0aDlOazhjZXYxNU1ya1AweEhWQ3J3UFdlckRhNm9MZmVaanlwWktlMUVIc09TOVk3dE1lbEtwWWtKbmhNYXlTLXJtNGZSVTNoa2YtLWtUYnRBc0NTaHlwVzl3SDVieE1pY0VWM3dzX1psUVRhZWlva3o3M2M0T0E3SE5FYmdaWE1aX0RIMnJiWGhjS2oxQmZyWEtIRkl6WDlWUG1pN2NKNnc0azhlUGhybE52NUFvSlNGMXBGb2hnNnJDSUlVczJ0Y0R6eGNVOU14UVhYWXh0QUlQTGhJTW9aRHZDelZKcDluTU81OEphcmk5eU9Hd2Rvd2ppTVUwaFpXa3VOOVl3WHdxRC1HcGVBbzlibGhoTTBFRUljbEdqbXBRVXg1SkpB?oc=5) <sub>GlobeNewswire</sub>
- 📰 2026-12-23 [New Mexico Trial Lawyers Association outlines priorities for 2027 Legislative Session](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPcE9wRU1fY19kTm1lczFFdE9sbWhVRlk1Q2syOENGZ1BRMXhSZFdvQk1vUW5RNGZUTGdDbDNlVnloRTBUaGgzVlZEUUV5LU04Rld6RURvMUM0VG90dFNfckVqSTRwUF80WEFhRlkxa0g0V29Ca2VmYllXMWVTanh0TU9fbnA4dlpoeXpvVkZkcnRxaG5KN2duRGNRY0ZmQkZpQTVTa2hzemU?oc=5) <sub>KOAT</sub>
- 📰 2026-12-22 [Pomerantz investigates Aurora investor claims a...](https://news.google.com/rss/articles/CBMihAFBVV95cUxOYlFIbVgwbFQtQ1A3TWZQUDZUZXcxXzh1dkZ2ckFTVFhxMUNkQW9hMmtIbm51UVIxU2dHTjR5S3N1SExyWklHcGhVX21rOW5LN0pLQ2pLWTladkkxdWZQRDMyMjFGX1hCTlIyTEVHS2hfdktCSG85VUNsNU83dzY5TS1WRkg?oc=5) <sub>Pluang</sub>
- 📰 2026-12-22 [Autonomous Freight & Logistics Market to Reach US$290.87](https://news.google.com/rss/articles/CBMilAFBVV95cUxQWGNJM1lxSjM4dXR3S1h0R2ZFekJzR3pqSUJ2eE5vNnB4M2RaM3JwNmdZWEk4MGdsNzNoUGZKN2xEQkREN25QdWItUHV5VDc2T253dTRsd2dlRlE1Z29zd0E4Skt5c0dxdEp0V2psOEZrWS00TnRXbmRsNF9UdmVYRDZWdkNmdG4teDA5bm5DaEs2NTBf?oc=5) <sub>openPR.com</sub>

</details>

<details><summary><b>Zoox</b> (114)</summary>

- 📰 2026-12-24 [Robotaxis Racked Up 1,375 NHTSA Crash Reports in 2026, Up 32%. In 677 of Them, the Driverless Car Was Just Sitting There](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNUkF3QmJsQ2czRF85THBUR2pmS3NPYzBjN3pJZS1FbEhVa3hZLW1DWUNrNlkxS082UGpFeVZMYkJWQ2xVNzNJUWYwdkZlUEpEbUN3WmtwU2t1NHM5QjZCVGktSUltNkw4WnVvcFNYVzl3b0RKcHRkMkhBVW84blNJc0tvUGR6NWxXTk1LY1Vhcy02YVRfenBWYllXZk5Bci1MRFBhSFp6ekROSm1Dd05YeUljTU1venhhbEstU3o0eUpnelFPTlFYNzdYSnZxYnZPMi1TQ3ZhbzRseE9tWFNnNHdpM1ZtZk1raEhLd2hESW1pZw?oc=5) <sub>The Auto Wire</sub>
- 📰 2026-12-23 [Zoox San Francisco Robotaxi Permit: The CPUC Request](https://news.google.com/rss/articles/CBMimgFBVV95cUxQa0ViUGQ4RFgyZGtubmZPSkljeFQ5MkpMSDVVNkFQY0NZNWtEaWpSbWtReWx3UGtoLTJtbXdEOVd5bHdFX2h2blBWQVB2VEVEc3g5WU9IWTZjeEIxaklxSnBkUGhWWHEzazkwWkZSS204YmI4a1RtZzkyVUlGODh6MXpyQlNwQjdBZG1pNUhhcW5MUFJIekxvXzZR?oc=5) <sub>NeoTeo</sub>
- 📰 2026-12-23 [Tesla Cybercab First Delivery: Dec. 23 Plan, 0 Specs](https://news.google.com/rss/articles/CBMijwFBVV95cUxNLVhFWUN3bG5pczZMdEVRU0dneFdPSTlRc1ktTDd2dEZ4RlR2c01uNGFsaVhZOEJfektOT0Z6SWJNa2ZHT1NwNlhTN3hPSDhEOE5UNDV0REx0X2xMd2YxQmZhVHJZTVdKOEtZN2Y2aWtkaElRVlVQaHpxQ3FRNUVEbTNTMllZODgtaU9QLU1POA?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-23 [Tesla Driverless Testing Permit in California: 50,000 Miles](https://news.google.com/rss/articles/CBMimgFBVV95cUxPZFUyakNQaXUtUTdIdUpnaTV5dm16emVyQXJRcUk5LWVaR18zNG5TYWlJQ0ZZVW5mQnB6RW12WGc0a0ZMaU5DTi1zck1KWW5xczNhTzlfNW56bDhSSU5rd0p0U0dNYkJpWW91ZFBTLWZ5OE4tRll2MG04eGFaQldZTHBOZnh6U0lhTE1OaFV5VEpocjRMcndNaGVR?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-23 [Zoox seeks CPUC authority to charge for San Francisco robotaxi rides](https://news.google.com/rss/articles/CBMimgFBVV95cUxQa0ViUGQ4RFgyZGtubmZPSkljeFQ5MkpMSDVVNkFQY0NZNWtEaWpSbWtReWx3UGtoLTJtbXdEOVd5bHdFX2h2blBWQVB2VEVEc3g5WU9IWTZjeEIxaklxSnBkUGhWWHEzazkwWkZSS204YmI4a1RtZzkyVUlGODh6MXpyQlNwQjdBZG1pNUhhcW5MUFJIekxvXzZR?oc=5) <sub>NeoTeo</sub>

</details>

<details><summary><b>Motional</b> (63)</summary>

- 📰 2026-12-24 [Hyundai Motor Group’s Physical AI: Atlas Meets Motional IONIQ 5 Robotaxi](https://news.google.com/rss/articles/CBMioAFBVV95cUxQbVBMUjU3Ynl6ZkYzTHQ5Q09XTmJwYmFfTUZRaVB6QjJobk9CUmxaazhyNndFZGF3a1ZrRW1ZaExVTnc0YWlXRFpQU0hXLXhHVndPRjRnc0NaUWdUVmdqQ05DOUJDcWM1N3JkS2wyX1B1em5KdFBuNU1VR3ZiXzFTMXlVYkw2NDdDSUxfcW1KWWg5YlR5bHYxUUNJVm5lOHFp?oc=5) <sub>hyundai.com</sub>
- 📰 2026-12-24 [Hyundai Motor Jumps 5%, AutoEver 10% on Atlas-Robotaxi Video](https://news.google.com/rss/articles/CBMioAFBVV95cUxOSHRWaTJxWjVGdGhMUXlhdGE3WTk3M0tENHphTmdld01URHZzU2xJTjBveHhGa3NrQ2MzQmt0NE1IaFlnYVhqRnlhZUZScXJVb0hOX091QUg4eTZLOFJuYkllV0ZNWEVfN1pBMG1fTDhRYURwNWxZVWItSTJGZVFXT0JraWFGWTdVX0NUWmJCRThPLXZGYlRJaWRObEdjc05U?oc=5) <sub>Seoul Economic Daily</sub>
- 📰 2026-12-23 [Humanoid Robot and Robotaxi in One Video: Hyundai Motor Group Goes All-In on Physical AI Ahead of CES 2027](https://news.google.com/rss/articles/CBMidkFVX3lxTE9zcTZxMExhSTRRODJlWEZJbzQtX0ZnNTRhQkVZZ0Jtdlk4VVZJZjIwSlV6dFpDUk1tWlJzZ1loVE83LWIyZFkzX1BNUFJrVTY1RGo5VWFmUmtIRjBoRjYzTHBacHQ5R1JwRGpNYVNsVUFQWGowd1E?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-23 [Hyundai Motor Group showcases Motional robotaxi ahead of CES 2027](https://news.google.com/rss/articles/CBMiggFBVV95cUxNb2MtenFkenJHWXRQMmhZSENDTnRHWHVhV3hNZHVuN1BnRmVPVUdrWnR2ZVhja1hPRXRTX2djbzVyOGROd2R0eWhoTThBY1RJSGdGRVY5V2x1NWNvY2IyUmxDVmJ1a0Rfd29fU0RqS0VPQlBPNDNiNzhaUmdZN2MzSzln0gGWAUFVX3lxTE92bEZscF9JajlKOHBZcGFyYzBpVHR2UWFsYnZ1b25mcUNHeFIyOGRkLWFTSVpXOTJjMWpqZnpGMm53Nm5selY4d3RmOVZGOXM2dnNyS2huT1hUdGVzMk94YlpMdVVHUWd5ck81OVlYbVlRTl9FQ3QzMzk2QUY0aF82NXo2bFBmdURNUGxVdGR0VFh3c19pQQ?oc=5) <sub>Chosunbiz</sub>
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
