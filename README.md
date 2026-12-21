# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-21 · 1,403 papers tracked · 49 curated.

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
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 54](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 1 | [⭐ 6](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA](https://arxiv.org/abs/2612.04922)<br><sub>Canyu Chen, Yuguang Yang, Jianing Pang et al.</sub> | NeurIPS 2026<br>2026-12 | [⭐ 2](https://github.com/Mashiroln/Coarse2Refine) | Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 5 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 17 | [⭐ 424](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 35](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 56 | [⭐ 597](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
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
| [UNIVERSE: Unified Video Action Models for Autonomous Driving with Flexible Mask-Modulated Modality Generation](https://arxiv.org/abs/2607.05133)<br><sub>Mengmeng Liu, Diankun Zhang, Jiuming Liu et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 24 | [⭐ 6](https://github.com/xiaomi-mlab/UNIVERSE) | World Action Models (WAMs) can improve action generalization in autonomous driving by learning scene dynamics through dense future-video supervision |
| [MOJITO: Modal Joint Learning for Unified End-to-End Autonomous Driving](https://arxiv.org/abs/2607.23511)<br><sub>Zhijing Cheng, Xuancheng Zhang, Donglin Di et al.</sub> | ECCV 2026<br>2026-07<br>📑 1 | [⭐ 32](https://github.com/mumucc01/MOJITO) | End-to-end autonomous driving systems commonly follow a cascaded two-stage pipeline where a perception stage compresses multi-modal sensor inputs into a compact context and a downstream planner predicts trajectories cond… |
| [DreamStream: Towards Policy-Oriented Generative Simulation for End-to-End Driving](https://arxiv.org/abs/2609.26792)<br><sub>Ziyang Leng, Sicheng Mo, Seth Z. Zhao et al.</sub> | CoRL 2026<br>2026-09<br>📑 3 | [⭐ 18](https://github.com/VAIL-UCLA/DreamStream) | Faithfully evaluating end-to-end driving policies in simulation requires observations that are not merely photo-realistic, but preserve the scene features a policy relies on to make decisions |
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 9](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 33](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 21 | [⭐ 157](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 42 | [⭐ 222](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting](https://arxiv.org/abs/2608.22449)<br><sub>Wen Wang, Ruibing Hou, Hong Chang et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 3](https://github.com/wangwen-banban/EMPIRE) | Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [SUV: Future Scene Understanding as Video Generation for End-to-End Driving](https://arxiv.org/abs/2608.03084)<br><sub>Yibo Yuan, Jiacheng Fu, Jiangtong Zhu et al.</sub> | arXiv<br>2026-08<br>📑 16 | [⭐ 34](https://github.com/ASH-2046/SUV) | End-to-end driving requires a coherent understanding of future scenes, yet existing methods model these scenes using task-specific heads and output formats, with limited scalability |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 2 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 19 | [⭐ 95](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [OSWAM: An Effective World Action Model with One-Step Action Generation](https://arxiv.org/abs/2610.35850)<br><sub>Guowen Zhang, Liyi Chen, Xu Hu et al.</sub> | arXiv<br>2026-10<br>📑 8 | [⭐ 27](https://github.com/PolyU-VCLab/OSWAM) | Direct-policy World Action Models (WAM) have demonstrated the benefits of decoupling action generation from explicit future visual prediction for efficient inference in autonomous driving and embodied control |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 8 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
| [ContinualDrive: A Deployment-Anchored, Multi-Axis Benchmark for Continual Updates of Learned Driving Planners](https://arxiv.org/abs/2611.32529)<br><sub>Zirui Li, Zhiqi Mao, Yangang Ren et al.</sub> | arXiv<br>2026-11<br>📑 3 | [⭐ 2](https://github.com/continualdrive/benchmark) | Learned driving planners keep being updated after deployment as new logs arrive, yet continual learning evaluations rarely ask whether an update improves on the deployed model, and their verdicts rest on unstated evaluat… |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 252](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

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
| [DRS-VPT: Directly Relocalizing in a Scan with Vision Point Transformers](https://arxiv.org/abs/2609.12557)<br><sub>Lanke Frank Tarimo Fu, Maurice Fallon</sub> | ECCV 2026<br>2026-09 | [⭐ 37](https://github.com/ori-drs/drs-vpt) | We present DRS-VPT, a feed-forward transformer architecture for foundational image-to-scan registration |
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
| [Flow-ERD: Agent-type Aware Flow Matching With Entropy-Regularized Distillation for Diverse Traffic Simulation](https://arxiv.org/abs/2607.06957)<br><sub>Seulbin Hwang, Kiyoung Om, Dae Jung Kim et al.</sub> | RA-L<br>2026-07 | [⭐ 0](https://github.com/seulbinHwang/flow-erd-project-page) | Realistic and diverse traffic simulation is essential to autonomous driving development |

## Safety, Robustness & Evaluation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [CCFM: Collision-Constrained Flow Matching for Safety-Critical Scenario Generation](https://arxiv.org/abs/2607.04451)<br><sub>Ke Li, Kaidi Liang, Yuxin Ding et al.</sub> | ECCV 2026<br>2026-07<br>📑 4 | [⭐ 6](https://github.com/KELISBU/CCFM) | Evaluation of autonomous vehicle (AV) planners in safety-critical closed-loop simulation is essential for real-world deployment |

## 🏢 Industry Tracker

Latest 14 days of news, official blog posts and new open-source repos from tracked companies. Full daily feed in [`daily/`](daily/).

<details><summary><b>Waymo</b> (202)</summary>

- 📝 2026-12-17 [Beyond the Crash Test: What Being a "5-Star Safety Organization" Actually Means in Practice](https://waymo.com/blog/2026/12/fia5star/) <sub>official blog</sub>
- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📰 2026-12-19 [FIA gives Waymo's whole US driverless operation five stars, not just its cars - The Electric Viking](https://news.google.com/rss/articles/CBMiO0FVX3lxTFBYY3cyN1JUdHdsYmNIRHJ4clZGbVZNdEZnYnhQcjRtalU5bFFwS0s5cVVwTzI1aVp4Y2Mw?oc=5) <sub>Howl.link</sub>
- 📰 2026-12-19 [Waymo Lobbies New York to Revive Robotaxi Plan Hochul Dropped: Report](https://news.google.com/rss/articles/CBMipwFBVV95cUxNWmgtVnN0QVJsSWtZM09BdlV6Q1lpcGFrd1JHeVk5VGNuWjRBUXl1SV93NmlrX0t6MkZiWTZucUdlcDZoS0hLLUhBRXRxYXZ1Ynh6bE5kYWZxeE5GbEFQMjY0MkR5Q1JpMjdGajR6a3ktU2RWbnB0VGpEcUtTMlZZaHhxU05vNnpQQVQzOWFrcHRHdWNxYUluNzV5RVZqZllxUEVNOWhvSQ?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-19 [Waymo Filed 1,113 of 2026’s 1,375 Self-Driving Crash Reports](https://news.google.com/rss/articles/CBMijgFBVV95cUxNZjVhNzh5OGZEYThjLXZFNXVUY1dwR0w2YWYyQ0VfTFAwbmlCM2hsc0dPcF9DMXA3SkUwRzlWR2xZbkNnSDRmRG54V3cxSkFUOTJvT1NIQ29uWFRzanZOUnRTUTAyVFl2NGx2Q0RIaGlTNUs5VmZMVEhOOWZaVnRRa3hkMUp6Tzc1SDBpSk93?oc=5) <sub>FourWeekMBA</sub>

</details>

<details><summary><b>Tesla</b> (315)</summary>

- 📰 2026-12-20 [“开着同一款特斯拉，为什么只有我不行？”……FSD为何在韩国受阻 [Why&Next]](https://news.google.com/rss/articles/CBMiZEFVX3lxTFBvSmF2VS01d1kwVWVkckgtRnJGcUJYV1BDbVdwM2R5cXNZemFGdFcyYW5QWjQtVWc4WUs3RV9ROExlRkowWk5od3pkNlJQZnFlTlRUVENMWXZtaGMxOFpSazFJdDU?oc=5) <sub>아시아경제</sub>
- 📰 2026-12-20 [Chinese Tesla FSD May Differ from U.S. Version Even if Approved in Korea](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1zQXl6a213MThfazIzb010NHlHTVhmWXZFZHdvRnhySTZ3X1Zvdmp2OWoybGp6M0Z1aFF3OWg1REVuM1I2UHR6bTNZUG8wcVdRejlDeFNMdTJid1U?oc=5) <sub>Aju Press</sub>
- 📰 2026-12-20 [AI Über Alles (Conquers All)](https://news.google.com/rss/articles/CBMickFVX3lxTE4xYUhKZnM2V1FxWVhIWkFRcXhhcFlfTklZQktuQldXa1p3MXg1YkN5ZnA2UHNrWVBjd25rUzJmVUFzWkxIdE50UFhhZ3N1YTdfaFhPb3p6S1ZoZkxMQ3I1T2h1T1FncW9hNjhvQm01ckZVdw?oc=5) <sub>CleanTechnica</sub>
- 📰 2026-12-20 [Driving a Tesla Full of Friends Home From a Concert, His 2026 Model Y Spotted a Wrong-Way Driver Around a Corner and Calmly Changed Lanes](https://news.google.com/rss/articles/CBMiwgFBVV95cUxNV0I2ZUs1NE03U1FLQnRFWVNtNU9yRFg2S3VDUENjaGxEM01qTm9vT2lpU0dqU3paSGczS2t1Wjd2YlBRWkVsakk1ckswR3ZqdGJXVVlTR0dseUhFM0dZdWVRRmZjRWZEbzZrN3N1ejBSZWpCVUl5eGI4N015Y19BakRLTXFjSzVGZ04waXdwU1NHV0daZ2J4RzBQT0JxMDBlTlBBYmJzMjh6MmdRaXBPcm1lcE85ZjhqTmM5clRUR2tCZw?oc=5) <sub>Torque News</sub>
- 📰 2026-12-20 [特斯拉FSD v15实景视图爆火，日本初创7小时复刻](https://news.google.com/rss/articles/CBMiXkFVX3lxTE1sQlJaLWhJZXA0bGNCM2ZoTGt2azUwTThkc2tpR0x2a1M3RW01SHp5U00ySVNHLUlkWGVMd2dfTHF0ZzEwRnh0cGYxeE56R3piN2t5b1Y3WW96dlhNSXc?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>NVIDIA</b> (223)</summary>

- 💻 2026-12-09 [NVIDIA/halos-safe — NVIDIA Halos SAFE is a safety evaluation framework that accelerates autonomous vehicle validation with simulation-based NCAP, DCAS, and SOTIF test suites.](https://github.com/NVIDIA/halos-safe) <sub>GitHub</sub>
- 📰 2026-12-19 [Trump administration blacklists Megaspeed unit](https://news.google.com/rss/articles/CBMirAFBVV95cUxNcWtnVzV5bUcxdGJUeDFKaDE3VVBpMVdLN2gyZ24ycWJ4WWZBMld5c1pFUWRYSDU3RnFMa0xheERic0xacUVVUDJHeHdMZGNQcHV2RlJUY2w5QUZ1d19oRTgtRnlYeUwwVHZxZEo3dnZFMXlLUldndUZEampGeFl3dXdKUkR2WXRMTUN5TzZZT0dZLWwxMUFXanBzUFozc3RyVGZkQnQ2R2hjRzJH?oc=5) <sub>93.3 The Drive</sub>
- 📰 2026-12-19 [Why does Nvidia matter? It's a pillar of the AI industry, Wall Street and the US economy](https://news.google.com/rss/articles/CBMi0gFBVV95cUxPNHo1ZUFGOVU0MEtoaWVla1BVUWtYVWh5QXVud3Jmdl9Ld0NGaWg4UkdWZjNHQnoxdkViSFYtbHVYaWMzRTFDRHAyUlZLLVBFMnN0UVQ2Mno4ZXBzcjk4ZF8yRTFPWkEycG5yQ3JiSG1HY1VLTEh4a2tNMnpnUWxWZC0tUDlJRUFBVC1PNVI5SW5TekN3Q0cyMUdBTHlQRmc3Smd1OXlBX3lueUI4VzU3UmRrdEhMSC1XMlUxVDlvbjloOUlkWjFteDJ4V1B5U2ZPcVE?oc=5) <sub>News4JAX</sub>
- 📰 2026-12-19 [A test of the unofficial GTA VI VODKA port v0.8.0 showed 89 FPS with DLSS 3x in 1440p.](https://news.google.com/rss/articles/CBMisAFBVV95cUxOUHpBVGpRUzEyT3RVSlRMbHRJZUszdkRIV0JybjN4alRFQWRQMTBNN1htbmRzWVhpR2hhS2RoWXUtY0dCTjZGT3I3S1FPNHJNTjdJRlVDVGV4WUNNNm5zVVBPdGpaQlE1eHFnaE1TWEx4N1NfMGxyZGZHQ2hrRVZDcWcxdnBqUkVjNGY4ak95aUZYMVFQaGx4TG11aWVxOTFuRGw4MzlZZUd6RHIzOVQ4Zw?oc=5) <sub>GameGPU</sub>
- 📰 2026-12-19 [Nvidia stocks fell 35% in 2026 as AI chipmaker faces fresh challenges](https://news.google.com/rss/articles/CBMirwFBVV95cUxPd09uYXItMGd0cG9JZWl3bmNLZTc3Y2NvUXZISmRWN3VaUFNOY3g5a2dnVVdqMjA2bEIxNzFwMFo0enBvM1BqdmhUYWRsbVpNamxkbzBSTGV0Rnd6aDRpZk1INVJIRW5udThHNmFURV9maEw1MGVPV1QtbHQ3eTZQUHZXNHQ4WFNlUTlpUFZMTG1vclNWYUJOc2JoaFMzUUJWMWdHeFBremVBcVY4X2RJ0gGrAUFVX3lxTE1aNDB1QmRxRWkwempNRU1ua3pwc1M3d3BfMm9Xd2Q4cTZCNFRVMDByaWFpVmFVUHlYVHM2ejRWU181SlIxQ29WdU5uQnNaNFd1QUEyMU4yQkkwVjlIdi1FNXltaEtVbG5nbTBlaUZrYk93VWlSNllxaUpHeW9wb0stRXhFUFJ4dVg0MlltbF95dnFnVjBLcEJQQzU2dklJOGZHWDNER1lXS3JxQQ?oc=5) <sub>The News International</sub>

</details>

<details><summary><b>Wayve</b> (34)</summary>

- 📰 2026-12-20 [AI can't beat our Knowledge, say London's black cab drivers](https://news.google.com/rss/articles/CBMiS0FVX3lxTE5XTnpudk9FUWhRMVBGVjQySC03M0IzZGJSbGNxR0wwRjJwS2phUTFPSTY5RWNLUzBNVV9oRW1wRDhZaFBZRzZ1WTV5Yw?oc=5) <sub>Bangladesh Sangbad Sangstha (BSS)</sub>
- 📰 2026-12-19 [Inside Wayve’s London robotaxi: how its AI learns from danger](https://news.google.com/rss/articles/CBMikwFBVV95cUxPOVV3T2V1Y2F2alJKSTN4aFBDaV9NcktrMmNFU29HbzhwOERGbS1EdmxyRDdOdVc4LVM1VWZsSFFKczdOU0hUUEFyRDN2VWZ1eUFYVkxaWHdKX3AwRjQ3eDM5aElRdFVFbjhSMHFQWWFmTGZQY1JtTjJScFQ3SEc5OEYySV9IdVlCOGlfS2dFclpVQTA?oc=5) <sub>Periskopi</sub>
- 📰 2026-12-19 [Daily Mail tests self-driving Wayve cab to see how it makes decisions](https://news.google.com/rss/articles/CBMinAFBVV95cUxNZGRzS2Nvb1FCc1p4cm1wUmhxU0lNNUdFekRYcDhCa3NNZDl0MjMyNTk3aEJvaDZ1TVdqY19rRV9McWt2TW5na3MyZS1OYm1sbW9jNE9hb2hsWnlxamV6R0cyaVZtUVFuLTE0RXFHRzV4UlNNN2VkYmZSbVBsaHVkSWh4Wkh5aThubS1oTVF0SGdFX1VTc0oxRTJLQ3Y?oc=5) <sub>Daily Mail</sub>
- 📰 2026-12-18 [All jobs at risk at Scots car company as firm is forced into compulsory liquidation](https://news.google.com/rss/articles/CBMigAFBVV95cUxQYjhyY2RNa2JGWEJYVkl4WVF1eGdjclduNzhVLU1YeHVmZnlHMnA5UHR0SjZKN3hHVHU1QmtoQlhtSnlXcjZLdFp5V2ljSEZLV1B6X3FERVFMdzRpblpHT3hxd1M5Wks4NktNVTdIbTRoemVZSm85ZkpNcmlfaUpLUA?oc=5) <sub>The Scottish Sun</sub>
- 📰 2026-12-18 [Car buyers put cost and safety ahead of latest vehicle technologies, FIA study finds](https://news.google.com/rss/articles/CBMitAFBVV95cUxORWlIdkRzT21Wd0NBUlI2NjQtTV9YSXhRcVNsUk5oWTRvYXAxdEJpanhzSllJdEdpaVRieUxTZ2dfRzZMd0x1OHhycWNYVThqdWNCUmpWNlFVYkp6eVFoRWNfOVU5UzhxQXkxX25qcHhQUVllUFNVbVlaRE14Z245Y054NS1Hak1EYThGTUxYamZwSE5sc1EzakZyOXV3VnZRNkloaGFva2xXcnYzcVU5ZFNaVG8?oc=5) <sub>Zag Daily</sub>

</details>

<details><summary><b>Momenta</b> (184)</summary>

- 📰 2026-12-20 [铂智7深度测评：20万级合资纯电旗舰，14.78万起值得买吗？3个维度说清+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE9xcmZKQmVtODJYbzVBOU44aFBoVUd1V2NJMXVSS25zbzdYR09MUERkYXRNajg0RjZrbFBxS0E5N0V6QU9ObWdvRmtYQ2ZLVzByNnBqVU1FSkJ0bUZ2c2htUmh0RmJ0bnlfUlQ4RnJuNjhVUQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-19 [ID.ERA 8X测评：德系增程凭什么45天交付破万？3个维度说透+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1WSGxYbWhmTFNDSGZUbWdZaktxc3ZUdDRmcUJENThmZTZ0bWVwbWp4UXpneXhXUEdQbEl0d0c0eGRoQW55dGxwQVZRSTZSd3llTDJ5aEItYjBaZlZKM2pR?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-19 [AION V霸王龙家庭版评测值得买吗？3个维度说清650智尊版的真实体验+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9SYkE5TjRTaDJhSGlUUGZWaDd5T0czVmRuUWNZYTZlU1pOekhuR0Vya3BmdkVDRU9lV0NRdFU0WkpHd0dKTlVYYmFGODhzNmxLOEhRT29FZlBzTjRodHV3?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-19 [4款近期合资新能源SUV横评：15万级到26.99万起，低配够用吗？+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE1MOFdvYXM1S2FMaHBXeUdYcEtNOWFjTDE4Q0N2bVViQl9vRV9Oa2Q2Yk9NeHdvR3JiT3hzNzFSLWRRRF9jbHhNV3BWQUl2b1FhcUpjNjFhNmY3dDdwU0JoeW1WSUxhMDdVdlZQUTBBcmh6QQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-19 [2027款奔驰S级上市：101.6万起标配Momenta R7，这次真值得买吗？+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9tS2xkZHNMWEtOalQ1Nm1nVmV5NC03RFNJdXVmV1NIY2w2TmVoOHNwWC1id3E2SXE1enJjbGRuR193UUFNWENCMV9KOHduZmxjS2VRMnJISWIta2hIMkNn?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>XPeng</b> (268)</summary>

- 📰 2026-12-20 [4款大五座横评：小鹏MONA L05把时尚与大空间兼得，年轻人第一台车选谁？+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBzQ2hoa2JJaDAtSHp6azlFeXRZeF93UkRXYmtqV0tLc0lFSW5pQTltZGcxcUI4ekZseDJhb0NLLXI4VFpGSWxMbXhQT1F6d2RmOUlaVi1HN0Nac3BrT004?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-20 [三款大五座新能源SUV横评：小鹏MONA L05用2940mm轴距与87%得房率交出2026新答案](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5XTE5yZENqMXhqREUwMkVwSXRGWTRWbG03TnFKQ2tZWWcycGc3dVpnLW5fN21mOXdHdnUxQ3RQWjFhRFJycnJSWWp2cHdVSi1NXzdIdkdzV1ZrSzJCMlZn?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-20 [2026大五座新能源SUV横评：深蓝S07、零跑C11、小鹏MONA L05谁更值得看？](https://news.google.com/rss/articles/CBMiX0FVX3lxTE10TTF5ZmZucU93SUdzYlRMeUd5dVZqbzdxTXhERjllbXpPWU9uX0R1eGw0eXBLRGZROWV1R3RYanJsT0pSNGN5VjRmdDl3NW4zeW1TbFFIZnJ2VzJHZDQ4?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-19 [13-18万大五座新能源SUV，小鹏MONA L05对比零跑C11、深蓝S07、海狮06：四车怎么选？+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9Qcjd2bXo1YnV0OE9KYjBmWWFIOWE2WXdnZ1daTGlnSFVaaklSa0NnV0FTV0MtRklfX1JYNFZjTDlNdDhuT0wza1BpUWZVNHpGYzM4Zl9xWHFkZ2RvcERB?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-19 [四款纯电大五座SUV横评：小鹏MONA L05领衔，13.98万起把续航空间快充拉满](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBXMWhrNUo5dXpRdS15VlVqTmRBODR2cld4dXF2QjlxRWVOZjk0NGJzWU5VQk1UNmNDR2FYRV9nRVh5Q2tVdVZYLWtKSmlKc1MtVGtUajRISjZaSGRFNUlR?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Li Auto</b> (198)</summary>

- 📰 2026-12-20 [德国车评人试驾理想L8落泪 单轮10000N悬架](https://news.google.com/rss/articles/CBMiXkFVX3lxTE1PVFp5cW1mNzAybFZMbEtVaEhpbmpqeHZnRVNEYlh0M3V4S3pNNHBlV0FYWkxkVUtVR2JwVFhCSVpENGNQeUdTZXczRk4tN2lLc0duMnJBT19PaElURlE?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-19 [最贵的理想i系列来了，理想i9申报图曝光，预计50万+？](https://news.google.com/rss/articles/CBMiXkFVX3lxTE9xUjhybVU5dDlPem5QOEZfSkUwNnU1dTFYQzRsWVdJbGtSR21jaUVSUHZQOHJTWjV2OENMZ0pGWGxCNjZhSVJibHZFNFExSVR3VjhBVDlaZGtxd2NsV2c?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-19 [哪些车有自动泊车代客功能？2026年5款实测车型3个避坑点+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBORlNZUEFoeURMSnlSbnVtSFNXR1FLS1ZJQzZuRkd3Q21oYzFUV2VzeG53UEVjWGhib0s3aTd2dUhiWEpYVVNCaU1RR0xvUGZUSlZ5QnVHSFdGRWJWeFlB?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-19 [全家出游开四款增程SUV，问界M7和理想L8的后备箱差多少？](https://news.google.com/rss/articles/CBMiW0FVX3lxTFA0bmRCSUJDZE5tOVRLM0pibUwyZHZtMUV1Ym9XdEJ0REJidXFtQmlKQ3A3dEtyN0NpVncxbzdxNFNlR2NQLXBVQ1BOYklhZjZOcjBKeXcweGNMU2s?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-19 [六座带全家出行，奕境X94.8秒破百 vs 理想L8怎么选？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE0yTmc1WTBTbzhKaktFdGhlVWF5MkNjTEFYbDdsWTBJR1N2ZFp6NVM5MExwT2VSNHV4UkJaZDV3eGZfd3VFWm80Q2lHdHBiUTBQQmUyX2pFdU5GMWc?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>NIO</b> (242)</summary>

- 📰 2026-12-20 [小鹏2027年二季度对新用户推智驾订阅](https://news.google.com/rss/articles/CBMigAFBVV95cUxONGF0cVh5TlFpZ3N5ZllaZWgxSk5xZDZzM1A0eDUwSTd1dGdVSXZYZEhyOWRSWl9YWmo5ZFBBemZydXNkbENBN0o4TV9sM1pyVFE2ZVRvVzNHbUg1ZDVVcF92MGhvalJrUUdXbmlvb2F6TDUzbHVBQkd5UF9YSm15OQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-20 [李斌称蔚来有信心实现2026年全年Non-GAAP盈利](https://news.google.com/rss/articles/CBMiTEFVX3lxTE1hUDN1bzdQbkFEVGlpV013aGdlRlBKQ1FFX1E0YU45dm9iaDJPMTM0Z0J3WDFua2VBUnBlc1FOck11ckJUa290TTQzbEY?oc=5) <sub>www.itsdw.cn</sub>
- 📰 2026-12-20 [【网通社快报】蔚来李斌在NIO DAY 2026媒体沟通会上回应智驾收费话题](https://news.google.com/rss/articles/CBMiTEFVX3lxTE9HRGdFSU5qRHBSQXUzZTg0ek9MRXQ5Y3NRLWFOa1JiNnhrMXY3MGNXX3o1SkRjNmVNT1d4VlMwRXZIVk1tWk5JNUMxRVU?oc=5) <sub>凤凰网</sub>
- 📰 2026-12-19 [【网通社快报】蔚来全新ET5T在NIODay2026亮相并开启预订](https://news.google.com/rss/articles/CBMiTEFVX3lxTE9Cb0xfY0FHZFBYVUdnZ3NBU3VTMGtoNTdsbEl0OFZhQTVqZDRJNXZoYmVVNkw0OTF6VlRSak1fWTkxR090RVZ5b0xZMGc?oc=5) <sub>凤凰网</sub>
- 📰 2026-12-19 [问界新M8、蔚来ES8、岚图泰山怎么挑？3款40万级高端纯电家用SUV横向复盘+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE0yaDBValQwbUVRZ1BNVlplbUszaXQ1QTRFM1VRdDdOVTlVZm93QmNaWDZkSENaSzluLTdSS3ZuSkwwSEtQajBaWWo3NjdyRmZmTVYwLUkyODNzQTFMY3Rr?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Huawei</b> (343)</summary>

- 📰 2026-12-20 [华境S汽车全系累计交付突破5万台，标配华为乾崑智驾ADS Pro](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPMXRGRjVuMlQzU2JCaXFKZlh4Rks2WVozUUo5ZDZYLWFFTVBCVXJGaUItQ1ZLX0VNR092V0NIYzZmRE92aGZxZExPdlBMMHkzaE1NN044Wi1fbk90RFQxOGlaSEdOb3l3WkRFLXNGQ252RndVQ1Bwb1lzajYzN0ltSzJ0TDNhYW5t?oc=5) <sub>Sohu</sub>
- 📰 2026-12-20 [自动泊车代客哪个品牌做得最好？2026实测3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBwb3Nad1gwUjNrTDlQWXJhYWM3a2JVX1FVSXJyMVRHRDBFWlVsM1J0M3NLeWRKTmMwUVdHcnpZaDZYR3ZLVzU0XzhZNmdGV0RQdDBwODg0WkNaUEozMktN?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-20 [高端自驾车选哪款？华为/蔚来/理想/仰望4车实测，3维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9RcFhiUXRkQ1BNNWZvYVZyc3JOSGdKUWphZjNiOFl5V05fcjF3NlAxWDBObUp3ZGNTQy1wdkJ3Z0szbThTYTlYQTYyRlpFUVMyclc2NzQwQmttUlNpQVlF?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-20 [岚图梦想家PHEV值得买吗？华为智驾+5.9秒破百，4个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBHM2hWQ1lCVUozdkRNUU5aME5yUjFPS1BTY3dRcFNVZWREVnUyOGJ6Uk4ydUtWTHc2eFN6ZnpkdmVWY1pwU2YyaW9lV0tpYTIwb3N2NHA1ZW91QzZ0M0Vr?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-20 [【视频】一键变出2米纯平大平层，华境S五座版空间玩法看懂了吗](https://news.google.com/rss/articles/CBMia0FVX3lxTE1xZkR4RElmMDMyc0x0M252SUVqOWUyaWJKTEZCSkFtNWdTSGRaNjM5OUtyZUhfaVZBSnpEZ1UzdVlXdi1hRDBLOWN5RTg1YWptV2JnQUROYTA5WHJIb25zbVp4VlBrTXhPMG1N?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Baidu Apollo</b> (42)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-19 [《女人与ZZZ0OOOXXXX》全集电影在线播放- 未来影视](https://news.google.com/rss/articles/CBMiYEFVX3lxTE1McUtJOWJUX21ES1YwQmxYREhaVTVrRlFSNllMZ3FEUllNajFkcU9tY1RtOTlSa2ZVd210SjctZDNLUFFkeUR0NG5KT09WTnhEWWhTRHRYVDhMRmEyMEl3cQ?oc=5) <sub>CTI论坛</sub>
- 📰 2026-12-19 [《网址av》在线观看第06集（HD）BD-未来影视](https://news.google.com/rss/articles/CBMiTkFVX3lxTE9UOXBmRU16NGttMl9Ec1l1amdlT1ZzZmRwUmxTQmw0cWFLaFFFRlAxYXJ6d2NhTk5ZOGhHWFV5M09ZaEZkZnBnRGg3MFkxUQ?oc=5) <sub>CTI论坛</sub>
- 📰 2026-12-18 [Apollo Go expands Dubai robotaxi service area to 200 square kilometers, extends operating hours](https://news.google.com/rss/articles/CBMi7AFBVV95cUxNRUs4Zzh3QXVUa1pVckk4MWtNMldVbko5VU1DSVVreUxSTVZPUGNCWThiVHJWWGZPZmpHaXFEaFlYZE1lb3dkYzVqWmhCaHRLY1ZsYjJBY3JFbmd5VnpySmg3d0lwSmVaM1JjTmRxQ1JERVh1NUFoMUp3OUVNLXNNaHpCS21KaUNrZlk4SUpNenNJTURCWXM0ZmZjRDVlbGNWZ3NvdDdxYkVmYjJ1UFZEUXlVMkp1ZzFLdTVIRDloZ0xXdkRPTjE5eE9NS2ZLM2RtYTVteUNybzZfRWl3TVpPeHJrM0xWRTVvSy1Wcw?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-18 [《欧美亚洲日韩A级乱码》视频大全在线观看-未来影视](https://news.google.com/rss/articles/CBMiXkFVX3lxTE9abU94RUdDTTNjYndueUFSUmRvRFdZVTVhV3pZakc1Rm1hT24zNndiRlJBQ0pSOUFJQkFhVUJndWljS3Z2enItdFZTNjFBWnEtRUhtU2l5OEFnNUcxbEE?oc=5) <sub>CTI论坛</sub>

</details>

<details><summary><b>Pony.ai</b> (126)</summary>

- 📰 2026-12-20 [百城共启“可信引擎” 数智湾区向新而行——第二十二届中国城市新闻网媒联盟年会暨GEO协同生态大会闭幕](https://news.google.com/rss/articles/CBMib0FVX3lxTFBleHpTUml6R2JGOGtDbjVlV2JCZ2tzWnhnQmJ6UF9SUzBGN1haYXJDSVEwUUQzSWJpNHVscXFDcUlnUXFjbjQyd2dvZFFvTTZwZFd1N3Z0SXhWODhZZFVxemJraENHd2w4ZkdaRVA4NA?oc=5) <sub>胶东在线</sub>
- 📰 2026-12-20 [发力欧洲市场！哈弗Jolion Max HEV登陆德国市场,不到3万欧元](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9CZ2JOQWZla2l0LVRWVVA2SFpJY2dnUE5RTWh1bi1oRWVBNFZ2SlFVZEdCRFQ3UUNkOE5DLTBHU0xBZlFzRHh2MFoxSWlib3ZPek9ZQm84LUN0OFU?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-19 [奔腾小马哪款能横着走？3个维度说透蟹行技术+FAQ](https://news.google.com/rss/articles/CBMimAFBVV95cUxQYWd0aTdZTFd1WWlLZGppdTFMbGVhU0tWZUR1MUxIUllHOUFBelVUZG5ubFZFdEx2c0dJWEZkMWpJT3o5eGpYRTljVGFQdWN0Q0lQdFhURGI4WGdsUUZjVVBTemYzeUlFMFpISGlscTFRUzlGT0VQNnJBcDBmVm5ZZjVoay1tLUpDaExOZ2pDc3ViY3dRVmZ3Sw?oc=5) <sub>新浪财经</sub>
- 📰 2026-12-19 [Connected and autonomous vehicles - Robotaxi programme expanded in Zagreb](https://news.google.com/rss/articles/CBMirwFBVV95cUxNYTNSRFgwVGxnT3AxNkw0eUhHaG92S3FPTTJlWWhneHM5THRzeVdvVnpWMVB6U05wSS16Si1Ec0VpTmFVOEVIM25lcFNhT09ySERvWFZwU2ZQU3ZHYTRNdVZQRzROVkNfV2R1WGg4YVJYaEhmbnYtXy1fQnFmeTh5bkxKQmFlTEI3bWMwZk5lYVJ5em8tSjI0UEhVMi00c1hWalZRRWxGNFZvWTdRZlV3?oc=5) <sub>Smart Cities World</sub>
- 📰 2026-12-19 [Pony AI's $44.6 Million Quarter: Is Robotaxi Growth Hitting A Tipping Point?](https://news.google.com/rss/articles/CBMi1wFBVV95cUxNM21JMnNhaDUxU1hYc1psZTdOczM3VzlLajhvRzRDNm10Ry15LXRBQmUtdjNUWEVlaVBCREFOeWpoZTZrT2Q1Ulh0TVBRbWh4TVFsWFdhcnl1SUxpZC1DUFk3cFlEenRsM2o5NUpKSWxwYWM5SHQyaUptUmFDNWJrNV9xMHdiUmFxLWlodlM0OWJSdjU2QzNzQ0VsTHlDTUFHZlFiNXZvSmpySTJjU2h5djN5RFVBLXhVQzNQMi1feUZLTlFJeFBfUjdFY1JNTzl2MFh3TW5rSQ?oc=5) <sub>Smartkarma</sub>

</details>

<details><summary><b>WeRide</b> (147)</summary>

- 📰 2026-12-19 [WeRide begins mass production of right-hand-drive robotaxis for Singapore](https://news.google.com/rss/articles/CBMimgFBVV95cUxOTnRCQV95bEU0cF9RYndiM2xyN1dEWjh0V3J0SVpIOGdZQTlVOHBMX1p6ckhDYTFMUi1Db0xmbFhiTjJoUUFxRWZLSE5rX3ZJVktJYlJSMUpyeFdlZ1N6R0xIMEoxRlZpemZ5eVlKTnNjMkdTOTF0WGFIdmlBdkY5OGlTN0tQeEdRMEVjMUdtSGJGcWxJQXMtT1B3?oc=5) <sub>MLQ.ai</sub>
- 📰 2026-12-19 [WeRide puts world’s first mass-produced RHD robotaxi on line](https://news.google.com/rss/articles/CBMikgFBVV95cUxNS0NCcWdKdk9oVnlFTFdDSGdOTU4yNVNZOTJ1c3ZnRjB4SDd1TnRhUFp6eWF1dDlyRUtEYXZGV0hFZm82dnA2ZmhsdUxkUXAxRXh3SjhVTHJNM25hZDhzdTJwUzcwaFhSeHloMWxlQ2czZFRnLWZpcUdhYktZd0EtS3hDVnZkMXV5c3d6cG1Ea2h1UQ?oc=5) <sub>Interesting Engineering</sub>
- 📰 2026-12-19 [WeRide's Right-Hand-Drive Robotaxi Rolls Off Production Line, Targeting Markets Covering One-Third of Global Population](https://news.google.com/rss/articles/CBMidkFVX3lxTE9lb3JQbnpza1AtLXVIRDBCc3JGNGVIZWdLd3EwS09EVFJmSDhoX2wydENoVGswTFB0QTBpN2tPZ28xTEVSQklSTDZlaWpoVEFEdm1NdmdENjVKbUFwd18xejM0RWZuV2VJM0dpMTBUYUpsMktPRXc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-19 [WeRide builds a right-hand-drive robotaxi and the fleet math stays small](https://news.google.com/rss/articles/CBMiqgFBVV95cUxQWk5UT29XMkwzbkJFY3dIUEpTTFJ2dFViOXJheVk0X0pZYWJFdFRVV25LTU5yQTJhdlhYUkRCS1hVaHdtbndZUEFpTlY0SHdWWmZZLXZlaWp6b210dVd4U1d3YWU2VFRhZ0lCbHJVdGVuS05vSDFNa2FuMHhYUS15ZHY0cnhXZ3VyOFBXSkJsOEFVOU8yQlpEOWdrQXloZGk0eW1UNXhxcnNGdw?oc=5) <sub>Quantisnow</sub>
- 📰 2026-12-19 [文远知行启动右舵版 GXR 量产](https://news.google.com/rss/articles/CBMiW0FVX3lxTE83aXNkX3pYNjFTUTBvVG1wMnlEOFYzVEVJMy1NYy0tRzdvb2xOZ3VTT3gwSUtRRzYxSlVIM0ktWnBtVGVmWU05UGEtUENqTDE3NjBZLWxkY2hnR1U?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Horizon Robotics</b> (112)</summary>

- 📰 2026-12-20 [2026地平线技术生态大会深圳开幕，共赴物理AI新征程](https://news.google.com/rss/articles/CBMiYEFVX3lxTE5QeEFkdVpvcEVyQVczLUI0eVpfWWJpWXFCYnFtOWJobU5UOFh6akhScVVTYjkxalFRakM1WEFjTldWb2NwbWM5c2t1QnBYMkZQN3d3MHo0WXRjVGpIOGhTYg?oc=5) <sub>ThePaper.cn</sub>
- 📰 2026-12-20 [地平线技术生态大会发布征程7P与物理AI成果](https://news.google.com/rss/articles/CBMia0FVX3lxTE5JNFhLWmVDblpwT1ltdERJWWhhdFp3d3lRYjVhSWgtOHlycloyREFNVFJHSE11aGMybFhDZ1hSejFINVhlbHJjc3ZrRG5Oa1pON2FUNGkwdlRQaWVqMlF5LXpkeUxJX0d0VVE4?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-20 [TSMC Pledges Guaranteed Automotive-Grade Capacity, to Launch 3nm Automotive Process Cooperation Next Year](https://news.google.com/rss/articles/CBMidkFVX3lxTE5UMEx3RkoxaEp5SE5sSzc0U2tVZVJxcW1zNTJJU01iVkJlaURGeVNFZE0wQlFJTjVSWFlERG1PcGRpY0FjVVA2M3gxUDNEbWppRllLdTU0dWVhakNXN3NoV3Y5c2Jub3FnNXBpMVhINTgzeW1ldHc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-20 [China’s Horizon Robotics expands chip licensing business](https://news.google.com/rss/articles/CBMikAFBVV95cUxNb0lyMUpJYnBJQW5pVWl4MWZERy0ya2lza0Nubl81dUJwd2VYajlaTHVZS2g5YWhrZVdXSlM1QVJyOThpMnJNbXdwNG1iOXEtWDdTUDVDQzdXbTA1Q0M4cFJOMjF1VW1kcjZfTU9nRjZLNjBzRGFOQWZyX1QyTU84UUozNlpGVGp1akhvNThlYmc?oc=5) <sub>Tech in Asia</sub>
- 📰 2026-12-19 [地平线星空与咖咖虾正式量产落地，全新风云T9L 全球首搭](https://news.google.com/rss/articles/CBMiUEFVX3lxTE1vX1Q0US00RmhxakYxb1dCMTI5SW00WXJpUFVUWFVKSlYxLW5UZjMtZUdqdGhLaHQxa3c3QVdDSGVIV0xnZlRDY2lUSTQtczcz?oc=5) <sub>盖世汽车</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (26)</summary>

- 📰 2026-12-19 [赛力斯联手字节：纯血豆包汽车AIVA ME7要来了](https://news.google.com/rss/articles/CBMiT0FVX3lxTE9ELUpUYjJIZzRZRkJ0RXQwVklWb1h1MTMtWW5LeGlib0FmNktQcVpvcGZEeGVHYjQzTW8teE1falAyLVo2ZHVrcXo3OS1vUXM?oc=5) <sub>热点科技</sub>
- 📰 2026-12-18 [270kW单电机，配灯语大灯与激光雷达，AIVA ME7将盲订](https://news.google.com/rss/articles/CBMiW0FVX3lxTE14MXJkUFlMVjNHUUhHUHhRLWNaWS1hNkl5WE93VURMZG1pc2ZFOWVtQ3FkTElsVDVUNWM0RXlzRElaSzhuaDZOcFExVWVTM3UzbjVwWE9jOEFaLWM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-17 [元戎闪耀国际AI顶会 携手港科大拿下nuReasong Challenge双项大奖](https://news.google.com/rss/articles/CBMiWEFVX3lxTE5SZzg1TW1HN3JhSF9JNkNkMzJrYm1FNFBPVnJhTm9JaDF5bkZneFprQ1FHNkJnRWFWWkt4VE5TQ3A2YTQ3b0JwV1JnNGZ2Vnc2dkhmb3BZM2I?oc=5) <sub>驱动之家</sub>
- 📰 2026-12-17 [赛力斯代工纯电SUV，4999mm宽体5座，配元戎启行智驾](https://news.google.com/rss/articles/CBMia0FVX3lxTFB2Q200V2JvOW9QeHdxbllSa1o5UWZSenFGUjNBWVlKd3J4dzhLZkNOMk1lSlBNc2piR3o0UUlGWV9TVWlqaHpYcnFSZU1ka3RuM25QQVVIclFnbFpma01sVmtrUS1IMzFyU0gw?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [瞄准YU7！赛豆ME7实拍，撞脸保时捷+571马力，配豆包屏+天际屏](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBIdl9VWUtlOV9ldHZKUzlUM0RPTzUyNzU2czUzQW43RTNDWVdZMWNsWnlUalowVFhxT05ySWRfVFhUSjZqa3ZHb244b1o0RXJ2NUlpRFlralBqOE0?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (23)</summary>

- 📰 2026-12-19 [All-New Nio ET5T — Rally Film](https://news.google.com/rss/articles/CBMigwFBVV95cUxOdGxRQ0lRQWtjUkVvVE1OUWVXNEYzLXZ5OHp3SGxNcEZ1Vk5Zb2xBanpISUpqTFhmaHd5SFpRWnJrNTV4a2xOVW9QdjRCMFRHWEgydXEwdTNDSTRJUVF0U3VMckFIc2U3QlpSbzQ0SE02NHcweFJ5a0I3VGZMRXhEc2h1bw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-18 [CRN Exclusive: Intel VP Poulin On Partner Opportunities For AI In The Data Center And Optane's Multibillion-Dollar Potential](https://news.google.com/rss/articles/CBMimgJBVV95cUxPc0lVY3IxUVBBUDZMQVBtM0FLZS1DVlRDSGFfWTRxZXdBd1FzTE4zQS1hZmJEVUlPVWI2Um5zOVN5WFl3Tm5NaWRoVnJ2MFl6TncyRG9UXzRZeEhDMzVleVJFdG5LcGFmMVBkc0ptUHU3YlB1RGxSQ1pXMDdabUh6S2dWaGNDZDZpenFFbEdiNGwwbjFNNXl6NGhJaTY1NjZ2Ukk0WFppN1BvYkdRUFdOTldyemNBcXhZNzJhWjFlbkV6NHZZTlRReGVwOVRJSFNlVHpDcWhhckRtcWlPaGVmRWJjck1vNzFVdXhzSmg5dWQzZHJIOUR0b0V6VmtDTzBoSmc0Z2lPTnhJRXczekx4WXdDT2tRWGFoaEE?oc=5) <sub>crn.com</sub>
- 📰 2026-12-18 [Raiders Quarterback Fernando Mendoza Rides With Waymo](https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZHlra0FielJ6dUdsYUNLNXZhX2JHcEtLTHhMQkNzMjFSVlh1WXhzVEMtRE11UDBzZW1CNzB5MTA4MHc1V2I3Q0xSLWdpM2s4WGJHUzJORVRjdlZIRU5sWV9TZjY1R0lRTzI4Z3RNMzA2eWE2RnROd244dXlheWdhdjRnSEJSTkgwbmlSMVVjT2tITzNjb2RVMGhpMGNudEQ1TlBwOXpseU8?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [Inside The Ride — How a Zoox Robotaxi Sees the World](https://news.google.com/rss/articles/CBMiowFBVV95cUxQelA0MkswUTEtYUMtOUtRZ0pSbjZIcEdUTnZ5bmxMTTluYTFRS3JPZHJ5eTlCcF9hdC1WNDlPZFFlMmlPX1psNDR1UHBGY3FYNTJZVWFweVpQYkFRR0hfYjU4eC1nNWpuZkhmYnlqUWRpQmlBVS1Yd1BkV3pDUGdaX2ZQYklLaE5yMWVfZmprZmtXMldGTnV6Z0hIcmpOa3RBVFlR?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [BYD Seal U DM-i — UK TV Advert](https://news.google.com/rss/articles/CBMihAFBVV95cUxPLUV3QXB3S3lPb1Z5ODFvX3RzT0ExYUg3NFVmV2swam9hLTB0RDhSMEsxQVZZaHZpbjFiWTFubG1JNEtuRFd0NVhTUXd1Sl80QzBOdW1TRUZGeU5JTW5FX1drNU4wajlQbldhWFE1VllDdFltLVJlWF9GWjdFRzFUTU9kdXo?oc=5) <sub>Electric Vehicles</sub>

</details>

<details><summary><b>Aurora</b> (45)</summary>

- 📰 2026-12-18 [Kodiak launches driverless IKEA deliveries with a single truck](https://news.google.com/rss/articles/CBMigwFBVV95cUxNeUlIblZTdm40S0hsVEFTRjRBTnZSbW1HSXFlSkN3R2VPVHhRNTNQYVkwaERHQmtBenI1TWNKZ0d1R2l0b18xdElTcU1lOUxrY3hWZWFpV1VTM25NMmtKM2Vpb1VjU0owN0tnTGRieG05a0dOeEJmV2xNZDlwRU1naWpKOA?oc=5) <sub>The Rundown AI</sub>
- 📰 2026-12-18 [A law firm is investigating whether Aurora misl...](https://news.google.com/rss/articles/CBMiqwFBVV95cUxNa3M0N2VYX1Z0Y2xZa0MzeTBSS2EtLXVWVXB3RUk3ZlUzMzFfZmQwVmdjRFVkQ2c1cnI0RnBSTzVpcEcwN2VfRkFib2cwSlZJQWQzUUdpTnFiMjZXeklmdi1jSm5Hem53QnJpLThJRVBVLWR1QjVudm10SnlyZGZuV0J0dnNBMVpBV3RqRDJmdTRoTkp0aF9jak5IWWloUGRpMnNwU20tX2JBN2M?oc=5) <sub>Pluang</sub>
- 📰 2026-12-18 [AI Startup Unleashes Driverless Big Rigs Onto Texas Highways](https://news.google.com/rss/articles/CBMijgFBVV95cUxPZV9xTFpvQ2ZacVk2bWFpZ3dqbHdOY3Y3bHRLZjg1cmxheU5aSW9MUVdTT05FdjVBRUtHQUhFNV91bDNxYkRLY2JZcWVPd2hOVzZjbXVrLWZrSm8yRUtZUnd6RmJMTDIwYVdwbnlxSGd1Vmx0c0NaQzd2SVlaeElocXJMazhMcjJzSS1ZQTdR?oc=5) <sub>Futurism</sub>
- 📰 2026-12-18 [Volvo expands service network ahead of driverless truck launch](https://news.google.com/rss/articles/CBMiuwFBVV95cUxNbnJqUEU1aUt6S1RDOWFORF9XX09lX0d2MkppZHZYc05RdFM5eXd6cVFqdV9SRi1qbFZRSWNhV2doU1VJSzV6VDJQbDdWTlJtYnlXUm0zSDVMeWMyNEtBd05zUG5vSE94N1ZBTVpCbXZPRVRRR0U4NHljTHhkUmdOaVc5aVZyZWZmdmtIU3p2eGhqdFoxOXJVS292WGlaLVhScE85dXl5LXJ1ck1NX2xTdW13dVB5bm9Bc29V?oc=5) <sub>Robotics & Automation News</sub>
- 📰 2026-12-17 [Driverless Truck Now Hauls IKEA Freight Every Night Between Dallas and Houston](https://news.google.com/rss/articles/CBMiigFBVV95cUxQZXRaSGhUTFVDRUFzOVdHM1YyaDNoZUhEbW8xZmJYaFZhQXhlZlZZakt6d3FyMWlHaW1nX2RCWkJxaHkzYk4zNTgxT0FUZGVqM04zc0ZndzllSW9qdE1fQy1neHl2WDRiMmFYM2N4Q1JtLTlyV1F6YmVtLUhfcW55czZBUU9iRXNZdXc?oc=5) <sub>Brasil do Trecho</sub>

</details>

<details><summary><b>Zoox</b> (96)</summary>

- 📰 2026-12-19 [All-New Nio ET5T — Rally Film](https://news.google.com/rss/articles/CBMigwFBVV95cUxOdGxRQ0lRQWtjUkVvVE1OUWVXNEYzLXZ5OHp3SGxNcEZ1Vk5Zb2xBanpISUpqTFhmaHd5SFpRWnJrNTV4a2xOVW9QdjRCMFRHWEgydXEwdTNDSTRJUVF0U3VMckFIc2U3QlpSbzQ0SE02NHcweFJ5a0I3VGZMRXhEc2h1bw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-19 [Why Rivian's R2-Based Robotaxi Keeps The Steering Wheel](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNSjRwbjhScjlRRGN4Zy00dVZROXhGN3IxYVF4eElaZUJ6YjF3OFl2bzRtYldiN1J2S0EyNDZ2QncyOXFOWkRmXzRlUzlNSjFENkhVRzV0R29DRnZYSDFfeHRQUzd5ejVxUHdfTzNtakxON1VSRHAyM0hJZHhXOG0tU2Q5STlrdDlB?oc=5) <sub>InsideEVs</sub>
- 📰 2026-12-19 [Six profiles, no report: the Zoox and Klavi study that nobody can verify.](https://news.google.com/rss/articles/CBMirgFBVV95cUxOWGVESFNXb1lkVzN3enJVQmExTXp5c2F6NU1MSjUxYkMxUW5IYVV0d3hVaXRxUm80QTRFMnZMTWFhUWRmTzlrMGVNYk41MS0tVDJVdmdCTERSelpEWGFoUzJoME93ZkJzZ2lBaFAwYkVsZjVsX0dRYTNZcC1LVVVCMW5LdEl1MDM3T3Nab2I4UFpGQ1hkZE9WUUR6T1NGdmZBOGZJank1S2ZpVjd3WHc?oc=5) <sub>BNLData</sub>
- 📰 2026-12-18 [Ford Ranger PHEV — Christmas Road Trip With Pro Power Onboard](https://news.google.com/rss/articles/CBMirwFBVV95cUxNRGMxWXRzckJ0Ukk0bklzdzN5WG45NzBGT3RZVlZuQVd0aGoyaTdlLTd4UE1SOENyTkRHdzF2N2pRMld4SktCMzBoWDZKQ0VFdWtGbjdKclkwQlRCcnFGLVZtdWhZUlJhSURBc0lqdjdMdnVYUlY2MnhvVVlqd2tYd0tiUldteTVnOHZKa0lzZ0Y5d2Q2Y0dOLVlrcGxNUi1DVFYtWXRST2x1NmZnNFFv?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-18 [Tesla Seeks California’s Blessing to Test Driverless Cars](https://news.google.com/rss/articles/CBMic0FVX3lxTE9PUUZpLXpLMFJWaGpkcGZJX3l3NmxwZGRFUmp5QjByUHAwZk1JaEw5aG5KNW5KSGNYZUN6dkpja3AyMzhXVm41aEJXNlFfZVZNWTU5Ym9KWjZKZGRaaGk4Wk51TzJETFNmemE4eVNUVWw5dzg?oc=5) <sub>Claims Journal</sub>

</details>

<details><summary><b>Motional</b> (54)</summary>

- 📰 2026-12-18 [Beyond the Lab \| Hallym University Sacred Heart Hospital Medication Delivery Robot PoC](https://news.google.com/rss/articles/CBMivwFBVV95cUxQQ19OWFhVU1l2eTZCV2RYNHlmQW1IQ2dhLU1OZ0lHa1Z1NDhqenhJeE14RWRoaElDdmpyejRuTDJOT0tQbmtGSzQ1YVBDdnpsbUR6VE1uOFFNOVhQa1N1TXNjUFFtcHB1ZWFUUC11TmtZM0xva01WNG5fenQwQWQwVGliajItZkMtMy1aTkt3WWhuOWM1LW0tYmxhY1dMN0VlcG8tWU5zU1RST1JtX0o1aDdXckFNYU5fTVhHSm5mUQ?oc=5) <sub>Hyundai Motor Group</sub>
- 📰 2026-12-18 [Verne and Pony.ai Expand Driverless Robotaxi Fleet in Zagreb](https://news.google.com/rss/articles/CBMitAFBVV95cUxOZXFtUmJteXVnczNkYlBqNUJxQjFlMG42cjRwOE9LU0R3aktxU1UyYmFOc05OcFRHTXlWSEpnQ2U5dFVrWFBta29CODB2cVNCdzU2SnlqZzhRT3NnZFBlUGVoNkctMTNqMENoaWJwVkp3WGNGeTZCNFJJam5lLUNXR0lIRDlMMnlWdVVyM2tvRTRURklNOGpIZE8wV3pPMlc2X2NyVmp0Y3phbEpocVRIMW5BLUo?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [Uber Ends Record Losing Streak Amid Robotaxi Competition](https://news.google.com/rss/articles/CBMib0FVX3lxTE1USHBORXdQd1ZHQ0VITkI4S2FqeFdnTXlkVUhVWWIzYmk5Uk9reS02UGRUbS0xMVNjNGhpT0wzZG9UMUhORXBQTmZBMjk2aFRoeWF0dXMyeGNyTno4aXlBOTJkTGVTRVFIUHMxSzhFNA?oc=5) <sub>bsinews.id</sub>
- 📰 2026-12-18 [Xiaomi SU7, YU7 and SkyNomad — Extreme Cold Range Test at -35°C](https://news.google.com/rss/articles/CBMisAFBVV95cUxQMko4a2FmQ2M4azVwaEhwbFRTVzJzZHVsV3ZRdHhFcHQ1Q2ZnMXJKV2ZqTE81VjdfUVRTTXZJa01PMVZ6d1BEY0JGMEpGbncxTmdyNjFhRlNEeWVFTUxNZHdYb2tNZXVKQU03OEprN1FqaWpPQ3BTQnpud1drNDlwOHVQT3RsRHhyY0dZVldVcDdaeFNOVDBiQXI4TmszUThtSWZ6amNFOWJQN2xZTkRGZA?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-18 [Nuro Says It Hopes to Bring Robotaxi Tech to Las Vegas After Bay Area, Houston](https://news.google.com/rss/articles/CBMisgFBVV95cUxON0hlNnRaOXB1SER5Z2ZJNFlQYlJXVm0xY09aVWJtbUpEYXJSSTRxX1gzNXFyaVhyUFR0WGFEdkN1OGJjdUR1RHdudEk2d1lRQTFlWU1sZnN1YXZrTkZWekpnanZHWGFKQy1fMlNDR3NsY193MnEweEdEc0Y1MmJPLTRIdDlZbTFBZkRfbnYzQS01aEwzaTRVbkUwaXFJQ3ppTzRzM0U5X0ExdDdlS09PQzhB?oc=5) <sub>Electric Vehicles</sub>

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
