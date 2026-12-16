# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-16 · 1,398 papers tracked · 49 curated.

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
| [OSWAM: An Effective World Action Model with One-Step Action Generation](https://arxiv.org/abs/2610.35850)<br><sub>Guowen Zhang, Liyi Chen, Xu Hu et al.</sub> | arXiv<br>2026-10<br>📑 7 | [⭐ 27](https://github.com/PolyU-VCLab/OSWAM) | Direct-policy World Action Models (WAM) have demonstrated the benefits of decoupling action generation from explicit future visual prediction for efficient inference in autonomous driving and embodied control |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 8 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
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
| [LExUS: LiDAR Outlier Exposure for 3D Unknown Segmentation in Autonomous Driving](https://arxiv.org/abs/2612.07716)<br><sub>Alessandro Marinai, Shyam Nandan Rai, Carlo Masone et al.</sub> | RA-L 2026<br>2026-12 | [⭐ 4](https://github.com/vandal-lab/LExUS) | LiDAR panoptic segmentation for driving scenes is challenged by the presence of instances of unknown classes |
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

<details><summary><b>Waymo</b> (231)</summary>

- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📰 2026-12-16 [U.S. Waymo Has Logged 400 Million Kilometers of Data... Korea’s Self-Driving Sector Is Stuck in Sangam-dong](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9EX3hqMHZZNjVPWHRkZHFiY2M3V2pYdURzdk12R2tRR1N6ajVlQ3l4ZGYzcU8wYWpmdXE0Z3haQXJnWmRFUE0wR1QxWkdaNVotLTJv?oc=5) <sub>매일경제</sub>
- 📰 2026-12-16 [Neolix Deploys Autonomous Fleet Nine Times Waymo's Size, Gears Up for Hong Kong IPO Next Year](https://news.google.com/rss/articles/CBMiXkFVX3lxTE43b3NFRlpPcUNVclIyM3dZcUZXVlA0MjdUT25JUXNqTzEtSXFzTElqeFZubzZqaUhtSUxtUnZHMGpMOENtRzhiY3JMNkE2anNLdkdjampadkNFXzdtVVE?oc=5) <sub>뉴스톱</sub>
- 📰 2026-12-16 [Google ya podría tener su fábrica de coches autónomos](https://news.google.com/rss/articles/CBMilAFBVV95cUxOR0pKVkJWOUc0OTgxQVUtdnJVNl90bUdqOWZuQzVPaW41N0V1N0F3U044UGtudExudFJUdklqQmZWUk8wMllFUWpfR0FYYzZjaWJVNHBQU1FueENYUWQ3Vm91bXVpVUxlcTh4RGFDN2p1a2xQa0FaWkIzYVA3eDdUQV9OYmhERUpyWk56VmJ6WEVUT0h0?oc=5) <sub>Highmotor</sub>
- 📰 2026-12-16 [Alphabet could buy Uber to secure robotaxi future, argues Reuters](https://news.google.com/rss/articles/CBMiugFBVV95cUxOUENwMlM0RHk4NC1COVJBYUMtLUUyZlAwdkhURXJhUWs5aXk5bHlvMGFPMWgzLVE2UWtJZUZHUjFaNERKeFRubUpZT2VvN0FfZnR6bXRNd1BzMFBZclJQNU53V0JFTy1UOXU5TGxoTDA0Z0FId3ZMWHQwTTJfSWc2ekhfMVZMZDBmdl9HdXF0ZXo4NVRhNUR2cF80am9GeVBPRl9sWlFoOXNsNEdGSi1Fd0I2aTA2dVF3U0E?oc=5) <sub>scanx.trade</sub>

</details>

<details><summary><b>Tesla</b> (344)</summary>

- 📰 2026-12-16 [2026.44.25.7 (FSD 15.1.2) Official Tesla Release Notes - Software Updates](https://news.google.com/rss/articles/CBMihwFBVV95cUxQWmhFMHhFM29RYVh1V3pod1A4VWtxak92Slp1MGE0X0c1MkRrSThZWHFZN2Q0OXdjSVRGR0ZwYno2MGxwaFVpQ2lkTW41MGZ4a2I4TldNRnpnMlVUZWZNWlZUbko2QWNCSUtLSWgzMmEzSmZiTmJVR2xWZ2hMVE9LVHRCaHN1ams?oc=5) <sub>Not a Tesla App</sub>
- 📰 2026-12-16 [Tesla FSD Wins 1 EU Vote, 0 Final Approvals Yet](https://news.google.com/rss/articles/CBMioAFBVV95cUxOUXFrdXJVdDVpSjgzQm9rVmxSTk90aWkwcWpGYW5kakZUNThsWVdxakVadVRDdUFvYzhSdW1RYldCblc0S2Q4QnFlSmFSVlBicW95dXFIZS1YbV9YSnl6YWxLZlo4Y2VlSHR4T1dDbDJubE1kU05Mb0NCVC1JUXdvZkd2bzg4MlI5WDg2LVNPcEhmRW56R2c4WGladE1SV2pu?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-16 [Tesla FSD for China-Made Cars Must Pass Korean Road Tests, Ministry Says](https://news.google.com/rss/articles/CBMiqwFBVV95cUxOWkNoRDg2Q1hqSG15czdJNUszaEd3TU8wWkNGY3JGQ3VtQm5lRk9zV0NPMW5lNXg5M0lFRXVsQTlFcExiRzN0Z1NvUTNNaDVkVkVET1cyYW1QYWRwSGhhMDFIZWFqa1hXRXBlTEd1aUxzdlFaRW51NWFaYUM3ZWhVUDcyNC1OZ0k3aDZGamhabW9jeHIwYm9JeC01alZqWk0tREhtUVFJZ3ZNSjA?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-16 [Tesla's next big bet after SpaceX is self-driving software for the cars already in customers' driveways](https://news.google.com/rss/articles/CBMisAFBVV95cUxPV2dNTFFwemRtaHFkNkx0a0ZJNW1LcV85OG13c1FzZlM4R2ZjSE9jTWtqakVQREpqX3llNVRPS0U4OEYxdlloLTg1aTIzQWJmZHVuN3BGSS1SZjVib3BvVW8wN2wzRm1fTFRYNGVsTThWV0JQbXp2WHRLaVF0dmU4dUxwWExKX092Y3EwNERYMV9WZlUxdUk5OVJEY2NCZTMxV0xLd3dLMkN1VVNGTTUxYQ?oc=5) <sub>Business Insider</sub>
- 📰 2026-12-16 [Tesla’s Full Self-Driving Finally Gets the Green Light in Europe](https://news.google.com/rss/articles/CBMimAFBVV95cUxPZ2h0YUJzUWR3VzgydTNHUVFpMFJiR01oVG5BWGdKTDY3T3ZuMU5Cc2Q1N2NnR0x3cFY2ekhIWlNGSjV1eHNZWW5kTEIzYjdha00tZmEwSEptalBWa1pvLXlkM2NwY2UxU1ZrRV9yaFR3aEtKSWdpSnFiNGM3dGYyX0pQWXlNcHJ2MG1Ick1fdnE3T0xBdGFENw?oc=5) <sub>Autoblog</sub>

</details>

<details><summary><b>NVIDIA</b> (228)</summary>

- 💻 2026-12-09 [NVIDIA/halos-safe — NVIDIA Halos SAFE is a safety evaluation framework that accelerates autonomous vehicle validation with simulation-based NCAP, DCAS, and SOTIF test suites.](https://github.com/NVIDIA/halos-safe) <sub>GitHub</sub>
- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 📰 2026-12-16 [Berlin Startup’s Self-Driving AI Model Outshines Nvidia](https://news.google.com/rss/articles/CBMinwFBVV95cUxQMS05aWlEcm5QdTN5YUIzd1ZpY29GTjNtQnNoTmlJVl8zdlNEY1Y2VXptUWhubjdmeUY3Uk0tUEJxUkVMdjRWLWVheFNVNHJaQXQwOEgwZFRKVnctSFRtY3FJN1NWMThSNGx1R2k4dndpYUNoMkI4ZjIxcXRnSnlCNGZQUnpjdDVQZlVxSVpMZVNfMUVPcUpZZmkzQXBtWVU?oc=5) <sub>The Engineer</sub>
- 📰 2026-12-16 [Morning Bid: Nvidia halved](https://news.google.com/rss/articles/CBMic0FVX3lxTE1jY0phTDZtZGxfTlVSMzFzUm9IcXFHd2c3YlRrQ0kzV0FaYXRiV3I0OHJxelAtR0pWeVZUcG5WbTIyMGR3VlZ2ZVZHa2JMWHlyTXNSX0dKNGhkOGk4YWcxa0lvZ1ZISkp4UF9VRXU5c1dCNnc?oc=5) <sub>93.3 The Drive</sub>
- 📰 2026-12-16 [Tech Money Flow: Anthropic Leads Net Inflows as Micron and NVIDIA Drive Heavy Selling](https://news.google.com/rss/articles/CBMiowFBVV95cUxOUXdDQ2VTSTRwd3NjV3UxS0xHN25nT3FlLUI4QzNYdDZYdWN3bVZGeWxiUHJJcThXclVRaEFWTEtseDVRTnVjcEw5RS0wZnJnMmFneHBaMWdKQk93TVhNRGdEdVduWVdnRS1kX0llTW1uR2ZhQWZ2dU5PWmlDbmpFSWlMLWt4dG5wS1FXX0FHdjhOSXNtNjNlT2xNeWRyaW0ybG9r?oc=5) <sub>Moomoo</sub>

</details>

<details><summary><b>Wayve</b> (37)</summary>

- 📰 2026-12-16 [Wayve and WMG Build the Safety Bridge Autonomous Driving Needs](https://news.google.com/rss/articles/CBMingFBVV95cUxQUWhfckF5ck1oX2FyekprVUg2VnM4TEhjeTl6V1ExeEZmTHFqRWZCcWpBLVhtWnd6djdKcWpZelo1bzZrdVliR2VWajdxbW16OG9UMXdjTG9XNk83NWU4c1hCT05yNzZITU1DUlJwd2c2XzFHSFhmQlpGV0V0OFpIU01oSHpydm1NZW1UQ1dhcHhrNWRDSXdRZURQcHZuUQ?oc=5) <sub>The Futurum Group</sub>
- 📰 2026-12-16 [With AI set to transform taxi services, drivers keep faith in human connection](https://news.google.com/rss/articles/CBMiiwFBVV95cUxON0Jrak1VYzBHQjh3TGtiZjdiVlJLYldpeWZpOV8wS3l6a2U4Y2pDenNaNE5ldzcxWGxaVmY2eWtTaFFWUW04ZHdlcXhQY3BlZXdBSjZ2MDNidXZUYjZVWERnTnVXZktuNFZfV20zVlRwRlNiUDl6eFNaM1h3MEJmZDAyQ1JQaEVyb0NJ?oc=5) <sub>The Japan Times</sub>
- 📰 2026-12-16 [Top 10: Europe’s biggest funding rounds of 2026](https://news.google.com/rss/articles/CBMiigFBVV95cUxQVE0xbUJBSU56Nkh1ZkZJYll5eGJvdGtXVkNZbE51SVRPMDN4aXJPQVdpYUlEZS1ISmRKMUx1OVAzVzNiN0p2N1BMbTVBbklYcjRjODZQZmF6cXhlM2hqOER6cUx5WWl6Y2pKUkZKd1NldldmM2NFRUtoY2g0Mi1Qc3Qxekw1VTJHR3c?oc=5) <sub>EU-Startups</sub>
- 📰 2026-12-15 [Valeo and Wayve to Develop Point-to-Point Driver Assistance & Parking Software](https://news.google.com/rss/articles/CBMirwFBVV95cUxOOU1UOGxjQTNHM0VQMkhBaUprcmFVUHYzcXJ1Z25LWnZCUk1kOEdTRURmYWRFY1B6dTJnOGg5QlB1Q25qbDRrRmVMc1B2NUFVbmVLMG5HZjJGVWEwZTFHOGlQdW1PeVZZYXF0Q0JPY25CVzNXcXVYUjFIY216SldWa19keDMtQkk0NXoxckZJcmxVQmxDN2RiOVdTNlZYZ1dUeHNQU3dsN0V1VDc2NDQ4?oc=5) <sub>Future Transport-News</sub>
- 📰 2026-12-15 [Robotaxis in Europe 2026: Paid Rides Arrive, Drivers Stay](https://news.google.com/rss/articles/CBMilAFBVV95cUxPOHY4dEM4U2dSZTU1ZlVzRXNjM1ZiXzhKeHo5UXFXN0FsUmdCRjltc1JkOHRvSVBVRVU2NlB1dzE3cktDcFVHeFZkNTdLVWF4M1pDbFpOblJUeGhUX2I4U0ZTTkNXamZ0RmdFMnJxajBVQVpVTmxidEJ1VFczVEhwTktPNTBCQlRaYVNESFJuR0dpR1lx?oc=5) <sub>Technology Org</sub>

</details>

<details><summary><b>Momenta</b> (188)</summary>

- 📰 2026-12-16 [Momenta, Mercedes-Benz and LUMO demonstrate luxury robolimousine service in Abu Dhabi](https://news.google.com/rss/articles/CBMi3gFBVV95cUxPN0xwQ09NaGVETWxESlFwbENjU2RxdURsTUxYV044SnpuRFNKdWxuZ3FfWHBjVmR0eTRVc3lTb2RidGxMZFAxVFgwM29HWHpjeDVxdFB4S1ZUenhZNndHQjF2YWFETEY1TXg2NVlXQ3ZDQV9kMWtJM1pYc09ic0czTUhSdzl5eXlZbHlxSENtZTkyTmhHRTJiZGs2VlVoaC1kaWUzWktYSXM4TUxkYkM2TE94RUVKaURWdHVCZ3JKSXd4Ni1fZ3pqWkpqeHk5Z0RmOGdhdUNOc0p3MzluVXc?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-16 [Used cars carry driver data. Who must delete it?](https://news.google.com/rss/articles/CBMihgFBVV95cUxQWk0yWGhvUTRxbHlLRS1iREI0T1lLOHg0UjY2U0xoM0thNWpuMTJJNEJBdWhUTU1sRXdRV1lVUHBkTmJYZUVHQjY5UmdiY2s5SV9CcFFsblR3MXE4T1JkSDZzRUNvUmx0VzVFUFRoSFg1OVl3NUtMdW5qQ3FlM3l0MDQyQ0c0Zw?oc=5) <sub>Automotive News</sub>
- 📰 2026-12-16 [新款宝马7系到店：3.0T轻混+Momenta智驾，D级豪华车也来补智能化](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1ZU0lGY0NBdGE1ZVFBRTlzZmRfYnlFclZFWlBCbnBjamlaUFhacmVFMDVDOWJQSkNKQkFxdWN4S1NnUnNfQzBCRGctSEU2R2diS0tZcUxLT0FNbkE?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [纯电GLC：奔驰的“杂牌车”偏见，Momenta治得好吗？｜视频](https://news.google.com/rss/articles/CBMiW0FVX3lxTFB4cFVteHIyTlJkbmVRWkJ6emlySEVJVkExeS1qd0NmRlRVUEo3d19iNU9TMFFGM0dWWlA2eFMxc1FYc2NIQ29Fb1pnbDhBZmNzcV9BT0pFSWpxaFE?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [宝马iX3还是宝马3系？26.99万起的纯电SUV值不值？3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9IdzVtZWZDQ1FfWnF1ODVOX1EzT3F3LUd0aTY5ckRLcjVSVnlVX192MFFyUk5fR2VZZEhnc0F1Z0hVRlNCRlJDbG9uOGFiWnVqc2YyV05LbFhvUmVWSUFF?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>XPeng</b> (345)</summary>

- 📰 2026-12-16 [XPeng's hands-free driving system set for 280,000km of testing before Australian launch](https://news.google.com/rss/articles/CBMiqAFBVV95cUxNLXdLZFRKamhVVE82S05kYjdEN194dWNGRDdIRWhRVjFDaXBjc0dOOWs4dE1Gdm9kU0gtUEVPRnFnZ2syX092aVJ1TXhHbExpUzdtckprYzFiQS1BZjA1QVpuaE9SR3dnblFUaENyckZubWVXVFZnWnlrQXBtWThSdl9VV3RHRWFxS21BckNVN0Z0S3dsU21TNEpUWFotZ2xhM1oxY3NlRDk?oc=5) <sub>Drive</sub>
- 📰 2026-12-16 [XPENG establishes Hong Kong R&D center focused on robotics, general-purpose AI](https://news.google.com/rss/articles/CBMi0gFBVV95cUxPV2JEcnh6R1Fjc01OTFdwbkVXNGJnaXp2UUVSR0E5OEVJanpJNUZFZ1BtYXdXOTFUVzZPeC10UTcwWDBTM1hXYVBJTU14ZzBrMFN0REdRZjB2ZGNMbEszMHFyS3F4TnFDRGJHMWNzMU5MM0U5SFpiWi1ncHM1S293R3UwNUVkNWFzZENkNEZENmRvcHFIZVJlQmRCcUJpNkQyemc0aE1obl9ra3Y2LUlJUFdlRGFlSjdfWDg4WXQtdkhpQkx3ODB0UWJ4Tmp2RHBydUE?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-16 [Tesla wins EU approval for hands-free driving after name change](https://news.google.com/rss/articles/CBMipgFBVV95cUxORTNWTEJNUkxYQXhsbHBEQm1lQVVaalppb0J0aUJfaGx4RFFJb3ZYVTA1MW5vOHM3WGlSSm1nblI2aFNQTG9sUlBvcTlwLWJ6V2ltcU1FcGtLWWhvVnBUaTMzSXVsV29pYm55RWE4LWZFcFNMU0Y0N2ZGYi1ReHBfdGdvVUppdWIySldsTVRJblk0ajlDZXJFR191Nk9Lc2NGbG1kSEVn?oc=5) <sub>Autocar</sub>
- 📰 2026-12-16 [EU countries vote to approve Tesla Assisted Driving across the bloc - ArenaEV](https://news.google.com/rss/articles/CBMiqAFBVV95cUxOSVZSaEFnYnNnSlJGQ05ncUQ5VzYyS2stZ2g5cExoaUpYak9DbWpRdFc2N0g0aVNoZWpDRDVOYVNoWmVMVHNnZC1uS1lCRWlIaUJCNk1pMm9rLWRZZEE5OFgzME1qOURzUlVNTlZQWUV2LTdHRFRIWU8yU054T214SXhZcjZ2MEtERk44aW14cXpDamQtajlIOHczcWVjcmo5dHFjUHV1UXTSAaQBQVVfeXFMTUFGeGt3Q0pGSXBCSjFOWTVXZVBZZVowZzFmRE0ycTl4WlpVWEQ5dXdFc3JiTDdtLTRYakpFT2lDak5uRlRGM2E4WER6LXFMLVNuakNnNThfVF9oQXZoaEQ1dUdjVWg5V0lOVzVEcDVfWThYbzdWUjk0UEJ0Z1NqSVhrR2NMRjJ4RmpFXzBValVFQnBiMnRHV2VMNEQ3YWxvRC1QSFM?oc=5) <sub>ArenaEV</sub>
- 📰 2026-12-16 [XPENG G9L Pricing Confirmed for Australia: from $74,900](https://news.google.com/rss/articles/CBMib0FVX3lxTE56TTlfcWVmQUZxNGxLVFZiUnI4eFc0T1dMcWlqZUR3YmhfTWtFNXdQaFF1NDVIbnJ4ODZseHRWQXZGRjdzYWNMR1ZSek1ZQzN4NGJVeFN4VkJFbW1ZMW14VmUwUkdkaHpTUm9PbW1fUQ?oc=5) <sub>XPENG</sub>

</details>

<details><summary><b>Li Auto</b> (200)</summary>

- 📰 2026-12-16 [NIO-SW ES9 Obtains L3 Autonomous Driving Road Test Licenses in Shanghai and Hefei](https://news.google.com/rss/articles/CBMihgFBVV95cUxOVHg4S1JKVXkzRUdSaHRKZ0FUazV5QlYxLThXTldrLUJaVVE4YkFGaDR6anI4Nk41UTg0WlRPWEh6QmhjZ2ZDQTVQU2t1LTJrSXVfaWx6QS0xTWZkMG9GQXlaVnk1Rmlyc09xOGF5OEZvRXE5MDJjU3BnMTV5dWFaelRYM3luZw?oc=5) <sub>AAstocks</sub>
- 📰 2026-12-16 [30-40万家用买啥车？3个维度说清轿车SUV怎么选+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE1uQTBrc0hvellaREJWX0NwNUdYWVlfTkc4ekFCN2xrRGZpcXI2OW5nb2RyUld4ajY4TUhISVdhYXFqdXlpSTkzVXVUNkQ4WkFCOWc3UTQxYTlWT0tDUFp6UFBqV005Wko3Q0stWE1PNkxiUQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-16 [25-30万增程车怎么选？5款热门SUV按座位对号入座+FAQ\|多车导购\|中高级车导购\|新能源\|理想汽车\|理想L6_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9KZW1aUUdxa3JLVWQ5V2x0OG9wT1JWck9iUmx6TWhFU0Z5WmhndWpFOVhJelo0NWZXc3NBYWNVWGk2WTEyaUZGaG9KUU0zX1BhSzZpdFlLRHhFdXlLREhn?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-16 [哪些车有VLA模型？2026年量产上车名单及4款代表车型解析+FAQ\|汽车技术\|国产\|魏牌\|长城汽车(魏牌)\|蓝山_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBWeTQ0UGtsOUdtTVhhNVhOaFdEc2YySEFuSlhueUZ6eFVQdXJYLU85LWdoNHgxNThNUWxrdVpxZzVGM3AzdmdVSjNPU1pCWVk2U28zSEVqcnZILWVxOW5J?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-16 [25-30万纯电车买哪款好？理想i6/小米SU7/Model Y实测对比，3类人别选错+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5pZktKVWwwc2hFOUp1Z01TOTgtZW1QdENOWmo2WkF2TmhwakxZaHEtZFIzazgzLTNZRW5kTGo3X1VEcXpRT25rUW5aZldvRkd2dmh6a2xYRzQwRHBaOFJj?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>NIO</b> (250)</summary>

- 📰 2026-12-16 [NIO ES9 Approved for L3 Autonomous Driving Road Test License](https://news.google.com/rss/articles/CBMivAFBVV95cUxNRG13Ml81U3VKWENEYzlfZF9TS1lKaUhORi1lWWplMUFjMXZFR1g3czBfVUtzVzlRUC1BQThNcHpZMFRiOUo0MHNTUHNuRFVsSDVXZ1ozY2hTUTNKNG8xaFZaVkJSd3NudUhLelFUZmRscmx6N25tbFhuUUZTVzUzbEJKdGdVcThoZ2k3eHJSZDhNZkNhZEV5b1FfZkc3YVhQZl80RkEzYVVKTndvcG15a1I1VzMyOGszTmc3OQ?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-16 [NIO-SW ES9 Obtains L3 Autonomous Driving Road Test Licenses in Shanghai and Hefei](https://news.google.com/rss/articles/CBMihgFBVV95cUxOVHg4S1JKVXkzRUdSaHRKZ0FUazV5QlYxLThXTldrLUJaVVE4YkFGaDR6anI4Nk41UTg0WlRPWEh6QmhjZ2ZDQTVQU2t1LTJrSXVfaWx6QS0xTWZkMG9GQXlaVnk1Rmlyc09xOGF5OEZvRXE5MDJjU3BnMTV5dWFaelRYM3luZw?oc=5) <sub>AAstocks</sub>
- 📰 2026-12-16 [CATL wins 1.64 GWh energy storage order for Mexico's first GWh-scale project](https://news.google.com/rss/articles/CBMiekFVX3lxTE1UbWd2WTlTamJjZU5zLXIxTkN3MTlKMmdjUkhCYjBnZEdXX25YYVVHbGItRjFxSWlYamlVWVJFajFwQUF1QXA5aVFXODJRS2lrdkVZaEQzRGtCZTUyTjBsSnNUODlwUkhDbE5KbEV0R3lnckt5QnZaR1hn?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-16 [NIO-SW Launches NIO Power 2 Station; Nationwide Charging and Battery Swap Stations Reach 10,066](https://news.google.com/rss/articles/CBMihgFBVV95cUxORXRuQmRvY3dBU2xJNV9VOEU2TmJtaTM4N0JBMTdfbkMzbkJJM1Y0TFVTYXNpblZiTjBuRHBVT2lNd1o1SXNVSzRLNDVOUjQ0bDVwSjZpQ0pNM29CbDlDN3hFSHYzQ1pqcTFEQXlwbXQ3UXVKakNic1QybTNXWjFQdC1Jck0xQQ?oc=5) <sub>AAstocks</sub>
- 📰 2026-12-16 [BYD launches third-gen Qin Plus EV in China starting below $15,000](https://news.google.com/rss/articles/CBMifkFVX3lxTE84TFNmSjZvT05BbWNma2xVUzVTV1dGMXBiVmJEbjhUYWlPQmhaZHlrZGRUQWprTnl4eG9PQ2xSTUJVZDU3RkdhYW9PYURhbFNNRjdPMlhheXU2cmJiT3dPR1VjNHFpYy0wLUZydEUxOUhxVzBway16SGtpSkNydw?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (356)</summary>

- 📰 2026-12-16 [All-new AITO M7 officially hits the market, starting at 289,800 yuan](https://news.google.com/rss/articles/CBMixAFBVV95cUxNa0NRNkM1d282MVBfMTUzWmtFUkdNazR0RGtNZ3hGNktJWkFDSWh0SnNMbWhXZjVCTndvUDkyLVF6dG4walFfdDh0TS0xUkdfYl9UcE1fdXo0Q3VEQjJNVnQwSnBTcENCWTJHeWl2aHk4Vjk3ZC1UYmtVeXpfN25GX1p4OTFNQVJVQUxzSW1rUXhpRTdoT0ZxMWpkcDdJbTJUQk85TDNjV0RwOEVhbm45S2pJRFU3MEdRWngyNjJCSjBYa180?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-16 [AITO’s New M7 Opens at RMB 289,800 With Huawei ADS 5 Standard Across the Range](https://news.google.com/rss/articles/CBMic0FVX3lxTFBUTVluczV6ckc5dnlLdGpGSjFkYm1HRVYtVWVBYk1IQ1N6cHhfd0czMHRZN1BLcmY1VGdUbUhSb3J3c0pBdG9BRURUUDBjaHZMcHZZWTdyS21WckR0dXpBYUdMd1NsUnR3cTdneWRUMW14LVE?oc=5) <sub>Pandaily</sub>
- 📰 2026-12-16 [BYD’s assisted driving fleet passes 4.41 million cars](https://news.google.com/rss/articles/CBMikwFBVV95cUxNM3I3WlM1ODNDTHYyOXhsOFVQVjVLTWxzemhlbTRJWkdiS2VFR3FMRWlfMldUX044bUgwbVRVTGQ2UGtEQUxxa3RwNS04cnJMbUNidzJzRHVob25TbG1hM0JQRDItd1dsYlB6NmVjVVRLRVdjQ1VTaTNsY3hFczBFZkROZTdZcnBmYjF3Yy1Wa0swUHc?oc=5) <sub>CarNewsChina.com</sub>
- 📰 2026-12-16 [China's AITO New M7 Launches at 20,000 Yuan Lower Starting Price; Richard Yu Says Huawei Leads R&D and Builds in L3 Capability](https://news.google.com/rss/articles/CBMidkFVX3lxTFBHTjZnTkhzVFZfTWU5S1BaRWFGTGNhZ245Z3pnX2tOSmtDR1hKZlNVWTZXYUllM2lZbE05U0gweVA5b1F0V1l3THp1Q3hDVkVPdnF2V1g4YmpPejhBUFE5UEo5QjM4dVRpVHNOaWRRUU1ESjVNakE?oc=5) <sub>finance.biggo.com</sub>
- 📰 2026-12-16 [Huawei’s 2027 Aito M7 SUV Gets Cheaper and Smarter, With Up to 715km of Range](https://news.google.com/rss/articles/CBMic0FVX3lxTFBENWxrc2lmaElPLWtnRFlfcnFHUkRYSHVsM19Ca1dpTVVOSHlPR1cwQkdHcUM3ME16UkJCczZQOU5PVWVadHhsbXpPVFc0STVxZDIxUWVuOHIwOEVMSEJoYjd2cG9ySEM5SFZWU0VZMFJUQzA?oc=5) <sub>CarSauce</sub>

</details>

<details><summary><b>Baidu Apollo</b> (37)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-16 [百度萝卜快跑迪拜再扩区，运营面积达 200 平方公里](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5BNW4xZ2pKU08tY01nQWEwWGxRSllqQUJ4MFlCWWY1c0Jqb0xDM0RLRV8wc1JsOUo2dktuc0k4WnY1bkZxLVl5enJrTnBmOVF3eHBoU194eEFlZ1k?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-15 [Driverless taxi begins service in Seoul as South Korea chases US, China](https://news.google.com/rss/articles/CBMiwgFBVV95cUxOMWxfQVFZRXBFOERmY3h6Tk5IczcwSlNERDNuYldWOGVueW9JdWRyZ1FldmFvcUNkTUJsY2czTFBrSW95T1BLVE91ZFRWYUYyVXEtX3hMM0UyVU4zakNkYVh1S3V6aF9KNkktbkdQWTN2ZVMwYnVzZlBGMV9VdXdtdHRaQlFRVDNvZzhTR25lbmFZRU42b1QxYUhLOTlYWnBudFY0dFdvR0h4RGgtSkRmU3V6Q0h5eXBZNnpVM3doMlFVUQ?oc=5) <sub>Bangkok Post</sub>
- 📰 2026-12-15 [迪拜 200 平方公里的无人车，今晚7 点前都能叫车\|萝卜快跑\|百度\|无人驾驶\|迪拜_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE1qcDVZM2EyQ1JmSFVlUEQyZW9QUEZaYnRXODUxWFZMQUxFMVRzYUlQdWZLLUJRdldpQmktQVM2QWZCTnpOMVdheDNPRUhpN1BnMDIxZmhFRVFsUFlPc2hpS2FhVQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-13 [Uber Is “a Steal” in the $60s and $70s, Says Jason Calacanis. Arete Sees $46. Who’s Right?](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNSE5UTHR3ZmxNd2liNmpkemhIT2VwT1hFUHRRRGEyb0xBaEVvVDJ1ZWYweW1pNXJVTU0wV0RHT0NuRklXYWhFYzF2cnAwR1JvS0RqbDZEZjJpSV8wMW01Ulh1TGc5SVp5QlhJRVV5QnJPZ3VCSGtMNXR2cTBYaS0tSnVfSnJWV3J2cjliNl96WVUzcUV4T0xiX1dLY19BNzhKalU3OXVub0FQQQ?oc=5) <sub>TIKR.com</sub>

</details>

<details><summary><b>Pony.ai</b> (149)</summary>

- 📰 2026-12-16 [纳斯达克金龙中国指数收跌1.20% 多只中概股下跌显著](https://news.google.com/rss/articles/CBMicEFVX3lxTE5BQjVNVHpTVlJxVnV5b3ZmVlpLUVhvOFVVOVJ5Q0NKWWY1SU1DNnlTTl91M25odC1NTTVEQkFVZzRjcVZ2MG1PZmZ1NFV2RDBEYUVjbUNTN2RuaGdNX01OV2RBZ0MwMDRRd3U1OXhBblY?oc=5) <sub>中华网</sub>
- 📰 2026-12-15 [Pony.ai — Ten Years in Motion](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNQ0NNVmpLZ3NqWGdpYUdCOXhwUDRkVGNXanZiMENfZTNYTUlBVWxtaXZDQVU4a0pBSkpiLTh4cU9kRmM1RVlTSmE5ZkJlamlVZDJZalVyU19FVEItUzFvczhsM2czMlpUYXBCaFlCQkVJV2V4TGVMeEdBVWN1OE5JYjlrR0lFRGs1?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-15 [Chinese Robotaxis Head to Europe via Uber and Bolt, with First Vehicles Expected in 2027](https://news.google.com/rss/articles/CBMi3AFBVV95cUxQeE5HWG0xbC1lcGhaNnVFTzlCMGRURS1fd0xQY0pNeXhHZ2xsN0VveW43WUEzOVVDbktzNDlRSnJhSHRfNEhycHB0ajdxVUx4MV9FQmRHUGpwMUs4Q242Z1lEWVZFQXg3WENxbFM5OEhRMy1hRlY4Vjd2R1RRM1ZZbXFjUkFyRGROR3gxZ0lOX3QtUnJwNjNBU3JOcDRRZXNUQldzb3BZSXFHWk9HcmNoOWI4c1F6eUt2Qzc4eHE3M1JDVzlmZU16ZGFhZmxESjUyY1l3aG0xQ0NvZnM40gHuAUFVX3lxTFBvUDdaZzNTRDFvYUNVRmhNcDFmMWFGY0U4WVd5VF9NWW9xcTlVSG9HSnBBRERRNG92dWdxWnZRaEEzaXI0VFNBb2pDLW91UER1UnUwMnBPVW15MTBoWDFuQ1pxTWxydXB1aEFvM25WQ1loVEFIbDdaMnJIMVBpNkZTOWpIc2ZUT0FTalJNNlBBOGpaRl9lalR3TG5TVzlBdDdEcU8wUVVxaUVxVGJHejhkaTZIMG9pMjl4ZXNObTdkNnhQVEc3TjczVWdfVUR2emk2WnRPbHVSNUc2Y0lIZW85MkstY0RMYklEclpZR2c?oc=5) <sub>Металлургпром</sub>
- 📰 2026-12-15 [Musk: Tesla Maintenance Costs Are “Already Much Lower.” That Makes Cybercab’s Cost-per-Mile Math Easier](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQR2tlM0dwY3JPNTJCZ0lvbkQwX3JJX0JHQUk4MEtrTWl5T1lWbGR6S3RVcWdhTE4yUm8xY3QwZm1ZbThtd18yVkt0ZThTWDdpNnlTLVVnNURqM0RxRmN2RVFfaTh4bUxyVjZLR1F2ZEJVckhYWm1pZ05Id3FrWHV4RUQwaGtIVlNHSmZJTG5iTVh4R1NlVF9DV3Q2OXpub2t2VnJVQy11TGpIb2RoY0pieXhaUkhKaEc2emRQeE9yakdIME0?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-15 [港股人工智能股走低 小马智行跌超6%](https://news.google.com/rss/articles/CBMieEFVX3lxTE9rbmd3bXp1TVl6MmxGcWtWWFM5bTZhYV9tR0tpQk4wbnFtVnNnRnI5R2ljYVVJQnBNRTVkZlBERzdnbWxNbE4wZDFya0xmWTZweVYtck9WSUpjd2o1bF9PMHZwRzhzeUNuTXM4TXg4Rnl2UHRucXUwUg?oc=5) <sub>新浪财经</sub>

</details>

<details><summary><b>WeRide</b> (173)</summary>

- 📰 2026-12-16 [Driverless taxi service begins in South Korean capital](https://news.google.com/rss/articles/CBMirAFBVV95cUxQcXJjR1FSMVpPY1JHY0Y1R1hfT2xNRFF4WFBQaEhEMjZ5MUNpSW5sUXRDa1d5RGE3cWsxcEIwLWxiUGFVR21ubUpnUl9SVUd5VWNsTnhFWE1vUlJ0NlBfbDl2UGYwZTJXT05ER0kxTDhWZk93WmdiV1pDdThkZjFyVXJGVXZwN2Nmc2NOOXpibDctaVltcWw5TWtpeEtXd1lZN2xSY3RQaFEycC1j?oc=5) <sub>ABS-CBN</sub>
- 📰 2026-12-16 [哪些车有端到端大模型？5款主流智驾车型横评+FAQ\|行业新闻\|限行\|15-20万suv\|深蓝汽车\|深蓝S07_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTE52UGR5MEhFUEVFbFBKdk1lYkFNLVp4UVE5cXRPb2dpSDh6ZHB4eGVFeUxCTnQwNGJwZV9kWFZFQXpVV3VJYTc3X0dkNWw2QlcxNFdKd0dFOHNxTW5JZ2R3?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-16 [AION i60 520宁德激光版多花1.2万值不值？3个维度说清+FAQ](https://news.google.com/rss/articles/CBMif0FVX3lxTE92OHlYbktiOXViZDMwdFJQVmstUWY2Y3FGU2dJaXl0c2hPN1dfMWlTZzVZdmhOZzRJUHZpY1ZBUllNSFNjbklLMVVMS1VTX2g5U2xsaW5MZnJaME5aRkZMblR6MEFtcDVuTzZCNEIzM1NWcXAxc2x3b2FEZ1c0bnM?oc=5) <sub>新浪网</sub>
- 📰 2026-12-15 [Chinese Robotaxis Head to Europe via Uber and Bolt, with First Vehicles Expected in 2027](https://news.google.com/rss/articles/CBMi3AFBVV95cUxQeE5HWG0xbC1lcGhaNnVFTzlCMGRURS1fd0xQY0pNeXhHZ2xsN0VveW43WUEzOVVDbktzNDlRSnJhSHRfNEhycHB0ajdxVUx4MV9FQmRHUGpwMUs4Q242Z1lEWVZFQXg3WENxbFM5OEhRMy1hRlY4Vjd2R1RRM1ZZbXFjUkFyRGROR3gxZ0lOX3QtUnJwNjNBU3JOcDRRZXNUQldzb3BZSXFHWk9HcmNoOWI4c1F6eUt2Qzc4eHE3M1JDVzlmZU16ZGFhZmxESjUyY1l3aG0xQ0NvZnM40gHuAUFVX3lxTFBvUDdaZzNTRDFvYUNVRmhNcDFmMWFGY0U4WVd5VF9NWW9xcTlVSG9HSnBBRERRNG92dWdxWnZRaEEzaXI0VFNBb2pDLW91UER1UnUwMnBPVW15MTBoWDFuQ1pxTWxydXB1aEFvM25WQ1loVEFIbDdaMnJIMVBpNkZTOWpIc2ZUT0FTalJNNlBBOGpaRl9lalR3TG5TVzlBdDdEcU8wUVVxaUVxVGJHejhkaTZIMG9pMjl4ZXNObTdkNnhQVEc3TjczVWdfVUR2emk2WnRPbHVSNUc2Y0lIZW85MkstY0RMYklEclpZR2c?oc=5) <sub>Металлургпром</sub>
- 📰 2026-12-15 [Geely Starts UAE Robotaxi Tests, Swappable EVA Cab Due in 2027](https://news.google.com/rss/articles/CBMipwFBVV95cUxQZHpSU1hCZDRVM0NVQy1sOUp1cHJDSzFoRmJ2OUVjeHo4V1ZLd1llNnF5N3VXQ21jamZxUndlUWs4N0NvMi0xb2xUY1ludkdwOURzcnZ2amNFZXVyU0poQmVoYk5OUlVBZTlyQzdkdHpJSUZ4SmhfSGZ6MlMwXzdTbXpaT05oTy1iWWN4Tzl3RXM5SnUtSlRHOFhLc2RKZlNxVS1yMFFnTQ?oc=5) <sub>Electric Vehicles</sub>

</details>

<details><summary><b>Horizon Robotics</b> (117)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 📰 2026-12-16 [[News] Horizon Robotics Says S6P Driving Chip Unaffected by Nov. BIS Rules: China’s Auto Chip Impact at a Glance](https://news.google.com/rss/articles/CBMi5gFBVV95cUxQSjZlUFUtcFJ6WG9BTXllZEtMckNfbjFYdlVCZXpqUlNuM0JWaEdxeEMzVmozMXZvSWZhNmt4dVB0NVh6RUgxZS1XSm1yeVlhRDl1RGpLX1BHb2pmVE41elVMSXU3cTFWVWU0LTNwOEZsYjR4dGV3VVJtY0RXYi1TTFhQYjlGUG5GeS1Wa2x4bUpuUFdSREdOR1FxYkZFOFg0UWJzSnV4TFloejRVUXo1d1pvZ1hsd3JnQXBHRFd4VzVHZDh3NWlRUHdFSk1XbGdQck54SHNGZnFXZGVIOE9TLVEwR21yQQ?oc=5) <sub>TrendForce</sub>
- 📰 2026-12-16 [Horizon Robotics says its 5nm S6P chip is unaffected by US export curbs](https://news.google.com/rss/articles/CBMigwFBVV95cUxPYlJVdF84QS1VOEljUEMwUEJFTVlUR3VpYUtSTi1TMllQUVBITGZXQlp4bFcyWTBlYWd0SXpGSzR2X1FsSWxzaWkyWkcyTF9PN1VIWXlLdTRlSFdqbnJKLUF4dEl1d3VMSms0WUhxMEZlVjB0dEVpUWp4VURyZllBb2c5Yw?oc=5) <sub>Crypto Briefing</sub>
- 📰 2026-12-16 [Horizon Robotics Says 5-Nanometer S6P Avoids U.S. Export Curbs](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5DUU1IX1dtNllXdENTa2V0a1RtQ3lyMHRLb3BCall5akJTdTNiZWx6V0lta3lmbUt0Mk9tNTViQm56dV9RbnFtcURHM1RhbllRaUU0SEYyemw1Z2M?oc=5) <sub>www.tokenpost.com</sub>
- 📰 2026-12-16 [地平线余凯：确认星空S6P可正常生产发货，不受BIS新规影响！](https://news.google.com/rss/articles/CBMiiAFBVV95cUxOeW81YXM4a05HS0NUNWh5VW53Tm42RFE0clhZUnhDV2hqQlJ2VFFkR0hYUWp5Zl93Sy01ZmIyeVQ3ZFdlcmxiWWpUVGVqUHdubXZHN2JVVjJTV1JUTzBENTNudkptVmxhM0pQWmNzV0hfbVFUSVYtWTJSaGRvN2ZaN2Z6b2FJSnUz?oc=5) <sub>Sohu</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (25)</summary>

- 📰 2026-12-16 [AIVA ME7 12月21日盲订：赛力斯代工，用豆包不用华为智驾](https://news.google.com/rss/articles/CBMiW0FVX3lxTE04bjlOa0d5d1c5a1lxNUZDZVpSMXMtQllrMEZSQldxTGlGNEhqeWtYNUd3Y0lBTHJmLTdxVXNETEpUbS1PWjNPZFhLdktOTHBPR2FCeVNMMm55WXc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [哪些车有VLA模型？2026年量产上车名单及4款代表车型解析+FAQ\|汽车技术\|国产\|魏牌\|长城汽车(魏牌)\|蓝山_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBWeTQ0UGtsOUdtTVhhNVhOaFdEc2YySEFuSlhueUZ6eFVQdXJYLU85LWdoNHgxNThNUWxrdVpxZzVGM3AzdmdVSjNPU1pCWVk2U28zSEVqcnZILWVxOW5J?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-16 [837km续航+豆包座舱，赛力斯"脱华"首作靠设计够不够打？](https://news.google.com/rss/articles/CBMia0FVX3lxTE9Sc0tmWTBnbVRBT19EZ2ZqM3cxdm1yeWlSWnh0Qll3M1hCZDdFcmQyYS1FSnQ4eVVibU9HWEp4Yzdid19lY1lXVnMzamVNWk1WUkl1N09IU1lsNnRFQU9mcjFtX2phX2JzM0Y4?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [又一全新SUV将上市，问界M7同线生产，配豆包大模型，能走量吗？](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBZUkh2SnBDbkRQVzNMMWJsWVk5VE84dTRzU1BVVGJuLXZPUkhiZHFuWlkzTVRGODg1dVVxWE92dEdZdVVXSjREM1Z5dTdlZXpZVHlpLXhtOGd2MkU?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [瞄准YU7！赛豆ME7实拍，撞脸保时捷+571马力，配豆包屏+天际屏](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBIdl9VWUtlOV9ldHZKUzlUM0RPTzUyNzU2czUzQW43RTNDWVdZMWNsWnlUalowVFhxT05ySWRfVFhUSjZqa3ZHb244b1o0RXJ2NUlpRFlralBqOE0?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (18)</summary>

- 📰 2026-12-16 [Musk Thanks the EU, Which “Voted Overwhelmingly” to Approve FSD. Is Europe Worth $1 Billion a Year to Tesla?](https://news.google.com/rss/articles/CBMixwFBVV95cUxQQURjZml0WFVRc3pocE9BRExyX3pTeEpFbFVCNUQwbllSOVF3YUxtczBKQzVQaW1yWkdGYXZuSklmaEJJRDhYTEVVRmN6M3I3N3dGVjBnWnJFX0M5RjJ1RHJvQ3EwRzBjN3NFN0NabnNzOVBEQ0hoSFd5dlkwYmlhNzhFTzRjR3JzQjhGclFCWUR2bEZybGVUMnpQcTgtOWEyN0g1cFNPQ2lGRjJQcEc5ZmRkQmNzNklzOE9Pbm5pcTl0UjdYTFg4?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-16 [Qualcomm Completes Landmark aiMotive Acquisition, Bolstering Snapdragon Ride for the Autonomous Era](https://news.google.com/rss/articles/CBMiaEFVX3lxTE5Qd2F3YW5XazJsVnA4QkF5cWZwV1ZiemFTZkZkTVdKamUta285T0ExQnZtMm9xS3U5ZmhKYXdNRndKcXlweGRVU2QybWxZLTg0dGNyc0xQQXNqTjV4U3p6eXFJQmc5Z1FW?oc=5) <sub>TechnoSports Media Group</sub>
- 📰 2026-12-15 [BMW M3 Electric: 850 HP, 4 Motors and 650 km Range](https://news.google.com/rss/articles/CBMie0FVX3lxTE5SdXZPcFZQdnhxQ0RkZ29GeUljSUlpNnpYZzhKTUZkLW5FdWxxR3NiTnRScDYyQlR1aTBLMUpLbGNPUjFfaXNTZTc0WTRXSEs4TVlsMUVWUXhqNXMxMm9IeDFrbE1QdWlreDF5LVNKYUpFZlJJYk9ZdWh5Zw?oc=5) <sub>Electric Cars Report</sub>
- 📰 2026-12-15 [Tesla Soars 5% as FSD Expands to China and Latin America](https://news.google.com/rss/articles/CBMijwFBVV95cUxORllhckZWWHg5TUswRER5QU1KVG9NMEhqVFR2VkhKWTdDcENaQ2pLbnkwemg4UnlWWHNOVHNBNXBRVHJFeGdTU25ZSWFUZVhLb2p1N2IyNGsxck14R2FjN0ozQTBIeEdyNWJOWVNIQjItOFBZbXpEeE1CZTJHajMybkhZODhwcFJpYktOelVkZw?oc=5) <sub>JournalArta</sub>
- 📰 2026-12-14 [Micron ships first automotive LPDDR6 samples for AI cars](https://news.google.com/rss/articles/CBMimwFBVV95cUxONTdLYnktZEpOSDlaclluWUlCZkVocTJuNkxRcElVNWgtampvUkhMVHZsZnY4LXpSdmNCMVliUnhOMmx2VzFVMGEwdVNyOEZRaUZmRDBjdF9JUDNJTmxtMWl6dVR6ZkpQLWZERkM5Q0k0UnZfelJXWGZnMTBkOHJrN2Y0bUhFcnEwdm1KYVAtT0hFN0NvQ1BfRWZzRQ?oc=5) <sub>Bisinfotech</sub>

</details>

<details><summary><b>Aurora</b> (47)</summary>

- 📰 2026-12-16 [$AUR Reminder: BFA Law Notifies Aurora Investors of its](https://news.google.com/rss/articles/CBMipAJBVV95cUxNODVCMFlZVEhlTlNmY1ZRaXZKX1A0eTZhX3NaU2lsNGhQX18xQ3ZtYlFtNFN1LUtwYTlGWlZfanp1R0hNbGdNNFNsZzhWUW16SC00TG4teWUzUG1UWUt0allqLU9YZ1dpSkNvLWNqWWxQNjd6SW9uQm5seGZ1VGRfRVlGQmJGNWZxQ0x0TXREMjE3cnMtelB6SDRWX3NuQy1WelJCMzJVV0cyd1RhODctNGk3aW44dnBfSzRGYi1FdGJSRmNLQkw3Ymd3YXRNbmZrSEdoeHZTcXh0TmtDT1g2aGZNQ2g3dWRadXp0SlpJRkNWLTdaanh3blZmc2x0NmR2aFNrWHg2T2laaGpPX1ZiWUdvYlJ0cFRNbW1KNzJoYk4zSVpi?oc=5) <sub>GlobeNewswire</sub>
- 📰 2026-12-16 [IKEA Furniture Hauled by Driverless Truck in First 352km Commercial Run on Texas Highway](https://news.google.com/rss/articles/CBMidkFVX3lxTE9Dd2JCQnh5SU9qWld6RWdvdm4zV2hYa3NPR01pVUg3b0NnaTRCVEhJYnd3R1BBXy1qT3hqZ1dIelFLVDR5MENnLVdWX3JHdHVDTXRITzZzV1V3STI4TFdNU1FzWTloREhHazR6ZG1zUmJlTFMtUGc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-16 [BFA Law is investigating whether Aurora misled ...](https://news.google.com/rss/articles/CBMirwFBVV95cUxQNnlJa2hjZ2pJenJrb1JWczg3eVR6dV9jaHdSU00xZ1JNZHZEX1BQU1lITVFyS2tRVS1hZkFybXlaMzhuemhqMWVpNjd2ZG5EdzBQaWg0ZEwyRFRINkxHVzVpeHJkWXFwWk8zbW0tOW04RHdibGhNNGlRdDJEUnpnUjZjOUo4QWthdEZocjhFanFPUl9MRURyYVRyV2dNdkZRRWo0eU1hTW9ibm10aHFV?oc=5) <sub>Pluang</sub>
- 📰 2026-12-15 [Kodiak AI (KDK) starts daily driverless IKEA runs in Texas](https://news.google.com/rss/articles/CBMigAFBVV95cUxQS2U1RWVFVnZuaG1qUnlqbk1nMW1OT1NDcHVUcVRuaWN3MHhna2k5N3ZlYmJmTU5taFFtYkR3Mm1pMmVRUHd3cWN3TmVBMm5ObXBGMks0d0wyQTlBTUJUVHVjRnFQb1BFb1hqTUFRWHJCNUdzMVZKdHM5YjhiQTZfOA?oc=5) <sub>Mugglehead Investment Magazine</sub>
- 📰 2026-12-15 [Kodiak’s Driverless Trucks Are Now Hauling Ikea Cargo In Texas](https://news.google.com/rss/articles/CBMifEFVX3lxTE5TX2Y1RVNOM2RYUzJMbGdZNGxONlhKX1lVWXJacldCajVWTThGQ2I4MDVpYk5OVzFELWVCNkM3WDI0emhXTkV2V2d6NE9XOWNIZTFZbFBNY09jLVl5cEZTZGZxWXQ5VTgwXzlBbHpUVFRVRzFIem9oTVpwUjY?oc=5) <sub>InsideEVs</sub>

</details>

<details><summary><b>Zoox</b> (104)</summary>

- 📰 2026-12-16 [Openpilot 1.0 and Comma Four Bring Full Camera-Based Assistance to Everyday Vehicles](https://news.google.com/rss/articles/CBMijgFBVV95cUxPU0wwN2EzTXpjcHEyeEoweFdMZWkxMTNZT0JXZEZlRjV4LVRuMHJIR01EZE9JOTF0Si1ZQnZXRlJUR1pYOUxmYV9pR0NHcGZqNUlEb2V5NktJak1uVXN0THNXcDFwZ2QyWXExeWlLSGpya1B1MVdQWDNPQm9tcGRCNnI5cmZ5blRheTVvUG5n?oc=5) <sub>TechEBlog -</sub>
- 📰 2026-12-15 [Lucid’s Former Cost Engineering Chief Cory Steuben Joins Amazon’s Zoox](https://news.google.com/rss/articles/CBMipgFBVV95cUxOenBTMzFDTkJ1MVktYWpfTTZxN3cyX2lQS2VnYW5YSnM5X21oMkNqYmNZRWhJcmtzd0tzSThONFZienN4OGtiOTI4MTdjTzY3Z3hYTDQwR2t1dlRLOGZGMGo5NGlURjN3ajE0RXVYQXRfT2VRUDRldnVPWnhrdU92Y0I5eXNqSVpfMXltSldXcXdybUVjQXhwRDlUdHV3Uk96MFlSTzZn?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-15 [US robotaxi incident filings rise 32% to 1,375 as driverless fleets grow](https://news.google.com/rss/articles/CBMi0gFBVV95cUxNbktKS2lwaGZRdlpRRGxZZ1E5V3BVcEt6ZEltT3pQTjRtRFF5dnRHSWNVb25ZNElTLWo3MFMyalVHVTkzNnJQTkZ5TjZIdnFzNldMVlAxamRkZ21BT0pMYVhkcFlSVHJsM05vZm9wUU9xY1RSNlRsNm1PUThpMjhUTE1qNWluYWtEdktSdlptQU9BdXRrMGEwUDdtTG1vdW5XbVdrUVNJSF9VM1h3azJ4VHluMWhHZkRwTWFrRFdCTXRXdUR0S1VHNzhmTUY5aUtDY0E?oc=5) <sub>MLQ.ai</sub>
- 📰 2026-12-15 [Novel rental car company launches in Austin](https://news.google.com/rss/articles/CBMikwFBVV95cUxORmZuemRrUFZwbW5YYmplS0t4cTlaS2F3cXV5UEEwdjg4dWtvS1JsdmJhdmlDZ2ppbmJZMkVqMmhmSnJpV1RrQkI5OWd1cVpYQlA3NTJXOUVxdFZMbmtYNXJOQWUwTGxBb29wZHV4djRvcEhzeWhjMTlBVUVyeFRlQXpmSFB5Tjg5dkdNN1BocUFab2M?oc=5) <sub>Axios</sub>
- 📰 2026-12-15 [Humble Robotics to test self-driving system on California public roads](https://news.google.com/rss/articles/CBMisgFBVV95cUxQQW5YbGlJUGxqNUVQRTZhcTh6QThzV25GYlVOci1fOTc5LTJDUl9XUEI0Rkp0ZGhsWU5hSHg5Wll2NmFJRW1mMzJxY196R2otNUZhN3hKNFdmMHZhbnR0M09tNjZvclZZQnNEc0pERXk3LW1jOVFNdGtDZ05lX0U3U0pjRGNNNW8wSjFTNmkxYWFyLUQ2dW1IdG5Ha3diSzJ3dzVsdU4wemZlX2Zfd1NVbXR3?oc=5) <sub>Trucking Dive</sub>

</details>

<details><summary><b>Motional</b> (116)</summary>

- 📰 2026-12-15 [Waymo Taps Hyundai for 12V Battery Packs via POEN](https://news.google.com/rss/articles/CBMijAFBVV95cUxQcHBTM083TlhDSGg3S1J6VlBfcm1VbW9LbzhYVUxWQTgyM2xpYVR0RzYteU5jbXkzb2UyQ2pkRFl2UGhkYkRqVVR0MW1kRno1azBRVEE3NTNnNlBSQk9zZ2ZqZ25vV2N3aUpGVVkwWEVjMXdadkZQWTBSMmNxRmg1eUtuNW4yeGpoMUNZQg?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-15 [Driverless taxi begins service in Seoul as South Korea chases US, China](https://news.google.com/rss/articles/CBMiowFBVV95cUxOM0ExYlBaM1p1elBvVVprbFZhYTZhZkxybHhySXdMcnhXeExqV0FRdG9sMkk5VVNEN0xieTNCMjJpNzlyVVRLaHVyeGFpaEFUQ3U4bENrbXR3ZXY3MVh5ZW1GeDFrWXUzSDR5RkVtbEJuckpOdFVnQjVnbV9KcHpIV2E2QTY4NHZGME5wQ2QyTzl2UTdwbHpoTGpYNGtRc09JN1Zz?oc=5) <sub>WTVB</sub>
- 📰 2026-12-15 [Hyundai Scraps Electric Van It Was Developing With GM for U.S.](https://news.google.com/rss/articles/CBMioAFBVV95cUxPX1lfVm9wWGxVSXR6cWVWSmdvcm1TYVF1XzY5bmIwVkVJSENOWmRBZjZxX082cnV1UzFDSV9uMU8xVkVub0l0ajY0QWJXdWhRWHBOeUtwNExzd2JZWkdRa3FIX1BEYjJKVklJU01DNUJjQ2E0QWZhS1FuSDhyck9GeUtjS0hsckpuNDVVdWFnV0duY2NMajhEc2tfMktOLVU3?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-15 [Kodiak’s driverless semis now haul Ikea freight with nobody in the cab](https://news.google.com/rss/articles/CBMiqwFBVV95cUxQaUJpcURpc1B2THo2cW5NcGlyRFhGV1VDd3IxTE1iVDFIdDBmeG9rTUhKN0RaTGFwTUxoREpVeXE0SHM1Tk5YYW5SSFBWU0o2bEJNVlh4aXRsZVJtNWlfZWlTYUVtMWM4SlN0cU15U19MMlpkQ1c2WU94ZzNsZFpqZUxnckFPaXNMSS1LdE9GM05KSjgzOXNvV2gtRWl1VlRseGtCUmpENENWelU?oc=5) <sub>Martin Cid Magazine</sub>
- 📰 2026-12-14 [Hyundai takes the driver out of Uber](https://news.google.com/rss/articles/CBMickFVX3lxTE5IajJZbDJGSnZhQ1BBd2c5bmpHYlpYa0VTV0tFOWNKWWppX0xHUkRGaXBKYTlFRVVWNl9oeGhramVjSVFvRXhpdV9tcDlEVWplRzJQZkZZVG5XVU8ycUJ6MEM2Q1FMa0dLTGhJMGMxY1BKZw?oc=5) <sub>Fleet EV News</sub>

</details>

<details><summary><b>comma.ai</b> (14)</summary>

- 📝 2026-12-15 [openpilot 1.0](https://blog.comma.ai/1.0release/) <sub>official blog</sub>
- 📝 2026-12-15 [openpilot 1.0: Model Card](https://blog.comma.ai/1.0release-model-card/) <sub>official blog</sub>
- 📰 2026-12-16 [Openpilot 1.0 and Comma Four Bring Full Camera-Based Assistance to Everyday Vehicles](https://news.google.com/rss/articles/CBMijgFBVV95cUxPU0wwN2EzTXpjcHEyeEoweFdMZWkxMTNZT0JXZEZlRjV4LVRuMHJIR01EZE9JOTF0Si1ZQnZXRlJUR1pYOUxmYV9pR0NHcGZqNUlEb2V5NktJak1uVXN0THNXcDFwZ2QyWXExeWlLSGpya1B1MVdQWDNPQm9tcGRCNnI5cmZ5blRheTVvUG5n?oc=5) <sub>TechEBlog -</sub>
- 📰 2026-12-16 [comma.ai ships openpilot 1.0 with unified end-to-end driving model](https://news.google.com/rss/articles/CBMijgFBVV95cUxQSnlPclFpWTdFYTN2aFRkQ3k1c1c1Szh3RXNDLWt1Qm0wTlliek1iYjRIQkFwa2lLUFBfMC1Ua3hjS2FBVnlHYkdVaThSV0txREM0ek43UXhCcHZzTWNOdXNheHRIMEh0VENlNE81Y180R1pZY0F3SHgwakVfZkpkbmZIbUJZVHd3S2d4UGdB?oc=5) <sub>MLQ.ai</sub>
- 📰 2026-12-15 [Comma.ai Makes End-to-End Speed Control Standard in Openpilot 1.0](https://news.google.com/rss/articles/CBMikAFBVV95cUxPaUZhVTY0WXQ5V25URFhBeXhMV1o5RW1QVmVZdUpxSFdzNkF0cEE3a19mcFRUWng5OFU1T2pyRnBUM1IxZHl2S05rZU1sOG9MT01CQVBKaXBiX3QtTzFTMlFWN21qdmVPNjBsclprUDhMYThFX0k1N21PNzFHS3VFVDg2YVp4aFZ3ZGttV2xWTy0?oc=5) <sub>Unite.AI</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
