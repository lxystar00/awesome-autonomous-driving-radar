# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-17 · 1,403 papers tracked · 50 curated.

**Selection rule.** A paper is listed only if it (1) is primarily about autonomous driving,
(2) has public code, and (3) shows at least one strong signal: accepted at a top venue
(CVPR / ICCV / ECCV / NeurIPS / ICLR / ICML / CoRL / RSS / TPAMI, or ICRA / IROS / AAAI / RA-L),
≥200 GitHub stars, ≥3 citations / month, or a well-known lab with traction. Papers are then ranked by a
composite score (venue, stars, citation velocity, LLM rubric for novelty / rigor / impact, SOTA claims)
with a per-topic cap. See [`scripts/rank.py`](scripts/rank.py).

📅 [Daily digests](daily/) · 🗓️ [Weekly digests](weekly/) · 📦 [Raw data](data/)

## Contents

- [VLA / VLM for Driving](#vla--vlm-for-driving) (14)
- [World Models & Generative Simulation](#world-models--generative-simulation) (5)
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (16)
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
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 53](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 1 | [⭐ 6](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA](https://arxiv.org/abs/2612.04922)<br><sub>Canyu Chen, Yuguang Yang, Jianing Pang et al.</sub> | NeurIPS 2026<br>2026-12 | [⭐ 2](https://github.com/Mashiroln/Coarse2Refine) | Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 5 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 16 | [⭐ 434](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 35](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 53 | [⭐ 591](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 455](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 7 | [⭐ 33](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
| [FrozenDrive: Zero-Shot Text-Guided Driving Scene Generation and Data Augmentation with Parameter-Free Frozen Diffusion Model](https://arxiv.org/abs/2606.20110)<br><sub>Yuhwan Jeong, Hyeonseong Kim, Daehyun We et al.</sub> | ECCV 2026<br>2026-06<br>📑 2 | [⭐ 10](https://github.com/daehyunwe/FrozenDrive) | Synthetic data for autonomous driving is surging, powered by diffusion models that promise scalable scene generation |
| [MESSENGER: Memory-Enhanced Sequential Scene Flow Estimation via Autoregressive Next-Frame Forecasting](https://arxiv.org/abs/2610.10759)<br><sub>Jiuming Liu, Jianing Li, Mengmeng Liu et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 0](https://github.com/liujiuming123/Messenger) | Scene flow can capture low-level 3D motion displacements in dynamic scenarios |
| [ASTAD: Asymmetric Style Transfer for Synthetic-to-Real Adaptation in Autonomous Driving](https://arxiv.org/abs/2606.29286)<br><sub>Dingyi Yao, Xinqi Zhang, Lihui Peng et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 2](https://github.com/Dingyi-Yao/ASTAD) | Synthetic data mitigates the data scarcity problem in autonomous driving perception |
| [DriveCache: Action-Aware Cache for Efficient Driving World Model Inference](https://arxiv.org/abs/2608.16354)<br><sub>Jianchun Yang, Jian Liang, Xianda Guo et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 1](https://github.com/Florian-yang/DriveCache) | Driving video generation models support autonomous-driving development by predicting controllable future scenes for simulation, planning evaluation, and offline data generation |

## End-to-End Driving & Planning

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [UNIVERSE: Unified Video Action Models for Autonomous Driving with Flexible Mask-Modulated Modality Generation](https://arxiv.org/abs/2607.05133)<br><sub>Mengmeng Liu, Diankun Zhang, Jiuming Liu et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 23 | [⭐ 6](https://github.com/xiaomi-mlab/UNIVERSE) | World Action Models (WAMs) can improve action generalization in autonomous driving by learning scene dynamics through dense future-video supervision |
| [MOJITO: Modal Joint Learning for Unified End-to-End Autonomous Driving](https://arxiv.org/abs/2607.23511)<br><sub>Zhijing Cheng, Xuancheng Zhang, Donglin Di et al.</sub> | ECCV 2026<br>2026-07<br>📑 1 | [⭐ 32](https://github.com/mumucc01/MOJITO) | End-to-end autonomous driving systems commonly follow a cascaded two-stage pipeline where a perception stage compresses multi-modal sensor inputs into a compact context and a downstream planner predicts trajectories cond… |
| [DreamStream: Towards Policy-Oriented Generative Simulation for End-to-End Driving](https://arxiv.org/abs/2609.26792)<br><sub>Ziyang Leng, Sicheng Mo, Seth Z. Zhao et al.</sub> | CoRL 2026<br>2026-09<br>📑 3 | [⭐ 18](https://github.com/VAIL-UCLA/DreamStream) | Faithfully evaluating end-to-end driving policies in simulation requires observations that are not merely photo-realistic, but preserve the scene features a policy relies on to make decisions |
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 9](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 33](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 18 | [⭐ 156](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 41 | [⭐ 221](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting](https://arxiv.org/abs/2608.22449)<br><sub>Wen Wang, Ruibing Hou, Hong Chang et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 3](https://github.com/wangwen-banban/EMPIRE) | Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [SUV: Future Scene Understanding as Video Generation for End-to-End Driving](https://arxiv.org/abs/2608.03084)<br><sub>Yibo Yuan, Jiacheng Fu, Jiangtong Zhu et al.</sub> | arXiv<br>2026-08<br>📑 15 | [⭐ 34](https://github.com/ASH-2046/SUV) | End-to-end driving requires a coherent understanding of future scenes, yet existing methods model these scenes using task-specific heads and output formats, with limited scalability |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 2 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 17 | [⭐ 93](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 8 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
| [OSWAM: An Effective World Action Model with One-Step Action Generation](https://arxiv.org/abs/2610.35850)<br><sub>Guowen Zhang, Liyi Chen, Xu Hu et al.</sub> | arXiv<br>2026-10<br>📑 7 | [⭐ 27](https://github.com/PolyU-VCLab/OSWAM) | Direct-policy World Action Models (WAM) have demonstrated the benefits of decoupling action generation from explicit future visual prediction for efficient inference in autonomous driving and embodied control |
| [ContinualDrive: A Deployment-Anchored, Multi-Axis Benchmark for Continual Updates of Learned Driving Planners](https://arxiv.org/abs/2611.32529)<br><sub>Zirui Li, Zhiqi Mao, Yangang Ren et al.</sub> | arXiv<br>2026-11<br>📑 3 | [⭐ 2](https://github.com/continualdrive/benchmark) | Learned driving planners keep being updated after deployment as new logs arrive, yet continual learning evaluations rarely ask whether an update improves on the deployed model, and their verdicts rest on unstated evaluat… |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 247](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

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
| [DRS-VPT: Directly Relocalizing in a Scan with Vision Point Transformers](https://arxiv.org/abs/2609.12557)<br><sub>Lanke Frank Tarimo Fu, Maurice Fallon</sub> | ECCV 2026<br>2026-09 | [⭐ 36](https://github.com/ori-drs/drs-vpt) | We present DRS-VPT, a feed-forward transformer architecture for foundational image-to-scan registration |
| [PointLAM: Local Attentive Mamba for Efficient Point-based 3D Object Detection](https://arxiv.org/abs/2609.21780)<br><sub>Xuanming Shang, Weijia Zhang, Chao Ma</sub> | ECCV 2026<br>2026-09 | [⭐ 6](https://github.com/XuanmingShang/PointLAM) | 3D object detection from LiDAR point clouds faces a fundamental dilemma: voxel-based methods achieve efficiency at the cost of geometric quantization, while point-based methods preserve fidelity but suffer from prohibiti… |
| [PriorMaskMap: Robust Online Vectorized Map Construction with Biased Priors](https://arxiv.org/abs/2610.39283)<br><sub>Haoming Xu, Wei Li, Yu Hu</sub> | ECCV 2026<br>2026-10 | [⭐ 2](https://github.com/healenrens/PriorMaskMap) | Online vectorized map construction provides autonomous vehicles with essential, real-time semantic and geometric scene understanding |
| [PRISM: Prompt-Queried Rotation-Equivariant Representations for Outdoor Point Cloud Registration under Large Rotations](https://arxiv.org/abs/2612.11085)<br><sub>Guohao Peng, Yichen Zhou, Heshan Li et al.</sub> | AAAI 2027<br>2026-12 | [⭐ 4](https://github.com/Ea510chan/PRISM) | Large-rotation outdoor point cloud registration is a critical yet challenging problem for autonomous driving, long-term localization, loop closure, and large-scale mapping, where LiDAR scans may be captured from substant… |
| [LExUS: LiDAR Outlier Exposure for 3D Unknown Segmentation in Autonomous Driving](https://arxiv.org/abs/2612.07716)<br><sub>Alessandro Marinai, Shyam Nandan Rai, Carlo Masone et al.</sub> | RA-L 2026<br>2026-12 | [⭐ 6](https://github.com/vandal-lab/LExUS) | LiDAR panoptic segmentation for driving scenes is challenged by the presence of instances of unknown classes |
| [TFTrack: A Template-Free Framework for Efficient 3D Point Cloud Tracking](https://arxiv.org/abs/2609.07738)<br><sub>Zhaofeng Hu, Sifan Zhou, Jiahao Nie et al.</sub> | RA-L 2026<br>2026-09<br>📑 2 | [⭐ 1](https://github.com/tftrack-anonymous/TFTrack) | LiDAR-based 3D Single Object Tracking (3D SOT) is critical for robotic perception and navigation and aims to localize dynamic objects across frames in sparse point clouds |
| [Vernata: Self-Supervised Learning of LiDAR Point Representations](https://arxiv.org/abs/2608.06919)<br><sub>Oliver Lemke, Alexander Liniger, Abel Gawel et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 24](https://github.com/rai-opensource/vernata) | LiDAR serves as a primary sensing modality for robots operating in outdoor environments |
| [X-MOS: A Heterogeneous Cross-LiDAR Generalization Framework for Moving Object Segmentation](https://arxiv.org/abs/2612.10540)<br><sub>Minjae Lee, Ilhwan Ha, Sang-Min Choi et al.</sub> | ICRA<br>2026-12 | [⭐ 2](https://github.com/MinChoi0129/X-MOS) | Moving object segmentation (MOS) is foundational for autonomous vehicle safety |

## Motion Prediction & Behavior Modeling

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Flow-ERD: Agent-type Aware Flow Matching With Entropy-Regularized Distillation for Diverse Traffic Simulation](https://arxiv.org/abs/2607.06957)<br><sub>Seulbin Hwang, Kiyoung Om, Dae Jung Kim et al.</sub> | RA-L<br>2026-07 | [⭐ 0](https://github.com/seulbinHwang/flow-erd-project-page) | Realistic and diverse traffic simulation is essential to autonomous driving development |

## Safety, Robustness & Evaluation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [CCFM: Collision-Constrained Flow Matching for Safety-Critical Scenario Generation](https://arxiv.org/abs/2607.04451)<br><sub>Ke Li, Kaidi Liang, Yuxin Ding et al.</sub> | ECCV 2026<br>2026-07<br>📑 4 | [⭐ 5](https://github.com/KELISBU/CCFM) | Evaluation of autonomous vehicle (AV) planners in safety-critical closed-loop simulation is essential for real-world deployment |

## 🏢 Industry Tracker

Latest 14 days of news, official blog posts and new open-source repos from tracked companies. Full daily feed in [`daily/`](daily/).

<details><summary><b>Waymo</b> (223)</summary>

- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📰 2026-12-16 [U.S. Waymo Has Logged 400 Million Kilometers of Data... Korea’s Self-Driving Sector Is Stuck in Sangam-dong](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9EX3hqMHZZNjVPWHRkZHFiY2M3V2pYdURzdk12R2tRR1N6ajVlQ3l4ZGYzcU8wYWpmdXE0Z3haQXJnWmRFUE0wR1QxWkdaNVotLTJv?oc=5) <sub>매일경제</sub>
- 📰 2026-12-16 [Alphabet could buy Uber to secure robotaxi future, argues Reuters](https://news.google.com/rss/articles/CBMiugFBVV95cUxOUENwMlM0RHk4NC1COVJBYUMtLUUyZlAwdkhURXJhUWs5aXk5bHlvMGFPMWgzLVE2UWtJZUZHUjFaNERKeFRubUpZT2VvN0FfZnR6bXRNd1BzMFBZclJQNU53V0JFTy1UOXU5TGxoTDA0Z0FId3ZMWHQwTTJfSWc2ekhfMVZMZDBmdl9HdXF0ZXo4NVRhNUR2cF80am9GeVBPRl9sWlFoOXNsNEdGSi1Fd0I2aTA2dVF3U0E?oc=5) <sub>scanx.trade</sub>
- 📰 2026-12-16 [Neolix Deploys Autonomous Fleet Nine Times Waymo's Size, Gears Up for Hong Kong IPO Next Year](https://news.google.com/rss/articles/CBMiXkFVX3lxTE43b3NFRlpPcUNVclIyM3dZcUZXVlA0MjdUT25JUXNqTzEtSXFzTElqeFZubzZqaUhtSUxtUnZHMGpMOENtRzhiY3JMNkE2anNLdkdjampadkNFXzdtVVE?oc=5) <sub>뉴스톱</sub>
- 📰 2026-12-16 [Google ya podría tener su fábrica de coches autónomos](https://news.google.com/rss/articles/CBMilAFBVV95cUxOR0pKVkJWOUc0OTgxQVUtdnJVNl90bUdqOWZuQzVPaW41N0V1N0F3U044UGtudExudFJUdklqQmZWUk8wMllFUWpfR0FYYzZjaWJVNHBQU1FueENYUWQ3Vm91bXVpVUxlcTh4RGFDN2p1a2xQa0FaWkIzYVA3eDdUQV9OYmhERUpyWk56VmJ6WEVUT0h0?oc=5) <sub>Highmotor</sub>

</details>

<details><summary><b>Tesla</b> (354)</summary>

- 📰 2026-12-17 [How Much Will Tesla FSD Approval Increase Tesla Sales In Europe?](https://news.google.com/rss/articles/CBMiowFBVV95cUxOTjBGZExoUVhYa2k1TWR4eTl1SXQ1eGYtVkZFSnFLQzdBRmZJc3pUUFNHRU9fWVIwbXR0bnpyeVMtcDg0T0k5TlA5eDdFSENzZGZDYXNyVVY5ZTl6LTR4Y0xZeEdJU0Z2ZjktOHJjenljZWVMRVJIcGRraXVOLXZzRDZBYlFBQmFRS2VjTTRWVE5xbEpwckNMTUlucDRHWDQta2dj?oc=5) <sub>CleanTechnica</sub>
- 📰 2026-12-17 [Tesla secures permits for nearly 88K-square-foot Robotaxi hub in Orlando](https://news.google.com/rss/articles/CBMifEFVX3lxTE4td0Z5UFR3T21VT2NLNU1INGtabjFTNDBHdmpWb3ZlaG5kYnN3WlFWcnNaa0tJd3k3MVdha2pxTGVwSVdKVDViSTBHWXItUzd1Vmp4TE1UU1pDaGFFQXRlSUNLLWdUNVFvNFd5aWZzWXpWZmVudDRkVXZNMmU?oc=5) <sub>WESH</sub>
- 📰 2026-12-17 [Tesla FSD v15.1.2: Still Supervised, 0 Proof Yet](https://news.google.com/rss/articles/CBMinAFBVV95cUxNRENaNUlEMjdJZkhiRnd5aVZSWTFxN0xQZXJPazVoS0NLUmpKYngtWUFXS2ZUS2Y4RTNTb1ZDUmRoel80WTMyTm9tTEpYVXZyUEtfSU1OYmtYa2NsanNpWUNxX3FZRTVESzJtcFBWWjlXUUdQUm0wMGxqbWV2c2loVHJDckQzZ3lJVFV5MkNFcVpGVm9Kek5JdDhMdXQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-17 [Korea delays FSD review for Chinese-made Teslas](https://news.google.com/rss/articles/CBMioAFBVV95cUxPLThCRU1rT0dYd0VwMkF0Nk1YWW1vVE1fcWhzZ0czQXFieWNFbjdsYWZJRVhYV1dibE5vRkFudmJOSDhRTzVLWEVNNWlYQzd6Vm5fYWtGTHBWZ01famRfYmhBSndyMElVTDB6Z0ZfSDRrNGJma1VtcDBFSmxTY1NaZUplQTVHS0NJd2c0WmZuZHU4Q1NpVFpvQlRaczBZUXNK?oc=5) <sub>Korea JoongAng Daily</sub>
- 📰 2026-12-17 [Tesla Halts Round Rock Robotaxi 2 Weeks After Expansion](https://news.google.com/rss/articles/CBMimAFBVV95cUxQV1dqYTRLYXV0NjBEV0FZdHlncmRUYUljR3NzdEdmUDlqOGNXVkFUNnhOa1lYYUFySE1vUFVvYkpBc0M1R0JYU0hjby1jYUNQUEJzMGFqMEJodGNQREV4RmVHU3d0TUw2UHBmY3JOdks1RnVmcndmLVp0ekhxeXlFMjgwRlV6WUNFV09HWVNOU25zdE9Va1BNQg?oc=5) <sub>shattered.io</sub>

</details>

<details><summary><b>NVIDIA</b> (237)</summary>

- 💻 2026-12-09 [NVIDIA/halos-safe — NVIDIA Halos SAFE is a safety evaluation framework that accelerates autonomous vehicle validation with simulation-based NCAP, DCAS, and SOTIF test suites.](https://github.com/NVIDIA/halos-safe) <sub>GitHub</sub>
- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 📰 2026-12-17 [HERE Technologies and NVIDIA Expand Automated Driving Collaboration](https://news.google.com/rss/articles/CBMiqAFBVV95cUxOaUd5VFY3VVM3UnRwN1d6Y3RodzdhX0xqZEwydk1JaU9zV1RoSHJjNV9rMlFpMldyX0FLb3pXZ0l0XzBfSlpVSVcxSGtISUZKbDhZMEVpeXZNaUl0MERHaUI2NGZ3OHRwcW90NkJwNEFDaTRhOGZSeWtZaE9CTVRhdllaY09YSEZvX0d6VjA0QTMyQlllaUZybmREYk1QZUlpY2RHZUVzOELSAbABQVVfeXFMUFhyZ0tlVUtmNXRqbXdYYzgycEdpSEFXWTNfbnFLVzlqbUJva1F4N284cTNrd2stTXU0eVdTRUtMaTZYcnd1eHhqUDNLTHlRTkkySkJDY1BXblZkRUVnekNHZEg5SjV3d1NNQUtuRFFsUUgtQjhuQnFsaEdVbHgxWlV0RGZndTJLQm9DdDJXODExZkFUNEtGX29GeXNRMTJ3VDBxckc1dVZNODQxQnZoZHQ?oc=5) <sub>Autocar Professional</sub>
- 📰 2026-12-17 [HERE Technologies, NVIDIA Integrate Mapping With Alpamayo Stack On Hyperion](https://news.google.com/rss/articles/CBMiswFBVV95cUxQNVpjOE55RWxKZW9adzYtVFFBcGxVWXJSY1BtQ040OHRXSFpyMTNQT2dmdWxobDRCVzNuRHJoS0pEU2dmUzBSbE12amFLRWRQOGJacEFXdnVsMWlDdU1jZlQyVEpiSmh3emJsX0R6Z1p1S090d0xtOGIyampyWFlPc01FeW90eTVtZmxWZWdpMlY0eUpzR24yMlU5d0FsZDJHTEd6bXNMWml3MFhYWnRUTXFZNA?oc=5) <sub>Motoring Trends</sub>
- 📰 2026-12-17 [Commerce Secretary Lutnick is testifying to a hostile Senate seeking answers on Nvidia](https://news.google.com/rss/articles/CBMiwAFBVV95cUxOMXl3SVVpa1ZtUzdtSXpERXlhSnJoOW83d0NUSUQxX1ZQa1VTNE1jZnY5SXZQV0E4c295NkNpT3JvSGtyOXVqbWVweUVOSHRGbDE0SGFuMmZFSENaMUNReUFEeVo4YTJ5RWU5djlJc0s1ZjE3cnBnd2VRV25ILVVCeVJucGhyUS1WeDdZb2NlS1JMLWROVkNLQzB6N2FVNzQ4TVd2c2NTT2pMWVNHRXdaay13dEhYUjZBcjlkVVA3eDE?oc=5) <sub>Audacy</sub>

</details>

<details><summary><b>Wayve</b> (35)</summary>

- 📰 2026-12-16 [Top 10: Europe’s biggest funding rounds of 2026](https://news.google.com/rss/articles/CBMiigFBVV95cUxQVE0xbUJBSU56Nkh1ZkZJYll5eGJvdGtXVkNZbE51SVRPMDN4aXJPQVdpYUlEZS1ISmRKMUx1OVAzVzNiN0p2N1BMbTVBbklYcjRjODZQZmF6cXhlM2hqOER6cUx5WWl6Y2pKUkZKd1NldldmM2NFRUtoY2g0Mi1Qc3Qxekw1VTJHR3c?oc=5) <sub>EU-Startups</sub>
- 📰 2026-12-16 [Wayve and WMG Build the Safety Bridge Autonomous Driving Needs](https://news.google.com/rss/articles/CBMingFBVV95cUxQUWhfckF5ck1oX2FyekprVUg2VnM4TEhjeTl6V1ExeEZmTHFqRWZCcWpBLVhtWnd6djdKcWpZelo1bzZrdVliR2VWajdxbW16OG9UMXdjTG9XNk83NWU4c1hCT05yNzZITU1DUlJwd2c2XzFHSFhmQlpGV0V0OFpIU01oSHpydm1NZW1UQ1dhcHhrNWRDSXdRZURQcHZuUQ?oc=5) <sub>The Futurum Group</sub>
- 📰 2026-12-16 [With AI set to transform taxi services, drivers keep faith in human connection](https://news.google.com/rss/articles/CBMiiwFBVV95cUxON0Jrak1VYzBHQjh3TGtiZjdiVlJLYldpeWZpOV8wS3l6a2U4Y2pDenNaNE5ldzcxWGxaVmY2eWtTaFFWUW04ZHdlcXhQY3BlZXdBSjZ2MDNidXZUYjZVWERnTnVXZktuNFZfV20zVlRwRlNiUDl6eFNaM1h3MEJmZDAyQ1JQaEVyb0NJ?oc=5) <sub>The Japan Times</sub>
- 📰 2026-12-16 [Wayve Says Its Point-to-Point Assist Reaches Customer Cars in 2028](https://news.google.com/rss/articles/CBMimAFBVV95cUxOdGI0ejRiZVlpYl8xZXVMajZIRE5HckJmbGVEbmpudElmeFdHLThobWxMYy1QVjRPUTR6MWt6cjliMzhaQ2dwcWJ1UW8taEhiQVhsR0gwVG02MnM5ZEttbXJ1cXA4Nl9CSXk3eVdMYk9ieWJzQXpzTFFxSHVoVHBPRWQtaTdWQzJUREdMUWl2MnQ3RkdFYWFiRw?oc=5) <sub>EVXL.co</sub>
- 📰 2026-12-15 [Valeo and Wayve to Develop Point-to-Point Driver Assistance & Parking Software](https://news.google.com/rss/articles/CBMirwFBVV95cUxOOU1UOGxjQTNHM0VQMkhBaUprcmFVUHYzcXJ1Z25LWnZCUk1kOEdTRURmYWRFY1B6dTJnOGg5QlB1Q25qbDRrRmVMc1B2NUFVbmVLMG5HZjJGVWEwZTFHOGlQdW1PeVZZYXF0Q0JPY25CVzNXcXVYUjFIY216SldWa19keDMtQkk0NXoxckZJcmxVQmxDN2RiOVdTNlZYZ1dUeHNQU3dsN0V1VDc2NDQ4?oc=5) <sub>Future Transport-News</sub>

</details>

<details><summary><b>Momenta</b> (187)</summary>

- 📰 2026-12-17 [朋友说展车都没了，日产 NX7 上市 20 天订单破纪录\|东风日产\|NX7\|Momenta R7\|宁德时代_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE9sNm5sVUpPTEdULTZwVU1wOU5zaDkyWVB2OUhRMW9wbkYwdWhqVXZpUHRJdE1DVmRpc2h2eDFSTkVJYVA3Q19iU2l0NWF1QmZTMVgxRVMtbklNZGtRYUlTUUl5MA?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-17 [ID.ERA 8X和9X怎么选？双旗舰差在哪，3个维度说清+FAQ\|单车导购\|豪华车导购\|新能源\|大众\|上汽大众_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1pZ1M5LTNSYTdZX3I2Y3B5cVVpTGRpaEtwU0stNDdHckl1aVVlUVp2M3ZMMDdWWS1PT21CMFN4T1kzYkJWeFlYdEs3cVpnWkhCRVRsVWlMd1ROWjEwTktv?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-16 [换装3.0T V6+48轻混，搭载Momenta辅助驾驶，新款宝马7系即将上市](https://news.google.com/rss/articles/CBMia0FVX3lxTFBPN2hsR1pWRFJkYkpvV201MUNpNFpDTUlYSnJjdVQzQzktRHdpUnZUeUVrSzAtY1hXMVJDeU1yX3l5di0xUTNyQzMyYXNxaWxRTExMYmNuRW56cTEwRlpFX0NxcG91dEhvQW9N?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [纯电GLC：奔驰的“杂牌车”偏见，Momenta治得好吗？｜视频](https://news.google.com/rss/articles/CBMiW0FVX3lxTFB4cFVteHIyTlJkbmVRWkJ6emlySEVJVkExeS1qd0NmRlRVUEo3d19iNU9TMFFGM0dWWlA2eFMxc1FYc2NIQ29Fb1pnbDhBZmNzcV9BT0pFSWpxaFE?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [新款宝马7系到店：3.0T轻混+Momenta智驾，D级豪华车也来补智能化](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1ZU0lGY0NBdGE1ZVFBRTlzZmRfYnlFclZFWlBCbnBjamlaUFhacmVFMDVDOWJQSkNKQkFxdWN4S1NnUnNfQzBCRGctSEU2R2diS0tZcUxLT0FNbkE?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>XPeng</b> (344)</summary>

- 📰 2026-12-17 [XPeng reveals Aussie testing is a big part of its plans to rival Tesla’s self-driving tech](https://news.google.com/rss/articles/CBMiogFBVV95cUxPYVk4allwMXU4YWhkWGpiRVNBVGptODZ5Z0dIVGJ4Sl9DeGhLUDhGZkJJdEdKSkZJWTR3bzR6WmFBZG1md3cxeTBkNXNrMXlWLXVKY2Q3X3dfclFxNlF6Tnd6MHVlcVVxUmloeGkxemNrOFNZU1hpMVZKS0dGQTJrYkJ6VGZBNE5RTGtYdm44VVdhQ081WVk5Z2x2bi1RS3lZZHc?oc=5) <sub>WhichCar</sub>
- 📰 2026-12-17 [15万预算别乱选？4款刚上市年轻化大五座SUV横评，小鹏MONA L05空间和智驾值得看吗+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9kcE9pN0dIVEtDSDNzdEFxcWVUeU1oYVVFWEY0TUpSVlZ3b2llT1dWd1liMVVVS25ONTlwYkN1c1ZrMTA4ZmtpZlF6dThmeFBOV0MySTQzMTNUejZXOHhJ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-17 [4款大五座对比：13.98万起的小鹏MONA L05，如何让时尚外观与87%得房率不打架？+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1VMmpzb2VQX1Azb2cwVFBkVGMtZjdqQ0hLNHVMdkNIMkVndDNzVXlNdWNGbHcyVzd2MFFyb3QweUxfYWlIV1M4ZGstUk1PV2ZoRElMUzNaOU1EV2lZc1Fz?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-17 [4款年轻化大五座SUV实评：13.98万起的小鹏MONA L05把颜值空间智驾拉齐](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1wSGFFTFA2TmV2ZVhXS1ZGTDRwQ2EtRFB5aGpNMXZWN0FXS2J3S3hZbTJXZVN1bWZhUGUySkI4UllyMU41QmpOc3ZJQlVQeFNva2NPNVE1NmFxclpsVHZr?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-17 [3款刚上市大五座SUV横评：年轻造型+大空间，小鹏MONA L05怎么选+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1JZVVSU1lySDFNZW9mTXZ1QWlnT2tScVdDdTZVN0M2NjR5SWE3MHJIeFNsakduZExld0d2TFo3aHRJUFMyUFFmNW5RejlyUC00dUQwUjFHTWl2MU05TFdJ?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Li Auto</b> (206)</summary>

- 📰 2026-12-17 [智驾真的安全吗？拆解137起事故背后的3个真相+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBscWxLdDcyR1JCQ3EtQ1BiYVM0MkVNUHIzZ2lPT1JCNnQ5eXV5M1lwSWpJcm96VW8xdXhuYjltQlVTd0tRNDdVc2c1b1MyY1VSVFdzNEw3RExVSENheGs4?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-17 [【视频】理想汽车理想L8 2026款 Livis](https://news.google.com/rss/articles/CBMiW0FVX3lxTE55SHV4djlreU9nYzBPbXdPSjJyMFRvNTY4NUpjY3VxVUJTdE9CQk43bVRndFZoQldtSXZsQU03dXoxaER4aS1qS3JFZTREcHlRQVl4SzRLUkota2M?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [30-40万家用买啥车？3个维度说清轿车SUV怎么选+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE1uQTBrc0hvellaREJWX0NwNUdYWVlfTkc4ekFCN2xrRGZpcXI2OW5nb2RyUld4ajY4TUhISVdhYXFqdXlpSTkzVXVUNkQ4WkFCOWc3UTQxYTlWT0tDUFp6UFBqV005Wko3Q0stWE1PNkxiUQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-16 [25-30万增程车怎么选？5款热门SUV按座位对号入座+FAQ\|多车导购\|中高级车导购\|新能源\|理想汽车\|理想L6_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9KZW1aUUdxa3JLVWQ5V2x0OG9wT1JWck9iUmx6TWhFU0Z5WmhndWpFOVhJelo0NWZXc3NBYWNVWGk2WTEyaUZGaG9KUU0zX1BhSzZpdFlLRHhFdXlLREhn?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-16 [哪些车有VLA模型？2026年量产上车名单及4款代表车型解析+FAQ\|汽车技术\|国产\|魏牌\|长城汽车(魏牌)\|蓝山_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBWeTQ0UGtsOUdtTVhhNVhOaFdEc2YySEFuSlhueUZ6eFVQdXJYLU85LWdoNHgxNThNUWxrdVpxZzVGM3AzdmdVSjNPU1pCWVk2U28zSEVqcnZILWVxOW5J?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>NIO</b> (241)</summary>

- 📰 2026-12-17 [US Senate passes bill to ban Chinese cars for at least 15 years](https://news.google.com/rss/articles/CBMic0FVX3lxTE90ZHBXa2E0VGdKcGJLMEZZUzJYOXNlTjdmaWMxa0Rob0JWeW5pOFFsNFRkYjFoMGRHSkRjdTJ6bk9XV2xnczJ3VGpoS0pVVFhYdlJmOHZ6REZWMmtwVHl3eXlXNjFnUmJxbUNoWFNQZW90a2M?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-17 [China's proposed tighter testing rules said to delay at least 20% of all-new car models](https://news.google.com/rss/articles/CBMilAFBVV95cUxNdGF6SzlVUGZqNFZqdmhwRFlwQnRsS0FXdk5kSjZ5SVh5bnVHNVQ2REFaOUctSjhlNTY4VGxKM1lPaWgwdVFtYm5TYkstT3c5aUV2emZPZVZJbEIyR3JQWmR4eTZGNjd0NHpyZXkzM01hVjc0M2VKcGNOc0tVbkJqdkdtY2dLT0tpbDY2RUVsREl1TTVO?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-17 [BYD's Denza D9 production hits 400,000 units in just over 4 years](https://news.google.com/rss/articles/CBMid0FVX3lxTE5aZmlMN1FldE84ZjEwM1k1bURlMHAtWEFEenlIcktWYm5tRUhZQWdwTTF4UU9lMmRpbzlXVWhUQkM5bXFvTUpldlJNUURGdmpBalc2M0k1TE9jQktsRmp4ZmJjcFhFLTlmV0NraTExX0MyamM4VjVR?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-17 [Geely, Volvo in talks to share production capacity in China and Europe](https://news.google.com/rss/articles/CBMikwFBVV95cUxOVU9uaFBxbWplWFhidjhxTlZOd3dCbkVyVFUycUJKeVFnQjVQMXo2R01hQW1HYXRRMzZsZ0lwNjVzUlhyYjg5MmlBdGpkenlqbFo5TXk1SGJRQXVrc210Mk1SblJQTy01TEhRYTJxT0x5VEUxeHp4UFVmdW4zWU9hbDl3Wk9aZ2JkTkZHSHVTX2dBX0k?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-17 [【视频】纯电SUV中的长期主义试驾蔚来ES6](https://news.google.com/rss/articles/CBMia0FVX3lxTE8zZlZqc2d5UzZ0U3YyaGNZYU9oRmNEM1dMSUlkbk1nb0VLb2w5OXhUdzd6M05PSEJkWHZYMTE3S0pJNGhhckRuQUNodnlnQVR3azdjT005YVV0TEczdjIzWVNvNDlWMlJicnV3?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Huawei</b> (355)</summary>

- 📰 2026-12-17 [China's proposed tighter testing rules said to delay at least 20% of all-new car models](https://news.google.com/rss/articles/CBMilAFBVV95cUxNdGF6SzlVUGZqNFZqdmhwRFlwQnRsS0FXdk5kSjZ5SVh5bnVHNVQ2REFaOUctSjhlNTY4VGxKM1lPaWgwdVFtYm5TYkstT3c5aUV2emZPZVZJbEIyR3JQWmR4eTZGNjd0NHpyZXkzM01hVjc0M2VKcGNOc0tVbkJqdkdtY2dLT0tpbDY2RUVsREl1TTVO?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-17 [Aito M7 2027 Launched in China, Equipped with Four LiDAR and 715 Km Travel Distance](https://news.google.com/rss/articles/CBMiREFVX3lxTE5fcnR4M1d5Y1BtUnU4eDVKOVU4eWdKc0FETEN1bWxsVE1JUnVubDdCcE1HQW9HenpRN2x5NzZrRmdSRWUw?oc=5) <sub>VOI.ID</sub>
- 📰 2026-12-17 [BYD's Denza D9 production hits 400,000 units in just over 4 years](https://news.google.com/rss/articles/CBMid0FVX3lxTE5aZmlMN1FldE84ZjEwM1k1bURlMHAtWEFEenlIcktWYm5tRUhZQWdwTTF4UU9lMmRpbzlXVWhUQkM5bXFvTUpldlJNUURGdmpBalc2M0k1TE9jQktsRmp4ZmJjcFhFLTlmV0NraTExX0MyamM4VjVR?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-17 [Geely, Volvo in talks to share production capacity in China and Europe](https://news.google.com/rss/articles/CBMikwFBVV95cUxOVU9uaFBxbWplWFhidjhxTlZOd3dCbkVyVFUycUJKeVFnQjVQMXo2R01hQW1HYXRRMzZsZ0lwNjVzUlhyYjg5MmlBdGpkenlqbFo5TXk1SGJRQXVrc210Mk1SblJQTy01TEhRYTJxT0x5VEUxeHp4UFVmdW4zWU9hbDl3Wk9aZ2JkTkZHSHVTX2dBX0k?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-17 [岚图梦想家PHEV尊贵乾崑版值得买吗？华为智驾加持38.99万起，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFAzalh0ejdjaEY3MG41OW5scG5HTThUM3JkQzFmekxBMk11MWVyVDJQekJPWUlxWU1ZblRPc18wRmlfUm8tUEIxekpteUhWVko1SElvLWFFQlhsY2JaYk1n?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Baidu Apollo</b> (35)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-16 [百度萝卜快跑迪拜再扩区，运营面积达 200 平方公里](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5BNW4xZ2pKU08tY01nQWEwWGxRSllqQUJ4MFlCWWY1c0Jqb0xDM0RLRV8wc1JsOUo2dktuc0k4WnY1bkZxLVl5enJrTnBmOVF3eHBoU194eEFlZ1k?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [Baidu shuts down Wenxin AgentBuilder on December 31: what happens to your agents and where they go](https://news.google.com/rss/articles/CBMiogFBVV95cUxOX1R1bG5sQ1ZyUHp4VTVxR3NsY19nWU91V3U0TUpFeEcwSGVUdGtrZW44RVB6ZVlDREpZUi1lTXNOZGF2eHNkUmJVSnBIaVk4dzlnUnRWYjBoOEpRYmg5dTBxSnJjRUtpZ2ZEVTVGLVBvazY1ajVTdkQyYllGN1dpTEg0em45NlRNUURUU255SnBFMV9majZYWGIzTHB1S2V1Ymc?oc=5) <sub>OpenTools</sub>
- 📰 2026-12-15 [迪拜 200 平方公里的无人车，今晚7 点前都能叫车\|萝卜快跑\|百度\|无人驾驶\|迪拜_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE1qcDVZM2EyQ1JmSFVlUEQyZW9QUEZaYnRXODUxWFZMQUxFMVRzYUlQdWZLLUJRdldpQmktQVM2QWZCTnpOMVdheDNPRUhpN1BnMDIxZmhFRVFsUFlPc2hpS2FhVQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-15 [Driverless taxi begins service in Seoul as South Korea chases US, China](https://news.google.com/rss/articles/CBMiwgFBVV95cUxOMWxfQVFZRXBFOERmY3h6Tk5IczcwSlNERDNuYldWOGVueW9JdWRyZ1FldmFvcUNkTUJsY2czTFBrSW95T1BLVE91ZFRWYUYyVXEtX3hMM0UyVU4zakNkYVh1S3V6aF9KNkktbkdQWTN2ZVMwYnVzZlBGMV9VdXdtdHRaQlFRVDNvZzhTR25lbmFZRU42b1QxYUhLOTlYWnBudFY0dFdvR0h4RGgtSkRmU3V6Q0h5eXBZNnpVM3doMlFVUQ?oc=5) <sub>Bangkok Post</sub>

</details>

<details><summary><b>Pony.ai</b> (137)</summary>

- 📰 2026-12-17 [百名总编、媒体大V琶洲试乘小马智行触摸广州“智驾强市”脉动](https://news.google.com/rss/articles/CBMifEFVX3lxTE9yLTU2RVA4TXhFX0NxcXdoaERMem9ON2thWHlMTW9kcjBncWZ0Qm52UFVoX3F4T3A1TXgtc1JsWGxyck5HOG5Ea1VDazJZOEVDV3hKcTlOQzRCX05qWmVIS3hHblhBUUgwcTU5dTcwTXBGeTcyaWtRV2ItaUc?oc=5) <sub>杭州新闻</sub>
- 📰 2026-12-16 [纳斯达克金龙中国指数收跌1.20% 多只中概股下跌显著](https://news.google.com/rss/articles/CBMicEFVX3lxTE5BQjVNVHpTVlJxVnV5b3ZmVlpLUVhvOFVVOVJ5Q0NKWWY1SU1DNnlTTl91M25odC1NTTVEQkFVZzRjcVZ2MG1PZmZ1NFV2RDBEYUVjbUNTN2RuaGdNX01OV2RBZ0MwMDRRd3U1OXhBblY?oc=5) <sub>中华网</sub>
- 📰 2026-12-16 [Westwell, Hutchison Ports Sohar Expand Autonomous and Electric Truck Fleet in Oman](https://news.google.com/rss/articles/CBMiuwFBVV95cUxNNU1hdzdDejlQYXVZd3FqM1ZwN3hrWndvM2poUnVvMEtGNmRWT0x3cnowTWJsV2RlS3FFV3VpV1UwaDBLWXZGaFRZYzlqYjZzdUt4MURNTGlXX3JPaGFBR2Z5RFRpRW1GSnVwbDhUQjNvSThIRDFZVjN3NlVLUTlvVkYtU2VrS3JmUUR3YkoxYWNFbnRVSFBwcmhnQlV3eEd6UGVhLXNmSHY4LWJZTVdTdjNGZWxlcmctQW4w?oc=5) <sub>AI Insider</sub>
- 📰 2026-12-16 [数智无界百城共生——第二十二届（2026）中国城市新闻网媒联盟年会暨“百名总编、新媒体大V看数智湾区”活动在广州开幕](https://news.google.com/rss/articles/CBMiigFBVV95cUxOVFBwbHRCczFJMC1sMUcwZU9UWlNYYUpWdFhsOGdYcTdtbzZpd2xSVG00OEJNbDFpQmplZ2NRZE10aGN5X0ZWTTlkcjhZbWMzdW1oeE42cVpSUHR2dVd0QmN4QTQxVVRDTFEycDZOSm9WdGptUGJfSEwtZkFBYVBDUUxXbERFRU52aVE?oc=5) <sub>广州日报新花城</sub>
- 📰 2026-12-15 [香港恒生指数开盘跌1.26%，恒生科技指数跌1.44%](https://news.google.com/rss/articles/CBMiYkFVX3lxTE1hbTN2YU9aZGV4ckpoSFRsSnhhVkhEOWY4WjFwRE1QTnBram1aWk90VXV0LUZFa2dsclZSMlpiZmhuRmJKUklLRk1xUDdvdVpsWFZLd0NiSEw0LS1NNzE4NDNB?oc=5) <sub>证券之星</sub>

</details>

<details><summary><b>WeRide</b> (176)</summary>

- 📰 2026-12-17 [【视频】2026年10万级SUV榜单TOP10，广汽埃安凭智驾重回巅峰](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5kY1UxNkNHUjJkLWxfLWUycHlNV0N6aVNkSGlHYlRvd0I4RzVKOXVOMHJMc1dZQmxWUDdsSWgyclNIcDIzdFhMYm13Vnp5Rk1fVktOMjZmWVpGMkk?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-17 [【视频】2026年终A级SUV销量盘点：每3分钟卖一台的i60，凭什么稳居前排？](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBqV2V6NmNNNkhndE9sNFBZdHJYWU16R21fRndTc2NMZlBuVElDLWNtUkhoRk55S2dTZDhRYUE4dmdOMkhtOTJTRlhSbGoxQ0w2VWVCOVEyellKYXc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [AION i60 520宁德激光版多花1.2万值不值？3个维度说清+FAQ](https://news.google.com/rss/articles/CBMif0FVX3lxTE92OHlYbktiOXViZDMwdFJQVmstUWY2Y3FGU2dJaXl0c2hPN1dfMWlTZzVZdmhOZzRJUHZpY1ZBUllNSFNjbklLMVVMS1VTX2g5U2xsaW5MZnJaME5aRkZMblR6MEFtcDVuTzZCNEIzM1NWcXAxc2x3b2FEZ1c0bnM?oc=5) <sub>新浪网</sub>
- 📰 2026-12-16 [哪些车有端到端大模型？5款主流智驾车型横评+FAQ\|行业新闻\|限行\|15-20万suv\|深蓝汽车\|深蓝S07_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTE52UGR5MEhFUEVFbFBKdk1lYkFNLVp4UVE5cXRPb2dpSDh6ZHB4eGVFeUxCTnQwNGJwZV9kWFZFQXpVV3VJYTc3X0dkNWw2QlcxNFdKd0dFOHNxTW5JZ2R3?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-16 [Driverless taxi service begins in South Korean capital](https://news.google.com/rss/articles/CBMirAFBVV95cUxQcXJjR1FSMVpPY1JHY0Y1R1hfT2xNRFF4WFBQaEhEMjZ5MUNpSW5sUXRDa1d5RGE3cWsxcEIwLWxiUGFVR21ubUpnUl9SVUd5VWNsTnhFWE1vUlJ0NlBfbDl2UGYwZTJXT05ER0kxTDhWZk93WmdiV1pDdThkZjFyVXJGVXZwN2Nmc2NOOXpibDctaVltcWw5TWtpeEtXd1lZN2xSY3RQaFEycC1j?oc=5) <sub>ABS-CBN</sub>

</details>

<details><summary><b>Horizon Robotics</b> (122)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 📰 2026-12-16 [【视频】吉利混动i-HEV、EM-i、EM-p三套混动对比有哪些差距？](https://news.google.com/rss/articles/CBMia0FVX3lxTE1teGJodnVnYlFlelRfd3JldWZpMVBkcVlvckVEM3J3VXhkeThXZnA5ejNVbmlJWmxiTE5lSEFnNGhBZUN1amFPWXQzN3Y1cGJ3UV9reU1VajhTZVR2UU5zV2NySDFlTjU4VGlN?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [地平线余凯：确认星空S6P可正常生产发货，不受BIS新规影响！](https://news.google.com/rss/articles/CBMiiAFBVV95cUxOeW81YXM4a05HS0NUNWh5VW53Tm42RFE0clhZUnhDV2hqQlJ2VFFkR0hYUWp5Zl93Sy01ZmIyeVQ3ZFdlcmxiWWpUVGVqUHdubXZHN2JVVjJTV1JUTzBENTNudkptVmxhM0pQWmNzV0hfbVFUSVYtWTJSaGRvN2ZaN2Z6b2FJSnUz?oc=5) <sub>Sohu</sub>
- 📰 2026-12-16 [新浪网·](https://news.google.com/rss/articles/CBMiY0FVX3lxTE9CM21yTm8zQ29ubGQtQ0ZaOTA5NVpMa0xhWjEyck5ucGlZSFFjaTlJRlI2ZF9qVXNsaFlaeUo2akhCdnhhLU44eXBOQkUwSDdCT2Q4N29vcGNwLUJLSE4wbzRBVQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-16 [Horizon Robotics Says 5-Nanometer S6P Avoids U.S. Export Curbs](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5DUU1IX1dtNllXdENTa2V0a1RtQ3lyMHRLb3BCall5akJTdTNiZWx6V0lta3lmbUt0Mk9tNTViQm56dV9RbnFtcURHM1RhbllRaUU0SEYyemw1Z2M?oc=5) <sub>www.tokenpost.com</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (25)</summary>

- 📰 2026-12-16 [瞄准YU7！赛豆ME7实拍，撞脸保时捷+571马力，配豆包屏+天际屏](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBIdl9VWUtlOV9ldHZKUzlUM0RPTzUyNzU2czUzQW43RTNDWVdZMWNsWnlUalowVFhxT05ySWRfVFhUSjZqa3ZHb244b1o0RXJ2NUlpRFlralBqOE0?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [又一全新SUV将上市，问界M7同线生产，配豆包大模型，能走量吗？](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBZUkh2SnBDbkRQVzNMMWJsWVk5VE84dTRzU1BVVGJuLXZPUkhiZHFuWlkzTVRGODg1dVVxWE92dEdZdVVXSjREM1Z5dTdlZXpZVHlpLXhtOGd2MkU?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [837km续航+豆包座舱，赛力斯"脱华"首作靠设计够不够打？](https://news.google.com/rss/articles/CBMia0FVX3lxTE9Sc0tmWTBnbVRBT19EZ2ZqM3cxdm1yeWlSWnh0Qll3M1hCZDdFcmQyYS1FSnQ4eVVibU9HWEp4Yzdid19lY1lXVnMzamVNWk1WUkl1N09IU1lsNnRFQU9mcjFtX2phX2JzM0Y4?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [哪些车有VLA模型？2026年量产上车名单及4款代表车型解析+FAQ\|汽车技术\|国产\|魏牌\|长城汽车(魏牌)\|蓝山_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBWeTQ0UGtsOUdtTVhhNVhOaFdEc2YySEFuSlhueUZ6eFVQdXJYLU85LWdoNHgxNThNUWxrdVpxZzVGM3AzdmdVSjNPU1pCWVk2U28zSEVqcnZILWVxOW5J?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-16 [AIVA ME7 12月21日盲订：赛力斯代工，用豆包不用华为智驾](https://news.google.com/rss/articles/CBMiW0FVX3lxTE04bjlOa0d5d1c5a1lxNUZDZVpSMXMtQllrMEZSQldxTGlGNEhqeWtYNUd3Y0lBTHJmLTdxVXNETEpUbS1PWjNPZFhLdktOTHBPR2FCeVNMMm55WXc?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (18)</summary>

- 📰 2026-12-16 [Musk Thanks the EU, Which “Voted Overwhelmingly” to Approve FSD. Is Europe Worth $1 Billion a Year to Tesla?](https://news.google.com/rss/articles/CBMixwFBVV95cUxQQURjZml0WFVRc3pocE9BRExyX3pTeEpFbFVCNUQwbllSOVF3YUxtczBKQzVQaW1yWkdGYXZuSklmaEJJRDhYTEVVRmN6M3I3N3dGVjBnWnJFX0M5RjJ1RHJvQ3EwRzBjN3NFN0NabnNzOVBEQ0hoSFd5dlkwYmlhNzhFTzRjR3JzQjhGclFCWUR2bEZybGVUMnpQcTgtOWEyN0g1cFNPQ2lGRjJQcEc5ZmRkQmNzNklzOE9Pbm5pcTl0UjdYTFg4?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-16 [Qualcomm Completes Landmark aiMotive Acquisition, Bolstering Snapdragon Ride for the Autonomous Era](https://news.google.com/rss/articles/CBMiaEFVX3lxTE5Qd2F3YW5XazJsVnA4QkF5cWZwV1ZiemFTZkZkTVdKamUta285T0ExQnZtMm9xS3U5ZmhKYXdNRndKcXlweGRVU2QybWxZLTg0dGNyc0xQQXNqTjV4U3p6eXFJQmc5Z1FW?oc=5) <sub>TechnoSports Media Group</sub>
- 📰 2026-12-16 [Qualcomm Completes Acquisition of Hungarian Autonomous Driving Software Firm aiMotive, Filling Virtual Validation Gap in Snapdragon Ride](https://news.google.com/rss/articles/CBMidkFVX3lxTFA5WjJoV2RBZTl5TGhvUVVkSHdjU0pSQlpwZkVnbUdPLVNrRzM0Rk42eUlDXzR4dkgxUlBMblJUWDM0TnlzZ3VMRGJaRHlGa0JxeHNEZlJuTmQyUXJUb0FuV0tCQnNTdnJvZ2l3ckk1Y1ZRMG90MUE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-15 [Tesla Soars 5% as FSD Expands to China and Latin America](https://news.google.com/rss/articles/CBMijwFBVV95cUxORllhckZWWHg5TUswRER5QU1KVG9NMEhqVFR2VkhKWTdDcENaQ2pLbnkwemg4UnlWWHNOVHNBNXBRVHJFeGdTU25ZSWFUZVhLb2p1N2IyNGsxck14R2FjN0ozQTBIeEdyNWJOWVNIQjItOFBZbXpEeE1CZTJHajMybkhZODhwcFJpYktOelVkZw?oc=5) <sub>JournalArta</sub>
- 📰 2026-12-15 [BMW M3 Electric: 850 HP, 4 Motors and 650 km Range](https://news.google.com/rss/articles/CBMie0FVX3lxTE5SdXZPcFZQdnhxQ0RkZ29GeUljSUlpNnpYZzhKTUZkLW5FdWxxR3NiTnRScDYyQlR1aTBLMUpLbGNPUjFfaXNTZTc0WTRXSEs4TVlsMUVWUXhqNXMxMm9IeDFrbE1QdWlreDF5LVNKYUpFZlJJYk9ZdWh5Zw?oc=5) <sub>Electric Cars Report</sub>

</details>

<details><summary><b>Aurora</b> (48)</summary>

- 📰 2026-12-17 [Kodiak Runs Driverless IKEA Trucks: 219 Miles in Texas](https://news.google.com/rss/articles/CBMijwFBVV95cUxQVUUyWlhFLThSdFZ5WTlReWh4X042ZElKR0FtU2g0d1drb191MThxVXlTcHUwWHZkTEdfQXJ6VzZHWE1DZVJ0UW5DdFZsLWI3M2NBbHBLbHllYU8xQkxJaWtLUlJuSDV6UWlSMmZubkVWYWExX3NwQmFXT3NINWI0YV96ckh0ME0xNWhmbHkwQQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-16 [$AUR Reminder: BFA Law Notifies Aurora Investors of its](https://news.google.com/rss/articles/CBMipAJBVV95cUxNODVCMFlZVEhlTlNmY1ZRaXZKX1A0eTZhX3NaU2lsNGhQX18xQ3ZtYlFtNFN1LUtwYTlGWlZfanp1R0hNbGdNNFNsZzhWUW16SC00TG4teWUzUG1UWUt0allqLU9YZ1dpSkNvLWNqWWxQNjd6SW9uQm5seGZ1VGRfRVlGQmJGNWZxQ0x0TXREMjE3cnMtelB6SDRWX3NuQy1WelJCMzJVV0cyd1RhODctNGk3aW44dnBfSzRGYi1FdGJSRmNLQkw3Ymd3YXRNbmZrSEdoeHZTcXh0TmtDT1g2aGZNQ2g3dWRadXp0SlpJRkNWLTdaanh3blZmc2x0NmR2aFNrWHg2T2laaGpPX1ZiWUdvYlJ0cFRNbW1KNzJoYk4zSVpi?oc=5) <sub>GlobeNewswire</sub>
- 📰 2026-12-16 [IKEA Furniture Hauled by Driverless Truck in First 352km Commercial Run on Texas Highway](https://news.google.com/rss/articles/CBMidkFVX3lxTE9Dd2JCQnh5SU9qWld6RWdvdm4zV2hYa3NPR01pVUg3b0NnaTRCVEhJYnd3R1BBXy1qT3hqZ1dIelFLVDR5MENnLVdWX3JHdHVDTXRITzZzV1V3STI4TFdNU1FzWTloREhHazR6ZG1zUmJlTFMtUGc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-16 [BFA Law is investigating whether Aurora misled ...](https://news.google.com/rss/articles/CBMirwFBVV95cUxQNnlJa2hjZ2pJenJrb1JWczg3eVR6dV9jaHdSU00xZ1JNZHZEX1BQU1lITVFyS2tRVS1hZkFybXlaMzhuemhqMWVpNjd2ZG5EdzBQaWg0ZEwyRFRINkxHVzVpeHJkWXFwWk8zbW0tOW04RHdibGhNNGlRdDJEUnpnUjZjOUo4QWthdEZocjhFanFPUl9MRURyYVRyV2dNdkZRRWo0eU1hTW9ibm10aHFV?oc=5) <sub>Pluang</sub>
- 📰 2026-12-16 [Autonomous trucking: Kodiak AI goes driverless for IKEA](https://news.google.com/rss/articles/CBMioAFBVV95cUxOc0lSTmtDTmhFdTVlZUxwUmQyUFZHa2c2NDNZRzNCM3dZS0d4Z1JWcDhSREU3bjlBNmoxb0FfemppSURyRktkcXNUT2d4d25EUHFhWURLZFkzNW5KdXBhN0NVRUVfOUt2dHduYm9vTmZCUWxSY2VPQ05DZzJmSUxUT2V3N28yY0otZHU1T29xZHZfbGpVWXR4ZkVGTXdlZWgw?oc=5) <sub>Dallas Innovates</sub>

</details>

<details><summary><b>Zoox</b> (104)</summary>

- 📰 2026-12-16 [Openpilot 1.0 and Comma Four Bring Full Camera-Based Assistance to Everyday Vehicles](https://news.google.com/rss/articles/CBMijgFBVV95cUxPU0wwN2EzTXpjcHEyeEoweFdMZWkxMTNZT0JXZEZlRjV4LVRuMHJIR01EZE9JOTF0Si1ZQnZXRlJUR1pYOUxmYV9pR0NHcGZqNUlEb2V5NktJak1uVXN0THNXcDFwZ2QyWXExeWlLSGpya1B1MVdQWDNPQm9tcGRCNnI5cmZ5blRheTVvUG5n?oc=5) <sub>TechEBlog -</sub>
- 📰 2026-12-16 [Amazon's robotaxi Zoox launches first paid service in U.S.](https://news.google.com/rss/articles/CBMiXkFVX3lxTE1PV0dyUnR6RjBKQldFSDNVa01pajkyN0dIenFfQnJzaDI1a1BmMndjQ3huRXcwRUQ5eXlkdTNvLVRTY09qb2xRX05rUENnOUJud01HV2lXV1VHblVSOGc?oc=5) <sub>Mashable</sub>
- 📰 2026-12-16 [Tesla Seeks California Permit to Test Robotaxis Without Drivers: Report](https://news.google.com/rss/articles/CBMiqgFBVV95cUxPWXFZYnVPUERBeVdCb0tJdUVpRDREUm9IRWxsMHRTMGtHaXprQzFPYW1XRmRJdUlRVy1OLWg2VU82TWU1Zm0tQ0xNUDlJZmZrUmgwWUNwc2w2bWpSdDg2VWI0NzgxTGhHLUcxOGM3VEI0RHJfd0pyeEMzQnBTdU45eHdFS2pqQXJwaFc4Z002ZllhMWQ0cklxZVdycXJ6VXBMblBocWRXOFR0dw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-16 [Tesla applies to test fully driverless cars in California, DMV says](https://news.google.com/rss/articles/CBMikAFBVV95cUxOSTFHZlpyeGFzSFduaTFjM09OUUJHOHh0SjhHWHhmUVlYSDIxa3diV2x4RWpJYXlYaU13N01uNDRaS2dyUTJJN1dzMWZrVVBvT3dpeFFWeTI3bEhJQTBGNkFFd2s4VWwzNlJpUEVIY2dackI2ZnRzdlFGRkUzRUdKYVlib3NNbDRhT1MyWllEdUg?oc=5) <sub>MLQ.ai</sub>
- 📰 2026-12-16 [Tesla targets California for driverless vehicle tests](https://news.google.com/rss/articles/CBMibEFVX3lxTE9ZMWNCSEx4YU9Denh5ell4cVNRVFNZTXVfMmU3QkR2TV84dGc4cm05RGdnQW1xdnEzMkRVemRmTFZneFBISmRYUzgxLWxWSGVCRll4LUNPcUN2cGg3OFJiZlZkVzQ2N212NnAybg?oc=5) <sub>Transport Topics</sub>

</details>

<details><summary><b>Motional</b> (88)</summary>

- 📰 2026-12-16 [How do rideshare drivers in the Mountain West feel about new robotaxis?](https://news.google.com/rss/articles/CBMiqwFBVV95cUxNMnphT05NMW9WQVlLX2VabTFXa3FZYUVCdWtqXzdHWXBacDdnNktXRVRVYV9LVzJrTG9DaXVib05oNzNCRi1kLUE2SVFib3ozc2Z2SFEwYzVRTXZraDl3OHpha2o4c1hLLThnX0tFTXhaNzVxVTRJUmlGazNRSVJlWFFucDltUVdLcnJmMUl3eTJaOW9yQTF3Qm5CY1ZXLUJBOFE4c2VMVldvd00?oc=5) <sub>KSUT Public Radio</sub>
- 📰 2026-12-15 [Hyundai Scraps Electric Van It Was Developing With GM for U.S.](https://news.google.com/rss/articles/CBMioAFBVV95cUxPX1lfVm9wWGxVSXR6cWVWSmdvcm1TYVF1XzY5bmIwVkVJSENOWmRBZjZxX082cnV1UzFDSV9uMU8xVkVub0l0ajY0QWJXdWhRWHBOeUtwNExzd2JZWkdRa3FIX1BEYjJKVklJU01DNUJjQ2E0QWZhS1FuSDhyck9GeUtjS0hsckpuNDVVdWFnV0duY2NMajhEc2tfMktOLVU3?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-15 [Waymo Taps Hyundai for 12V Battery Packs via POEN](https://news.google.com/rss/articles/CBMijAFBVV95cUxQcHBTM083TlhDSGg3S1J6VlBfcm1VbW9LbzhYVUxWQTgyM2xpYVR0RzYteU5jbXkzb2UyQ2pkRFl2UGhkYkRqVVR0MW1kRno1azBRVEE3NTNnNlBSQk9zZ2ZqZ25vV2N3aUpGVVkwWEVjMXdadkZQWTBSMmNxRmg1eUtuNW4yeGpoMUNZQg?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-15 [Kodiak’s driverless semis now haul Ikea freight with nobody in the cab](https://news.google.com/rss/articles/CBMiqwFBVV95cUxQaUJpcURpc1B2THo2cW5NcGlyRFhGV1VDd3IxTE1iVDFIdDBmeG9rTUhKN0RaTGFwTUxoREpVeXE0SHM1Tk5YYW5SSFBWU0o2bEJNVlh4aXRsZVJtNWlfZWlTYUVtMWM4SlN0cU15U19MMlpkQ1c2WU94ZzNsZFpqZUxnckFPaXNMSS1LdE9GM05KSjgzOXNvV2gtRWl1VlRseGtCUmpENENWelU?oc=5) <sub>Martin Cid Magazine</sub>
- 📰 2026-12-15 [Driverless taxi begins service in Seoul as South Korea chases US, China](https://news.google.com/rss/articles/CBMiowFBVV95cUxOM0ExYlBaM1p1elBvVVprbFZhYTZhZkxybHhySXdMcnhXeExqV0FRdG9sMkk5VVNEN0xieTNCMjJpNzlyVVRLaHVyeGFpaEFUQ3U4bENrbXR3ZXY3MVh5ZW1GeDFrWXUzSDR5RkVtbEJuckpOdFVnQjVnbV9KcHpIV2E2QTY4NHZGME5wQ2QyTzl2UTdwbHpoTGpYNGtRc09JN1Zz?oc=5) <sub>WTVB</sub>

</details>

<details><summary><b>comma.ai</b> (19)</summary>

- 📝 2026-12-15 [openpilot 1.0](https://blog.comma.ai/1.0release/) <sub>official blog</sub>
- 📝 2026-12-15 [openpilot 1.0: Model Card](https://blog.comma.ai/1.0release-model-card/) <sub>official blog</sub>
- 📰 2026-12-17 [Embodied-SafeWorld tests 23 robot AI models on 21,600 hazard tasks](https://news.google.com/rss/articles/CBMijwFBVV95cUxNNF96Rks1WTVkdk1lVXZKaVRfMG1PT2VrRFIwUER0MEJRRHpwaVpHblotVXl0V1VHRXZrcG1ZbHdUSW1lTldVWGlTbnJLVkpQTVN2alZXZnkwYk1DWkExVkdZMXYyRWxMUTdkWTNTeTJoWGMyUXRxdVpMNXVSYUEybXhZeWtEVVduUlc0MnhrVQ?oc=5) <sub>MLQ.ai</sub>
- 📰 2026-12-16 [Openpilot 1.0 and Comma Four Bring Full Camera-Based Assistance to Everyday Vehicles](https://news.google.com/rss/articles/CBMijgFBVV95cUxPU0wwN2EzTXpjcHEyeEoweFdMZWkxMTNZT0JXZEZlRjV4LVRuMHJIR01EZE9JOTF0Si1ZQnZXRlJUR1pYOUxmYV9pR0NHcGZqNUlEb2V5NktJak1uVXN0THNXcDFwZ2QyWXExeWlLSGpya1B1MVdQWDNPQm9tcGRCNnI5cmZ5blRheTVvUG5n?oc=5) <sub>TechEBlog -</sub>
- 📰 2026-12-16 [comma.ai ships openpilot 1.0 with unified end-to-end driving model](https://news.google.com/rss/articles/CBMijgFBVV95cUxQSnlPclFpWTdFYTN2aFRkQ3k1c1c1Szh3RXNDLWt1Qm0wTlliek1iYjRIQkFwa2lLUFBfMC1Ua3hjS2FBVnlHYkdVaThSV0txREM0ek43UXhCcHZzTWNOdXNheHRIMEh0VENlNE81Y180R1pZY0F3SHgwakVfZkpkbmZIbUJZVHd3S2d4UGdB?oc=5) <sub>MLQ.ai</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
