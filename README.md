# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-26 · 1,442 papers tracked · 49 curated.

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
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 61 | [⭐ 601](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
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

<details><summary><b>Waymo</b> (195)</summary>

- 📝 2026-12-17 [Beyond the Crash Test: What Being a "5-Star Safety Organization" Actually Means in Practice](https://waymo.com/blog/2026/12/fia5star/) <sub>official blog</sub>
- 📰 2026-12-26 [We went to Texas to hail a Tesla Cybercab and Waymo. Here's what happened](https://news.google.com/rss/articles/CBMizgFBVV95cUxQTHlaVHlJSFlEYnhka21xX2w1X2huSDlBa3hyQmp3NGFQRUU0VmVObGl3czhQclVzNnl5MXNHX2NkVGVFNXA5c3FKanJaYW4tbGJWM044RVdKZG5xUlY0TzZGRW1SVExxZ25ZZFlGVlpiUG5CZnNZMmo0S1I5TEZ3QmVNTlVVektGSDZUZFg5UUgtanFhMVZMNFBhd1BGV2xMaU5UODMzbFdEcDJUZF9uYXFPMk9CSVNSNHBPUVgzUm9udUFIa3hIcl83WHFTQQ?oc=5) <sub>The Detroit News</sub>
- 📰 2026-12-26 [San Francisco Burglary Suspects Escape in Waymo Robotaxi](https://news.google.com/rss/articles/CBMiYEFVX3lxTE1hRG4zaDBXa09Uc0lwbDRkRjQwek1Oa0pyaktldjJYR21kZ0lEWmRTQ01OeUFtMjVUM1FiOHR4aDF2d2tiYWxFNk9iWTBuSzFmTEJyNXpCOEMzdzlyYzVSUQ?oc=5) <sub>cwibc.co.id</sub>
- 📰 2026-12-26 [Waymo becomes first autonomous mobility company to earn five-star FIA Road Safety Index rating](https://news.google.com/rss/articles/CBMiyAFBVV95cUxNUlNoRTNaSjZaUDJyVXBuQW5MZnZkS0Vsc293Y0lFZTFobWdiSjhzdU55clJ3R29ydllIelNiYmdUX1hyeEs1TjM4b09kMXFYdmFUNTg1RjVzX19vQ2o0NXNIN3pZS0JtZVVDRjk5UzVBa0MwdzAyS0RsNnQ5T1ZoeFRmeTNxaS1manZTbXM1OGdlZVpQaHl5UldBN0ZXVWlnamJjQ2pxX1pYaDZOajhiY0J4TENjenBaU2Q0bGd3bDhPdExBd2Zneg?oc=5) <sub>Tarmac Life</sub>
- 📰 2026-12-26 [California takes aim at Waymo after hundreds of minors rode alone — now it faces massive fine](https://news.google.com/rss/articles/CBMihgFBVV95cUxPY2ZfRzdJYm82REhhNVdJVUNPdHhEZXhZOWgwemFRUGtTeURZNjRGc1V1ZFlYYlY4bmRxMlhtUW5leXNGUEMxRjlfeVBiZU43ZlBOQWpyY1BmdGVtR0tsbFItTG5IRmxzeXNFaEJZcTV2bjl4Mmg1ZnJXY3U3UGhoVDl2MFMyQQ?oc=5) <sub>AOL.com</sub>

</details>

<details><summary><b>Tesla</b> (323)</summary>

- 📰 2026-12-26 [Update 2026.44.26 (FSD 14.3 Lite & 14.3.13) - Release Notes](https://news.google.com/rss/articles/CBMihAFBVV95cUxPaXJHUks5d0ZPSmhRU2cyaVdCZHlHdV95allMYk5EdVIxampyZEl4V0dNMVpmNzhvY25xb05vbDRjbE9MZkpxZVpsdTFGNTBiSTJRa21wTWtpeWJkZmo2SXRlbnJhVlhYMkprOFJOTmw3Qm96R2lFbXRCbHE3cmtCeGFMUlQ?oc=5) <sub>Not a Tesla App</sub>
- 📰 2026-12-26 [Tesla FSD v15.2: How to Start Self-Driving With Grok](https://news.google.com/rss/articles/CBMihgFBVV95cUxPdkRQWnNDR09rbFhfel9ZVHM5bVByWEExRVpjU3RBX0VsNFZ5Y3dNZ2VhWHRsVnBNMkVacWlUbnlPUllGa1p4M0FqeVpfZ2tFUG5YZjlPY1BQVU5fdlJXLTRmYkxOVTVHNWluRUp2TmZGUFlTYjV4dXRUbUVJRHVxQ0xmcjFJUQ?oc=5) <sub>Tesla North</sub>
- 📰 2026-12-26 [Robotaxi's Tesla Cybercab and Model Y models in Texas](https://news.google.com/rss/articles/CBMi0AFBVV95cUxOOUU1bkpMdVJzUUhhb2RIUlFPcE8yaU5ST1JIR1NySUJhaS1aTGhkdW5Ra29lVkt6eGRHR28yUy1jN2prU1FsQmpuQ29rWlh4Y0p4T0xXSDlOdGNYRkp4WE9EaVAtdkdseWxCTmRPVjNXWXI1NE1XektIZGZRTjlGRWwzZGV4b0NfVExwRGwyYlQwYU9MSUhjUU5KMzZmbGRyQV9ObVZTQUZ3Mk1oX3U5Z2xqbWdvSzdESmdXX2NLSUdzM2xPWGcyNHJLa0d5d0ZT?oc=5) <sub>The Detroit News</sub>
- 📰 2026-12-26 [Tesla Teases FSD v15.2 Reality View Tap-to-Park With a Flip-to-Back-In Hologram — With No Release Date Yet](https://news.google.com/rss/articles/CBMibkFVX3lxTE55ZkhqYXhJSVR0cG5BZVozYnBkbFRXMHVOUmZIU0lhZHZITGF1RTVKQnNFT0piVU1hRkhYazM5dWt4dXBnUHVzeVZ5SjFjbWNRMnZGOFhIdXFKVFYyN292U2syeERzZTNKTnRIdW9R?oc=5) <sub>AutoSpies</sub>
- 📰 2026-12-26 [Lucid sends Elon Musk a 35,000-car message](https://news.google.com/rss/articles/CBMinAFBVV95cUxNZklvT2RBSmhnTHZOQmdWbUhySm9uR0ZxZnFMbkhmTS04RHcwTnFvcHlYdkNMdWpyOHQ1NDZSRU05MVozeXJobHJzRlVLb1FVTmdub1NIVGtDTVdpZU55YzJqQjB3R0RPYVhNRHo0cDU5a1Q5T3Y5NG9hbFZFM0tSY1o5dDVLeExoUmRyYl9rNVJTTjhfdmxVNWlHYjU?oc=5) <sub>TheStreet</sub>

</details>

<details><summary><b>NVIDIA</b> (214)</summary>

- 💻 2026-12-21 [NVIDIA/meld](https://github.com/NVIDIA/meld) <sub>GitHub</sub>
- 📰 2026-12-26 [The developer has released a free PSWloader loader for native launching. Windows 11 on PlayStation 5](https://news.google.com/rss/articles/CBMi1wFBVV95cUxNQ3dWYllNRGIydDdFQ0tCTUlzanZXaWh6MGZrdHRWeWpsTTNSNTd1VFRpZDdJN1dFd1hoQmhhXzJNQ1VfZUtWbXM2WFhEa0Fid0hzVnhPZjc1T3J5dWk3dVQtNDNkUWxjNEU0YlhTVzNKbTZ4TzhBT2dsbXZ3bDhGQ1JHTUloRDZfN05wZU1GdjJkY1h2b1ljZEZ6eTc5Q2tabTE5Y2VQTHJiWkVER3VVdEl1WDhsS21MaUdZWTNuUlB4YThEOEplUFowaFdYei1HRkZnMnJCaw?oc=5) <sub>GameGPU</sub>
- 📰 2026-12-26 [Enthusiasts compared a PC build with two GeForce RTX 5060 Ti 16 GB and NVIDIA DGX Spark for local AI](https://news.google.com/rss/articles/CBMi0wFBVV95cUxNOExvS2VZcDNEc2d3UFR1UnBfT0xYU2QxTUNHNFpnb3RaVUhiQmFhWm1ZNGc2NDh1Nmplek5UcnRLeUVGNVJLb2pqc0VFMWpuaEJ2VDk4azVVc3hwX1hDYzBXUWhOLWZUQUVZNzdpeVhheW1KT1dZeFJid0hlWTFVb1haVVNtZ2tGaXBVcUtnTnYzRmhHODg5Z003Q1BOOEhRSVpLaU1WcjlLR1ZVRVVWNGxFR1NTMm9SNmFCOUNhdENoeFliajJ4aWgxNjZoTDFoaWpF?oc=5) <sub>GameGPU</sub>
- 📰 2026-12-26 [PlayStation 6 may cut off access to physical games for PS4 and PS5 owners.](https://news.google.com/rss/articles/CBMisgFBVV95cUxQcW1velMtSEIxNEtfaHhPdTRQcnZlLVJfTmVFMmhwWXFHUUFzaGJtTGd0T1JRZTE1UEh2aVp5TFlSX0dDUndYdU9vblpOY0NyMVI2RnRIV0RUYlJVUmpaYmxGMzNDT2FLZzlISFN1c3ZFZ05sOEJkRjBSZUZTclZrWU5nV2p5V0dKTVk1UV82VWFNbjhEdXhPMmhDeGVDUGxTWFp0ZFVWbjg2UW1vWGRxNkdR?oc=5) <sub>GameGPU</sub>
- 📰 2026-12-25 [Wayve Uses Azure NVIDIA H100 GPUs for Driving Simulation, While AI Driver Runs in the Vehicle](https://news.google.com/rss/articles/CBMiygFBVV95cUxNSmxWemdmc1FCVVFQREpRQl9UbUdkWTZEbE1ENE9iVk83MjNEZzlDcDFQdVlpTnBfdWpTVDZfblU5a0VZbE84MlpZcXI1eEdUc2dyT1V5MTVGdTNfR1otRENIaTVyTGk2TlhwUnNDSUxRRVE5aklGY2JLcmN0VFdrOEpual9IeVAxNVA0Mmg2Q0R0Tng0Ry1ldGtLMHZIWmtfdmdKZ3J6bk1nVEVwWEZLNG5IWVZqMXM1c1JLZUlpVTdDYk1DbWpSczZR?oc=5) <sub>Windows Forum</sub>

</details>

<details><summary><b>Wayve</b> (33)</summary>

- 📰 2026-12-25 [Wayve Uses Azure NVIDIA H100 GPUs for Driving Simulation, While AI Driver Runs in the Vehicle](https://news.google.com/rss/articles/CBMiygFBVV95cUxNSmxWemdmc1FCVVFQREpRQl9UbUdkWTZEbE1ENE9iVk83MjNEZzlDcDFQdVlpTnBfdWpTVDZfblU5a0VZbE84MlpZcXI1eEdUc2dyT1V5MTVGdTNfR1otRENIaTVyTGk2TlhwUnNDSUxRRVE5aklGY2JLcmN0VFdrOEpual9IeVAxNVA0Mmg2Q0R0Tng0Ry1ldGtLMHZIWmtfdmdKZ3J6bk1nVEVwWEZLNG5IWVZqMXM1c1JLZUlpVTdDYk1DbWpSczZR?oc=5) <sub>Windows Forum</sub>
- 📰 2026-12-24 [Uber and WeRide Begin Self-Driving Vehicle Tests in London](https://news.google.com/rss/articles/CBMiuAFBVV95cUxOY0E2X0F4N0tnbE1hakgzQlFDUTNGbThSLVRpQkhCM0tQeXR6M0xJNU1paVdGQTJlZVYwelBIZ2p3MTI2a0hpeVJ0M1dFZURjZndxWmJQRnNCTjFYakNMQ3VEeTI5LTFlVVV0dm1nQVJsQWZyT0xPRVYzcWstMURUUXJjZmNlOEhBSTRUcGZwLW11NUR2bWpReThHV1Y0UllGck01WGI3bVVNNW9FY3FWQWFJc2pCUjNN?oc=5) <sub>NewsBreak: Local News & Alerts</sub>
- 📰 2026-12-24 [Wayve scales embodied AI for autonomous driving with Microsoft Azure and NVIDIA GPUs](https://news.google.com/rss/articles/CBMigAFBVV95cUxOOHo2d0pfV3lzeEE5c1NiVWN0aDl1VlNDdms3eU9wOGxlSGZlazY0Q3FySm1CTTd6VUJrZUdtTmM1WVN5eDhkR1dYdWJVZ29RdkZCclFfWVNKSUxMemd1b3RyOGpid3J6WlI2cFF2SXdocnM3ZjVEeDZkLXNUb3lHeA?oc=5) <sub>Microsoft</sub>
- 📰 2026-12-23 [Cambridge reaches 30 unicorn businesses, highlighting Britain's potential as an Innovation Nation.](https://news.google.com/rss/articles/CBMivwFBVV95cUxORkp0Qmg1WVhsQVdkOVNXRE9wU2lPYWRuMnBwek1lYXRSSloyT1ZMNGl0ekNSdUxCcHVwN2c2R21qcXpTWEpneTlXT0lmWGExQnJWNW84RlNFeDlUeUo3dHgyYTVnYWJrRlBGVmw4d3hkeWtwRDhkTnFWaWF0b25PSjZhR2psVTZDNEpOR21EM3l5MXFoOGs0em9GeE5sN0RTbS1vX0Y5WFpfQUtzNGlrdmNLVXJCVVBuSHVDRlRadw?oc=5) <sub>University of Cambridge</sub>
- 📰 2026-12-23 [Japanese carmakers to use AI for hands-free driving from fiscal 2027](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5qcXUwM2puUXFPMG1oNVRrUjBGN1N6YUJacXNPU1o1enYwUDFXQTJyR0FyNGdfNDNGcXRheWlzckhqclZDTndhVEE1NXJoZ2drTjlQN2Mxb1dtdTZueDlJ?oc=5) <sub>Nation Thailand</sub>

</details>

<details><summary><b>Momenta</b> (171)</summary>

- 📰 2026-12-26 [搭载Momenta智驾的车型有哪些？2026年7月五大优选推荐](https://news.google.com/rss/articles/CBMiXkFVX3lxTE1ZSDFEUm9yb3JVU01TU052dkZ0b0lnYUthQlJDdWloSGtvc1ZNeS1HT1ZmMTVkNWtPbmJFZjctY0ZqQXBmRG1zdTZYcDZXUHBITVFkeFlxcXdDeWp0NFE?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-26 [2027款日产N7限时10.99万起值得买吗？3个维度说清合资纯电怎么选+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1UQmF6N2lyX0NEaU1aa3RQWnppYUVmRnhRZzluVFVCR3Zwc1hqcmpVSWYweTc5VUxtVWN1Rjd0dW1SbTNVYkRROVZidmd2NVdCSXNWTVdXVTRKT0ViaFlj?oc=5) <sub>新浪网</sub>
- 📰 2026-12-26 [艾尼氪V实测续航到底打几折？12万级纯电轿跑落地价与真实电耗全账本+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBiTmNkTnhVUFBrNEEyR3hITWIxVjFsRjd1Y0s5bHlxVTY1eVpfY1RUZ21ydTV4bTk2a1d4Y1VGTEFRNGNwVXg3Y0kwRG9DNkV0bVRiREJMMlFBenMxQUtN?oc=5) <sub>新浪网</sub>
- 📰 2026-12-25 [家越07怎么样？值不值得买吗？3个维度+优缺点表说清+FAQ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPSE12SmxlM185TFN2Wjc5ZGhjZEFfZTdxQTJRa09YZk1uQnVPYU80TlU4RUd1U1BYaHRnZld6V0F4SWxFWkdrTUg4UXRFRGM0RVlQSENwekE4Nnh3TTlPMTNoM29vRVJYd0d3UGJlY1NOX09uR05jZklkbk1VQXR1ZVhmbjZ1eGdxT2doVFBzaTVIQQ?oc=5) <sub>新浪财经_金融信息服务商</sub>
- 📰 2026-12-25 [【视频】全系续航320km，日产NX7三版本怎么选最值？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE81NmFyemRYRGNjbVc0X1hna01zelUwekFZc3NudGN0SjNNX2Q0ZHhyb2RyaVhSUTNNOFJVdG50bGdBMTVpcXN0QkdFVlUyT1NpSWtXc0NMU0Q1UFU?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>XPeng</b> (300)</summary>

- 📰 2026-12-26 [GAC gives no new date for small-batch solid-state battery trials](https://news.google.com/rss/articles/CBMioAFBVV95cUxQMGd6SEktMDB4UnJfcXhLRWhzWjdvRkljQ3V5d1hRS0swTzBwQXRSUENIQkNtM1NxUldfZWpiVTBEVDI4RDBYZHpfWDNGc25CTHVpRVNiZ1FvZGMtUE1PaWxPZThaSS1QWFhrVUJacVJ2eFlGbG5iOXdHZlB1MnFFdkhhRGVvR2pCTnBBU3UxTTJ0ZWowNU92NzRrS3NaQUxZ?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-26 [Changan to lose control of Tianshu after 6.7 billion CNY raise](https://news.google.com/rss/articles/CBMingFBVV95cUxPQ1lSRlVPVnRGdkYtaDNsNFgwLXpjRnNtczFPT0JNbGpBVGNiaHFHV1hmVUZ5M3AweEFPTWZWSjRYM3pCZ3hsQU0ySkdjcElKdnVYMmQteVFZdXItUEdUNjNQNDdJbUlMQ0MwVUdKa3p4OElJdTVPNXdYc0t4VDhDbVdTNXM5SmF6VHFBa0NtZGFFVGp2T25GNlNJU09pdw?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-26 [Tesla Expands Robotaxi Fleet Amid Safety Concerns](https://news.google.com/rss/articles/CBMicEFVX3lxTE1zRHNWUFVyS3dzYVpTLWxkM2tTVnZWS291UXhrOV81c3NaR0ZnX1IwZTFYR0pYbXZ4bEdkUHY0bThQanBHOFJTbmJiU3RuUjNURklpYzF2cmR3aUwtUE1GM3RWdlp3eXhCZEJ2VTBINVI?oc=5) <sub>Limapagi</sub>
- 📰 2026-12-26 [Tesla Robotaxi Fleet Tops 18 Million Miles Amid Safety Concerns](https://news.google.com/rss/articles/CBMibkFVX3lxTE9NcG1pMTFRMWRJWEtVRkp3amIzR2V3NUhuS2pJU1hPdWJZMlltN3dqVFVhZTNZUnZYLWZGMlpHOUtoX2JwQVZwOWRTbTQtQlRodEw2anNnSXB2VTRZYkVuaTVkQnFRaEV4bEpFWlZB?oc=5) <sub>bsinews.id</sub>
- 📰 2026-12-26 [【视频】不到14万起？小鹏MONA L05值吗](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBNM2lWYUgxN21JZzZsWTFqNms4SS1JZTV1Wmtmc01YYU5QZFFIanJfbEhBR3l0UkQ4UjBOOFpNOE00QU9sdXRfelBnQnNGZE5JX09ZbnRSYnFqRFE?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Li Auto</b> (202)</summary>

- 📰 2026-12-26 [Geely brings robotic EV charging and Zeekr flagship SUVs to CES 2027](https://news.google.com/rss/articles/CBMipgFBVV95cUxNRWJmcnJsNDZXb3BJMERDbExqbkdVQXBIbXdWZXY5cW12UEVEcW8td2VJVVU4NHAyVXlLNVB5T1V0cFo3SWZYSndQN3BrNmxHUm9wOHk5TFYtQVV6cF9SNVM3cE5hRTVMcUpmN2VkN1dLRk5yZG9RQ05IRkJ2TXFJNktlcHJ4TExTZWVMQ2pER0dJa3U2ZXZ5MDlsTmNPYlZUUXA4eWJn?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-26 [理想L6二手25款多少钱值得买？2026年行情+选购避坑指南+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9fT2lfMmlJUkhwSDlWQ3ZpYnlOOGdFQ1VkSlp2U0R0enpOWFBlNzJWTEx4UVdzWWZwYnNyczZId1B4VDZuQnF1T1o4REdUSkd6SkZKMHY5SEttako2MG1n?oc=5) <sub>新浪网</sub>
- 📰 2026-12-25 [How XPeng's YOYO robotaxi runs without lidar on Turing chips](https://news.google.com/rss/articles/CBMimgFBVV95cUxOTU9pSWJKOVY1NHk1Mi1xVjhkeDVIUUVUTW1QVnIxZkhmbjNmdVlfb3BzZ2d2UEZ6RFBhWmdEYUwwenFVa3h0TTZpR3h3ZC1ERlBBb1B1eUxMZ1NDTnl4dzcwN0VBQzJRRW9mSDR0eUVCZzRmb1JMcmdMVEZWbXVlSHJGX1dEU1ROaUpvN3lyTnUxOXhjbzF6RlBB?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-25 [华为智驾每月499元，理想L2坚持不另收费，智驾订阅能落地吗？](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5fUzRSa3QzZjBhQ2d4cjkzcUFDTjd6Qlo3bTctSi1xVGRrbmFQRWhYZjhkODFrUEpNSXBWcHI2bVNXNWlybndHc21sRlNzMlVhampiSVBn?oc=5) <sub>QQ News</sub>
- 📰 2026-12-25 [Xiaomi Auto Nears 1 Million Deliveries in 33 Months as China's EV Startups Shift Focus to Delivery Efficiency and Profitability](https://news.google.com/rss/articles/CBMidkFVX3lxTE9IbjJpUXdoRExSVlhVZldackVrT1gtdkFWSUduMzFHM0ljTmpEREYwbTR4SmdOTkFlNVF5Yk4xMlJITGtUazhxNGs1WG5Oal94alkxd0kwRUFsZHVZcjI1TFR0NDB6NGVNLVZBLUhUY0lWVG9FaGc?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>NIO</b> (255)</summary>

- 📰 2026-12-26 [Nio's semi-solid-state battery supplier WeLion completes nearly $300 million pre-IPO financing](https://news.google.com/rss/articles/CBMidkFVX3lxTE9OMktjREZvdmNqajdQcmZ6ZlNfVElwS2dOalVTOFdJQkhDaVpONlk2TU84UHYxZ1NuaXdPUFJKRFg3Nm9aaXRyU2JmcEVuRHItSklXbHEyaVlSeTE2aFpxWmxSc2ZSV0t5Q1dzNnFKN0ZGUHdmTUE?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-26 [哪些车有预瞄悬架？2026年8款车型25万到100万落地价+配置全解析+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9PTnNvU1ZQbVdzaHJpclh1N3AtUm1YQWJyQ3JhQ1RmNGRaSTRnSUlzSV9ud1AxTmxvSnQ3Vnk2dDFKelRqN2RDMjhGa0xUU2N2ZmlNYXZEN3FpT0lRVVFz?oc=5) <sub>新浪网</sub>
- 📰 2026-12-26 [乐道L70车顶激光雷达上身，家用SUV智驾硬件没缩水](https://news.google.com/rss/articles/CBMiW0FVX3lxTE92c1ZMMjRCbDhKNjZ3VUVadElHeWxpQlN6UHlxZl9QeExTUk1wWFBFa2lVNUlWQUw2Y1F3NUotNVJ0M192SXZETlhON0NPVThXN1JlNjQxNEZ2YWc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-26 [理想i6和蔚来ET5T怎么选？王自如聊到这些](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5CWlY4bms1UGtmbGlkZEdYZTZ5Z0wtR3AzMjViSmJOcWJJZ2VlNzY0aE1XMVBCelFqM1pNdHVRNFNvS0xybG5sUnJKWFNFTHdRanhZaXpZSDVXekk?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [BYD Fang Cheng Bao surpasses 700,000 cumulative sales as 2026 volume more than doubles](https://news.google.com/rss/articles/CBMijgFBVV95cUxNQVhwWEl2cVVnSUF2bGdzSldEVmVOYURRSmNaZ3VWcHVTb19zVXBzZU52MkwxekJJemE0M2RYSHl4UmZhZEFpWTFOMU1PT1h6VlM3ZTgxXzFheWVIdTNWdzVjd2VDRE1vaTJDU25NY1dTRjlsc0M3OXFFU1BfRFdnb3NUWEpXUlFJbGh4Uzln?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (312)</summary>

- 📰 2026-12-26 [China introduces broader insurance for “intelligent” vehicles](https://news.google.com/rss/articles/CBMinAFBVV95cUxNa291YllYRUt0aVJrbGRQVWt4YkpxejFvMVdzMU80MXFfSUx1ZU9MclU2U05PbnpWVWhLajZqelFDdkNEb3BZRl9oektNM0R4ZWlqOTJfT3hXdU5lTXByYzMzaTlZcktlOXZoVVFLTjVIMGx6cW13VWdWZXhiRzA3TXFLMHJLdTNnSExrWmN2MjFqR2ptSVl3dmYzX1Q?oc=5) <sub>CarNewsChina.com</sub>
- 📰 2026-12-26 [Nio's semi-solid-state battery supplier WeLion completes nearly $300 million pre-IPO financing](https://news.google.com/rss/articles/CBMidkFVX3lxTE9OMktjREZvdmNqajdQcmZ6ZlNfVElwS2dOalVTOFdJQkhDaVpONlk2TU84UHYxZ1NuaXdPUFJKRFg3Nm9aaXRyU2JmcEVuRHItSklXbHEyaVlSeTE2aFpxWmxSc2ZSV0t5Q1dzNnFKN0ZGUHdmTUE?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-26 [【视频】持续体验华为乾崑智驾ADS5，尚界Z7越用越好用！](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBtd2pxczQtZkphdUc0ZmVvNm93WnczdTBSaDdkaUtiN1c5WmpoSXNFcENzLWxFZVZSTFNEUkwtT2dlMHFzZWZqeHVzOVlESFBOd01Va1Y2cEM5OHc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-26 [深蓝S07华为乾坤智驾26款落地多少钱？限时14.99万起+购车补贴全算清+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTFBBYklXbzlnbEN2MlFxOGdGejdodWhaUjRsbm91ZlJYNm0tclktVHl6RUxNNFRQLXZnakdyLVQ2dUNMRlAwNVFrTVVyblVjUlVTZzhEWmJzRFpQR0luckRLcWNaV0tVejYwN2pHdFNtZUdRZw?oc=5) <sub>新浪网</sub>
- 📰 2026-12-26 [深蓝S09华为乾崑ADS 5 Max接受开元路到锦绣路考验](https://news.google.com/rss/articles/CBMiggFBVV95cUxOWDV0Y3BIV3FKQUNCV2ZraXAyNnY3NlMyUVpXQWpzYV91THIxcUVkNjQ2XzhPNlktd1A1Yk1pWHgtWlJEdk5CMEhLc1ZEYkpCM0JuVWs4WDZXa2NXTUlIVkwyU0wzYm5vQm9xbGZjZ18zZUlPci1TcmJCa1hwTlNQeTlB?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Baidu Apollo</b> (55)</summary>

- 📰 2026-12-25 [Protect wheelchair-accessible black cabs from robotaxi cream skimming](https://news.google.com/rss/articles/CBMimgFBVV95cUxONFJfenBNWjhLbXdHSzhHNXZsem9kZTlNbjRJc3JscXQ4aWp1QlBGQXIyVnFoY3Y3Z2ZGc3VoejhzVDhoVWZWeVVObE9FU05iQ2xtcFY2bE9UZEVHZ3dLSk0zUkZaakNVUlF1NWs5RDhhb1FiRzNaVkhiR0RSa3AweHBsNENTS3luUVRRLXNDbGxBQWZmVVl0cDNn?oc=5) <sub>London TV</sub>
- 📰 2026-12-25 [联想天禧AI接入美团跑腿、萝卜快跑：一句话下单叫车，支付不用跳出App](https://news.google.com/rss/articles/CBMiTEFVX3lxTE1BenFPVlRGVGd2bThqN2ZvRHFpdDBpcEZ2Y1JmYjRRNmo2U1g1MnNMekJLT2ZXOVdneWhSQ1lERlQ4eFQ4U082SmtYcjk?oc=5) <sub>爱范儿</sub>
- 📰 2026-12-24 [小鹏Robotaxi向公众开放，从2022年百度萝卜快跑到2026年小鹏悠游，自动驾驶出行这四年经历了什么](https://news.google.com/rss/articles/CBMiXEFVX3lxTE9zZldiSEVzRFpoTkphS0NGcVkyQ3pJMnBKd3JBaWNsRkFIY1ZqUXpCOXh3LVpOY3hUVmgwdDM2aHF6bVU3aFR3dGtySEZKWXlZZTk1VVV5NlE5Szk4?oc=5) <sub>网通社汽车</sub>
- 📰 2026-12-24 [[Weekend Money] "Looks Like I Won't Have to Take the Wheel": Robotaxis Set to Take CES 2027 by Storm; How Will Hyundai Motor Fare?](https://news.google.com/rss/articles/CBMic0FVX3lxTE80c3FIMDlvQzVyVzY2eGk0U2Z2ZFFuQlFTYmV2dWYtMktVbXJyWjZXVzRIOXBMTHUwYWx0dV9hNmN4Y2pZN0JIamNOcFppYVNXMlgtS3o5TU1vWTUxTmhoWEpUVGZMbnQwczl5aWl2QlJnTVU?oc=5) <sub>아시아경제</sub>
- 📰 2026-12-24 [Claude 3D Builds vs Apollo World: Toy vs Traffic Model](https://news.google.com/rss/articles/CBMicEFVX3lxTE92bUdUTmlXWi1LcXdvYkJ4UXZWeUlJWnI4M2tPUE5hU055c2p5UXpOaFdXa3EySGtENGdiRXFKd0YxbHVHb3ZtRUZGQVJLRTZBQzdQOWkxdjd4NTIyalZDRUwwWElWVzh6a0hUZ2hOR3g?oc=5) <sub>OrcaRouter</sub>

</details>

<details><summary><b>Pony.ai</b> (169)</summary>

- 📰 2026-12-26 [Verne Plans Berlin Robotaxi Tests: 3 Districts, Early 2027](https://news.google.com/rss/articles/CBMingFBVV95cUxPVVlFbXV1WmNDWUJRd2pTLUJYQ2d6VUJBNENFYk9yVEpGSkNJYmZPR2F6QjYyblhVYUgxUUJEMzRXay1NLW42RUExcEdkWFA3UVR4cFdBazQyTVh3UlBMbkNFZTA1aEExOExYdGpMR2VtRzEtTE04TWxMX1N2THdpWGJ1a0ROSkJiZmtCZ1dQdTRFUVNoYzlKbkxiRlJTQQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-26 [Pony AI (PONY) Secures Berlin Robotaxi Launch After Germany Level 4 Permit](https://news.google.com/rss/articles/CBMixAFBVV95cUxNNGtVU2U5RFJoa2xJU1dVT053aTFDaXY5V25NV0dZQ0g2QllBS3U3TE9sUUhYYUNhY0NzN2VoVlZUWWR6ZjN4SndWY0JiaG5lblpRcG9aTDJWbmQ5UURqUzM2bUluODVaVWpBblVPRVpDd0RFWTVuRmo1ajRHOVpPcDNDbmtsd05DVDJWQnQxaUU5c3hDNThUaDJFX2JMOWlSTmVLenQ1N1pIMmZ1Q3pGNXEySmRMYTlZZWEzbGstZVZEcGNy0gHKAUFVX3lxTE9vV1JnOXFyZlpQZzdUMXczNTcta05TRU1qWXA1Tm9PN1pHOXJscWUteWFGMW1aVWRua09CSVdCVlFLdnVuQkNGMS1zaVJxTndUUWhsdTZtNzY4TC1KY21VTk1RS1JBbGhNaEZ5NWdSZUY4WUt6LTU0bzJsV3pOMHJ5dnk5bmtFYjdDNEdTSFZHNDJrN2tOS1RnMnRkckM1c2ptMzNsRHEybnVNLU01UTFLbTQ1TzdBN1pmWGhleVRTS3lRZWEzeG9USXc?oc=5) <sub>Simply Wall St</sub>
- 📰 2026-12-26 [Verne prepares Berlin robotaxi trials with Pony.ai and Uber for early 2027](https://news.google.com/rss/articles/CBMirAFBVV95cUxObW11LUxQWTdWOWdmOUwxZWFfd21YT29xUzJxbFItTVMwTUlTX1g2R2s3eFp2b0ZSbDI5OXpUb0ZBZ0hzVTBYUjVOb1lvMVN5UUh1eXRDMGNVdEc5R003eHYzQTZvRzRPdy1yRUZvdm0tOFhZU1pmMWpaaWpFWXFyQk9xLWlJanllVUc5WWJMb1hLdkZheW8wS2xTUE5RS3JZcmdKcHpyUG5IUVND?oc=5) <sub>Superpower Daily</sub>
- 📰 2026-12-25 [小马智行与Verne拟于2027年初在柏林启动路测](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9xWERSQkx6SVVDTDBJN1BKUFdKOVlmZW10a2laOWdZTmp6Nkg2R0dGQl9LWEZxc0RXczJXRUVQV2pwQWg4aE1aQzNNbnZDVzRHVWhEclJxTXpKRTg?oc=5) <sub>网通社汽车</sub>
- 📰 2026-12-25 [Verne, Pony.ai and Uber Plan Robotaxi Service in Berlin for 2027](https://news.google.com/rss/articles/CBMipgFBVV95cUxQVzl6WXhqVUVyWEdwYUxOSnpJdktvdmNzcGZWOVN5YzhvYXJyNUFpdWRIVmhfeEtMQXRNV2FZZWFlWnB5VTRJTXhkam93U201YWg1RndYaWN1SndySkFUOThFTDF1UUhIWXN4bEcyY2hfV1BTYXJnalh4NWN1a1Z6NXNqZnV6RlByRk5nRnVraXF5Qnp5NmcwTHp5WmNlRWhKdjdWbUdn?oc=5) <sub>Electric Cars Report</sub>

</details>

<details><summary><b>WeRide</b> (169)</summary>

- 📰 2026-12-26 [Lucid sends Elon Musk a 35,000-car message](https://news.google.com/rss/articles/CBMifkFVX3lxTE9fWjdrWk5teGU1SjZoQWR1N3RLUW04c2YwdDNRaEo5REdWUEN6eksycVY3cGlfdEE3cjExVjZLbzFCM1h6Q3V5RDFRUm51bFZKT2ZreVhrUTNaNktaTHhYT05KVWpsRWg5SllnYzJHUUVtdFdNY1RvdlhycG1BZw?oc=5) <sub>Yahoo Finance Singapore</sub>
- 📰 2026-12-26 [日本五年规划2.5万亿日元追赶自动驾驶，政府预计仅投入575亿日元](https://news.google.com/rss/articles/CBMiVEFVX3lxTE5jc3JSUjQ5VjRrdWU5Z3FOQlBIcmpXdnZRWmdxYmF4Ynp3UjFPdm9Id0hkM2QyS3Z0LTBFeXNjTDZNbENWSjAxNi1VSEh1LXgzY0V3eg?oc=5) <sub>虎嗅网</sub>
- 📰 2026-12-26 [百万英才汇南粤 华南理工大学2026“海外学者华园行”活动举行](https://news.google.com/rss/articles/CBMiY0FVX3lxTE53aE5vOTlRVDhrZllQeXJsdGRwNXpnckEyaE1uNzBnVHBROExSVGNjeG9QTUtwZHZPMFp5MFZlTC1sckJjeEtxaGxqZXVJODJyRm5LeUNRSjJnMVJmcFBvSVkyWQ?oc=5) <sub>华南理工大学新闻网</sub>
- 📰 2026-12-26 [【视频】零下6度山路实测，埃安i60冬季续航达成率稳不稳？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9JcWZsQmFNdVZRek91T3RLRFpzajNhZGRXYUJ4VWdrelAwSFZPZF8wUjI1TzMxUGdqb3habTNqYkszTzFiaU5CWUM1Y2pfQ2oxcmpQdUNlb3Y4aXM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-26 [【视频】10万级给到L2辅助驾驶+智能大屏，这台家用纯电够聪明吗？](https://news.google.com/rss/articles/CBMiW0FVX3lxTFByWmtYeV9KQ1dBNnktUmp6YmtEX3Y2SlN4SkhoVV9yczlxUWVCQmU2X0RhTFd3Z2stSEdkZHNFZXExeTE0aVRvRXBQeTNSaExpRnNCTlo0MUZqZEE?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Horizon Robotics</b> (129)</summary>

- 💻 2026-12-24 [HorizonRobotics/IMPolicyHub](https://github.com/HorizonRobotics/IMPolicyHub) <sub>GitHub</sub>
- 📰 2026-12-26 [【视频】搭地平线征程J6M芯片，ID.ERA 5S把城市NOA拉进12万内，确实巴适](https://news.google.com/rss/articles/CBMiW0FVX3lxTE0xNENFRHcyTzMtLWZFN24tWFg0T09VSWg4VzFBY3R0RWJXQUVNRFdMU0J2MlNKd25ZR1g5aGNaSHFBZlY0djd5SEZzV0IzSm5lR3JXQWppT0Fka1E?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-26 [【视频】实测iCAR V27！硬核风味到位，纯方盒子可以重复1000遍！](https://news.google.com/rss/articles/CBMiW0FVX3lxTE84SUUxOGlUVDRPSEpWOFI3TjEycXlLd0MyTEZZZzljVnN0OHhTbHNsRDdGY3I2ZDI0WXRJNlN5M1BsMVRGQjhpT3VPa2hEN1IwNlJkZ09Kel95aEE?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [地平线星空6P量产上车，单车成本省500美元](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1FWi1Wc0VjNl9GNWpLWjczbzdjdDhrMFJ1TGpBVHVYcEpLMGFzLUphOFljeS13ZXZNdFZndzZickdUSkY1TFRlTEdDTFFOdV9FVjFON18yM0NJS0k?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [420TOPS算力，ID. AURA L5智驾芯片的硬指标](https://news.google.com/rss/articles/CBMia0FVX3lxTE9hNWRFY3ZfM293N1lfMTJDbTFVT1hHTFREeVBfMXNlLTNRLWk0UER3VDFtQkluNWhvVE9QM3g2MkF0UmowdGVTZkEtRmxCT0JOLV8yTS01clFFNmxwQllLN0hrdmhYRVZQaVpF?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (33)</summary>

- 📰 2026-12-25 [智驾独角兽元戎启行缩减人员，涉及约400人](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9zZFZ6c1VDaUJUZGJ1aTdndW1fbW5ZNU1oR09PdnFscUp1T3hPZXpUUnIxQXNSVkFDdTZJQmd1Q3dLSmVLUGFGcnFsYklJVi1HZGZxT2gxeGl6WHM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [元戎智驾装车超65万辆，零跑A10仅8.68万](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBlT2VaQWFpMktuX3NILXlXaktLZlFodWpSbFV1a19ERzNVcFJOZ3dLeUxNSXdOU0xEV2Eyb3dzZmRMeFpwTEctYUJndGVTS3lsbVVvMHc5R0VHems?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [30亿融资只是门票，元戎的下一场硬仗在Robotaxi与物理AI](https://news.google.com/rss/articles/CBMiT0FVX3lxTE04emJhNEFVWEJzQWo2VHRHeVJrMU5oLS1vZlR1OTN1cVNCSWk3SFhUVFo5UkJIZmJ2VE1BaUtwN1BTZTNDb210UjEtTElhQ2s?oc=5) <sub>36Kr</sub>
- 📰 2026-12-25 [元戎启行裁员400人，融资7亿美元后缩减](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1ub2VUZTBDblZSQmVEZWVjc29SM0g2a3AwMV9majhWSkJBUC1qRlFJWkZxR2NwWXVucHFpRi1TbGQtQ3RRdVF5aWtUYkxoY3oxM2JFNHNlNjVyM28?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-25 [元戎启行多轮人员调整，含外包约400人受影响，深圳总部约50人](https://news.google.com/rss/articles/CBMiVEFVX3lxTFBDVmFic3RFUzVCaW5zUWxkUkVucmoyY2VFT1lFdGJzQWpfWURwNlFHd1dRR3BqcXZLaUQ2dGdnaXQ1N3k0UHpmR2dzeGpBUGUxVkZXYg?oc=5) <sub>虎嗅网</sub>

</details>

<details><summary><b>Mobileye</b> (18)</summary>

- 📰 2026-12-25 [KIRA wraps up its testing phase with 135,000 autonomous kilometers](https://news.google.com/rss/articles/CBMipwFBVV95cUxOaV9fbnU5WHhEN3hjbTZwMFU2VkltUHA5N290NmJRd1FiR3lrc3ZGNDBXTlFsQmZiN1lyNHprVVJfSEVsQXhsMDhwV2ZQVE5oY2luRXMwWVkxaHo5d3dRQWRIcUJYU280TGliRGgtMW0tWHQ0X181RmJtZ3FUT3JzMm1HSmhzOG5VdVIxY2tSUzlCUjFvUDhkdnhyN0t4bngweUNXcFhhWQ?oc=5) <sub>Foro3D</sub>
- 📰 2026-12-19 [All-New Nio ET5T — Rally Film](https://news.google.com/rss/articles/CBMigwFBVV95cUxOdGxRQ0lRQWtjUkVvVE1OUWVXNEYzLXZ5OHp3SGxNcEZ1Vk5Zb2xBanpISUpqTFhmaHd5SFpRWnJrNTV4a2xOVW9QdjRCMFRHWEgydXEwdTNDSTRJUVF0U3VMckFIc2U3QlpSbzQ0SE02NHcweFJ5a0I3VGZMRXhEc2h1bw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-18 [CRN Exclusive: Intel VP Poulin On Partner Opportunities For AI In The Data Center And Optane's Multibillion-Dollar Potential](https://news.google.com/rss/articles/CBMimgJBVV95cUxPc0lVY3IxUVBBUDZMQVBtM0FLZS1DVlRDSGFfWTRxZXdBd1FzTE4zQS1hZmJEVUlPVWI2Um5zOVN5WFl3Tm5NaWRoVnJ2MFl6TncyRG9UXzRZeEhDMzVleVJFdG5LcGFmMVBkc0ptUHU3YlB1RGxSQ1pXMDdabUh6S2dWaGNDZDZpenFFbEdiNGwwbjFNNXl6NGhJaTY1NjZ2Ukk0WFppN1BvYkdRUFdOTldyemNBcXhZNzJhWjFlbkV6NHZZTlRReGVwOVRJSFNlVHpDcWhhckRtcWlPaGVmRWJjck1vNzFVdXhzSmg5dWQzZHJIOUR0b0V6VmtDTzBoSmc0Z2lPTnhJRXczekx4WXdDT2tRWGFoaEE?oc=5) <sub>crn.com</sub>
- 📰 2026-12-18 [Raiders Quarterback Fernando Mendoza Rides With Waymo](https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZHlra0FielJ6dUdsYUNLNXZhX2JHcEtLTHhMQkNzMjFSVlh1WXhzVEMtRE11UDBzZW1CNzB5MTA4MHc1V2I3Q0xSLWdpM2s4WGJHUzJORVRjdlZIRU5sWV9TZjY1R0lRTzI4Z3RNMzA2eWE2RnROd244dXlheWdhdjRnSEJSTkgwbmlSMVVjT2tITzNjb2RVMGhpMGNudEQ1TlBwOXpseU8?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [Inside The Ride — How a Zoox Robotaxi Sees the World](https://news.google.com/rss/articles/CBMiowFBVV95cUxQelA0MkswUTEtYUMtOUtRZ0pSbjZIcEdUTnZ5bmxMTTluYTFRS3JPZHJ5eTlCcF9hdC1WNDlPZFFlMmlPX1psNDR1UHBGY3FYNTJZVWFweVpQYkFRR0hfYjU4eC1nNWpuZkhmYnlqUWRpQmlBVS1Yd1BkV3pDUGdaX2ZQYklLaE5yMWVfZmprZmtXMldGTnV6Z0hIcmpOa3RBVFlR?oc=5) <sub>eletric-vehicles.com</sub>

</details>

<details><summary><b>Aurora</b> (47)</summary>

- 📰 2026-12-25 [AUR Investigation Notice: Aurora Investors are Notified of](https://news.google.com/rss/articles/CBMitgJBVV95cUxPZzJOTjVaYjJwMmM4MGRxVDRQYlhyTURLWFV3V3hub3YtRllXRDNhaEhwa1VaMGl6VEF3T0hfVHBzWWxlMEJZRlpfMHRfclVLS2JHTFJSV2tVdTVKWkdtTXFPSWM5SklwQ0gtMWtBblhEM01taFplY3FDT2czVGtiQ2ZkS3piVVJjMEQ4UXJRSFJZVmlERE04TWFHNElydTA2UlU3QmpqMnUwRWFJOVRoTzN0UnpoUVZFblV3WUl1Q09pQTR0MFptd09sTVBRNjlpOFJxeUhBY1VUeHd1ZTlQRHNDekw5WVQtZW1rcE80eHpmajB1Nm9WWUt5blYyYUFMaGJ5NlJIaHk1YVl1c2FkUG9naDFOcHl4U3Frc2RReVZJZnBZYTlVRkIwTlRpZ0M5RTRpbjl3?oc=5) <sub>GlobeNewswire</sub>
- 📰 2026-12-25 [Key facts: Aurora reports results; non-binding Charger deal covers potential 500 trucks](https://news.google.com/rss/articles/CBMi4AFBVV95cUxOaGc1QjZHcXFMRXhWYnF6aW1NZ3dBMUJKVlJoa1hJLWVtSWFLTW5NTmJHV1FoWEphakQ1QmlzTVJnaVVuVlMtNlYzbEp4TFFsaHU4S2s3dkNqVVZCdXptbE4ta0pSTUl4UlR3YjgzdFB4YTJSQWhyMkZkRXlLODZsam55R1BjUGVjdXRXREFpbkl1a0hERmlTU3V3LUR2Y2RHdzlwT3ZRNkptd0xwN0RnaUFwUDZRZVROaEM5SnJZNEYya3dCVm8xaVpJekhyR2JUb2UtdnhTQlcxaUU5M0JVSQ?oc=5) <sub>TradingView</sub>
- 📰 2026-12-25 [Is Aurora Innovation (AUR) Trading At A Premium To Book Value?](https://news.google.com/rss/articles/CBMizwFBVV95cUxQYmJRUGdZeml6QWR5N3JSUGdlUnpScGFKY0JBYXhnQ0l0b1FWbVRZN2taTzhaZ2xHalphdEVfN1hzNy1UTDRrOGhrVFdLTGtnZ2h5bHNXNzMtcG1NLXlER2hsTVNWZ2R2QkpXR3dEYlpvbXZoS0Z2Z0dHV0sxbUJBLVY0eFNoOTBfb1ItQXY1YU83T3BzeHRsOVNJcVNHcldhWjJENWJaMzl3Wi1mWTEwWGpoUzdwNGwzaG85UXY2eWVZZm5QUnpzSzc0dm1pT03SAdQBQVVfeXFMTVJ4ZndtWDU1bGhPUW95YjB4c0d0RVhfUWZkTHJCaFVCdzB2UnZrY1E1MTdLSmRSUWVEeC1ocDIxejM3ZGhjQ1RfRDdhbjN3cE9nT0lMamQ0aXV4aFZjMGE5ZFhuR2hFQm41WlF5Uy01bGpieG1HV3U3a1FIbmNDckZIa1htVEJxY2tyU1Z4MnVETndPaVlSd0M5SEFDQ1hCY1NBMEk0bmVvLUR2NXZ2QXVlVFhZNnY4MEZvX1BST0NfT19DQ3N6UkdhUVFQMEhWcFRWSy0?oc=5) <sub>Simply Wall St</sub>
- 📰 2026-12-24 [Santa's new helpers: Robots, AI and autonomous trucks](https://news.google.com/rss/articles/CBMihgFBVV95cUxQOVptdWRZc1R3bVgyV0VMeFlxTHB4MDJsMFFLOEo1aERKb043UThXYVd3VGhxcFlZMGppQ1phR3E1NkVxcDh5aWpGQ2xpc1pPeE5yMEJtWDhhNG1RTFNEYkJSbnVDVWhMZG1ycHhRU2wxOWJtWjdtdGMxbzlVOTdQTTRxMGI1UQ?oc=5) <sub>Axios</sub>
- 📰 2026-12-24 [FedEx and DHL lean on robots and driverless trucks for the holiday rush](https://news.google.com/rss/articles/CBMigAFBVV95cUxQcHBXQjlGSm5JYUNNeG9PY2M1OXNraEFqdHkzeC1GOGZWakpDZm0yTHJBLU50SXFQZG12ZWJXOHJmWW1UUnhCLWxNMU84T3JxQXNFTGY4eDJoVTdPV1E0UWNNX3BoQU9KandZdkJObXpoV0NGSUlhMW45MVBEbWhaUA?oc=5) <sub>Crypto Briefing</sub>

</details>

<details><summary><b>Zoox</b> (115)</summary>

- 📰 2026-12-26 [Robotaxi's Tesla Cybercab and Model Y models in Texas](https://news.google.com/rss/articles/CBMi0AFBVV95cUxOOUU1bkpMdVJzUUhhb2RIUlFPcE8yaU5ST1JIR1NySUJhaS1aTGhkdW5Ra29lVkt6eGRHR28yUy1jN2prU1FsQmpuQ29rWlh4Y0p4T0xXSDlOdGNYRkp4WE9EaVAtdkdseWxCTmRPVjNXWXI1NE1XektIZGZRTjlGRWwzZGV4b0NfVExwRGwyYlQwYU9MSUhjUU5KMzZmbGRyQV9ObVZTQUZ3Mk1oX3U5Z2xqbWdvSzdESmdXX2NLSUdzM2xPWGcyNHJLa0d5d0ZT?oc=5) <sub>The Detroit News</sub>
- 📰 2026-12-25 [These Are Car and Driver's Best Images of 2026,](https://news.google.com/rss/articles/CBMigwFBVV95cUxQVUdRVDB1em9MUXdpRDFvVTlQWDh1VVVHcFV3MEZXQU5zbVlMSXA4S1lJaEprbXQwR3BfM2JyZVRfOXNRZ1Y5VERLUGdzVEJWb05XaERKT0VnY1g4N2lIbXlMVUtaNUlKQTZHcjFFQ0wycXJDNjQ1SGlHeTNpZGQwV19fWQ?oc=5) <sub>Car and Driver</sub>
- 📰 2026-12-25 [SF burglars use self-driving Waymo as getaway car in brazen heist — and it’s not the first time](https://news.google.com/rss/articles/CBMi1gFBVV95cUxPZGh0TnpoVHZDSXpxX0t1cHgtb09RTTB2ODlsRldKM1kyUXJ4SGY4WnY3Wk80cFpRUFdra3ZXd2R5VjctY3NSZVI3Zk9qSjlFc1BXd3RnVFpweHY2QmxSYlkyLWhMWVZMbzJUNFVQNkp3dmc2TE9kMEJlcDYyVXFVNHRTeUU5TWVfQ3JiWU5ndjB3MEhQVkljUjJUTW5pN0xEc0l3Qk5jZ1lnUzc4OUlRRmtsXzNTM0xCV1RDdDRJVzhDb09EaTduZzd1Zk1SdjQ5bENweVZB?oc=5) <sub>New York Post</sub>
- 📰 2026-12-25 [How Waymo Was Upstaged by Tesla Cybercab in 2026](https://news.google.com/rss/articles/CBMiogFBVV95cUxPNXlrVkk4U0d5MzR4cG14QjJkenVVSWxDOWUzdXJqNXhPaVB5Q1pXYzRlY3lqQlJNN1V0YU1hekRfY2FOejZUZDBKeEdzVW55ZWZtMlRkd056dnllTF8tWHZTdWlUeXZoWDliaUVjZVU4U21aYUNFNTV1anlwcTlQT29oWFRvNkZQcG9kb1VaWTRLMUlKWVY4SjZ4RWpyNzhQaEE?oc=5) <sub>Business Insider</sub>
- 📰 2026-12-25 [This Man Tested China's Answer to the Tesla Robotaxi, and It Cost Him Just $1](https://news.google.com/rss/articles/CBMi3gFBVV95cUxQa3hOdnRnQUZIZVFBTXFac0FwWTM4OWQ2WGdESlN4Sl9NNTJ2NXktMnVNeWQ2bUpkZU1kZUZJY0xqTGgtZWdMa3JVaVpGRUI0OE9MbElpYUI5Y3FxY3RYUG1nbG5uOGxXR3JTUnJadXROSWE0RS05LVNHV2RSODhXQ1dVSFlTOGdrM2RpV01QbjVZU0syUUlZSEJMUTVmX285UmFwRnVJR0tCLTFkdzBacklCQjR6T1ZuNFUxZUNsa0txWXRsb3dvNEJxOVVWYzJuOTd3TnZsU1VrV1JUYVE?oc=5) <sub>NewsBreak: Local News & Alerts</sub>

</details>

<details><summary><b>Motional</b> (55)</summary>

- 📰 2026-12-25 [How Waymo Was Upstaged by Tesla Cybercab in 2026](https://news.google.com/rss/articles/CBMiogFBVV95cUxPNXlrVkk4U0d5MzR4cG14QjJkenVVSWxDOWUzdXJqNXhPaVB5Q1pXYzRlY3lqQlJNN1V0YU1hekRfY2FOejZUZDBKeEdzVW55ZWZtMlRkd056dnllTF8tWHZTdWlUeXZoWDliaUVjZVU4U21aYUNFNTV1anlwcTlQT29oWFRvNkZQcG9kb1VaWTRLMUlKWVY4SjZ4RWpyNzhQaEE?oc=5) <sub>Business Insider</sub>
- 📰 2026-12-25 [Atlas Works Without Tumbling, Hyundai Motor's 'CES Rally' Returns](https://news.google.com/rss/articles/CBMiVEFVX3lxTE9UOXFNOUptMU9ROWtNSmU5eV9qMVJRemphdVZ0ekdhaHF4RTlBVElXR3JWeWxZamZQTzBvb1pMRWNXd1Z3Y2xzVEJMUFlCN2xyNW1LVA?oc=5) <sub>뉴스1</sub>
- 📰 2026-12-25 [Tesla’s Cybercab Gains Ground as Waymo Expands Its Robotaxi Fleet and Reach](https://news.google.com/rss/articles/CBMiowFBVV95cUxNVmdsLWo4SVlsWnJJRTl4OXZuVFlSbGlpYVFHM2FSSEQ5OVpCSDZ1RXhtV0R0SUg0TjJkQi03NDQzTDZNT1I1cTlCVzFGX1N5VWZZOEhRQVljUVU4UDd1S0NfYm95bFRTN2ZrRklRWUNBUHprRzFjdm9DTkhBRHZBY0ZjeFRiSS16aGliRGZlSHl6TEJoUWF4OC1sMk1QLWNnX29B?oc=5) <sub>SSBCrack</sub>
- 📰 2026-12-24 [Atlas Meets the Driverless IONIQ 5 Robotaxi: Hyundai Teaser](https://news.google.com/rss/articles/CBMilgFBVV95cUxNbkRERlpFajd4QzZXQUJ2VHNSTkxrNUlNQ29zY1FtcEJCMENEclpld3pWSnJSbDZDN2hlTEJHZWt1bHZObVo2aFREenhGNDFmeEFDdkEyX1J6b0lGenM3WFNWRkNONUF3MVZEUFBPZTdTR3l4RC1IVGhUWWtOb2Z0ZHR2NkZnd3gybTlsMFpNSVpmSjZ2eVE?oc=5) <sub>Korean Car Blog</sub>
- 📰 2026-12-24 [Hyundai Motor Group’s Physical AI: Atlas Meets Motional IONIQ 5 Robotaxi](https://news.google.com/rss/articles/CBMioAFBVV95cUxQbVBMUjU3Ynl6ZkYzTHQ5Q09XTmJwYmFfTUZRaVB6QjJobk9CUmxaazhyNndFZGF3a1ZrRW1ZaExVTnc0YWlXRFpQU0hXLXhHVndPRjRnc0NaUWdUVmdqQ05DOUJDcWM1N3JkS2wyX1B1em5KdFBuNU1VR3ZiXzFTMXlVYkw2NDdDSUxfcW1KWWg5YlR5bHYxUUNJVm5lOHFp?oc=5) <sub>hyundai.com</sub>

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
