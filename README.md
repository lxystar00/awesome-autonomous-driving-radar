# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-22 · 1,431 papers tracked · 48 curated.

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
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (15)
- [3DGS / NeRF Reconstruction & Sensor Sim](#3dgs--nerf-reconstruction--sensor-sim) (4)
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
| [Pocket-SLAM: Rendering-Area-Aware Pruning for Memory-Efficient 3DGS-SLAM](https://arxiv.org/abs/2606.24796)<br><sub>Leshu Li, Jie Peng, Yang Zhao</sub> | ICRA<br>2026-06 | [⭐ 16](https://github.com/UMN-ZhaoLab/Pocket-SLAM) | 3D Gaussian Splatting (3DGS) has garnered significant attention in Simultaneous Localization and Mapping (SLAM) due to its advances in capturing fine-grained geometry features and synthesizing novel views |
| [NIDAR: NIR-Guided Intrinsic Decomposition for Scalable Scene-Agnostic LiDAR Intensity Reconstruction](https://arxiv.org/abs/2609.36878)<br><sub>Junjie Zhang, Jie Yin, Kefei Qian et al.</sub> | IROS 2026<br>2026-09 | [⭐ 25](https://github.com/Zjj587/NIDAR) | LiDAR return intensity provides complementary surface-response cues for robotic perception and state estimation, yet many simulation pipelines omit it or reproduce it using reconstruction methods that require real intens… |
| [MM-TRELLIS: Point-Cloud Guided Multi-Modal 3D Vehicle Generation in Autonomous Driving](https://arxiv.org/abs/2606.24301)<br><sub>Hongli Xiao, Youjian Zhang, Yucai Bai et al.</sub> | ICRA 2026<br>2026-06 | [⭐ 11](https://github.com/HongliXiao/MM-TRELLIS) | Recovering realistic 3D vehicle models from autonomous driving scenes is crucial for synthesizing training data and building simulation environment |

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

<details><summary><b>Waymo</b> (203)</summary>

- 📝 2026-12-17 [Beyond the Crash Test: What Being a "5-Star Safety Organization" Actually Means in Practice](https://waymo.com/blog/2026/12/fia5star/) <sub>official blog</sub>
- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📰 2026-12-22 [Are self-driving cars safe? What the data on Waymo and Tesla FSD show](https://news.google.com/rss/articles/CBMieEFVX3lxTE43by1SanNFaGNqUEtybktpUGF3em01Rl9XZ1JHaE5Hd3ctdzAtWGlqQURYME5WLS01Ul9oTFBRR3RUdDl6UEZtdGxSZ1EwdkdlMEg1WUZaVFUzLThDbV9kNXBOYVdvTVFqYzVtbkV1V1ZDM18wV0lObw?oc=5) <sub>globaloilshock.com</sub>
- 📰 2026-12-22 [Robotaxi Forecast 2035: 1.6 Million Cars excluding Tesla and Waymo](https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBpaXBpdnVpalMtT1gyVlZJWmpidExYektNQ2dkLUdRaFlYOHVPUUpmWjdkVHFUaTVUTU9lTUR5akNsYUM2REh6S2NlLU1Od1N6Q0tCTmJFM2dyT1pmTENHTzNhSC10VU0?oc=5) <sub>AktienCheck.de</sub>
- 📰 2026-12-22 [Self-Driving Cars Are Changing How People Drive Around Them](https://news.google.com/rss/articles/CBMifEFVX3lxTE45YWQtUk1zLUU2NzNUZjFfbmFfLWg3TTJrM0JhOF9lbkwyMUxfNXA0Sm9ZQUQydEpOR0RfZmZBUHA5RzVGNThZZlYtY045b3Z3a3VmWnU0UDhjYk9GMVU2bUVMUHJLck8yVzlaNGpaWE1XQnhtWVJsZHE5SS0?oc=5) <sub>infohub.kz</sub>

</details>

<details><summary><b>Tesla</b> (313)</summary>

- 📰 2026-12-22 [Lawsuit accuses Tesla of marketing, tech failures surrounding autopilot features in a deadly 2025 Monmouth crash](https://news.google.com/rss/articles/CBMi6gFBVV95cUxOVWRiclRBVjMtODdlcFdBeGdwaDBkRlgtLWxYQm1MMUEtSDBYT0hTZGtxZzFKMnF5MVdkQWZ1UklVMVh1T0ZJMXpOMUhFMjNBRHZjd0FOMHo3YTItbHFJZ25RS2RxaEZfMXk2d1dDdHl6ZEJxelJHUkp3Z2hlWjVMbmxOdFVrSlBBaEtUZktCNnN5UWVQUWZFbkJIdFhyeWJYektMOS00STdRZ2I1MUVzOWtMWVhJaDczRWdaZU93b1RmT05FUzY1SlY5MWVqMnV1eER0blRtRmdRUUJyaHFmanRWdlRpd3hXc2c?oc=5) <sub>WQAD</sub>
- 📰 2026-12-22 [Tesla Robotaxi: 16.77M Miles Logged, 17M Unconfirmed](https://news.google.com/rss/articles/CBMimgFBVV95cUxQTEN1Z0h4dGZPdkY2UzYwaExPeWMxWUVWOWVMOGNULWNzc1A0WjNUV3NJOVZrczdPaDRCLTNJcV9EZUJlOE4tWE1tMFJKOGZPZkJzNlhNbHF3QnNId2IwR0dsY0otLVZlSFE1RkllWjBQYndZOHM4cUFnYjNfREZKUmNsVkQwWUQxZFdKc1pPRUs3UXZSYllNVW9R?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-22 [‘Very Good Self Driving:’ Ross Gerber Praises Tesla FSD’s Latest Update, But Says It’s Still ‘Not Fully Self Driving’](https://news.google.com/rss/articles/CBMi9AFBVV95cUxNdTZERURDbFZadDVWNDBLQ2NmQjZYNjU4ckZpb3YyZnlIRE1FSWZ6M0haaGlxX2dLVWcwNC1kdWtmLUZmUktIMU9MSUtfczRvVEJNcEFMZVp6T0ZSVC0wQUFpV3NUeWRFdUJtTVp1MEc3NXJEdlZYZ0lxOTFQSmdwU2lJTFJsOXkyT3U3c1NoZHZWcE1COU5KS0ZEVjlyYzRnQ1o4TmFPRHpVTVFqRUZRa2w2ckxyQTlFeFVjT0p5OE5mX1hfLTNENWpDbEI2WnhfMS1MWm53clRnSlRiU2tFYldCQ1J1TktwNUtaWklCQ3REaFJE?oc=5) <sub>Benzinga</sub>
- 📰 2026-12-22 [tesla-fsd-tad-approval-switzerland](https://news.google.com/rss/articles/CBMiuwFBVV95cUxQZmtkMk1xdV9ET0RUNXRRRE52TlJvR2x1R2xCakZsNk56MG1sa0VkWksxTFlHbm52UmkyblRUQkR6NGFwMmRNRF95RjVlSUdXUV9wOW5YOEVkUFh6ejljY3VPM1NTbEFSNnZEdEdlRDg5QlFZUnQyMkRtc0F6ZDZDY1lYbGpvS1A2REVlcUJTTjhOU1hHOXFieTJrNzl5V2V4QWJOU1lZTWJncGNlME9Rbm9zaFB6NXN4Y0c0?oc=5) <sub>Teslarati</sub>
- 📰 2026-12-22 [Tesla Investor Ross Gerber Upgrades FSD Verdict: ‘Pretty Good’ Becomes ‘Very Good’](https://news.google.com/rss/articles/CBMi2AFBVV95cUxPZU1idEF1Z2d2T3AyU3RXSnBJWjFoRDV5a2RxNEdINUtVc0FzWUVqMkFVd2xlMU5PdHI0Z2tJVHROSVIycTM2MzhOR0lnUHpyS0FlSUItcl96aHcwWFFZT0pSVEhrcTZrS3ZIWERLMEQyQ0RNdUVuZExSWUpRNTFuOWpWR25fNmxjSUViSlFCeEstRHo1UGR1ODBjZDI2Z3FzSzE3RTVhcWd3ME82ZUtQUV9HcDlVdDhqZ1lGV3d3eF92QWRmdFpGODRfZi00VHhESjV2dGFyUmg?oc=5) <sub>Stocktwits</sub>

</details>

<details><summary><b>NVIDIA</b> (224)</summary>

- 💻 2026-12-09 [NVIDIA/halos-safe — NVIDIA Halos SAFE is a safety evaluation framework that accelerates autonomous vehicle validation with simulation-based NCAP, DCAS, and SOTIF test suites.](https://github.com/NVIDIA/halos-safe) <sub>GitHub</sub>
- 📰 2026-12-22 [2 men in thwarted $200 million Nvidia heist tried to foil tailing security detail, authorities say](https://news.google.com/rss/articles/CBMiygFBVV95cUxOa3kwb0hLR1VmYy15Mm5ScnAzMWZWUnlXQWN5UUh4NTF4MnVKQklkRjc2ZWt5bFBlbVFZZWw3NHNzY25udEdHMnFXTUlOR01rUWtFdGZCTzJTSm1ZWEpsVEFYS2Q0aFZDdVVSRW4xVHM2dE91b0F2blVaSkR0bUczMTY0SDRLdXF0TDk1NkxiWlJOY3c0cEJZYU5XZVRlcHo4WDVZUVU5SGZUQ2wxdllNRnh3Q0VmSWpBNG9XdThMZkY5LXdSNnJjYUV3?oc=5) <sub>San Bernardino Sun</sub>
- 📰 2026-12-22 [Disc sales grew 16% in 2026 despite PlayStation plans to remove disc drives.](https://news.google.com/rss/articles/CBMiuAFBVV95cUxOM1JHWHQxT3V2b1JiMjM5c09OeU15cXE2VUQ4dE0wOHlNbWUtQW01XzFadjM0Q1FxZ1FILVBQZ3VSeGh4S2d3MTBuSk1wQkxUei16M2k4V0pMaURMRWF3RG9pZHN6VFBNUndfclQ5c2RrN0FoZTN3YzMyR3lhcm05VEpXcVhrYUNSa1Nicm9hSWJGUTFudVFYOXA4YlYtcHdWdW9XbE9QbFFOZkRrdVZieGwzSVdhMEp0?oc=5) <sub>GameGPU</sub>
- 📰 2026-12-22 [Exclusive-Intel wins major China AI chip commitments as Nvidia falters](https://news.google.com/rss/articles/CBMirwFBVV95cUxNQzJYR0F5RlFCc3NOTnVfS2l3d1lqUHpwNHVqOWdmTmRUR0xUc0JPWUlOeHZqZXZWanNkbVdpdC1fVTBtdzdfR0lGdEJobnlwcEp4MG5zbGw0eVdUTlphM3c3dGRVd2JPdGRYZUZlalBjWUJFSkZwNklEOEx0Nmo0TE11QUlPakZWQWFxV0RSV3pRVGp1blNKSjRia3BzX2wwNGdjSzRVT0lKbWNpM2VZ?oc=5) <sub>93.3 The Drive</sub>
- 📰 2026-12-22 [Nvidia’s Open-Weight AI Push: 3 Facts, 0 Figures](https://news.google.com/rss/articles/CBMimgFBVV95cUxPU0psNnFKdkVLOGRhS21LcnJTNmF3QXMtRTZ5cjI0VnVtMDRhN2dGOTFPZkhZVGZoZ2lRVE5OZ2g0ZFY1NVpTMGlyT3JPYUhpeWZHaWRWVXNtX0RoRndQc0M3Zy1IT0dmUGtBeDU1bkh1cU9QV0c5eERpMnk5aTBuSU1oVVA2Q0paQ3FXeU5XU0luNEtUV3BPb1NR?oc=5) <sub>shattered.io</sub>

</details>

<details><summary><b>Wayve</b> (30)</summary>

- 📰 2026-12-20 [AI can't beat our Knowledge, say London's black cab drivers](https://news.google.com/rss/articles/CBMiS0FVX3lxTE5XTnpudk9FUWhRMVBGVjQySC03M0IzZGJSbGNxR0wwRjJwS2phUTFPSTY5RWNLUzBNVV9oRW1wRDhZaFBZRzZ1WTV5Yw?oc=5) <sub>Bangladesh Sangbad Sangstha (BSS)</sub>
- 📰 2026-12-19 [Inside Wayve’s London robotaxi: how its AI learns from danger](https://news.google.com/rss/articles/CBMikwFBVV95cUxPOVV3T2V1Y2F2alJKSTN4aFBDaV9NcktrMmNFU29HbzhwOERGbS1EdmxyRDdOdVc4LVM1VWZsSFFKczdOU0hUUEFyRDN2VWZ1eUFYVkxaWHdKX3AwRjQ3eDM5aElRdFVFbjhSMHFQWWFmTGZQY1JtTjJScFQ3SEc5OEYySV9IdVlCOGlfS2dFclpVQTA?oc=5) <sub>Periskopi</sub>
- 📰 2026-12-19 [Daily Mail tests self-driving Wayve cab to see how it makes decisions](https://news.google.com/rss/articles/CBMinAFBVV95cUxNZGRzS2Nvb1FCc1p4cm1wUmhxU0lNNUdFekRYcDhCa3NNZDl0MjMyNTk3aEJvaDZ1TVdqY19rRV9McWt2TW5na3MyZS1OYm1sbW9jNE9hb2hsWnlxamV6R0cyaVZtUVFuLTE0RXFHRzV4UlNNN2VkYmZSbVBsaHVkSWh4Wkh5aThubS1oTVF0SGdFX1VTc0oxRTJLQ3Y?oc=5) <sub>Daily Mail</sub>
- 📰 2026-12-18 [All jobs at risk at Scots car company as firm is forced into compulsory liquidation](https://news.google.com/rss/articles/CBMigAFBVV95cUxQYjhyY2RNa2JGWEJYVkl4WVF1eGdjclduNzhVLU1YeHVmZnlHMnA5UHR0SjZKN3hHVHU1QmtoQlhtSnlXcjZLdFp5V2ljSEZLV1B6X3FERVFMdzRpblpHT3hxd1M5Wks4NktNVTdIbTRoemVZSm85ZkpNcmlfaUpLUA?oc=5) <sub>The Scottish Sun</sub>
- 📰 2026-12-18 [Car buyers put cost and safety ahead of latest vehicle technologies, FIA study finds](https://news.google.com/rss/articles/CBMitAFBVV95cUxORWlIdkRzT21Wd0NBUlI2NjQtTV9YSXhRcVNsUk5oWTRvYXAxdEJpanhzSllJdEdpaVRieUxTZ2dfRzZMd0x1OHhycWNYVThqdWNCUmpWNlFVYkp6eVFoRWNfOVU5UzhxQXkxX25qcHhQUVllUFNVbVlaRE14Z245Y054NS1Hak1EYThGTUxYamZwSE5sc1EzakZyOXV3VnZRNkloaGFva2xXcnYzcVU5ZFNaVG8?oc=5) <sub>Zag Daily</sub>

</details>

<details><summary><b>Momenta</b> (191)</summary>

- 📰 2026-12-22 [IONIQ艾尼氪V值得买吗？3个维度说清15万级智驾与底盘真相+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFB2OVJqNm9OZE0xTnNsalhoSnBIQ2x2cmZPX3ZSY0tIRGFMOS01LXc4Y3hFRFVuWW9IcXJTdDU3OTNqanh3MjVQNTA3SmZFcHIwMjcyY1ZuTEFyckY3SXZJ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-22 [传祺E8 PHEV 2026款落地价多少钱？16.84万起购车成本+版本差异全说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFB2UHNsWGdMZ0hwMEVVdnoxOFVkWHFFZ0U0dnMwYkNTN04xM3gwN0V4YlFRREkzX1lqSEdiODJoaEZwMXZBWnJRWUVjWXN5XzZCWUNpTVZXX2s5UmdKVU1J?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-22 [ID.ERA 8X试驾测评怎么样？德系增程底盘是最大记忆点，3个维度说清值不值得买+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE0wNTQwU2x6a2E3YTJyQkZXa3B0emJDVWowSW5RU2czS2JtTnc1SnludWY2ekNiLW1MbkF5M2VxNWtlbEJtZGNER3cta29xNWRHTlUwZHBSSmY0TllERDR0cWh4RUNsUm9iVGFBS3RVXzFpdw?oc=5) <sub>新浪网</sub>
- 📰 2026-12-22 [城市NOA实测排名谁第一？华为、小鹏、Momenta三强数据打架，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1QN1ZFSnV3clhvenBvQnJrMTdxQVkxbktkLVcwOHJGcWxHVlgxVzhGLW0tTlZNaVZZSWx5Yi1vV1g4MFZsYk1leGw5dlpVdC1KRHJIQmFXc0x6bHQxZ3NB?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-22 [大众ID.ERA 8X和9X怎么选？差价6万，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMidEFVX3lxTE5CSHdEOU1JczU2TEVLX01SMzhXc1lRSTBLRk9JU2NJc2lHenVhdEdEMDYyWEtuV3duUDZjMWFhbng3akxwUnQ1WExybW5VUEs2a05Famt5SVRYM1IxaklRb0lhUHVNR25BZ2hCamtvX2UtVU1y?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>XPeng</b> (280)</summary>

- 📰 2026-12-22 [Xpeng officially launched Yoyo L4 robotaxi service in China](https://news.google.com/rss/articles/CBMinAFBVV95cUxNR1pCRzl1NS1KNEdyblc0UkItRzhyWjd4a3BKRlRKWl9zUFZzamRobllNSWd1ZE1ZZlltOXp5WEprdjRZT1ZKRXVZRWRyb3EzenVMSjFqcjlXUWNrLVFoTEVKcVVMQVI5ZmF5Z3dXUGhqYmVsU2VOTzZ4NDVYM0dfMmVhdFY4aU9IRlJLblBXZ2xKbC1zYVRLVWhyZ0U?oc=5) <sub>CarNewsChina.com</sub>
- 📰 2026-12-22 [Xpeng exec hints at major robotaxi commercialization news, vows to 'make big money'](https://news.google.com/rss/articles/CBMikAFBVV95cUxNZmRWNzZqRGo3RnZsempkT1M1c3VNZFJUakV0SEdvbDJxS1pSMkdTcnVxRndPaGIydjE5Xzlod2U4X1hpTlFMcUVlM3g3QnI4ampyeENmQWpSZzRoTEJrdTBmZ0RYRlBWS2pjcGczQm92SUhXRkt4QjU2S3VaU2htNlZXRFpSaVNRdDRsWE82bmg?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-22 [XPENG Opens YOYO Robotaxi Service to the Public in Guangzhou](https://news.google.com/rss/articles/CBMivwFBVV95cUxQV20zczVVbzBWZC1ERjlzbzhZa19RbFp1bWp4UExaQ0cxUlh2c1kwVDY1TUkxYWw2alp5eWxzR2hoTjRaZm1ZQzg0ZXFNQS1za0NaOW5MWE5TX3JnczBtQnFZdlJkdGpaYkRVUWgwUnBRYUtsRFg5YnFZbFpkYlBTekZ1bU55RnlCZ3doVm4yT1FqRlltbW1STVlvUVZJSjgyNGpXZ3FPU0czWnlNLTRJZndpZ1MzRWdFZ1RVLXZXdw?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-22 [Xpeng opens L4 robotaxi service to the public in Guangzhou](https://news.google.com/rss/articles/CBMilgFBVV95cUxQS0Y1LTNyOW1WODNtN21JTkxNMlNXZ19EeGJLejdnRWVTb0hFQl93ZDEycnR3VEloRTJNblhfbnZQT3NrUUd6M2J2enRNcVpQazlYenZMTDZIWUNHOG9TckZ4MS1XRjB5YVZ1VVhueTBkZlVjaXhZZDY5a1EwbExtZXFVQzJIeV9VWUd0WWFxb2ZWcHdOUGc?oc=5) <sub>TechNode</sub>
- 📰 2026-12-22 [XPENG-W Opens Robotaxi Service to Public; Initial Rollout in Parts of Guangzhou's Tianhe and Huangpu Districts](https://news.google.com/rss/articles/CBMi-gFBVV95cUxNd0FPZEM2WUllVXBoel9LWGIxU0RPcVM4Yk5DVGpJNy1TNmF4SWNPVmhOUEpMWUVONGwwcjltUVpkcjk5dUpVUHdtRm13cWhfTG9OUHhZWFFHeC1GX25SQkw0ZXVxQ1o2dUtnb0dQWlpTczNvcWhlX19sTjhFLWM1Z1RFYXdleWp1cXhpQnotWDhwRzBVM2VqeGl0SDBacW1EMU5SWVhCMG1nZGhYYlBRemtjY0Q5aW5FVkxtY2ZYLUxBTVBrZktuUHdKYjZnR3RYWEthN3I1Snh1T2dEQkJ5ZjFuNDFTYzZtWHpMdVExRnhfcU82aHpuZUtn?oc=5) <sub>TradingView</sub>

</details>

<details><summary><b>Li Auto</b> (219)</summary>

- 📰 2026-12-22 [Chinese EV makers seek outside investment and sales for chip businesses](https://news.google.com/rss/articles/CBMiiAFBVV95cUxQbGZzRkxGS0VsdEtmRkYxcWRmbTFaaU1nNkJfTVEwRE52VTJJNE1FT0RSWlhoY3hORF9YWXJ0dkoweVp5S3FOZURqbTJCS1QwVklvbUpJNDNLdEdoRVAxTm9LLV9KRnNjZXg2SFVjMzFwaWpBM2ZwOUlTSUFvdkg0S2ltRmdyTTZs0gGcAUFVX3lxTE5YTmFja2xhZFdzTnVJMHFUVTBkZE9McklIbkJ0Q0NSMy1pS1liR2V3REZfZkZ2bm9JQ0dYU0hiZ2lCOU9NNEFYSjExOFVJZnE0MkpBdkp6cVQ2cFBZT1dKdV9pckRkdUdzQ2NrUGdxMk9UZk1aTjBPZTdrZzk4ZjBxZkJRT2oxdzB1OXh3NXJ1SUNIQnlNY3p1eXRDUg?oc=5) <sub>Chosunbiz</sub>
- 📰 2026-12-22 [Xpeng opens robotaxi service to public, starting with Guangzhou](https://news.google.com/rss/articles/CBMie0FVX3lxTE5sd2ZXNXVhSjQ3b1lZSm1qYk9hTjRqS3BBSnA4cVFxVHZrUzBLVG95S1ZyR0FIVmpraGdKclZpeFd4SlF2NTFwNjZiWUl5eDBKdzBtQnB3aW0zXzRxWkN5azBuVEdUWEg1bmtaVVdYSXE0MDBhWlJHQTdvNA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-22 [IM starts nationwide deliveries of the LS9 2.0 four days after launch](https://news.google.com/rss/articles/CBMipwFBVV95cUxOU2FDUk1iWDdKTEFOOUw2VEhmZ25Hd2NzaEpPTFVKeDNIWDk4Wml2RWdzYUVRcUdIU1Q2TzBsOENNaFdtd3MtcU1YcHNmOXp6QXEzc1NDVDRwZzBLa0VkVmpSSm80UXdGTGVZSkVGdlBkUU96bjJtcFhZZy1mS0hvZnNobF8zdmlDalEwX0ZLLVdOQ2RiWWc0S0xmUFNRUGU1SzhIZ2p0QQ?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-22 [Xpeng exec hints at major robotaxi commercialization news, vows to 'make big money'](https://news.google.com/rss/articles/CBMikAFBVV95cUxNZmRWNzZqRGo3RnZsempkT1M1c3VNZFJUakV0SEdvbDJxS1pSMkdTcnVxRndPaGIydjE5Xzlod2U4X1hpTlFMcUVlM3g3QnI4ampyeENmQWpSZzRoTEJrdTBmZ0RYRlBWS2pjcGczQm92SUhXRkt4QjU2S3VaU2htNlZXRFpSaVNRdDRsWE82bmg?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-22 [【视频】理想汽车理想L6 2025款 Max 智能焕新版原漆](https://news.google.com/rss/articles/CBMia0FVX3lxTFBDZzhFbThRRFRtMGp3aUlMbzAwTER1ZERpUUY3Qzk5dHFRS3l3cDNKZEV0b1h4RnNPa0dwOENacmdSZEYxWDFyM3NDam9Ga2xUejgzZFNrN05TVTJ3YkhreFd6SW5xNmN6azVn?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>NIO</b> (262)</summary>

- 📰 2026-12-22 [Xpeng opens robotaxi service to public, starting with Guangzhou](https://news.google.com/rss/articles/CBMie0FVX3lxTE5sd2ZXNXVhSjQ3b1lZSm1qYk9hTjRqS3BBSnA4cVFxVHZrUzBLVG95S1ZyR0FIVmpraGdKclZpeFd4SlF2NTFwNjZiWUl5eDBKdzBtQnB3aW0zXzRxWkN5azBuVEdUWEg1bmtaVVdYSXE0MDBhWlJHQTdvNA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-22 [CICC: NIO-SW (09866.HK) Launches New ET5T, Steady-state Sales Expected to Reach 10,000-15,000 Units](https://news.google.com/rss/articles/CBMilgFBVV95cUxOT2padU14UmMzbzRQOGJMMWc5RnRMTlV2a2JFUnlhbjF3dTZicDRSX1lQVmdSdGdyMmlRUVJ2cVQ0ak5rMFdqVFR5b05Da3I4Q21BajhqUGRnWDVXVG9fNVUwMXVsRDlDVlRrQlRtUFpRbUNMdDdkMnl0QWxLSXlJMi0xSktNN2UyYnVUVGNRckxCU0M4dFE?oc=5) <sub>AAstocks</sub>
- 📰 2026-12-22 [Chinese EV makers seek outside investment and sales for chip businesses](https://news.google.com/rss/articles/CBMiiAFBVV95cUxQbGZzRkxGS0VsdEtmRkYxcWRmbTFaaU1nNkJfTVEwRE52VTJJNE1FT0RSWlhoY3hORF9YWXJ0dkoweVp5S3FOZURqbTJCS1QwVklvbUpJNDNLdEdoRVAxTm9LLV9KRnNjZXg2SFVjMzFwaWpBM2ZwOUlTSUFvdkg0S2ltRmdyTTZs0gGcAUFVX3lxTE5YTmFja2xhZFdzTnVJMHFUVTBkZE9McklIbkJ0Q0NSMy1pS1liR2V3REZfZkZ2bm9JQ0dYU0hiZ2lCOU9NNEFYSjExOFVJZnE0MkpBdkp6cVQ2cFBZT1dKdV9pckRkdUdzQ2NrUGdxMk9UZk1aTjBPZTdrZzk4ZjBxZkJRT2oxdzB1OXh3NXJ1SUNIQnlNY3p1eXRDUg?oc=5) <sub>Chosunbiz</sub>
- 📰 2026-12-22 [Nio in talks with Wuhan's Optics Valley over components manufacturing base](https://news.google.com/rss/articles/CBMiiAFBVV95cUxQR0hPVzgwUXExd19TVW14S3dXdHVtRDVmT2RZUVpkNnRYSTUyYXk3d000WlVmUnhiMlpYU1JqalpSTldXS0dqa1ZVZ05DY0VDanN5ZlljeFl4U2pjXzRmWmI1aE55VnVJSzd4QmRqZmlvYTFOTEhNSXBrVnNQLVBEOXBpRUdaMDJJ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-22 [Xpeng exec hints at major robotaxi commercialization news, vows to 'make big money'](https://news.google.com/rss/articles/CBMikAFBVV95cUxNZmRWNzZqRGo3RnZsempkT1M1c3VNZFJUakV0SEdvbDJxS1pSMkdTcnVxRndPaGIydjE5Xzlod2U4X1hpTlFMcUVlM3g3QnI4ampyeENmQWpSZzRoTEJrdTBmZ0RYRlBWS2pjcGczQm92SUhXRkt4QjU2S3VaU2htNlZXRFpSaVNRdDRsWE82bmg?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (357)</summary>

- 📰 2026-12-22 ["SAIC to Exit HIMA"? SAIC Again Denies Rumor](https://news.google.com/rss/articles/CBMipgFBVV95cUxPMUtfeUxHcUdTWEJfQWhzZkpCRzI0V2JtVG5pcTZVRTNNd2Nocy1BMG5uNXhXaWE5MGJmSmtIb3BGQnBlU1NVNThVdWdpNDhzN194Qkdib2JoT01OWGJhVG53QUhIeEhrdUNSYnZsUnNTaGN4V2RmOGczUHgwUnBjU0VySDdPRmdLb0laTnhfSjVGS1RMYzVKNnRLWWthYnpOVjZIc0Z3?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-22 [Xpeng opens robotaxi service to public, starting with Guangzhou](https://news.google.com/rss/articles/CBMie0FVX3lxTE5sd2ZXNXVhSjQ3b1lZSm1qYk9hTjRqS3BBSnA4cVFxVHZrUzBLVG95S1ZyR0FIVmpraGdKclZpeFd4SlF2NTFwNjZiWUl5eDBKdzBtQnB3aW0zXzRxWkN5azBuVEdUWEg1bmtaVVdYSXE0MDBhWlJHQTdvNA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-22 [Dongfeng Increases Investment in EPICLAND, Operating Entity's Capital Rises to RMB 5.52 Billion](https://news.google.com/rss/articles/CBMi6gFBVV95cUxPWlNySTBXVXNxT3NEeEpnOHBzbkcyQ2YxUlN5dVBYM2JxbUJneFhTdVlQTTVwcERKYjEwVmZyUVM2TllqQVhXQzUzQURHZ2xxS0UxVzRUU0U3WThvaXc0N1RERXQwUWtacjVFNHJhWjh1WU8tYVRvS2lFeWIwR0RsakxBRVBWSnFlb3Z5MjA4OEItU2t1UGhpU2xoM1JUNXBGbVRiYnFlZjlqaDZETi1iOHBlMFVCelQ2WmxPNEZ6WkpQMGwwazJ2N2dhWWp2a055dUFUZHN4TDNPUmpGWE5Bc3V1THlGRjFKdEE?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-22 [Xpeng exec hints at major robotaxi commercialization news, vows to 'make big money'](https://news.google.com/rss/articles/CBMikAFBVV95cUxNZmRWNzZqRGo3RnZsempkT1M1c3VNZFJUakV0SEdvbDJxS1pSMkdTcnVxRndPaGIydjE5Xzlod2U4X1hpTlFMcUVlM3g3QnI4ampyeENmQWpSZzRoTEJrdTBmZ0RYRlBWS2pjcGczQm92SUhXRkt4QjU2S3VaU2htNlZXRFpSaVNRdDRsWE82bmg?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-22 [Shenzhen Power Supply Bureau OTN Network Synergy](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNajRzdzBiejdJZ2tKcUtvaEZUR3RxS1VZOWJSV1pzLVpoYXFXNjN3WXBxOEtsSjlaTmlkMFhUYlBxWmE3YXdWSmhtZGZYNjN6VGxrWF9mME92TWNTTzFLcnBwNWFCV1RuaVFOSWVYeFE2WTZicHBIaVVkaklHcURmbEFadFNYdE5CVnVEakhPOFJva1FudWV6U2hPVlh0U0NDZU56cTVTa0M3dw?oc=5) <sub>PR Newswire UK</sub>

</details>

<details><summary><b>Baidu Apollo</b> (49)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-22 [Robin Li - Co-founder and CEO, Baidu](https://news.google.com/rss/articles/CBMiQkFVX3lxTE1HNVRIa1pQWWx4MXkzN0pPUUNRSVd4THJuNW0yR0hwX0YtVjdZOFdPVmktSUVPWkptRWFJeHBaTkdhdw?oc=5) <sub>yespress.io</sub>
- 📰 2026-12-22 [Xpeng opens robotaxi service to the public in China ahead of global expansion](https://news.google.com/rss/articles/CBMingFBVV95cUxOcW9nd2F3dUlhQldEcWdmWVkyMUN0VkprbGhvVmxMN0I1VjdZYmMxV1RMcHp6a3pPem1hS1V6X2FjTk10NzRLbTdzamt6UlJkLUp5M0p3dnJnR3ZpXzdpWkE0aXk4Sm9rTUktWmFibzBXRlBBNENhQjJoNmdSQlh0dE1VemxpSzE0cWE0aElWb282VW85WDFtZWx6aFYxQQ?oc=5) <sub>KrASIA</sub>
- 📰 2026-12-22 [Robotaxi Forecast 2035: 1.6 Million Cars excluding Tesla and Waymo](https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBpaXBpdnVpalMtT1gyVlZJWmpidExYektNQ2dkLUdRaFlYOHVPUUpmWjdkVHFUaTVUTU9lTUR5akNsYUM2REh6S2NlLU1Od1N6Q0tCTmJFM2dyT1pmTENHTzNhSC10VU0?oc=5) <sub>AktienCheck.de</sub>
- 📰 2026-12-22 [萝卜快跑迪拜扩至200平方公里，运营延至23点](https://news.google.com/rss/articles/CBMiW0FVX3lxTE10V0JKSmNBMVlvbmlqSUcwZ1JEak5RcEphZUlHRGV1dmxBNnRub0hRbXg0VG5XQWZBWXl5QmtzdXRKcjdKd1lxVVgtcWhuVExSVjVYbXJQRGs5NkU?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Pony.ai</b> (137)</summary>

- 📰 2026-12-22 [Xpeng opens robotaxi service to the public in China ahead of global expansion](https://news.google.com/rss/articles/CBMingFBVV95cUxOcW9nd2F3dUlhQldEcWdmWVkyMUN0VkprbGhvVmxMN0I1VjdZYmMxV1RMcHp6a3pPem1hS1V6X2FjTk10NzRLbTdzamt6UlJkLUp5M0p3dnJnR3ZpXzdpWkE0aXk4Sm9rTUktWmFibzBXRlBBNENhQjJoNmdSQlh0dE1VemxpSzE0cWE0aElWb282VW85WDFtZWx6aFYxQQ?oc=5) <sub>KrASIA</sub>
- 📰 2026-12-22 [XPeng's Robotaxi Service "XPENG YOYO" Begins Carrying Passengers in Guangzhou; 2028 Seen as Potential Industry Break-Even Turning Point](https://news.google.com/rss/articles/CBMidkFVX3lxTE5MUFNuVmhNQmNlQUdXS2EzS2h3Y0duOU9ETHk5bFQ0SVVpUmFMN2NRNk1YRHp6Vk1tU3VEMThfNWg2cWgyVDBPcGJIc2hzSEpxVTMyZHZoVjBLYmFzNXcxQUJKZHdhc0hFZ3l6VHRZMVljZ0ZmNlE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-22 [Tesla Cybercab Crash: 0 Injuries, Texas Review Unconfirmed](https://news.google.com/rss/articles/CBMioAFBVV95cUxQMmRQNWk4VEUyNHRYcnU5M19URE9haG5JNzlVN3h6Qmtybzhsd19PdWdLa3BSYmNJVFJOaHFfLU11dGExMW4zVHNzSHRPenJVbjltT0otakx0TjgwSDdmejJ4RHFwMldIUXRYUlNaYWpvblE0Q0pfMHdTeEFld0tZYW54enZpMk5oRTh2LWFQWi04OWhEMmlvWVYySE8wcnps?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-22 [官宣一年后终落地！小鹏Robotaxi面向公众开放 行业2028年或迎盈亏平衡窗口](https://news.google.com/rss/articles/CBMiSEFVX3lxTE4zRG5uTWEyZGFtVzhsM1VJYXJZOG1pbXFDSjNmZmtnMzlvUWRyTXkxcTU1VXJiUmJ6eFNzR2tDNlVmTVVFVGZSQw?oc=5) <sub>财联社</sub>
- 📰 2026-12-21 [Pony AI & Verne to Expand Fully Driverless Robotaxi Coverage in Zagreb](https://news.google.com/rss/articles/CBMipAFBVV95cUxNOF8tTXJ6Ti1KaER4STBnSGczbU9tQUYtUG1NSTZnUW96ejJGMnVMN1dWT2dxbU1HQ0lTZmlLejNwYzNsWHRaRXp2NUFMSEUweTd1SV9oeHFjRUFMUmZBZWlhU08zWjV6cDFEa3pUcXNOb1laNEFreGFqeGVDVG56S2VVU1JVMTJkYWdsV05LLWgyeEcxc21veDBvcWlfd0JKandmUw?oc=5) <sub>Future Transport-News</sub>

</details>

<details><summary><b>WeRide</b> (161)</summary>

- 📰 2026-12-22 [Xpeng opens robotaxi service to the public in China ahead of global expansion](https://news.google.com/rss/articles/CBMingFBVV95cUxOcW9nd2F3dUlhQldEcWdmWVkyMUN0VkprbGhvVmxMN0I1VjdZYmMxV1RMcHp6a3pPem1hS1V6X2FjTk10NzRLbTdzamt6UlJkLUp5M0p3dnJnR3ZpXzdpWkE0aXk4Sm9rTUktWmFibzBXRlBBNENhQjJoNmdSQlh0dE1VemxpSzE0cWE0aElWb282VW85WDFtZWx6aFYxQQ?oc=5) <sub>KrASIA</sub>
- 📰 2026-12-22 [Robotaxi Forecast 2035: 1.6 Million Cars excluding Tesla and Waymo](https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBpaXBpdnVpalMtT1gyVlZJWmpidExYektNQ2dkLUdRaFlYOHVPUUpmWjdkVHFUaTVUTU9lTUR5akNsYUM2REh6S2NlLU1Od1N6Q0tCTmJFM2dyT1pmTENHTzNhSC10VU0?oc=5) <sub>AktienCheck.de</sub>
- 📰 2026-12-22 [文远知行营收增长88%，单季仍亏3.1亿元，Robotaxi为何难赚钱？](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1BSTdWVWliNUY2ZGpfMzZHMXdzbkROdURSQVFOU2RmcGxVYzlhaUpFalAzVDlVRkcwRWZtZXNuMWxMbEJjd0tVS01qcnN5VjY4VXc?oc=5) <sub>维科号</sub>
- 📰 2026-12-22 [文远知行－W(00800)股价下跌5.069%，现价港币$8.24](https://news.google.com/rss/articles/CBMic0FVX3lxTE5HdkNFZWJkSGVSeUtkT1lSeFh1VExZUEFLRXJyNDJwbmpSbGR3NTY0dm1DS3gtY0t1VlFlV3ZWT1VQdDFTSl94NW5XYnplN2p4TTBLV2RwRG90cFF6NjJkMGkwWGhxcjNicXNjM3BPUG9ncGs?oc=5) <sub>AAstocks</sub>
- 📰 2026-12-22 [埃安AION i60 2027款怎么样？值得买吗？5个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE84M3h5TzE1dFg0RUloa0VWQVg5dmttTWE1ODZvQ3VBSGp3T0M1QnRaLWNwTjBuanZnWE1NNnZXdWdIaGZiS3VvdXpaRG0wTWNtZHJUUlFxUzQxUjRNbDNn?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Horizon Robotics</b> (126)</summary>

- 📰 2026-12-22 [Beyond Horizon: More Than Just Autonomous Driving](https://news.google.com/rss/articles/CBMirwFBVV95cUxOek8xZ2hLQ0MxYy1kUlp5ZlQ2Y3ZobW1JNDBUcktzdGg4elNBNmRMOUdud0cwVUd6dWYwS0R5LWxvcFg5NUxwZldIT0laM3p0MmlJU29VT1F5VW9wdWR5RGhLS1Vpa040a2F3MDJuZ3cwNU9XYmFrcjlNS01xOG1hUjdhVldhNnZlbGdwaGloUUFwZjVJVGtWaVp2ZXo4b2FhdGhCc3N0X1FvTVBiVzFj?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-22 [D-Robotics Sunrise 7 Series to Debut in the First Half of 2027](https://news.google.com/rss/articles/CBMiwgFBVV95cUxOeEdEQzhaeVY4LTJjRl9QYzdKNV9HY24tRHlWajZYT25ZWGRfdjZuWGhZZWtRNlNNZlFwNFFtZy1CQ3lGc05CRnZJZDN0aXFuRkdkdkZlZjlPa1VNSUl4ZGJPZWlydzRGUmlMUEtoR3hrX3RqOEQ4TU5icVJuRm5MNHlLeGpZNlVnRGdfSlpDbDNhVWRqVE51ekl4UHpfNmI0M2RRNV9jMGFST3lzSlphVkttazFmbFlEU3pYXzFlN284QQ?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-22 [TSMC's Roger Luo: N4A expected to be ready by end of 2026](https://news.google.com/rss/articles/CBMiuAFBVV95cUxNTjRsWjdQR1h1N085Y29LdHBUYWtodXpzSjJrcER4RnZGdXR3U0VwZHBzUHlPRm42V1EzSkF0SGRDYzlrZmhwaXZDLXdZM0tDZUlDWkctUFl6bTJQVWVfWGdHVzdVZzFOVm5HNlg0Vk5XRFJJYkhMQ1Z5azY0QTAzS3B3dllvRnBxRm55MXJaT2hVaDVzOTFYSmFSYnRuYkFIbktjUUFBbkV2Rjhvb21CenpvZ0lhb25r?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-22 [地平线拒算力虚标，征程6M配比亚迪吉利哈弗](https://news.google.com/rss/articles/CBMia0FVX3lxTE91b0F5X0pvajJFUkxDbjR2eEFxNXk4XzZkTTBsMVhUbUtEVmppa1ZZc1Q5ZUFtZkVNTGo2S3NiakU1aDVkYmlxQVNBcEdxUWlKU3c1RU5qU3gxWUZickJPdUhqeDFTRlZ3RWE0?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-22 [地平线亮出两张牌：星空6P量产，征程7P铺路L4](https://news.google.com/rss/articles/CBMiW0FVX3lxTFB2cWxaWnNjdDNKdmNDcHhab1Atb3Jac0VDOXp1WnJVRUR1ZU9EVEhtalcwbHplRXRmdVBDSW0xQVBYV2xKcXo3SlNDZlZPejIwM3VwaUpiVk5YNHc?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (30)</summary>

- 📰 2026-12-21 [元戎启行基于量产车打造新一代Robotaxi，在深圳正式启动示范运营](https://news.google.com/rss/articles/CBMiW0FVX3lxTE85Z0VycGRpXzRnQXBiajRSMHhkQTV3QWtUd0hFNlgxNGZkUTVIaWpIMkgxVE9tXy1nbjY1S2dFUU1mUkNjeXhpVEh4RldqWC1lMzA0ZkRJNUZLX00?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-21 [赛力斯代工AIVA ME7今日盲订，主打20万元以上](https://news.google.com/rss/articles/CBMiiAFBVV95cUxQdE5jb1J4NXMxRGNKZGRkQ19jcmpaM3BNTkY1bjBXTDhiY0xNMU9DVXp2WEk5cW5Lb1Z1TjgzSHN2Rk5mZlZTa0hzdU8tSmN3U2dfYTdnMk1hanNiUUxiUjlnUFdjdW1VX0lBa3FNUzY1QVNObG1OeW85ZVVKSlY1TXpSQ3NNZ2Q2?oc=5) <sub>搜狐网</sub>
- 📰 2026-12-21 [AIVA ME7预售25万起，续航超800km，12月底展车到17城](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBBMEhDbzRkQ1NXdDRTU1hGSTFwZkJSUlZST0ZuWlRUWS1OSDdrN1ZfRV9mVG9NWGtsNVVYanVsMjlIZXJWWHYzaGU0NlJiY3lsZlgta1BIRmJ3MmM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-20 [豆包上车，AIVA ME7盲订：叫板YU7和智界RX，底气够不够？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9MQzdzVk1memJMOXZuMHc1eUY1WGh3Q2pLdHFUN2NNbUxCalAzMF9TczA1Um0zMC1wS1F5X0dvNDZvamNxbnl1Si1MQ2UzYUxHVHp0NVptZkJ6VzA?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-19 [赛力斯联手字节：纯血豆包汽车AIVA ME7要来了](https://news.google.com/rss/articles/CBMiT0FVX3lxTE9ELUpUYjJIZzRZRkJ0RXQwVklWb1h1MTMtWW5LeGlib0FmNktQcVpvcGZEeGVHYjQzTW8teE1falAyLVo2ZHVrcXo3OS1vUXM?oc=5) <sub>热点科技</sub>

</details>

<details><summary><b>Mobileye</b> (22)</summary>

- 📰 2026-12-19 [All-New Nio ET5T — Rally Film](https://news.google.com/rss/articles/CBMigwFBVV95cUxOdGxRQ0lRQWtjUkVvVE1OUWVXNEYzLXZ5OHp3SGxNcEZ1Vk5Zb2xBanpISUpqTFhmaHd5SFpRWnJrNTV4a2xOVW9QdjRCMFRHWEgydXEwdTNDSTRJUVF0U3VMckFIc2U3QlpSbzQ0SE02NHcweFJ5a0I3VGZMRXhEc2h1bw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-18 [CRN Exclusive: Intel VP Poulin On Partner Opportunities For AI In The Data Center And Optane's Multibillion-Dollar Potential](https://news.google.com/rss/articles/CBMimgJBVV95cUxPc0lVY3IxUVBBUDZMQVBtM0FLZS1DVlRDSGFfWTRxZXdBd1FzTE4zQS1hZmJEVUlPVWI2Um5zOVN5WFl3Tm5NaWRoVnJ2MFl6TncyRG9UXzRZeEhDMzVleVJFdG5LcGFmMVBkc0ptUHU3YlB1RGxSQ1pXMDdabUh6S2dWaGNDZDZpenFFbEdiNGwwbjFNNXl6NGhJaTY1NjZ2Ukk0WFppN1BvYkdRUFdOTldyemNBcXhZNzJhWjFlbkV6NHZZTlRReGVwOVRJSFNlVHpDcWhhckRtcWlPaGVmRWJjck1vNzFVdXhzSmg5dWQzZHJIOUR0b0V6VmtDTzBoSmc0Z2lPTnhJRXczekx4WXdDT2tRWGFoaEE?oc=5) <sub>crn.com</sub>
- 📰 2026-12-18 [Raiders Quarterback Fernando Mendoza Rides With Waymo](https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZHlra0FielJ6dUdsYUNLNXZhX2JHcEtLTHhMQkNzMjFSVlh1WXhzVEMtRE11UDBzZW1CNzB5MTA4MHc1V2I3Q0xSLWdpM2s4WGJHUzJORVRjdlZIRU5sWV9TZjY1R0lRTzI4Z3RNMzA2eWE2RnROd244dXlheWdhdjRnSEJSTkgwbmlSMVVjT2tITzNjb2RVMGhpMGNudEQ1TlBwOXpseU8?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [Inside The Ride — How a Zoox Robotaxi Sees the World](https://news.google.com/rss/articles/CBMiowFBVV95cUxQelA0MkswUTEtYUMtOUtRZ0pSbjZIcEdUTnZ5bmxMTTluYTFRS3JPZHJ5eTlCcF9hdC1WNDlPZFFlMmlPX1psNDR1UHBGY3FYNTJZVWFweVpQYkFRR0hfYjU4eC1nNWpuZkhmYnlqUWRpQmlBVS1Yd1BkV3pDUGdaX2ZQYklLaE5yMWVfZmprZmtXMldGTnV6Z0hIcmpOa3RBVFlR?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [BYD Seal U DM-i — UK TV Advert](https://news.google.com/rss/articles/CBMihAFBVV95cUxPLUV3QXB3S3lPb1Z5ODFvX3RzT0ExYUg3NFVmV2swam9hLTB0RDhSMEsxQVZZaHZpbjFiWTFubG1JNEtuRFd0NVhTUXd1Sl80QzBOdW1TRUZGeU5JTW5FX1drNU4wajlQbldhWFE1VllDdFltLVJlWF9GWjdFRzFUTU9kdXo?oc=5) <sub>Electric Vehicles</sub>

</details>

<details><summary><b>Aurora</b> (47)</summary>

- 📰 2026-12-21 [Kodiak vs. Aurora: Two Driverless Trucking Companies, Two Very Different $3 Million Quarters](https://news.google.com/rss/articles/CBMicEFVX3lxTE56b19hdHZKZUtPX19WYnNPN21DVGh0Z3d6TmN4empZQmt1MXYwanZqc3F3dFhBeDY1X25WWmdrNjdJTmJNWXNTMWZXVjc1RlpqcVE2QTRfOF9UdFc2X2tfQTlwV0h1Z2p5UFoycC1UZ1c?oc=5) <sub>Securities.io</sub>
- 📰 2026-12-20 [Trucker watches self-driving semis in Texas: 'Where are these people gonna go to work?'](https://news.google.com/rss/articles/CBMilAFBVV95cUxPMFcxaTJBZmRNYkFsYXI1Rms0ZlZWaXNnbFotRDFTVTA4OTlHSC13Mjl1VXZEUTczN1E3bHFnOTA0MkU2VldBTG5XeHBUSFc2Rk1fMDJRZXU3am1TcV9FRFh1c1NodWVtTGh6ZWtweUdYY09YYXlZeldDc2pNdENRdDZ3YXhFX1FaT3hvN0xwNHV1MFNy?oc=5) <sub>The Cool Down</sub>
- 📰 2026-12-20 [Small study in Italy finds plastic in the blood of 84% of heart attack patients](https://news.google.com/rss/articles/CBMijAFBVV95cUxNbld1bVBnZUZUTTBNa042Nmp3TU5TUG5ueFlxR0drRkxNbjc3ZXJEeVNzSUREZ1ExOUxSTFlfY2NtNnRZUzREMWdMd0pjMTFuVnkxMkl4NEdpVlBLWDlITXNuZHZ0VnR5aklKbHA5RWtDaU9VSm8wYVpYQlBaRkdlSXVMNkZMRTRtdG1rUg?oc=5) <sub>The Cool Down</sub>
- 📰 2026-12-20 [Kodiak AI CEO Says Driverless Truck Milestone Took 18 Years of Work](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5uTDdDaldzRU9BMzFBM3E5Ry1tWWJucTR0VmRqNE45ZjhEc3h5TUhvTXhsU2tBM19XQnp0VHNkVkRveUFHc0hvQUY1cjZ0MDdLYTU4N3Rn?oc=5) <sub>www.tokenpost.com</sub>
- 📰 2026-12-18 [Kodiak launches driverless IKEA deliveries with a single truck](https://news.google.com/rss/articles/CBMigwFBVV95cUxNeUlIblZTdm40S0hsVEFTRjRBTnZSbW1HSXFlSkN3R2VPVHhRNTNQYVkwaERHQmtBenI1TWNKZ0d1R2l0b18xdElTcU1lOUxrY3hWZWFpV1VTM25NMmtKM2Vpb1VjU0owN0tnTGRieG05a0dOeEJmV2xNZDlwRU1naWpKOA?oc=5) <sub>The Rundown AI</sub>

</details>

<details><summary><b>Zoox</b> (99)</summary>

- 📰 2026-12-21 [Pony AI & Verne to Expand Fully Driverless Robotaxi Coverage in Zagreb](https://news.google.com/rss/articles/CBMipAFBVV95cUxNOF8tTXJ6Ti1KaER4STBnSGczbU9tQUYtUG1NSTZnUW96ejJGMnVMN1dWT2dxbU1HQ0lTZmlLejNwYzNsWHRaRXp2NUFMSEUweTd1SV9oeHFjRUFMUmZBZWlhU08zWjV6cDFEa3pUcXNOb1laNEFreGFqeGVDVG56S2VVU1JVMTJkYWdsV05LLWgyeEcxc21veDBvcWlfd0JKandmUw?oc=5) <sub>Future Transport-News</sub>
- 📰 2026-12-21 [Zoox Robotaxi Touches Crime Tape at East Austin Death Scene, Raising New AV Alarms](https://news.google.com/rss/articles/CBMisAFBVV95cUxNN05Nel80Vzc4TVdMdzkwM1JlOC1yLXpla0JJVDhTd0dxMkVXbG9ydGppc3JMZkZHMWx4RGZsYmRSWnRLelVJT3dublRfYmZ4Sm9oYW11VExDUGFVX1lQeS1HWGFCSW1xczEzd1QyMDZEWkI2eEoxZXdkYlBORkxEOGYzRjdjd25qc2pWZE9NVDRLamlDaUlmQVlCbjRIUHFZUG1leVd3UW1Jd1dtNGNBRw?oc=5) <sub>Hoodline</sub>
- 📰 2026-12-21 [Could a Texas bill keep driverless cars away from emergencies?](https://news.google.com/rss/articles/CBMiowFBVV95cUxOTGVwMnRoRGhZakItYzBHdGdnT1dRQkd6dlJocEVsQWxVU3NNUWRhdmJNbVpMLU14ci1zb2lxY0F2UG5sT3M5d195SjYxOTJ6U2NNQ0hNTEZvM3Riek5pTGV6NERuX0stYzVTdnA5VEk4WjJmdnBtZDd5aV9LT3BGbUZnRkQ1Zjl0VmZZSjgxa1E5VmprNXhxcHJwZy1kSW9EaVBV0gGoAUFVX3lxTFBybm9CdlRMZ2IyZTIxb3h2S0h2UE8zaU9oWGpZeWREVDhzbmYyQWNscWlrSTVJZDZXQTFjTEVzdGVrMzZ5VEZxV0lOVW1udlZ5OUVqS0tsS2hLVmhkQWM2Tlc3NjFHUUJ4UE1QNWsyRXhrX1NWMWhYMW5RSVhiNkZIMklTSl9jZWxPTDFfRWFRdzN1blU1UGo1QlN3UGtUQmJfNm8wQkowVw?oc=5) <sub>KXAN Austin</sub>
- 📰 2026-12-21 [Tensor World View — How a Tensor Robocar Sees the Road](https://news.google.com/rss/articles/CBMiqAFBVV95cUxORXdROU1FaGNnaml5MFlScldqY3hnbnFUS0RmUy0zREV0U1ZPLVNMcks2TTN3WkRNYlduenZCMExxVFYxYXNacTNJcnRsN3NDQzVuSERReHVDaUI3bGFvWGQtLWpIdkVjdjN5cmdUOUY0RVAtU2xJV1ZSbzVDUW9fM25kcWd1WFFQTlFCR3NfRzBtbzVNWHFqUzVnRk04Q3o5WjRFWlRjRU8?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-20 [VIDEO: Zoox AV appears to drive into East Austin police scene](https://news.google.com/rss/articles/CBMiogFBVV95cUxPMi1sRGlMLWhLWkVQRnRkTmtzb0FrLUtlUkxXOWFrRUtoenp5UU5MUWpRd0NwT3U0YURaaWVvNHZ5QXJCOThKbnQ1VFYzUDRaOFZ1WG9NMjg3VkZuRHp2QWZTWmpVRWdwdjJvbUw4Q2lXQ3d2ay1KZE1uX0xybk1uamh2S3QzQUo4ZHVfbWJ4cE8zRzdzUDVRdWRkUEVlMlREZ0HSAacBQVVfeXFMTnA2blM0VUxQNEFYUUlsUHhKd3BYRWRKMmNwTW0tc2I0ZFhOTmlwMVBEVW9LTWsxajlvOUNoTzE4UVlDY3oxUElUSmloeWl3dXhQOUZlNjM5NUY5aWdILTVWNkhjWTAyTGlOdDNISlROV2pYdGtYc2lQUkt1Q3BoUVdjWUl5LXI5b2hycVNLZ0ltQWdITjRhRDdiUFA2S0hZMm1UeE5vLU0?oc=5) <sub>KXAN Austin</sub>

</details>

<details><summary><b>Motional</b> (47)</summary>

- 📰 2026-12-21 [Pony.ai Robotaxi Goes Driverless in Zagreb on 100+ km](https://news.google.com/rss/articles/CBMinwFBVV95cUxPcnhRMWRZdjluMkljYldHb3g4VVpYQTgxdVBIejBvMUQ0ZG9EOVJCaG1YTHZCZXkwS3F0bno2WXd2Rm1rcjE4RDRQSU80VENlRmM2OWdjSlhvUmxhRnhLaU5ub1NWYkY0Q3BKRHZrWjZRb1JZRG92QlZWSFREaHF4UHlnem53LThXNTFDUnhVektVUmdqM3JJUXlSeDQyTW8?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-21 ['Tesla Is a Granny Shot,' Says Tom Lee. TSLA Is Up 14% in a Week as Elon Musk Says Used Tesla Prices Are 'Rising Fast'](https://news.google.com/rss/articles/CBMi6wFBVV95cUxPSVdvWmNsTWdGTUF4S1VrR3dCRE52aVVwQ3o5SkdPX0RIRzFfMEp2YjhSSVB3SjJfTnhQV1B5UjI2cXFlajluS01pQjQyeVh4WDJLaWZUazR0MlZJbWFtN3hPalJkS3BvWlhycXd0bDdnbzl3dGw5b2hYMkVkamR1OWgtN1lIMkJSbV9SNWl1UXIwc1hJMmJwRmVPZUV1blprZDhVR3EzYklVZk1UNnpSRU51WkZ4UWw1ZW44N2w1RGUzcTBSWVctZGlqYzBjaTNlMVFCdGUxNExSVnhXV1pjaW9udVM3V1dOLWJJ?oc=5) <sub>24/7 Wall St.</sub>
- 📰 2026-12-21 [WeRide Starts Right-Hand-Drive Robotaxi GXR Production](https://news.google.com/rss/articles/CBMihAFBVV95cUxOWGs1RVlsUTM3eGFVaDhHWWtmUnNEUFY3YnMyc3VVbmhmVGxGY0dFN1lfZkM2ME14blN3U2xJbkpoWjUzQm1RN0ZWSm1MbWEyRVBYb1k2ZF9RZUdEMF9qemE5VjJMNnRzZ2FBZXdFZDB0LU1aRHFrY2RzVGFwdVRfUEtTdDE?oc=5) <sub>TechnoSports Media Group</sub>
- 📰 2026-12-18 [Beyond the Lab \| Hallym University Sacred Heart Hospital Medication Delivery Robot PoC](https://news.google.com/rss/articles/CBMivwFBVV95cUxQQ19OWFhVU1l2eTZCV2RYNHlmQW1IQ2dhLU1OZ0lHa1Z1NDhqenhJeE14RWRoaElDdmpyejRuTDJOT0tQbmtGSzQ1YVBDdnpsbUR6VE1uOFFNOVhQa1N1TXNjUFFtcHB1ZWFUUC11TmtZM0xva01WNG5fenQwQWQwVGliajItZkMtMy1aTkt3WWhuOWM1LW0tYmxhY1dMN0VlcG8tWU5zU1RST1JtX0o1aDdXckFNYU5fTVhHSm5mUQ?oc=5) <sub>Hyundai Motor Group</sub>
- 📰 2026-12-18 [Verne and Pony.ai Expand Driverless Robotaxi Fleet in Zagreb](https://news.google.com/rss/articles/CBMitAFBVV95cUxOZXFtUmJteXVnczNkYlBqNUJxQjFlMG42cjRwOE9LU0R3aktxU1UyYmFOc05OcFRHTXlWSEpnQ2U5dFVrWFBta29CODB2cVNCdzU2SnlqZzhRT3NnZFBlUGVoNkctMTNqMENoaWJwVkp3WGNGeTZCNFJJam5lLUNXR0lIRDlMMnlWdVVyM2tvRTRURklNOGpIZE8wV3pPMlc2X2NyVmp0Y3phbEpocVRIMW5BLUo?oc=5) <sub>eletric-vehicles.com</sub>

</details>

<details><summary><b>comma.ai</b> (22)</summary>

- 📝 2026-12-15 [openpilot 1.0](https://blog.comma.ai/1.0release/) <sub>official blog</sub>
- 📝 2026-12-15 [openpilot 1.0: Model Card](https://blog.comma.ai/1.0release-model-card/) <sub>official blog</sub>
- 📰 2026-12-19 [Kris Kringle LIVE, Season Finale, The Business of Christmas｜TBPN](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5Sd3k5SEVZbVpWMlp5dFpjclpsVzlZODdRWVB0eTUzWVhmNlU0MEhfWk1zS1J0NUZmLVh6d2p1U0pNUnlHdWMyVmdDMVp1NGEzS3BQWnlvTllNejl6bm9F?oc=5) <sub>finance.biggo.com</sub>
- 📰 2026-12-18 [Founders Fund’s Delian Asparouhov says 2027 will be the year AI leaves software for the factory floor](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9kM1phT2w2WTIxZ1I1dk02dFgyc0ZNcVE3SzVYQ2l2bnFqckxNRnVhOXloNjc2YnhHYWpuR3ExemxYMEdtSl9RUDB2X1F5YllfMFlSd0ZiWTBLejg?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-17 [Physical Intelligence releases π1, a robot model that handles tasks 10 times longer than its last one](https://news.google.com/rss/articles/CBMipwFBVV95cUxOSFIwN1k2RFRCbEtlaktwdi1kS29xQ3lWbENVaTZvVF9BMlNBalJneVpwSmg0VjRIbmxMeFlCcjlOQzhGeUVnM2VwUUM1a3JkMUdaWjRNZHhYaU9Da0hlSDZha1hxb3JHT0V2amRUbGw3RFNBN2cwbVRMTmdjeVRsX3ZmM3JrWXd6X0RNc3NTNlZNMFZhNlhoakZVZjlEcGpQdkZRRmliWQ?oc=5) <sub>OpenTools</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
