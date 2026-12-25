# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-25 · 1,445 papers tracked · 49 curated.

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
| [Teaching Vision-Language-Action Models What to See and Where to Look](https://arxiv.org/abs/2607.01658)<br><sub>Yuguang Yang, Canyu Chen, Zhewen Tan et al.</sub> | ECCV 2026<br>2026-07<br>📑 6 | [⭐ 38](https://github.com/ShivaTeam/DriveTeach-VLA) | Vision-Language-Action (VLA) models have emerged as a promising paradigm for end-to-end autonomous driving |
| [SafeDriveVLA: Navigation-Conditioned World Model Dreaming for Conflict-Aware End-to-End Autonomous Driving](https://arxiv.org/abs/2610.20609)<br><sub>Shaoyuan Xie, Zihan Zhang, Jingxuan Wang et al.</sub> | CoRL 2026<br>2026-10<br>📑 3 | [⭐ 39](https://github.com/ASGuard-UCI/safedrive-vla) | Vision-Language-Action (VLA) models are gaining attention in autonomous driving, inheriting commonsense priors from large language models (LLMs) and widening the navigation interface from a fixed command set to free-form… |
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 55](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 1 | [⭐ 6](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA](https://arxiv.org/abs/2612.04922)<br><sub>Canyu Chen, Yuguang Yang, Jianing Pang et al.</sub> | NeurIPS 2026<br>2026-12 | [⭐ 2](https://github.com/Mashiroln/Coarse2Refine) | Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning |
| [ReTranDrive: A Reinforced Transition-Aware Framework for Vision-Language-Action Autonomous Driving](https://arxiv.org/abs/2612.38559)<br><sub>Rongjing Wang, Ji Song, Hao Chen et al.</sub> | ICLR 2027<br>2026-12 | [⭐ 2](https://github.com/AFARI-Research/ReTranDrive) | Autonomous driving policies are commonly optimized by evaluating the quality of each predicted plan in isolation, despite being executed through continuous replanning |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 5 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 5 | [⭐ 35](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 19 | [⭐ 427](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 61 | [⭐ 600](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 433](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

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
| [MOJITO: Modal Joint Learning for Unified End-to-End Autonomous Driving](https://arxiv.org/abs/2607.23511)<br><sub>Zhijing Cheng, Xuancheng Zhang, Donglin Di et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 32](https://github.com/mumucc01/MOJITO) | End-to-end autonomous driving systems commonly follow a cascaded two-stage pipeline where a perception stage compresses multi-modal sensor inputs into a compact context and a downstream planner predicts trajectories cond… |
| [UNIVERSE: Unified Video Action Models for Autonomous Driving with Flexible Mask-Modulated Modality Generation](https://arxiv.org/abs/2607.05133)<br><sub>Mengmeng Liu, Diankun Zhang, Jiuming Liu et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 25 | [⭐ 6](https://github.com/xiaomi-mlab/UNIVERSE) | World Action Models (WAMs) can improve action generalization in autonomous driving by learning scene dynamics through dense future-video supervision |
| [DreamStream: Towards Policy-Oriented Generative Simulation for End-to-End Driving](https://arxiv.org/abs/2609.26792)<br><sub>Ziyang Leng, Sicheng Mo, Seth Z. Zhao et al.</sub> | CoRL 2026<br>2026-09<br>📑 3 | [⭐ 19](https://github.com/VAIL-UCLA/DreamStream) | Faithfully evaluating end-to-end driving policies in simulation requires observations that are not merely photo-realistic, but preserve the scene features a policy relies on to make decisions |
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 9](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 33](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [CooperTrace: Cooperative Multi-Modal End-to-End Motion Prediction via V2X Communication](https://arxiv.org/abs/2612.37560)<br><sub>Bo Wu, Dylan Wong, Jerry Li et al.</sub> | ICLR 2027<br>2026-12 | [⭐ 0](https://github.com/UCR-CISL/CooperTrace) | Modern autonomous driving stacks transition from modular pipelines to end-to-end learning frameworks |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 23 | [⭐ 157](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 44 | [⭐ 226](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 2 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting](https://arxiv.org/abs/2608.22449)<br><sub>Wen Wang, Ruibing Hou, Hong Chang et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 3](https://github.com/wangwen-banban/EMPIRE) | Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems |
| [SUV: Future Scene Understanding as Video Generation for End-to-End Driving](https://arxiv.org/abs/2608.03084)<br><sub>Yibo Yuan, Jiacheng Fu, Jiangtong Zhu et al.</sub> | arXiv<br>2026-08<br>📑 16 | [⭐ 34](https://github.com/ASH-2046/SUV) | End-to-end driving requires a coherent understanding of future scenes, yet existing methods model these scenes using task-specific heads and output formats, with limited scalability |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 2 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 20 | [⭐ 100](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [OSWAM: An Effective World Action Model with One-Step Action Generation](https://arxiv.org/abs/2610.35850)<br><sub>Guowen Zhang, Liyi Chen, Xu Hu et al.</sub> | arXiv<br>2026-10<br>📑 8 | [⭐ 27](https://github.com/PolyU-VCLab/OSWAM) | Direct-policy World Action Models (WAM) have demonstrated the benefits of decoupling action generation from explicit future visual prediction for efficient inference in autonomous driving and embodied control |
| [ContinualDrive: A Deployment-Anchored, Multi-Axis Benchmark for Continual Updates of Learned Driving Planners](https://arxiv.org/abs/2611.32529)<br><sub>Zirui Li, Zhiqi Mao, Yangang Ren et al.</sub> | arXiv<br>2026-11<br>📑 5 | [⭐ 2](https://github.com/continualdrive/benchmark) | Learned driving planners keep being updated after deployment as new logs arrive, yet continual learning evaluations rarely ask whether an update improves on the deployed model, and their verdicts rest on unstated evaluat… |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 257](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

## 3DGS / NeRF Reconstruction & Sensor Sim

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [MCSplat: Multi-View Photometric and Geometric Consistent Feed-Forward Gaussian Splatting for Driving Scenes](https://arxiv.org/abs/2610.25345)<br><sub>Yifei Wang, Wei Tian, Wenhua Bao et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 2 | [⭐ 18](https://github.com/yfwang0824/MCSplat) | Driving-scene reconstruction via feed-forward Gaussian splatting from sparse multi-view images remains challenging due to two factors |
| [NIDAR: NIR-Guided Intrinsic Decomposition for Scalable Scene-Agnostic LiDAR Intensity Reconstruction](https://arxiv.org/abs/2609.36878)<br><sub>Junjie Zhang, Jie Yin, Kefei Qian et al.</sub> | IROS 2026<br>2026-09 | [⭐ 25](https://github.com/Zjj587/NIDAR) | LiDAR return intensity provides complementary surface-response cues for robotic perception and state estimation, yet many simulation pipelines omit it or reproduce it using reconstruction methods that require real intens… |

## Perception: BEV, Occupancy, 3D Detection, Mapping

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Horizon3D: Sparse Radar-Camera Fusion for Long-Range 3D Perception in Autonomous Driving](https://arxiv.org/abs/2606.31096)<br><sub>Geonho Bang, Geunju Baek, Dongyoung Lee et al.</sub> | ECCV 2026<br>2026-06<br>📑 4 | [⭐ 26](https://github.com/geonhobang/Horizon3D) | Long-range 3D object detection is critical for safe autonomous driving at highway speeds, yet existing radar-camera fusion methods remain limited at extended ranges |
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

<details><summary><b>Waymo</b> (194)</summary>

- 📝 2026-12-17 [Beyond the Crash Test: What Being a "5-Star Safety Organization" Actually Means in Practice](https://waymo.com/blog/2026/12/fia5star/) <sub>official blog</sub>
- 📰 2026-12-25 [Two Months Later, Is Tesla’s Robotaxi Still Compounding At 20% A Week?](https://news.google.com/rss/articles/CBMipwFBVV95cUxQQTRuWTBRTUhyREthSDBsLXZSRGZVYmRjSG1ELUJYS0xBd1pBbWtWUDY5SFFnVmdGcW1OeFVrX2VvV2lwMVJwSmdJRHFSVjhPbnFiWmZvQUpEOXNCMGo4akVaQ2F3Q0pleTZXUjdfQ3diSE9jdmRySXQyeWloZGdaM296bWhJeWhkUWJNUXVxdDdGOWVwUnhVbE1neVVhMjdIUmFWWk9Hcw?oc=5) <sub>CleanTechnica</sub>
- 📰 2026-12-24 [Waymo facing $2.5M fine for allowing minors alone in driverless cars](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNdDNEbUJERUlQN00yQmFoYWlYRk1OMmRWcGJlUkNXMmtLVkJzck1EWlp5X0JwUGNTT2hmT2xkVk5rR1RCLUg1THVndUIyTUJrZUQtLXF4UmVxTnBjN1Zxc0JnZVBjOThuSWtiSnloeFY3S0p5bFYySzVCOHUxVnRaVkFaRXVlclI4NndvTmotWUdOSGM5aXVBaEVKaXBnUi1Ya3RfbkNtcWVQdw?oc=5) <sub>ABC7 Bay Area</sub>
- 📰 2026-12-24 [Waymo fine — Autonomous Taxi Faces $2.5M Penalty Over Minors](https://news.google.com/rss/articles/CBMibEFVX3lxTE53WGNsYXhsUUQxTERRR1lkbDU4b3VkaUFWcWc0VXo1Q0tRdEZxSWFLVXBrcWg0YV94cThIdUI3dnlEazVmTHRIaGc1MzZ1Y0hmVnUwM1FuWktFOHhQRkFWeHhRMWNGRHc3R3k0SQ?oc=5) <sub>The Korea Daily</sub>
- 📰 2026-12-24 [Waymo faces $2.5 million penalty over alleged rides by unaccompanied minors](https://news.google.com/rss/articles/CBMihgFBVV95cUxNOFAwcFpMeWN4WGV5Z1R1VWJTUHlNTE1ZdlpFR2RYN2FyQkxVQ3RBNTNsUkNjSVA4X25pcS12WVR4Ti15TWx3TWV0ZkRkN1J1Nl90ZHlIV2Noa0d5U2I4LW1YNDg3R2pTaURYRDRsXzQzWjlndUsxTXZoYUU0YVU1Q0w2bElTdw?oc=5) <sub>Drive Tesla Canada</sub>

</details>

<details><summary><b>Tesla</b> (326)</summary>

- 📰 2026-12-25 [Tesla FSD v15.2: Tap a Hologram to Park, 0 Dates Set](https://news.google.com/rss/articles/CBMimwFBVV95cUxOZmJ2UlYxOFZaYWtoSjlTdkR2OEZXTldfc3I3S3M2US1PZlFqcmlkZUxqUXZSd1puWklIZ2Y0OEtKSGZ3RHVCTzI0WkhXZ1NnWWh5eUExLWk1YmlLWFoxUE9OQzdiWTNLRDA0SzlKSzU0akJHMDNpV1JwN2lsRk5hQXZLV3dRUTR3NzdPSndkWUNzNzVwUW9sTjU3NA?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-25 [Two Months Later, Is Tesla’s Robotaxi Still Compounding At 20% A Week?](https://news.google.com/rss/articles/CBMipwFBVV95cUxQQTRuWTBRTUhyREthSDBsLXZSRGZVYmRjSG1ELUJYS0xBd1pBbWtWUDY5SFFnVmdGcW1OeFVrX2VvV2lwMVJwSmdJRHFSVjhPbnFiWmZvQUpEOXNCMGo4akVaQ2F3Q0pleTZXUjdfQ3diSE9jdmRySXQyeWloZGdaM296bWhJeWhkUWJNUXVxdDdGOWVwUnhVbE1neVVhMjdIUmFWWk9Hcw?oc=5) <sub>CleanTechnica</sub>
- 📰 2026-12-25 [Tesla delivers first Cybercab to an external customer](https://news.google.com/rss/articles/CBMihwFBVV95cUxPd0djWF9lNzYzSDRvYmhPcWlRZWZoZGdpOGdFbWF3TW9ldWtzOUtyZkplcE5YZkc5a0U2OC1YMWJDdDZad3IxeURtWHlvNjR6V2tWdmlCSG5UVFp4YTh1eFU2OHoxUUdQV3h0WmNacElJYm1KR01hdU13MG1wc0tLT2FWTXByNVk?oc=5) <sub>KEYE</sub>
- 📰 2026-12-25 [tesla-fsd-15-2-spot-selection](https://news.google.com/rss/articles/CBMixwFBVV95cUxQTVdQaDI0S0Q2eXRMbDZ2VEFNSHgxUnZFV0hhVDNSRVR0ME5TNkFncWsxeC1BMlA5Z0liMk5ROWJ2TUJ3SHR1NHlOVV9uVGNBWVF5YTZrWXhobmxjVVJnOUJjUzBDaVlCSGxVcHRPZkNxTkpLUnNhOW4tMTRvN0pkYk1qZmdCNzhLTXNkRVRrelJMTXBILWhUaDlmWjZESUpjRF9kR0RDVVg3Ymt2NVZYdDlYUG1KM09SUzIxLVQxbGtFeGZRTlU4?oc=5) <sub>Teslarati</sub>
- 📰 2026-12-25 [Tesla Sued Over Fatal 2025 Autopilot Crash That Decapitated Illinois Doctor, Lawsuit Says Elon Musk Misrepresented Safety Of Autopilot Technology](https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBGLXd5Qy04TjJJNS1Ob001cjdvdnZtQ0JxTFR6UVA3Qy1hUTE3Wk1fQkp2bElDcktiY1ZxSUVEZ2dIbHFzU3A3RVh0Z3lrSE9kSUxUcDNVS2lMLTU0VHoxeFl6OFhoY1k?oc=5) <sub>IMDb</sub>

</details>

<details><summary><b>NVIDIA</b> (216)</summary>

- 💻 2026-12-21 [NVIDIA/meld](https://github.com/NVIDIA/meld) <sub>GitHub</sub>
- 📰 2026-12-25 [Wayve Uses Azure NVIDIA H100 GPUs for Driving Simulation, While AI Driver Runs in the Vehicle](https://news.google.com/rss/articles/CBMiygFBVV95cUxNSmxWemdmc1FCVVFQREpRQl9UbUdkWTZEbE1ENE9iVk83MjNEZzlDcDFQdVlpTnBfdWpTVDZfblU5a0VZbE84MlpZcXI1eEdUc2dyT1V5MTVGdTNfR1otRENIaTVyTGk2TlhwUnNDSUxRRVE5aklGY2JLcmN0VFdrOEpual9IeVAxNVA0Mmg2Q0R0Tng0Ry1ldGtLMHZIWmtfdmdKZ3J6bk1nVEVwWEZLNG5IWVZqMXM1c1JLZUlpVTdDYk1DbWpSczZR?oc=5) <sub>Windows Forum</sub>
- 📰 2026-12-25 [Nvidia App Bug Reportedly Triggers 30GB of SSD Writes and 40 Minutes of High CPU Use After a Single Screenshot](https://news.google.com/rss/articles/CBMigwFBVV95cUxPOFFUTlI0Rmx5TEFieExJQ3hNR19EczhoNmViYnBFazJlUW1iV3loem5CSHpneTk5LTQzY0FOS2ZVdDM4VjVCRGp6R2I4Qnp3Mm9aUVgwbDdYbFJxNXJsMEhlalVVS0xDWEVNMG9OT2NCYllZTklyV1Ryd29vb3o1WktTdw?oc=5) <sub>International Business Times Australia</sub>
- 📰 2026-12-25 [A GameStop salesperson called the $1400 PlayStation 5 Pro a bad deal.](https://news.google.com/rss/articles/CBMiuAFBVV95cUxOZ1RfZWI1cDdaa0haYktDaWtXSlhIbk5IaVJybm4xOU5DZ21CREdhMGQtWkh0c1VtdWc5blBpUGtVel8yR1dnalZMYkx3cHBibjhqUEJCMGVhNGRKTWhuVm5lSTkxbXJrVkZvYTZuUG5yYVdzZU5tcy1BS0hLN3hTZmVjWFpEcGZidVJsZ0RGanY1UDltaDFQVkMta2twd3NwYlcxUGNtcDZoLVNVR3dXNTM3Y2ZzNVh3?oc=5) <sub>GameGPU</sub>
- 📰 2026-12-25 [Enthusiasts have bypassed the network tethering of the removable Blu-ray drive on the PlayStation 5 Pro with firmware 13.60.](https://news.google.com/rss/articles/CBMi0wFBVV95cUxPaHB3TmpuQ3Bmb19EdDEwUDVTc25rc1hqZXpwa1A3SUYwV0RKQ3JPNjQ2NFdTbmtzRGx1b3VseWgxUGVzQjdZTnJETkNIb2R5RTRoa2E3clplOXNjZUUxMk1wcVpvZ0JPVmpMVDlQbzh4NUotdDhEbjJGX2lqZlJqU1NmcVpPdTlTNndOYWlKeWxERUtVQ091UzZSYTJ3SUROalQ2Ylh5UHdaeFZOMXZqalNyUmtHenlkZkpobHdubUVJcUVwOS1aMVRjV29KanA2XzAw?oc=5) <sub>GameGPU</sub>

</details>

<details><summary><b>Wayve</b> (35)</summary>

- 📰 2026-12-25 [Wayve Uses Azure NVIDIA H100 GPUs for Driving Simulation, While AI Driver Runs in the Vehicle](https://news.google.com/rss/articles/CBMiygFBVV95cUxNSmxWemdmc1FCVVFQREpRQl9UbUdkWTZEbE1ENE9iVk83MjNEZzlDcDFQdVlpTnBfdWpTVDZfblU5a0VZbE84MlpZcXI1eEdUc2dyT1V5MTVGdTNfR1otRENIaTVyTGk2TlhwUnNDSUxRRVE5aklGY2JLcmN0VFdrOEpual9IeVAxNVA0Mmg2Q0R0Tng0Ry1ldGtLMHZIWmtfdmdKZ3J6bk1nVEVwWEZLNG5IWVZqMXM1c1JLZUlpVTdDYk1DbWpSczZR?oc=5) <sub>Windows Forum</sub>
- 📰 2026-12-24 [Wayve scales embodied AI for autonomous driving with Microsoft Azure and NVIDIA GPUs](https://news.google.com/rss/articles/CBMigAFBVV95cUxOOHo2d0pfV3lzeEE5c1NiVWN0aDl1VlNDdms3eU9wOGxlSGZlazY0Q3FySm1CTTd6VUJrZUdtTmM1WVN5eDhkR1dYdWJVZ29RdkZCclFfWVNKSUxMemd1b3RyOGpid3J6WlI2cFF2SXdocnM3ZjVEeDZkLXNUb3lHeA?oc=5) <sub>Microsoft</sub>
- 📰 2026-12-24 [Uber and WeRide Begin Self-Driving Vehicle Tests in London](https://news.google.com/rss/articles/CBMiuAFBVV95cUxOY0E2X0F4N0tnbE1hakgzQlFDUTNGbThSLVRpQkhCM0tQeXR6M0xJNU1paVdGQTJlZVYwelBIZ2p3MTI2a0hpeVJ0M1dFZURjZndxWmJQRnNCTjFYakNMQ3VEeTI5LTFlVVV0dm1nQVJsQWZyT0xPRVYzcWstMURUUXJjZmNlOEhBSTRUcGZwLW11NUR2bWpReThHV1Y0UllGck01WGI3bVVNNW9FY3FWQWFJc2pCUjNN?oc=5) <sub>NewsBreak: Local News & Alerts</sub>
- 📰 2026-12-23 [Japan Automakers to Roll Out AI-Powered Driving Systems](https://news.google.com/rss/articles/CBMiVEFVX3lxTFBWM2tXNkIzR2Z1aWlhVGNjampDOFU1bjJTaVZBbkt4UzVIczNDNUJ3dlZ1WlU1Y2o0LTZDc3pBRkM4Q1dUY3lscWd6R180cFpRdU1DNA?oc=5) <sub>Nippon.com</sub>
- 📰 2026-12-23 [Uber And WeRide To Test Self-driving Cars In London](https://news.google.com/rss/articles/CBMijwFBVV95cUxOWXZ2OWRTN2xoR3ByY3BKMVFWQVJlUmdQQm1YTzRoQmJNV2llUmJiTmFlNEh0aEMwMk5aZUJxZnllbFJBRm8zR1UzdElLVFJWUml6ZUIySG4yaExZb0xIcldyOHlndkVKaHM4anVTTUVCRDVsVjg5bXVkT25wREVwS29TLW44OVdWaV95RVFNdw?oc=5) <sub>Dataconomy</sub>

</details>

<details><summary><b>Momenta</b> (175)</summary>

- 📰 2026-12-25 [家越07怎么样？值不值得买吗？3个维度+优缺点表说清+FAQ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPSE12SmxlM185TFN2Wjc5ZGhjZEFfZTdxQTJRa09YZk1uQnVPYU80TlU4RUd1U1BYaHRnZld6V0F4SWxFWkdrTUg4UXRFRGM0RVlQSENwekE4Nnh3TTlPMTNoM29vRVJYd0d3UGJlY1NOX09uR05jZklkbk1VQXR1ZVhmbjZ1eGdxT2doVFBzaTVIQQ?oc=5) <sub>新浪财经_金融信息服务商</sub>
- 📰 2026-12-25 [【视频】全系续航320km，日产NX7三版本怎么选最值？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE81NmFyemRYRGNjbVc0X1hna01zelUwekFZc3NudGN0SjNNX2Q0ZHhyb2RyaVhSUTNNOFJVdG50bGdBMTVpcXN0QkdFVlUyT1NpSWtXc0NMU0Q1UFU?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-24 [【视频】体验风云T11，成年人三排OK，Momenta智驾是亮点](https://news.google.com/rss/articles/CBMia0FVX3lxTE5aaFRfcFN5RTh0aFBocXZrT1BPY1pPVzhORzZXZWl2d1N0a0tTT0ZvdUtacHlxbXZkS0dzRkxkSXRHZFUtQXFRS2VzS1lBOXZUNDhvTnFmWkJOTW1IRHVSbVdkR19IelBMWVlB?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-24 [【视频】智驾深度定制的豪华纯电，奥迪A6L e-tron](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5oa1czM3hxUG9VSHZHeHdYYVZtQkJOQXp0cnJrY3hMVlRScVlyTGlwNkFWeDJibkx5enZ4ZmNrS1JIcTh1WUFNaVpDTDhBek9EM1FuZGhjY29uUDg?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-24 [凯迪拉克XT5插混版智驾落地多少钱？2026年12月购车成本与版本差价全算清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE13aHZrc3pZbUJKRnJqbjktTDZsSm5ZTHBuZ3dLZk11bWlhOGhmMVFiN0NiU05xMWFWRWw0aC0yT25MaTh2MHVfSldqYXFLSnJJSU0zQUpxMlFVbk53M0Zj?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>XPeng</b> (287)</summary>

- 📰 2026-12-25 [How XPeng's YOYO robotaxi runs without lidar on Turing chips](https://news.google.com/rss/articles/CBMimgFBVV95cUxOTU9pSWJKOVY1NHk1Mi1xVjhkeDVIUUVUTW1QVnIxZkhmbjNmdVlfb3BzZ2d2UEZ6RFBhWmdEYUwwenFVa3h0TTZpR3h3ZC1ERlBBb1B1eUxMZ1NDTnl4dzcwN0VBQzJRRW9mSDR0eUVCZzRmb1JMcmdMVEZWbXVlSHJGX1dEU1ROaUpvN3lyTnUxOXhjbzF6RlBB?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-25 [The Uptake \| The price of attention](https://news.google.com/rss/articles/CBMiY0FVX3lxTE9Jajk5S3ZMcnY0cjBJa2twNHhjUk9vZlBfMDJyQXMzRVNxTkJJZVA5Ym83Y0VGM20wT29sTGM4bHkyQ19MclZEeTRHYnlnTGlUUlVkM0NZcHZ4c3lwQzA0cjFlYw?oc=5) <sub>KrASIA</sub>
- 📰 2026-12-25 [同为六座：大众9X与小鹏GX的空间智驾](https://news.google.com/rss/articles/CBMiTEFVX3lxTE1wRkNzUk8zVHZROWNkYW9wdjBtbkhheDdDVlMwV0VfeTVUclYzRUpjU3B2LTZzcmhVOXdoRkJweUpuaEpJMVdUV2lWenk?oc=5) <sub>凤凰网汽车</sub>
- 📰 2026-12-25 [3款2026新上市大五座SUV横评：14万预算，小鹏MONA L05、零跑C11、深蓝S07谁更懂年轻人？+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9iRmZUZ3doaHdGcFpkZjBZdXF0Y0dmVy03TEhBZ2w5ejdBaEtpaFlWVFZybUVnbmFXYVhSNWd4M1U4ZF84Z28zSlBGVGh2YzRYX0t5aVlEZEF1ZHlmZl9J?oc=5) <sub>新浪网</sub>
- 📰 2026-12-25 [【视频】小鹏用一次OTA 让26万辆老车回归辅助驾驶第一梯队](https://news.google.com/rss/articles/CBMia0FVX3lxTFBsSWcxNmpRYTNLYXA1Mm43RkJlYlRjcVF1YzBjUnRZTTBfLWQtYjZRSExxTkp3SGFnaVhvR3VxWU95TWVyVmRvY0dqTWdOOVlmMlNxcHZJa2ZuWW5qRmJmWkJPRlRuU05FYkVJ?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Li Auto</b> (198)</summary>

- 📰 2026-12-25 [How XPeng's YOYO robotaxi runs without lidar on Turing chips](https://news.google.com/rss/articles/CBMimgFBVV95cUxOTU9pSWJKOVY1NHk1Mi1xVjhkeDVIUUVUTW1QVnIxZkhmbjNmdVlfb3BzZ2d2UEZ6RFBhWmdEYUwwenFVa3h0TTZpR3h3ZC1ERlBBb1B1eUxMZ1NDTnl4dzcwN0VBQzJRRW9mSDR0eUVCZzRmb1JMcmdMVEZWbXVlSHJGX1dEU1ROaUpvN3lyTnUxOXhjbzF6RlBB?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-25 [华为智驾每月499元，理想L2坚持不另收费，智驾订阅能落地吗？](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5fUzRSa3QzZjBhQ2d4cjkzcUFDTjd6Qlo3bTctSi1xVGRrbmFQRWhYZjhkODFrUEpNSXBWcHI2bVNXNWlybndHc21sRlNzMlVhampiSVBn?oc=5) <sub>QQ News</sub>
- 📰 2026-12-24 [汽车早报｜丰田回应“可能向日产注资”本田结束与通用近30年的现有合作项目](https://news.google.com/rss/articles/CBMiUkFVX3lxTE01SmVQNnNzdDQ5Y0xPdGgtcXZvYmdwaVpGQWJieEtsV2t1QllNaHJ1XzdGMm5yTGc1a0x0elA1OWtNY0g2MjZYZU1GZ3otMG9kZXc?oc=5) <sub>搜狐网</sub>
- 📰 2026-12-24 [Li Auto enters Kuwait and Lebanon, bringing 3 EREV SUVs to more Middle East markets](https://news.google.com/rss/articles/CBMib0FVX3lxTE1VLXBTYWNrWUpWcUF2RVFwZ3l4RTJUSllwMDJkcXpaT09qT2lRWTh1MGNxamkwZVAwWkh2TWRQU3RfZzhxaDJuSTNuN3l0S3lWMVllNHljLTgxTHRKcHlWVGFZT0psWDV6Rm1OWEx5bw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-24 [Pony.ai, Verne and Uber plan Berlin robotaxis after German permit](https://news.google.com/rss/articles/CBMinwFBVV95cUxNUm5nTmFqRWJtci0yQ3dQbkNjcW9rZHBjbWtFUGdhYmpJTjZmVHNQaUxMMlhFVjE5VzBVendVWXU0U29PVm1UOUhVVkhKeVZVSHE2c3NGV2dNaGEwYmpDS3dRRFpwY3E2MHY2ZzlodnpybWVrMEMzRVdnaFJvLWNBS3UyR0NrMHpfME56bVh2UjhJNUpXaHBDd3c0WVlCZmc?oc=5) <sub>GlobalChinaEV</sub>

</details>

<details><summary><b>NIO</b> (268)</summary>

- 📰 2026-12-25 [VW exports China-developed NEV for first time as ID. ERA 9X hits Vietnam](https://news.google.com/rss/articles/CBMigwFBVV95cUxNWWtjNWE0VlcwcmxTZEotdklXTWJoNS0tQWx6c0lyS2hVY2o1b2xZWVl1OVBpdDZJVXFvWWV6aDBOb2p3TnRwdndscTBaNjU1OGNRQXJMaW5WOUJxWjl4Y1VZZWxKMUtjN1hMRkRsU2w2eHlTWjdXZ2pUVWZES2pzblNnMA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-25 [How XPeng's YOYO robotaxi runs without lidar on Turing chips](https://news.google.com/rss/articles/CBMimgFBVV95cUxOTU9pSWJKOVY1NHk1Mi1xVjhkeDVIUUVUTW1QVnIxZkhmbjNmdVlfb3BzZ2d2UEZ6RFBhWmdEYUwwenFVa3h0TTZpR3h3ZC1ERlBBb1B1eUxMZ1NDTnl4dzcwN0VBQzJRRW9mSDR0eUVCZzRmb1JMcmdMVEZWbXVlSHJGX1dEU1ROaUpvN3lyTnUxOXhjbzF6RlBB?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-25 [BYD to hold vehicle intelligence event on December 27, teasing city-driving upgrade](https://news.google.com/rss/articles/CBMigAFBVV95cUxQNlc1UENEa3diWlBnbHVOVDBtTHFER1ZnRzBmcThCelV5NnJhS28zdS1ORk9hak1UMVRDM1QxM0xvRURzeFhIM0hRc0FRZkhoWE9RdjEyNlNXS0pVUlRmU2RfNkF0WlJCOFhpTzhiVTVROHRjQTRJRFd3cWg1c0trMw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-25 [BYD to open 3,000th highway flash-charging station in northeast China, highlighting extreme-cold performance](https://news.google.com/rss/articles/CBMikgFBVV95cUxQeWctM3VnSE9jOTJRN2VoMXgxa2ZZSFh6UklSZVdTWWNzQ1RocVh6Xzd2bU1FM2ZnT1BobWFjemNRaThfbmdwOUdmYnlncEwzOGpldTlQbGFOTElpSHE5b0dKQ08yNzFWZnlDN19EbjE4enlOUElUa2RCdnJHQjk5Ym0xQ1JZUGZhaThVb0FNOV9zQQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-25 [BYD Fang Cheng Bao surpasses 700,000 cumulative sales as 2026 volume more than doubles](https://news.google.com/rss/articles/CBMijgFBVV95cUxNQVhwWEl2cVVnSUF2bGdzSldEVmVOYURRSmNaZ3VWcHVTb19zVXBzZU52MkwxekJJemE0M2RYSHl4UmZhZEFpWTFOMU1PT1h6VlM3ZTgxXzFheWVIdTNWdzVjd2VDRE1vaTJDU25NY1dTRjlsc0M3OXFFU1BfRFdnb3NUWEpXUlFJbGh4Uzln?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (321)</summary>

- 📰 2026-12-25 [BYD to hold vehicle intelligence event on December 27, teasing city-driving upgrade](https://news.google.com/rss/articles/CBMigAFBVV95cUxQNlc1UENEa3diWlBnbHVOVDBtTHFER1ZnRzBmcThCelV5NnJhS28zdS1ORk9hak1UMVRDM1QxM0xvRURzeFhIM0hRc0FRZkhoWE9RdjEyNlNXS0pVUlRmU2RfNkF0WlJCOFhpTzhiVTVROHRjQTRJRFd3cWg1c0trMw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-25 [VW exports China-developed NEV for first time as ID. ERA 9X hits Vietnam](https://news.google.com/rss/articles/CBMigwFBVV95cUxNWWtjNWE0VlcwcmxTZEotdklXTWJoNS0tQWx6c0lyS2hVY2o1b2xZWVl1OVBpdDZJVXFvWWV6aDBOb2p3TnRwdndscTBaNjU1OGNRQXJMaW5WOUJxWjl4Y1VZZWxKMUtjN1hMRkRsU2w2eHlTWjdXZ2pUVWZES2pzblNnMA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-25 [BYD to open 3,000th highway flash-charging station in northeast China, highlighting extreme-cold performance](https://news.google.com/rss/articles/CBMikgFBVV95cUxQeWctM3VnSE9jOTJRN2VoMXgxa2ZZSFh6UklSZVdTWWNzQ1RocVh6Xzd2bU1FM2ZnT1BobWFjemNRaThfbmdwOUdmYnlncEwzOGpldTlQbGFOTElpSHE5b0dKQ08yNzFWZnlDN19EbjE4enlOUElUa2RCdnJHQjk5Ym0xQ1JZUGZhaThVb0FNOV9zQQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-25 [BYD Fang Cheng Bao surpasses 700,000 cumulative sales as 2026 volume more than doubles](https://news.google.com/rss/articles/CBMijgFBVV95cUxNQVhwWEl2cVVnSUF2bGdzSldEVmVOYURRSmNaZ3VWcHVTb19zVXBzZU52MkwxekJJemE0M2RYSHl4UmZhZEFpWTFOMU1PT1h6VlM3ZTgxXzFheWVIdTNWdzVjd2VDRE1vaTJDU25NY1dTRjlsc0M3OXFFU1BfRFdnb3NUWEpXUlFJbGh4Uzln?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-25 [BYD sets 27 December intelligence event, teasing God's Eye C city upgrade](https://news.google.com/rss/articles/CBMiuwFBVV95cUxPeVlJQjlHeV9BVFFKQUpnVjc1bW9ZSDNCRENvUzNUdWk4YS1qVVB2WWsxOW81bmxwbDlxRVJySjU0YXRvbWFuTW1pVGp3Y3E5TERGYm55TlZrWWpwRTd2aG1TQkxJcDVLN21QZ1QzT0czb0p0VDlzVVRBQ003RlJWRDUwVUM3U2RDc0NZeW5IbmFLUWs0ZjFNM3dOclZkMEMtaW9UMUhfZFBfUXNKcjdFRnlLaldDdF83T2NJ?oc=5) <sub>UrduPoint</sub>

</details>

<details><summary><b>Baidu Apollo</b> (57)</summary>

- 📰 2026-12-24 [小鹏Robotaxi向公众开放，从2022年百度萝卜快跑到2026年小鹏悠游，自动驾驶出行这四年经历了什么](https://news.google.com/rss/articles/CBMiXEFVX3lxTE9zZldiSEVzRFpoTkphS0NGcVkyQ3pJMnBKd3JBaWNsRkFIY1ZqUXpCOXh3LVpOY3hUVmgwdDM2aHF6bVU3aFR3dGtySEZKWXlZZTk1VVV5NlE5Szk4?oc=5) <sub>网通社汽车</sub>
- 📰 2026-12-24 [Claude 3D Builds vs Apollo World: Toy vs Traffic Model](https://news.google.com/rss/articles/CBMicEFVX3lxTE92bUdUTmlXWi1LcXdvYkJ4UXZWeUlJWnI4M2tPUE5hU055c2p5UXpOaFdXa3EySGtENGdiRXFKd0YxbHVHb3ZtRUZGQVJLRTZBQzdQOWkxdjd4NTIyalZDRUwwWElWVzh6a0hUZ2hOR3g?oc=5) <sub>OrcaRouter</sub>
- 📰 2026-12-24 [[Weekend Money] "Looks Like I Won't Have to Take the Wheel": Robotaxis Set to Take CES 2027 by Storm; How Will Hyundai Motor Fare?](https://news.google.com/rss/articles/CBMic0FVX3lxTE80c3FIMDlvQzVyVzY2eGk0U2Z2ZFFuQlFTYmV2dWYtMktVbXJyWjZXVzRIOXBMTHUwYWx0dV9hNmN4Y2pZN0JIamNOcFppYVNXMlgtS3o5TU1vWTUxTmhoWEpUVGZMbnQwczl5aWl2QlJnTVU?oc=5) <sub>아시아경제</sub>
- 📰 2026-12-23 [Pony AI, Uber Expand Robotaxi Partnership To Third European City – Trials Set For Early 2027 In Berlin](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNN1VXQlBBN1JXbUtqZFU3Yk16dVFtTUtkNWFOdThjQmQ0Y3VBODBOQVBjVWpucTd2Zmdudk9hMlA3bm5yVVBQd2xsZTRMa0wxWUNrZHpYaFhWNTE3T01FWlctRVhBVTJzakJJOU5fMTdPWTZtcHUtSG9hQ3RramlUZVU4cjFxRlE0RlphWHZ4UlNaa3VTNjJ0UGdtbldBY1VpS0NYZXhzaktkakZvWlZxeWxQOTQzYjJQUGw2OHZMVjIzNmc1ejRIeWZOdmZTZVBkSHZJUE81UTJhUlJsRWhPQjd2aDkxdWN5aGlmLTZhMWhwZw?oc=5) <sub>TradingView</sub>
- 📰 2026-12-23 [Building a Trillion-Yuan Smart Vehicle City: Guangzhou Takes Another Key Strategic Move](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBkemFWWUJJQV9rYWt0dFVuM0dsVFNDZHdmdEI4NU1LZE5CMWJSbkFEVU0yaHNzY3lpdU1kS0IwR1RrNnVFZWNSNERNaTFmT2gwbUdr?oc=5) <sub>36Kr</sub>

</details>

<details><summary><b>Pony.ai</b> (168)</summary>

- 📰 2026-12-25 [小马智行与Verne拟于2027年初在柏林启动路测](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9xWERSQkx6SVVDTDBJN1BKUFdKOVlmZW10a2laOWdZTmp6Nkg2R0dGQl9LWEZxc0RXczJXRUVQV2pwQWg4aE1aQzNNbnZDVzRHVWhEclJxTXpKRTg?oc=5) <sub>网通社汽车</sub>
- 📰 2026-12-24 [中国自动驾驶企业进军德国！小马智行获全境L4测试许可 明年落地柏林](https://news.google.com/rss/articles/CBMiWEFVX3lxTE9mQjVNWVExOXN6SXFIYTd2MWlyb3BTSHBnbEdBTDlBVlFlLXFURS1ZdkpXRDR0ZmdGbjdKLTlQcTg5SlJYbHBxYTZvcGVSeExhMC01VzFpMk4?oc=5) <sub>驱动之家</sub>
- 📰 2026-12-24 [小马智行联手Uber、Verne进军柏林](https://news.google.com/rss/articles/CBMiW0FVX3lxTE93c0o4eVBYUVFybE11QkFLUWVrYlVNZDBwM29mek53azlHNExVS29NWDNVRTNNbk9SXzJ3Z3JYYUhHaTJlUk5iRGtFaXRwaFYxWGJuUHVPbjNrWmM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-24 [小马智行获德国全境L4级自动驾驶测试许可，计划2027年在柏林推出Robotaxi服务](https://news.google.com/rss/articles/CBMiXEFVX3lxTE5kakNvRzdPYmJlbDh5SldZYVlhS0ZQdDJDME8tZmoxUTU5bDJRYzZTb0tKYV8zd25zelBCWlFmVEg1azJEME9HRDVQenpzS1NfbnA5NG1rTllhcTRM?oc=5) <sub>网通社汽车</sub>
- 📰 2026-12-24 [港股异动 \| 小马智行-W(02026)早盘涨超4% 小马智行携手Verne、Uber在德国柏林部署Robotaxi-证券之星](https://news.google.com/rss/articles/CBMiXkFVX3lxTE05bFBwXzRSWk54RlRueHM3ZjU1eWpHQjdpdmVKZ05reEgzQml2NGh6ZU5HV3VvOTRJQ1ZUSnJydnZlWV9hZ1NYZzFmV3BLdlh3cklpbGxNNV9PampnMGc?oc=5) <sub>证券之星</sub>

</details>

<details><summary><b>WeRide</b> (165)</summary>

- 📰 2026-12-25 [【视频】搭配5年/45万超长质保，埃安N60 510 Pro续航扎实靠谱](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5TalVhNE9CUUZmRmtUa1dyNGRpbmdRd1NBQVZ2c2VVSjZSd2tBcjB0STVBUDVGaDRUOThJc3hHMENhYU9uX1lJZ0JOS3AwdnJjRl9VWFBXZTJuTTA?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [【视频】埃安N60新版本卖9.98万，10万级电动车又卷出新花样了？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9RSmlOX3pzdjN1LWJSLWotallPbXpLX0RHenBEa3FCd2QwSmEtaW9ZeW9aaGpnUmF5eDRmQVh1bUp3aXZBM0xtV0tGMUVROVpDQTJBMl9FQU1ZaGM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [【视频】埃安N60 510 Pro焕新价9.98万，把一家人的需求一次配齐](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5rRlM0elZFRnhpX0lFTmpQZmxLYVVmc0hfZDVST2R6bktoMk9Sckx4dEV2MzBKWE9fTWx5cGpiZ2g4WnhaU0tSaktVakFDYXpERElVSFNkUFpQNEU?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-24 [小鹏Robotaxi向公众开放，从2022年百度萝卜快跑到2026年小鹏悠游，自动驾驶出行这四年经历了什么](https://news.google.com/rss/articles/CBMiXEFVX3lxTE9zZldiSEVzRFpoTkphS0NGcVkyQ3pJMnBKd3JBaWNsRkFIY1ZqUXpCOXh3LVpOY3hUVmgwdDM2aHF6bVU3aFR3dGtySEZKWXlZZTk1VVV5NlE5Szk4?oc=5) <sub>网通社汽车</sub>
- 📰 2026-12-24 [AI跑了200亿英里「假路」，为什么「真路」反而更值钱？](https://news.google.com/rss/articles/CBMif0FVX3lxTE9jRzhaemhCOWxpbmdoRU5mQnZhYkgyUlNCVmdRbWR3SzlTdTlXNDl5TUxzVWw5OEFGM3BPV2FuNUQ2RWcxdmttMjRpMDRUYUNkcDlVZDFqalR2ZFlXR0JpRzJKdXFoeHUtZ0lHaDdPZzQ1aDJuOEdOMXI5RTlzUUk?oc=5) <sub>新浪财经</sub>

</details>

<details><summary><b>Horizon Robotics</b> (125)</summary>

- 💻 2026-12-24 [HorizonRobotics/IMPolicyHub](https://github.com/HorizonRobotics/IMPolicyHub) <sub>GitHub</sub>
- 📰 2026-12-25 [420TOPS算力，ID. AURA L5智驾芯片的硬指标](https://news.google.com/rss/articles/CBMia0FVX3lxTE9hNWRFY3ZfM293N1lfMTJDbTFVT1hHTFREeVBfMXNlLTNRLWk0UER3VDFtQkluNWhvVE9QM3g2MkF0UmowdGVTZkEtRmxCT0JOLV8yTS01clFFNmxwQllLN0hrdmhYRVZQaVpF?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [地平线星空6P量产上车，单车成本省500美元](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1FWi1Wc0VjNl9GNWpLWjczbzdjdDhrMFJ1TGpBVHVYcEpLMGFzLUphOFljeS13ZXZNdFZndzZickdUSkY1TFRlTEdDTFFOdV9FVjFON18yM0NJS0k?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [【视频】iCAR V27每小时70公里紧急变线](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBiWHJBVGZOLXZIWW9SV2Z1YzBXVUxDZjl4Nk9NYWpLQ21fc2ZnaGZqQ1I4MkpSQ29qa1lLemI3d1RMZmhkUTFJWXduMlBOMWUxeFpzS0dJQ2pmcHc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-24 [SigmaStar Unveils SSC3108, SSC3010 and 20 TOPS SCM8006 AI SoCs, Upgrades Comake AI Into Comake Agent](https://news.google.com/rss/articles/CBMigAFBVV95cUxPZXAzZHl4N1dSTU9LRVNvSzUyZ3NOdmNIcmVUaVpfWXVpbDVQRlRya3V3NnJHRTMxc2h3dlpmWndZNHdQRGpNcDdkbzQ0YVRzREZ2anBVSEo4bTJvc3Z4b0pOS19Cd0FBMVNnNWVQTEdzYXF1M1dvbVhpSzhzT1c0Zg?oc=5) <sub>Pandaily</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (30)</summary>

- 📰 2026-12-25 [智驾独角兽元戎启行缩减人员，涉及约400人](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9zZFZ6c1VDaUJUZGJ1aTdndW1fbW5ZNU1oR09PdnFscUp1T3hPZXpUUnIxQXNSVkFDdTZJQmd1Q3dLSmVLUGFGcnFsYklJVi1HZGZxT2gxeGl6WHM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [元戎启行多轮人员调整，含外包约400人受影响，深圳总部约50人](https://news.google.com/rss/articles/CBMiVEFVX3lxTFBDVmFic3RFUzVCaW5zUWxkUkVucmoyY2VFT1lFdGJzQWpfWURwNlFHd1dRR3BqcXZLaUQ2dGdnaXQ1N3k0UHpmR2dzeGpBUGUxVkZXYg?oc=5) <sub>虎嗅网</sub>
- 📰 2026-12-25 [30亿融资只是门票，元戎的下一场硬仗在Robotaxi与物理AI](https://news.google.com/rss/articles/CBMiT0FVX3lxTE04emJhNEFVWEJzQWo2VHRHeVJrMU5oLS1vZlR1OTN1cVNCSWk3SFhUVFo5UkJIZmJ2VE1BaUtwN1BTZTNDb210UjEtTElhQ2s?oc=5) <sub>36Kr</sub>
- 📰 2026-12-25 [元戎启行裁员400人，融资7亿美元后缩减](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1ub2VUZTBDblZSQmVEZWVjc29SM0g2a3AwMV9majhWSkJBUC1qRlFJWkZxR2NwWXVucHFpRi1TbGQtQ3RRdVF5aWtUYkxoY3oxM2JFNHNlNjVyM28?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [元戎智驾装车超65万辆，零跑A10仅8.68万](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBlT2VaQWFpMktuX3NILXlXaktLZlFodWpSbFV1a19ERzNVcFJOZ3dLeUxNSXdOU0xEV2Eyb3dzZmRMeFpwTEctYUJndGVTS3lsbVVvMHc5R0VHems?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (19)</summary>

- 📰 2026-12-19 [All-New Nio ET5T — Rally Film](https://news.google.com/rss/articles/CBMigwFBVV95cUxOdGxRQ0lRQWtjUkVvVE1OUWVXNEYzLXZ5OHp3SGxNcEZ1Vk5Zb2xBanpISUpqTFhmaHd5SFpRWnJrNTV4a2xOVW9QdjRCMFRHWEgydXEwdTNDSTRJUVF0U3VMckFIc2U3QlpSbzQ0SE02NHcweFJ5a0I3VGZMRXhEc2h1bw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-18 [CRN Exclusive: Intel VP Poulin On Partner Opportunities For AI In The Data Center And Optane's Multibillion-Dollar Potential](https://news.google.com/rss/articles/CBMimgJBVV95cUxPc0lVY3IxUVBBUDZMQVBtM0FLZS1DVlRDSGFfWTRxZXdBd1FzTE4zQS1hZmJEVUlPVWI2Um5zOVN5WFl3Tm5NaWRoVnJ2MFl6TncyRG9UXzRZeEhDMzVleVJFdG5LcGFmMVBkc0ptUHU3YlB1RGxSQ1pXMDdabUh6S2dWaGNDZDZpenFFbEdiNGwwbjFNNXl6NGhJaTY1NjZ2Ukk0WFppN1BvYkdRUFdOTldyemNBcXhZNzJhWjFlbkV6NHZZTlRReGVwOVRJSFNlVHpDcWhhckRtcWlPaGVmRWJjck1vNzFVdXhzSmg5dWQzZHJIOUR0b0V6VmtDTzBoSmc0Z2lPTnhJRXczekx4WXdDT2tRWGFoaEE?oc=5) <sub>crn.com</sub>
- 📰 2026-12-18 [Raiders Quarterback Fernando Mendoza Rides With Waymo](https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZHlra0FielJ6dUdsYUNLNXZhX2JHcEtLTHhMQkNzMjFSVlh1WXhzVEMtRE11UDBzZW1CNzB5MTA4MHc1V2I3Q0xSLWdpM2s4WGJHUzJORVRjdlZIRU5sWV9TZjY1R0lRTzI4Z3RNMzA2eWE2RnROd244dXlheWdhdjRnSEJSTkgwbmlSMVVjT2tITzNjb2RVMGhpMGNudEQ1TlBwOXpseU8?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [Inside The Ride — How a Zoox Robotaxi Sees the World](https://news.google.com/rss/articles/CBMiowFBVV95cUxQelA0MkswUTEtYUMtOUtRZ0pSbjZIcEdUTnZ5bmxMTTluYTFRS3JPZHJ5eTlCcF9hdC1WNDlPZFFlMmlPX1psNDR1UHBGY3FYNTJZVWFweVpQYkFRR0hfYjU4eC1nNWpuZkhmYnlqUWRpQmlBVS1Yd1BkV3pDUGdaX2ZQYklLaE5yMWVfZmprZmtXMldGTnV6Z0hIcmpOa3RBVFlR?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [BYD Seal U DM-i — UK TV Advert](https://news.google.com/rss/articles/CBMihAFBVV95cUxPLUV3QXB3S3lPb1Z5ODFvX3RzT0ExYUg3NFVmV2swam9hLTB0RDhSMEsxQVZZaHZpbjFiWTFubG1JNEtuRFd0NVhTUXd1Sl80QzBOdW1TRUZGeU5JTW5FX1drNU4wajlQbldhWFE1VllDdFltLVJlWF9GWjdFRzFUTU9kdXo?oc=5) <sub>Electric Vehicles</sub>

</details>

<details><summary><b>Aurora</b> (45)</summary>

- 📰 2026-12-24 [Santa's new helpers: Robots, AI and autonomous trucks](https://news.google.com/rss/articles/CBMihgFBVV95cUxQOVptdWRZc1R3bVgyV0VMeFlxTHB4MDJsMFFLOEo1aERKb043UThXYVd3VGhxcFlZMGppQ1phR3E1NkVxcDh5aWpGQ2xpc1pPeE5yMEJtWDhhNG1RTFNEYkJSbnVDVWhMZG1ycHhRU2wxOWJtWjdtdGMxbzlVOTdQTTRxMGI1UQ?oc=5) <sub>Axios</sub>
- 📰 2026-12-24 [FedEx and DHL lean on robots and driverless trucks for the holiday rush](https://news.google.com/rss/articles/CBMigAFBVV95cUxQcHBXQjlGSm5JYUNNeG9PY2M1OXNraEFqdHkzeC1GOGZWakpDZm0yTHJBLU50SXFQZG12ZWJXOHJmWW1UUnhCLWxNMU84T3JxQXNFTGY4eDJoVTdPV1E0UWNNX3BoQU9KandZdkJObXpoV0NGSUlhMW45MVBEbWhaUA?oc=5) <sub>Crypto Briefing</sub>
- 📰 2026-12-23 [2026’s Top 10 Truck Equipment Stories](https://news.google.com/rss/articles/CBMif0FVX3lxTFA0YnVTRzRMT2dzRTVJMTVTR3VkbzhCcTgybnBpTWRKXzdzLXcwQi1vRFhWOWRUVGF3M3RiVXIxWjdSWGZnaTVNc0JUaFY3VXJkSWFYM08zeU5XZGxrb09Pd21tTFZFUWl1WnpVZlM2NVBqTmJVSW1rOURETWpOVEE?oc=5) <sub>Heavy Duty Trucking</sub>
- 📰 2026-12-23 [New Mexico Trial Lawyers Association outlines priorities for 2027 Legislative Session](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPcE9wRU1fY19kTm1lczFFdE9sbWhVRlk1Q2syOENGZ1BRMXhSZFdvQk1vUW5RNGZUTGdDbDNlVnloRTBUaGgzVlZEUUV5LU04Rld6RURvMUM0VG90dFNfckVqSTRwUF80WEFhRlkxa0g0V29Ca2VmYllXMWVTanh0TU9fbnA4dlpoeXpvVkZkcnRxaG5KN2duRGNRY0ZmQkZpQTVTa2hzemU?oc=5) <sub>KOAT</sub>
- 📰 2026-12-23 [AUR Legal News: Aurora Production Delays Trigger Securities](https://news.google.com/rss/articles/CBMiqgJBVV95cUxPTDV0aDlOazhjZXYxNU1ya1AweEhWQ3J3UFdlckRhNm9MZmVaanlwWktlMUVIc09TOVk3dE1lbEtwWWtKbmhNYXlTLXJtNGZSVTNoa2YtLWtUYnRBc0NTaHlwVzl3SDVieE1pY0VWM3dzX1psUVRhZWlva3o3M2M0T0E3SE5FYmdaWE1aX0RIMnJiWGhjS2oxQmZyWEtIRkl6WDlWUG1pN2NKNnc0azhlUGhybE52NUFvSlNGMXBGb2hnNnJDSUlVczJ0Y0R6eGNVOU14UVhYWXh0QUlQTGhJTW9aRHZDelZKcDluTU81OEphcmk5eU9Hd2Rvd2ppTVUwaFpXa3VOOVl3WHdxRC1HcGVBbzlibGhoTTBFRUljbEdqbXBRVXg1SkpB?oc=5) <sub>GlobeNewswire</sub>

</details>

<details><summary><b>Zoox</b> (117)</summary>

- 📰 2026-12-24 [Robotaxis Racked Up 1,375 NHTSA Crash Reports in 2026, Up 32%. In 677 of Them, the Driverless Car Was Just Sitting There](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNUkF3QmJsQ2czRF85THBUR2pmS3NPYzBjN3pJZS1FbEhVa3hZLW1DWUNrNlkxS082UGpFeVZMYkJWQ2xVNzNJUWYwdkZlUEpEbUN3WmtwU2t1NHM5QjZCVGktSUltNkw4WnVvcFNYVzl3b0RKcHRkMkhBVW84blNJc0tvUGR6NWxXTk1LY1Vhcy02YVRfenBWYllXZk5Bci1MRFBhSFp6ekROSm1Dd05YeUljTU1venhhbEstU3o0eUpnelFPTlFYNzdYSnZxYnZPMi1TQ3ZhbzRseE9tWFNnNHdpM1ZtZk1raEhLd2hESW1pZw?oc=5) <sub>The Auto Wire</sub>
- 📰 2026-12-24 [Zoox Pauses San Francisco Robotaxi Rides Ahead of Christmas Eve Storm](https://news.google.com/rss/articles/CBMipwFBVV95cUxQal9fdm9CVEd4ZmZVQjZjaUNSMUhEaDV1djJzSDd4ZmFqeVFJX3YyaHZZYzc4b0Ryc1h2Y3FpY3dyNWN3RGZrM0ZERDdwMmZaNTItRHg0YjUzTEVuTjNwMVE1dzN6RUVSdkN0Tnp5R3NsTkVVeHlwREE2NHlXVTFLS2JYaW5ydmVZOFhBSTNoSUZyOTR6TUlJNUhvUThQdXlRTXE2S2Y4RQ?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-24 [Zoox seeks final approval needed to start charging for rides in San Francisco](https://news.google.com/rss/articles/CBMiuwFBVV95cUxQN0hhUC00ejg5bjgtX1BhYVcwS1dsdl83ejJCekRWZ3pBemVCbWpHamwxc0RvNGxPZnAxUGRXM0xrNmUwcHdMd3BPTDVFOTlnUDRvUlJVdUV3SVNyWFJuZHBndW80NzUyUDVSTlkyMXZrMlBiM0puSHVRZ29pUDRZRElTSmRSTlhWbWM5ZEpGMTluV01JV1hnZHg3UjRhWHhIZ0J0OUx5WS1TbkpZZE9QRFJQWmhUY2paLS1J0gHAAUFVX3lxTE9qSElCY2gwbnFXWWxGWXRlRUJmaVYybk1Cc2tQWEpXVjlVa01QRndnSEIzWEFDaGJLeXRlcHR3V1YyUG1teEoxcXotelpYY0x6NXlORF9hQVRvUDRsdUQ1YzJ6Qmp0SG9MTEJ3bzFLWlk5VEluUlFVXy1VOVJoSW9CSHZqUmNDNzl6el80UlVqUE1hYkpsLWJWMVJfdzM4Z1hORllvWWl4YzRGVFNpb3MzVlVqRnVTanFNUWx6R044bg?oc=5) <sub>KRON4</sub>
- 📰 2026-12-24 [Zoox is gearing up to catch Waymo in 2027 with robotaxis rolling out in San Francisco](https://news.google.com/rss/articles/CBMipgFBVV95cUxQN0JfeFF1Q3V4cEZlYVlpRHFyYjVUN2hSMXNkOFg4YjEtclVXeGc3RXlPWmhPd0JXU21HUUd6QmFOdUwyQlpFcmtWN19acklYZFpxOG9lbW9zSnJnd09Sc3NScEJCUDIzN1VVdk1CRVctU09FVy1sbmF3QmlJMmRvaW11bUI4RW54cUEwZjNFQnAydnBwVWFLaVNYcUpRRUREVDd5TEV3?oc=5) <sub>The Business Journals</sub>
- 📰 2026-12-24 [Texas robotaxis grew in 2026. Lawmakers may weigh new rules in 2027.](https://news.google.com/rss/articles/CBMilwFBVV95cUxNOVNDWEgyZXVlaG9ma3J4S0llc0pETTBwdjZHS2lIcldDMUZlWmFZZTZmNXprMG1aaTFubC1YWU1FZ3VGWkktVE9GN0JRMEtzTmNsem1yU0ZDS2V1T1IyOWtSVXpLQnlmbVZUOGJiQUJMdXZ3MGstNXozMDZFeG1sLVBFMEFGQ1lueUtLMGwyRjFrdGx3SUFR?oc=5) <sub>Austin American-Statesman</sub>

</details>

<details><summary><b>Motional</b> (58)</summary>

- 📰 2026-12-24 [Hyundai Motor Group’s Physical AI: Atlas Meets Motional IONIQ 5 Robotaxi](https://news.google.com/rss/articles/CBMioAFBVV95cUxQbVBMUjU3Ynl6ZkYzTHQ5Q09XTmJwYmFfTUZRaVB6QjJobk9CUmxaazhyNndFZGF3a1ZrRW1ZaExVTnc0YWlXRFpQU0hXLXhHVndPRjRnc0NaUWdUVmdqQ05DOUJDcWM1N3JkS2wyX1B1em5KdFBuNU1VR3ZiXzFTMXlVYkw2NDdDSUxfcW1KWWg5YlR5bHYxUUNJVm5lOHFp?oc=5) <sub>hyundai.com</sub>
- 📰 2026-12-24 [Hyundai Motor Jumps 5%, AutoEver 10% on Atlas-Robotaxi Video](https://news.google.com/rss/articles/CBMioAFBVV95cUxOSHRWaTJxWjVGdGhMUXlhdGE3WTk3M0tENHphTmdld01URHZzU2xJTjBveHhGa3NrQ2MzQmt0NE1IaFlnYVhqRnlhZUZScXJVb0hOX091QUg4eTZLOFJuYkllV0ZNWEVfN1pBMG1fTDhRYURwNWxZVWItSTJGZVFXT0JraWFGWTdVX0NUWmJCRThPLXZGYlRJaWRObEdjc05U?oc=5) <sub>Seoul Economic Daily</sub>
- 📰 2026-12-24 [Atlas Meets the Driverless IONIQ 5 Robotaxi: Hyundai Teaser](https://news.google.com/rss/articles/CBMilgFBVV95cUxNbkRERlpFajd4QzZXQUJ2VHNSTkxrNUlNQ29zY1FtcEJCMENEclpld3pWSnJSbDZDN2hlTEJHZWt1bHZObVo2aFREenhGNDFmeEFDdkEyX1J6b0lGenM3WFNWRkNONUF3MVZEUFBPZTdTR3l4RC1IVGhUWWtOb2Z0ZHR2NkZnd3gybTlsMFpNSVpmSjZ2eVE?oc=5) <sub>Korean Car Blog</sub>
- 📰 2026-12-24 [Hyundai Teases Atlas Robot Meeting Motional Robotaxi Before CES](https://news.google.com/rss/articles/CBMiekFVX3lxTE5LVHB6SDhjOWE5RHNUVmd0aW1ZQUtyY1lnNk9rUlJZZE5sVkJTaWFLR1lFZ1ZPSDdsbjEwUUp4UUFIVnc4VUFHSzhLUWE3TWJ4VFBHZldZTzFDNHk5X1FpSktscUZNekNCOVNOM0p1bFJ2cjdzWERteTJR?oc=5) <sub>EVXL.co</sub>
- 📰 2026-12-23 [Humanoid Robot and Robotaxi in One Video: Hyundai Motor Group Goes All-In on Physical AI Ahead of CES 2027](https://news.google.com/rss/articles/CBMidkFVX3lxTE9zcTZxMExhSTRRODJlWEZJbzQtX0ZnNTRhQkVZZ0Jtdlk4VVZJZjIwSlV6dFpDUk1tWlJzZ1loVE83LWIyZFkzX1BNUFJrVTY1RGo5VWFmUmtIRjBoRjYzTHBacHQ5R1JwRGpNYVNsVUFQWGowd1E?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>comma.ai</b> (22)</summary>

- 📝 2026-12-15 [openpilot 1.0](https://blog.comma.ai/1.0release/) <sub>official blog</sub>
- 📝 2026-12-15 [openpilot 1.0: Model Card](https://blog.comma.ai/1.0release-model-card/) <sub>official blog</sub>
- 📰 2026-12-22 [Comma.ai founder George Hotz welcomes you to AI's 'perpetual underclass'](https://news.google.com/rss/articles/CBMikwFBVV95cUxOUERxM2l6RWZuaXltMGRPelFOeVVfdU9Id2sybEdVVnpyQlFHRkRQd3VQN0hQUG1vWVZwUW53Q0YtLWFtanZ2a1VuM3FWbWFFQVJEUlNYVVhxVHkzUkxoOEdEY0FMTm9LdVNnb0ZPcjB6UGtSNWFGRUZVVjc5eVp3QTZNejJPcGEwMENkM2xvSTZRWkU?oc=5) <sub>Business Insider</sub>
- 📰 2026-12-22 [George Hotz of Comma.ai invites you to AI’s ‘perpetual underclass’](https://news.google.com/rss/articles/CBMikwFBVV95cUxOUVZ3MGxZbjlWeTJacnVnSHdaczdibzR1ak5iblV2U18tSWJSaTU0UE5LdExLeUZsTkpFN3AzN1FjOXctSktveV9pWTF3MUNSc2x5cWR4SEZidmEyMTJhTXZFcUF0bi1pRzVDeHBURUc5aVliRFdOVjI4ODlQWTZNQ1lCZDJkRmlyNlRoT1hGdmZ3NU0?oc=5) <sub>FlipItMoney</sub>
- 📰 2026-12-19 [Kris Kringle LIVE, Season Finale, The Business of Christmas｜TBPN](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5Sd3k5SEVZbVpWMlp5dFpjclpsVzlZODdRWVB0eTUzWVhmNlU0MEhfWk1zS1J0NUZmLVh6d2p1U0pNUnlHdWMyVmdDMVp1NGEzS3BQWnlvTllNejl6bm9F?oc=5) <sub>finance.biggo.com</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
