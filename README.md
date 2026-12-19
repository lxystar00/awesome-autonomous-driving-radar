# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-19 · 1,405 papers tracked · 49 curated.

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
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 35](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 16 | [⭐ 424](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 53 | [⭐ 597](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 434](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 7 | [⭐ 33](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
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
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 18 | [⭐ 157](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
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
| [PointLAM: Local Attentive Mamba for Efficient Point-based 3D Object Detection](https://arxiv.org/abs/2609.21780)<br><sub>Xuanming Shang, Weijia Zhang, Chao Ma</sub> | ECCV 2026<br>2026-09 | [⭐ 6](https://github.com/XuanmingShang/PointLAM) | 3D object detection from LiDAR point clouds faces a fundamental dilemma: voxel-based methods achieve efficiency at the cost of geometric quantization, while point-based methods preserve fidelity but suffer from prohibiti… |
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

<details><summary><b>Waymo</b> (213)</summary>

- 📝 2026-12-17 [Beyond the Crash Test: What Being a "5-Star Safety Organization" Actually Means in Practice](https://waymo.com/blog/2026/12/fia5star/) <sub>official blog</sub>
- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📰 2026-12-19 [Waymo could bring fully autonomous rides to Philly next year](https://news.google.com/rss/articles/CBMif0FVX3lxTE1FOHFPMGxZR0JmUWlfS000WHQ4c2RFckRPdWkyR2FWTWtrOTRtYXpUc3lkZmFmY3ZRSTEwVzZDT0FjZEE5UTZtWTJaMi1ZUFlhTlJsMHJUTjZpSTRscmlJNDFnMnNwVUVxXzQyX2laNDZZdjZ1eWVZMXNnSExLdUE?oc=5) <sub>WHYY</sub>
- 📰 2026-12-19 [Waymo Mounts Renewed Push to Legalize Robotaxis in New York](https://news.google.com/rss/articles/CBMifkFVX3lxTE9PMjktYXdtU3NHS3NkN2o5NVdWcjZPZ3BjS2wxZHJCV0NDLUpsYjBtNmtfMmx5ZzFiVlozN2o2TnlEbTlad0xUTk9pZFg0Sm9UNGFZaV9ubFBGRjc3bHdYcG45cDlUWHR1T21sZUNDTFN2bFJwRXlZR1BzcmhqUQ?oc=5) <sub>The New York Times</sub>
- 📰 2026-12-19 [Colorado Lawmakers Target Waymo Ticketing Gap in Denver](https://news.google.com/rss/articles/CBMipgFBVV95cUxOdmphTzBFUEhRSFpZdGNMcHc4ZkZKVUVZSmFsanZiZ3hpZTYyN0pobEpSdDJ3ZEdpOXloWDNBWEVyMW4weHpxUzB4eHZkaVZTakN3R0xZcTB3UmxRelRXeEZPbmNTaThDNHhHOFUwTjhQeHFzNEViMGI4aVE0QmpwWXZzZGUzaV9xNU5Yb2Q5NXNyRWdDU3RQUFdhekdQY2I1TllfaWlB?oc=5) <sub>Hoodline</sub>

</details>

<details><summary><b>Tesla</b> (338)</summary>

- 📰 2026-12-19 [Tesla Robotaxi app blocks rides in Round Rock and Pflugerville after Cybercab crash](https://news.google.com/rss/articles/CBMitwFBVV95cUxOdGEwQlFRV1JhbnEyNUkxZzQzUEptUXJ3el85NTJxSmFVdTltUF9UUEhQM3Z0ZkoyaUtpOHJhYllfcm9RaHlVQXFGT3AyLWNWQTlCbHpGTlRYNmFkUVd4anQzUTMxdW1DUFB6LXBEc3VBWDA5aTNEakJhR2c1T0ZzLUR1WFZ1YkJtX1FuQlJOUGduNWxrLVhNY1MxUHhMQUJyZU50cjljdWtUNlk2d3BuM290dHUzbFk?oc=5) <sub>KEYE</sub>
- 📰 2026-12-19 [Tesla launches Cybercab robotaxi service in Miami](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBqTjdiMktVUnM2WFc5bWxZLTZmaDhkeWRsQ01Hd3N0c2NMV1d3THFoWXcwZ18wMDl2NHA1VTdxV1p4Q2hXWHZFRVFUUmdmYTQ4SExJbUNrQUtYUQ?oc=5) <sub>Mashable</sub>
- 📰 2026-12-19 [Tesla Falters in California DMV Fight Over Autopilot Marketing](https://news.google.com/rss/articles/CBMiswFBVV95cUxQTEdTZG45NTZOb1hUZlNwZ19EaW9RVHpzYW1nUzBZM3JyazFmODZ5cjNIOFBnd0ExQWRYQ25xYkEzZTA2ekg2RFJnaWFpWWlRSERxR3JOeVc1RUxYMHcwbWlMdExGM2ZtZXJRM2h1eU5kaUJtejY2SFZFSVloVmlEdUlSZS1kekxtUDFlUXZweVE2cXZYU2lnbmw3OHhTS1FSN0o3ZlBhWHQyVkVmRURCSkpxVQ?oc=5) <sub>Bloomberg</sub>
- 📰 2026-12-19 [Musk Says Used Tesla Model S and X With AI4 Could Top MSRP](https://news.google.com/rss/articles/CBMiigFBVV95cUxQRW9vbVpVTE9icVk5S2xyQkF0UXpMemZ0UHRmclV4VWxvcTZhMFFsVmtveFVCNjlxakN2TG01d2FxRGI2QnNtMV9tVHQ0bEtoVi1Yd2ttOXBoc1hQQS1QMmc3UUtrTkVLMFZmSkxlT0Z4cWlaR2FselN4b3RlNGFjd2NZaUJWcGxVT1E?oc=5) <sub>Tesla North</sub>
- 📰 2026-12-19 [Driverless Tesla Cybercab crashes on RM 620 in Round Rock; no one hurt](https://news.google.com/rss/articles/CBMipAFBVV95cUxOTHBnQVdXdFBaU05tNGpJQVY5eTMzQ1dYSVQydmUxNE00ZWlIeGcyaVB1WnFDLUI0X25JY3dQcC1aTTV6eW5mV0hkMGIyaFUzT1A2Vi1VTDNQRWwydkJ1SDZXNllVT0dtekF3X0RxaTJHTkszZlYySXJsQldsMUZ0ZjBkRXFzSllxejF2Nk5BemFiVk5wb2NfN2pRMlNCYW9SZTZiNg?oc=5) <sub>KEYE</sub>

</details>

<details><summary><b>NVIDIA</b> (231)</summary>

- 💻 2026-12-09 [NVIDIA/halos-safe — NVIDIA Halos SAFE is a safety evaluation framework that accelerates autonomous vehicle validation with simulation-based NCAP, DCAS, and SOTIF test suites.](https://github.com/NVIDIA/halos-safe) <sub>GitHub</sub>
- 📰 2026-12-19 [GTA VI PC Ports Split: 2 Branches, 0 Rockstar Approvals](https://news.google.com/rss/articles/CBMilwFBVV95cUxPanRaNjY5MmFGYXhtaVFrTng2dzFNcFdySjBHTGlEZEIxOWdpenRIeHVkWFl3VUZ0Vndhck5XSDF1aF9VcmpJbnF6ZTc3ZEJ5MjZJVXQ0ckxwN0hjYl9NRVV1OFQ3U3MxazBKYXBjaDFNUFAzdHFqR1BkeXA1bVhfNkFndENtZDVwVlplMllHdFpwdm9nR0FB?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-18 [Morning Bid: Is Nvidia off Santa’s naughty list?](https://news.google.com/rss/articles/CBMijgFBVV95cUxOUVB2VzZCZmU1dUpuNXE1UEJhMll5RVMyUzlXRzFuc0NlaUlTYlF2YkFzNnBVSWN6SzZqOHAtaTREMHlDRkJLVlc5OG9NbzBuTU9zOTJ6WFRKcktORG4xZWZvYmdNdDdCdE5VemVSNERMVUUtbTlQcHplVDBvVU14V2tYRlp4VGZGTnBpZU9R?oc=5) <sub>93.3 The Drive</sub>
- 📰 2026-12-18 [Latest News In AI Chips - Boosting Vehicle AI Performance With Cerence And NVIDIA Technology](https://news.google.com/rss/articles/CBMihAFBVV95cUxQYjFzNnRPNVk4S2wxdmY3MHNWNExwbHZ4Z1VmODlXUU1ObmtwcWVUdVBOMjQxSC0xUTU2dXRxOFo5Nkp3WWJvYXVIektmS19jVmN5YTFvcjdITy02S2l5cVRoZ1Q4ejgycDNFYS1CcWtjZFItRW01YjZZT0NjOGdkVHRBekU?oc=5) <sub>Yahoo! Finance Canada</sub>
- 📰 2026-12-18 [Cerence AI Integrates NVIDIA DRIVE AGX Thor Into In-Vehicle AI Platform](https://news.google.com/rss/articles/CBMirgFBVV95cUxQTmpfeUVrU2tIUW1jUVB5QndkTFM2UnR3MFdjY0kyNlVhcGxwWFJWMEhhQi1sZWZKbkl0TWlFMG9Jb25QTVhHcXZWU0RZTERIM01MdmgyZ2VtNUlZZ0tmaFBySDNsVnhQX1dOWFpqWjJvSEh6NGk2WjdXOTFIbE1WSm5UQ1dNa1FVblBWMnVkLWVpTjdWcV9OS3NXOENEUU1LTEVmcmJGdXplUDJHZVHSAbYBQVVfeXFMT3RxTUFIbFBEWW5Mc0hzckN2anQ5R2k5cWlTNWR5Zk1iZHg0eXBweHY3MFRnRXlpT29rYVlkczFjTk1mVkxMVnZoTUhKYjl0S0hVZEdRU1BKTWdGZXJxNGNVUkFEbjhiSS0xYm41VEVPTnJfanRvZlJrcGp3REp6cmEwSVhMUno1SHRiYi1jOGVZRDNQSlRhN19GSzk1aUlrajdDS2tRUkpvOWpqZE8xSS04YTlOeEE?oc=5) <sub>Autocar Professional</sub>

</details>

<details><summary><b>Wayve</b> (36)</summary>

- 📰 2026-12-18 [All jobs at risk at Scots car company as firm is forced into compulsory liquidation](https://news.google.com/rss/articles/CBMigAFBVV95cUxQYjhyY2RNa2JGWEJYVkl4WVF1eGdjclduNzhVLU1YeHVmZnlHMnA5UHR0SjZKN3hHVHU1QmtoQlhtSnlXcjZLdFp5V2ljSEZLV1B6X3FERVFMdzRpblpHT3hxd1M5Wks4NktNVTdIbTRoemVZSm85ZkpNcmlfaUpLUA?oc=5) <sub>The Scottish Sun</sub>
- 📰 2026-12-18 [Car buyers put cost and safety ahead of latest vehicle technologies, FIA study finds](https://news.google.com/rss/articles/CBMitAFBVV95cUxORWlIdkRzT21Wd0NBUlI2NjQtTV9YSXhRcVNsUk5oWTRvYXAxdEJpanhzSllJdEdpaVRieUxTZ2dfRzZMd0x1OHhycWNYVThqdWNCUmpWNlFVYkp6eVFoRWNfOVU5UzhxQXkxX25qcHhQUVllUFNVbVlaRE14Z245Y054NS1Hak1EYThGTUxYamZwSE5sc1EzakZyOXV3VnZRNkloaGFva2xXcnYzcVU5ZFNaVG8?oc=5) <sub>Zag Daily</sub>
- 📰 2026-12-18 [Would you trust a car driven entirely by AI?](https://news.google.com/rss/articles/CBMiowFBVV95cUxPQktiaUkwUHFsRUoyRkEza0JSYWd4cHl6YjYyRkRobGJxelQ1SlNpM2w4UHpBUWxCalZjanB1M3FPNDI1NGZyY3NlbGtQUXlsLVJPdzVoYlZXSkUtbnVYSV9OcnhJRXd4Vm1UTFZJaEVNeFhKUzhaTktwYV95TVh3cFdVYWVlWFQwbW1NNGNHdnIySXdqa09jeU5TUTdNbW9sdnJJ?oc=5) <sub>Daily Mail</sub>
- 📰 2026-12-17 [Early Revolut backer Balderton leads deal for cyberthreat specialist Sablefell](https://news.google.com/rss/articles/CBMitAFBVV95cUxOLTZLdk8tYXBwOEt1ZEFsaU1aM0xWdDhnVTlpeTQ4V1lCLWlwWWk5U0Y5MUl5RmZVOXpvQVNQMXhNSmZESE52Qi1xTm5TRUJpV0NPS3p2cXc5dmw5RkhKWFloWnFCeTJWWkhLZ0RmWnNCcExuV0dWbFBVbHpxY01abi0xSERkSkhUdHNJYzlZUVV0RWtaLWUxODRWNVlUbXZfUlcxYzhQWUt1SmhIYUEwVk5TNWI?oc=5) <sub>Sky News</sub>
- 📰 2026-12-16 [Top 10: Europe’s biggest funding rounds of 2026](https://news.google.com/rss/articles/CBMiigFBVV95cUxQVE0xbUJBSU56Nkh1ZkZJYll5eGJvdGtXVkNZbE51SVRPMDN4aXJPQVdpYUlEZS1ISmRKMUx1OVAzVzNiN0p2N1BMbTVBbklYcjRjODZQZmF6cXhlM2hqOER6cUx5WWl6Y2pKUkZKd1NldldmM2NFRUtoY2g0Mi1Qc3Qxekw1VTJHR3c?oc=5) <sub>EU-Startups</sub>

</details>

<details><summary><b>Momenta</b> (177)</summary>

- 📰 2026-12-19 [限时11.99万起，日产 NX7 领衔的5款最近推出的合资新能源SUV怎么选？](https://news.google.com/rss/articles/CBMickFVX3lxTE9jOTl6NktlVi1Jai1QUDA0VUdYVGhISFIwV3NyM2pWb0VHUW1vRVdPWUJVTV9tckp5TFR0anhOY1BYZVBZUWE3ZWJVZDgyRWJiTjEwN05Pa1JWQ0Qtcjg0ck5DZDF1QmI3S0JoRG5TcEVNdw?oc=5) <sub>新浪网</sub>
- 📰 2026-12-18 [奔驰S级101.6万起，标配Momenta智驾与3.0T六缸](https://news.google.com/rss/articles/CBMiXkFVX3lxTE00X2ExTk1xYkZWN2FBZnduelctNTNDTVpPWHNPeXVGWlhwRFlqMXZ6UFdLaEduNUQzNVd3Y0pMSUxtV3dmMy1QUlVvQzV4dGNYa2VZM1JVRWNxMS1kVWc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-18 [试驾过的人说认可\|Momenta\|曹旭东\|R7 世界模型\|新一代奔驰s 级轿车](https://news.google.com/rss/articles/CBMiY0FVX3lxTFBxNDRhbVh6UHNZU1BxVWdzdVpxdFRPU2J5cHJrWGpUNnpOUEpGdkJGZVRtanlSQVg1WDhTenA2RHpfVU1wUG9zMzM1cWZNNmczMmpVTF9ONkQwZll5TkYxM21vcw?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-18 [【中国智驾上车全系升级3.0T发动机！新款奔驰S级上市：101.6万元起】新款梅赛德斯-奔驰S级轿车今晚正式上市，率先推出S 400 L鎏金版和S 450 L 4MATIC星铂版两款车型，售价分别为101.60万元起和120.50万元起。新车搭载奔驰与Momenta合作开发的辅助驾驶系](https://news.google.com/rss/articles/CBMiY0FVX3lxTE9qUWFoS09ydTZmTzh1UWtWamJmSkEydldwZ2ItNURfOF9tRnJWNEJfNVRMNkNQZ2ZoYVJrRGt2cjBwS3lPQVg4eFpFc25RWFZIUTU4V19yRk5KbV9BV1ZGTXhlYw?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-18 [【视频】Momenta、奔驰、LUMO联手，豪华自动驾驶在中东跑出新模式](https://news.google.com/rss/articles/CBMiXkFVX3lxTE5Dd2ZiNXhDVHA1N1oxc1psY3JIeFEyVGlLN05weHZGRUQydWI2T0xDMjVTRFIzWUptd2FWNlA4R2ViTllITVJZTkllMmFwSlFKNXdJdmNaTlVRdGJHNUE?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>XPeng</b> (304)</summary>

- 📰 2026-12-19 [给汽车智驾开会员，为什么让人这么别扭？](https://news.google.com/rss/articles/CBMifkFVX3lxTFBBS3FvbVFVemptTlBtMkR1VmpTcGNZMThDd2NWeW85dXpUSENIYXctNmx4dFhJOEt0MGJoUXZIeVgwSmRlZzNtNnNlWjBuRldldGJlVnpMS0RsSXJwT21nc3VNMXpPbnVFUENIbGRLc241bHdQVkVrS3kzT2tCdw?oc=5) <sub>新浪网</sub>
- 📰 2026-12-19 [【视频】小鹏GX：为L4做准备](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5zbUw1b2Fiazg5WG0wYVhydWNRdmdNR3o3MHZkeVBxZzBsc255bGhkQTE3RjRldGItVXV6aFZuV2dSOTl3M0g2bFhubERiWjk5WmZNbmIxc2Z3eTg?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-19 [预算15万，小鹏MONA L05、零跑C11、深蓝S07、乐道L60怎么选？2026新上市大五座SUV四车横评+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTFA3M2MzRWhKV01yZ2FFa2ZZMFNIdHRWNzBIM2xRM3J4a3FETEV6MXZiTk9zSTQ4VG5QZ3dkQzRaM0VXd0VwcFVkMy1EUzVJQ1U5bkRhTFhhRmxYU2NVeEJkTzNEVzIzeWNHWTFlYV9zMHNUUQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-19 [知名博主DSP发言：蔚来、小鹏、小米、理想四家的高速智驾中，小米最好用！ 大家认可吗？ ​](https://news.google.com/rss/articles/CBMiY0FVX3lxTE5yWnBFdUJDZThOQXEzWENINkNDZWIxdUV6WDNkaUtCbm9kNkpQdXlrVkZYT2ZrRUtvUzVFcWM0UUFuTlhEUHdFVmtzWWg2MjM0MHBkc3I0R2owcWcwemlpZDl3SQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-18 [XPeng Is Down 59% From Its January High Despite Record Deliveries. Time to Buy?](https://news.google.com/rss/articles/CBMitgFBVV95cUxPYTJyUEFYeFB0dll1aGdiR2FvN3VxUDJfVjZSNU4wZGQ4UE1sMFVNa1ZnZW5pV19KbHNXVnlHcEN5VVV6ZEtuTk5Wa0ZqQU81S1hUQ3JjR2I4LWJ3d096UEl4S2VaZ3VBc01WcXRYMmRqdXF6SkVLYXVXakNkWDUzMEpnMklEY0Y3bTd1a0phUHhtb2NBY1RaZERYc2M4Z0hXWmRWNkdvdGFwWEd4X2sxeVdTdDlCQQ?oc=5) <sub>TIKR.com</sub>

</details>

<details><summary><b>Li Auto</b> (204)</summary>

- 📰 2026-12-18 [Tesla Ditched ‘Full Self-Driving’ and Cut Its Speed Margin From 50% to 10%. That’s What It Took to Win All 27 EU Countries](https://news.google.com/rss/articles/CBMinwFBVV95cUxOcVBSNTFzZ240d25fSk5FMktxQzF5U3ZQYkFsMUdPSHpDUjFaSUVOaFhWSUw4Q2VpSTQxdE1oa2hJNUQ1SWVKdWMyUmZLcFpFNHFWZlRpZEdjbmZ4dllrMTAyQXZ4VjM5dGhpay04QjZ1VUFzcEZ6UDNwc25vUEtDZmNCc05WaWc1SUItbndLOEZrWk16S25tU0o3bWhKVkU?oc=5) <sub>Yahoo Autos</sub>
- 📰 2026-12-18 [Xpeng reportedly spinning off Turing chip unit, following Nio and Li Auto in seeking external funding](https://news.google.com/rss/articles/CBMijgFBVV95cUxPRi00Vk9DcmNJbUhoUnp2cXYyR19STTR3Qm94VmcwUjJZd05qQi1mcWpRRXdNcTZsYVJWTkJ6STlndEVXNDRUb0ltclBPMmhGY1FwRXpjUlI0RjhGaG0zTUhYUzlEZVNna2hvQ3lfbnR1MU9NM2gyLXFwbzdkOE8tZXNzajFaVnR3eF9KTFpR?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-18 [XPeng Offers Free Intelligent Driving Features for Users But Its Intelligent Driving Division Faces Profitability Imperative](https://news.google.com/rss/articles/CBMiU0FVX3lxTE4yeUdBdy1BMU1SSXgyMnJYYTlMaVFFbVdpeEI2dFpvdTU3NUhCSF95NkpSeE16dU5SQmRpRnJ0V0pldGROTnN5U1gxbFJnSzV0NXkw?oc=5) <sub>36Kr</sub>
- 📰 2026-12-18 [XPeng Spins Off Turing Chip Unit, Plans Outside Funding: Report](https://news.google.com/rss/articles/CBMingFBVV95cUxNR05Ual9La1dhZVNSNGN3R2FhRHlJWWRYQjdROExXUUFWc0NoQTJndE0zX1cxV0o0WjVrZEFveHdyWlpBNG5NOG40b0FSWnZuQWVWbXlOaE12QnVsOGtXVTEwMk80QkVmVHlRUEdlNjBTVjROZzQ3MWExVGpmSE5xZW1KNDc4ZlcyLUFzVFhmenlNSDNRWklrb2JyTE0yZw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-18 [Li Auto aims to emulate Apple and Huawei through vertical integration](https://news.google.com/rss/articles/CBMitwFBVV95cUxQRnN4MEFGeTZQWF9xbVA5ZlZfR0R4a21MVHJlaGRDU1FCSVBIQXNMc2xFWUF0eVFZZjl4a1phU1RFaC01S1NzV0NrcDNRRjFtcFpvYTduckhVS0h0U3gtOTdoaGZmYmpRRnZkRzVPemVUcnl3N3REdE10R1gxaGdMNDhqakRnVDZ5eGUzamxIQkpHV2xfS0IyU3RaMUF2eXpOUWFfbWw3VHpCMzdWV0RSSGVwQm1SQzA?oc=5) <sub>scanx.trade</sub>

</details>

<details><summary><b>NIO</b> (236)</summary>

- 📰 2026-12-19 [知名博主DSP发言：蔚来、小鹏、小米、理想四家的高速智驾中，小米最好用！ 大家认可吗？ ​](https://news.google.com/rss/articles/CBMiY0FVX3lxTE5yWnBFdUJDZThOQXEzWENINkNDZWIxdUV6WDNkaUtCbm9kNkpQdXlrVkZYT2ZrRUtvUzVFcWM0UUFuTlhEUHdFVmtzWWg2MjM0MHBkc3I0R2owcWcwemlpZDl3SQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-19 [蔚来ET5T升级900V架构与102度电池包](https://news.google.com/rss/articles/CBMic0FVX3lxTE00Ui05ZmZWUHpMd2owa1pfVG9kbVlheTJfSV9vbEJ6MTZXWGIyNmhXSFdLSmw4Sll6YnJLemI5X05mVnZ0QVV2b2F4b3NxM1hvZVBTY3U5ZjZ0U0lwekFUd3doSE1Oa1dhWUlFT3UwdXcxMEE?oc=5) <sub>新浪网</sub>
- 📰 2026-12-19 [40万以上轿车推荐哪款好？3个维度说透6款闭眼入车型+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE5waXdjOXlkRFJxZGRCUXV0cUh3cmVZaEpPUXdKd1RwVDgtWGFTXy1hZ2Y2Wk1DLU9ESTljS2xJRmJ5d0c4cnhJSWJCeExvcmNLdmVabzdPUUQ0dDJBeWNYejBHNTlSRVM1ZnJmZnktSUdsZw?oc=5) <sub>新浪网</sub>
- 📰 2026-12-18 [Nio reveals 3 trims for all-new ET5T, to announce final prices directly on December 19](https://news.google.com/rss/articles/CBMifkFVX3lxTE9VcFhZNWl3bTM1NGU0Q3EtSHhjclFWZ3BSUEx5ZDh6OFM0UVVEMkNjNlpLOHVmbG9RbHl1TXgtS2hpTVZ5YlZyX3I5UTBfbEx5cTNXaDNvV1ZSVXljMWhfVExlblVZNUZGc20wczJzM0hDekVIY3lIWDlmUW5NZw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-18 [Nio reveals the next-gen ET5 Touring: 3,050 mm wheelbase, 900V architecture, deliveries from April 2027](https://news.google.com/rss/articles/CBMi0gFBVV95cUxOSmMtdmlZTDFJY3d1eXhUcWpWREo4NEF4YzBYOW50dU1XUHZ1NG9uNkxIVVFBOGRJZ3k0T2dfOEI5RzN0TktPYVRxckRudnIxX2tQU29qRGNKSnZ3N1QwMWd2ZkxaT3c0UVVGNHZ2eUNKNU03c3RUN0F5NzA0TWFGckFwWnRDTWtTLXp5YlBLdFB5cjJzaUJfdGFubHVYV20wU2Zkd2hKMVNGSWVrdTNSS3FvM0FGUUZZSmcyMzlCVGkzMXpuS2JDdkpxOENLcXVlYUE?oc=5) <sub>CarNewsChina.com</sub>

</details>

<details><summary><b>Huawei</b> (356)</summary>

- 📰 2026-12-19 [SGMW’s Huajing S five-seater launches from 27,900 USD in China with Huawei ADS 5 Pro](https://news.google.com/rss/articles/CBMiuwFBVV95cUxQV29YNE1mSFRKRXNzTHVfTXJodS1kM3lHRzRja2k2cDFrSnlIbmx1YWJ0WFB3WFRQdHlTVnNxck5xdGRmQVZ1ZDZpRzh1NUVuazFndDZTNkNfY1k5WHRQRklSVlRUZTRteEE0U0stdnlJT0hGV3RqS2pmWmM1MXIzeHVMREJNQ0hmb2dkMnBWX1lXQzVIblZrelRVZXBPQVRMdExONGI1S0Jpck9YNnZQRmxfRGpweG1Bcnlz?oc=5) <sub>CarNewsChina.com</sub>
- 📰 2026-12-19 [Regulators find design flaw in Huawei-backed Maextro V800 brake pedal, 25,321 vehicles are recalled](https://news.google.com/rss/articles/CBMizwFBVV95cUxORFhmbXRwN0JLQ2NLQnc0RmxEdEVRNGNlaTAtc2VMN0loNTNuZ3g2NFZVX0lWNFpSUkE4ZVk2UmdpTnk0cU9FdXljMHU0YTdibmFzZ3pSdXZlTXRjdnE1NTlKeXBrR1g1ajhsdlVacnRlMUlkYW5IR0tqcHRBTmJPZGRueHU5YnNzQnV1TUZHSFpYeEFsLW82SjF0VExQSjNkZEllVTFnVW5LbU1Rc1NZaU9TN3FmbFA3X3htUmdCUEl4Q2NJR2xrV1ZTMzNZZkk?oc=5) <sub>CarNewsChina.com</sub>
- 📰 2026-12-19 [华境S五座版17.68万起，全系标配华为乾崑智驾](https://news.google.com/rss/articles/CBMia0FVX3lxTE1qVjRqdVp6WWM3RzBDQmdtaHdNOGN0WXR4N3NQV0tndWpnVG9kdGxkWldUVThCNHVSZHZrN1E0d3RMeVEyb1RodDVhR0RPWG0tcVdCTDBMS2RiaEIzTE5oNmdTUXBnQ01jMzZr?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-19 [17.68万起华境S五座版：全尺寸大五座配华为乾崑智驾](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1RSG01bUpSNHpLTmpVQ2tmMF83dERiQlUwcFJuakpnRkg4YjNQbF96ZzlEZ0xBa3lxN1dqS0o3Z0pLdy05aHpBRmd6dXZfYk1hdm9SWnhrcm5qTzQ?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-19 [华境S五座版上市，17.68万起，标配华为乾崑智驾ADS 5](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1fUGtKTmRKRlBxR1BsZElNRmt1VEZqVHplWWdNeGF4aTZnamlPSVFoNENUQzVRWU53ajJXZXpoaHBVNWJ3aENHRFJIX1FSTGQwREZPUHFCZHkwMG8?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Baidu Apollo</b> (40)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-19 [《网址av》在线观看第06集（HD）BD-未来影视](https://news.google.com/rss/articles/CBMiTkFVX3lxTE9UOXBmRU16NGttMl9Ec1l1amdlT1ZzZmRwUmxTQmw0cWFLaFFFRlAxYXJ6d2NhTk5ZOGhHWFV5M09ZaEZkZnBnRGg3MFkxUQ?oc=5) <sub>CTI论坛</sub>
- 📰 2026-12-18 [Apollo Go expands Dubai robotaxi service area to 200 square kilometers, extends operating hours](https://news.google.com/rss/articles/CBMi7AFBVV95cUxNRUs4Zzh3QXVUa1pVckk4MWtNMldVbko5VU1DSVVreUxSTVZPUGNCWThiVHJWWGZPZmpHaXFEaFlYZE1lb3dkYzVqWmhCaHRLY1ZsYjJBY3JFbmd5VnpySmg3d0lwSmVaM1JjTmRxQ1JERVh1NUFoMUp3OUVNLXNNaHpCS21KaUNrZlk4SUpNenNJTURCWXM0ZmZjRDVlbGNWZ3NvdDdxYkVmYjJ1UFZEUXlVMkp1ZzFLdTVIRDloZ0xXdkRPTjE5eE9NS2ZLM2RtYTVteUNybzZfRWl3TVpPeHJrM0xWRTVvSy1Wcw?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-18 [China’s WeRide rolls out right-hand-drive robotaxi for SG, HK](https://news.google.com/rss/articles/CBMilgFBVV95cUxQWmkwclJtVGM0MmM5SXc3SjBPZ1RPQjh0UHN1LVJNUWl4aWlNeWpBOVJvNWxIQWJVX1NuOTlKaGM1bnlqN0FGR2o2Y2d0ZGVoOVdXMVE5UDZOaWJrdERHR0ZnMWtiN29kYTdvQWJuSzR1dlZDS1JFeE44cG1rZWFnMENOdGFONFZlSzJpekRrYVk0aHc5UUE?oc=5) <sub>Tech in Asia</sub>
- 📰 2026-12-18 [《欧美亚洲日韩A级乱码》视频大全在线观看-未来影视](https://news.google.com/rss/articles/CBMiXkFVX3lxTE9abU94RUdDTTNjYndueUFSUmRvRFdZVTVhV3pZakc1Rm1hT24zNndiRlJBQ0pSOUFJQkFhVUJndWljS3Z2enItdFZTNjFBWnEtRUhtU2l5OEFnNUcxbEE?oc=5) <sub>CTI论坛</sub>

</details>

<details><summary><b>Pony.ai</b> (132)</summary>

- 📰 2026-12-19 [奔腾小马哪款能横着走？3个维度说透蟹行技术+FAQ](https://news.google.com/rss/articles/CBMimAFBVV95cUxQYWd0aTdZTFd1WWlLZGppdTFMbGVhU0tWZUR1MUxIUllHOUFBelVUZG5ubFZFdEx2c0dJWEZkMWpJT3o5eGpYRTljVGFQdWN0Q0lQdFhURGI4WGdsUUZjVVBTemYzeUlFMFpISGlscTFRUzlGT0VQNnJBcDBmVm5ZZjVoay1tLUpDaExOZ2pDc3ViY3dRVmZ3Sw?oc=5) <sub>新浪财经</sub>
- 📰 2026-12-18 [Verne and Pony.ai Widen Zagreb’s Driverless Robotaxi Trial](https://news.google.com/rss/articles/CBMiogFBVV95cUxQZ0s4R0NwRUZUdG5tTnhWRUJGNC11VVF1d1ZvMWt0WmNCdjFmTjhDS2RUTXJZQ0RPR2tYcVRNd3RiUXdKY2M2ZUZ6VVFNdDVvdHU5SEl4bW9SUTJMVWltalVJc1lpc2FIaGo2SHpkeGU2b3Z0bUpucTM3dkFMdHdJMFdhSjh2b2VtbEljOE5rZzVJUGloYjI4Zk1XcXlOTThZZGc?oc=5) <sub>The Defiant</sub>
- 📰 2026-12-18 [Pony.ai and Verne widen Zagreb robotaxi rides to 100km](https://news.google.com/rss/articles/CBMilwFBVV95cUxQMnd4THFmd2ZlTkpETXpiQXpVSG9kXzBZeTdLbk9ndzdPcGdrcG91VlgzcnNpaXV2Y1JfTTRoNjVKVGNBSGtsQmVMNlFnTWZHNW9YR09oYTZfRHlVRk5EQTZFUHFraldhcm96V0o2VnFTZ0ZHcXJsQ2RyR3k5RDRQWG5zLVh4REFJcVhRN1BiOENZdmZsdW9V?oc=5) <sub>Automotive World</sub>
- 📰 2026-12-18 [Verne and Pony.ai Expand Driverless Robotaxi Fleet in Zagreb](https://news.google.com/rss/articles/CBMitAFBVV95cUxOZXFtUmJteXVnczNkYlBqNUJxQjFlMG42cjRwOE9LU0R3aktxU1UyYmFOc05OcFRHTXlWSEpnQ2U5dFVrWFBta29CODB2cVNCdzU2SnlqZzhRT3NnZFBlUGVoNkctMTNqMENoaWJwVkp3WGNGeTZCNFJJam5lLUNXR0lIRDlMMnlWdVVyM2tvRTRURklNOGpIZE8wV3pPMlc2X2NyVmp0Y3phbEpocVRIMW5BLUo?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [Zagreb expands driverless robotaxi rides across 100km of roads](https://news.google.com/rss/articles/CBMimgFBVV95cUxQTnNOYTk5UkZHRllIMzFtTDMxOE5uM3JYaXJYU01qUDY4MklGV0RjT0pqbmhacWdWeDZGMGJ6bU9qNmxEM3dyZ3NaS1ljOU84MG9wXzhrM3Z3TmJSN0pHZ0dQOFU3Z0hwazY1ZFBYanMwU29ZSnJMdW5mMGJXQ3ZIREl2dEtGbG9TUFZ4QjlocC00SnZDX0pISEhR?oc=5) <sub>Zag Daily</sub>

</details>

<details><summary><b>WeRide</b> (159)</summary>

- 📰 2026-12-19 [WeRide builds a right-hand-drive robotaxi and the fleet math stays small](https://news.google.com/rss/articles/CBMiqgFBVV95cUxQWk5UT29XMkwzbkJFY3dIUEpTTFJ2dFViOXJheVk0X0pZYWJFdFRVV25LTU5yQTJhdlhYUkRCS1hVaHdtbndZUEFpTlY0SHdWWmZZLXZlaWp6b210dVd4U1d3YWU2VFRhZ0lCbHJVdGVuS05vSDFNa2FuMHhYUS15ZHY0cnhXZ3VyOFBXSkJsOEFVOU8yQlpEOWdrQXloZGk0eW1UNXhxcnNGdw?oc=5) <sub>Quantisnow</sub>
- 📰 2026-12-19 [文远知行启动右舵版 GXR 量产](https://news.google.com/rss/articles/CBMiW0FVX3lxTE83aXNkX3pYNjFTUTBvVG1wMnlEOFYzVEVJMy1NYy0tRzdvb2xOZ3VTT3gwSUtRRzYxSlVIM0ktWnBtVGVmWU05UGEtUENqTDE3NjBZLWxkY2hnR1U?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-18 [WeRide Rolls Out Right-Hand-Drive Robotaxi for Singapore, Hong Kong](https://news.google.com/rss/articles/CBMipgFBVV95cUxPejVGb1Z3QjdpNVdmSl9RaWNkX2VhR0VVaEpORmlnTW92cURnbWZsODZqSmxWekNDYWhHVGF1N2lPdmRMenRFZm5SMDJuV0Y2WndKOWhpdWVFanhILXNRSFU0T0YtSFFEVzBoMGFtZ3BBN1RzS2tIS0pFZHNrMjNaZ3R0cHFsMmRHWXFrMlRzcFBXMTNRLTg3bGtoMFpiVVJkNmhCd2F3?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-18 [WeRide Unveils the World's First Mass-Produced Right-Hand-Drive Robotaxi, Expanding its Global Market Reach](https://news.google.com/rss/articles/CBMinAFBVV95cUxQUGpCRy0yV3pCZ2lzdWcxU1NCaWQ5QWt2b2JJc0V1RDlKMWswZkswVzdweGJiSVBOZkIwVXlZUGdSdFNWZkE2aGtvYjRqaU5yMkpRVWJNWWRaQTBOX0RTbUI3bHJ6OVYxTzJnQVZjeXVONDhjS1puMFJjcE94dTA4QmlDTlhRM0dmR1pzNy1TazV1TXNFQVBqNlZwVkY?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-18 [WeRide Unveils World's First Mass-Produced Right-Hand-Drive Robotaxi](https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVkhrWmsxV1pxckhOZnlnT2w3OEMxWHowYUZTQXU1R3ZwSkFfQU4tS0FpaHpxaThkOUowb1dBaWpQMHBZajdSNF9sdUFndGtZdzUtU2ZaODJ2N05iY2p5V3VLd19kWUVyZElqRnllWG5HZktNUVFPRjV5VVREN2xWVm9FdUc0MmhIRl9iTVFRMzR1dUhwX1Y0V25keVFlbVh1cWp6ZzNMdW1paXRrX2ZwOGJlQTBYaUxyWEY4RHFzeFkzSTg?oc=5) <sub>Benzinga</sub>

</details>

<details><summary><b>Horizon Robotics</b> (122)</summary>

- 📰 2026-12-19 [Horizon Robotics' Yu Kai: Overhyped Smart-Driving Compute Is Eroding Trust; Journey 7P to Launch in 2027](https://news.google.com/rss/articles/CBMidkFVX3lxTE91RjVrVlg3emN0M1NwR2dUbDRWTkZEdzRONlFPU08zQ0xNeXFmZmZXTWpkTUlzTGg1aGU1RVJ5TUI5NE4yWlBTd0hFRk5OMmhObko2emUyTFNTZGtjNHlkZERZRE90b1dsYjJNOWl6eUYwWDY4Z0E?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-19 [地平线余凯：智驾算力宣传透支信任，统一用8bit口径](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9kbFNrZHNpLXF0UnBPQWpERlpiSUUyYkFXYTNFSTlVYUk0SXVZVmVsbDZud3E3Y2dXUHAwMWJKbFJTc0lIMzFycWpGZkRKbWItWkdOaENydUJielU?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-19 [地平线星空与咖咖虾正式量产落地，全新风云T9L 全球首搭](https://news.google.com/rss/articles/CBMiUEFVX3lxTE1vX1Q0US00RmhxakYxb1dCMTI5SW00WXJpUFVUWFVKSlYxLW5UZjMtZUdqdGhLaHQxa3c3QVdDSGVIV0xnZlRDY2lUSTQtczcz?oc=5) <sub>盖世汽车</sub>
- 📰 2026-12-19 [面向L4级自动驾驶，地平线征程7P有哪些技术看点？](https://news.google.com/rss/articles/CBMiU0FVX3lxTFAxWWJPbVdYekczQ0liRHUzaURvQlRyNHFrUVNtdVp1NFFXNHVKa1pxMy1iUUJuVnJLeDlPZzBzWnZRTlhlRFlzV0FOOUx0S3NTSUxV?oc=5) <sub>电子工程专辑EE Times China</sub>
- 📰 2026-12-19 [余凯：咱们地平线有韧性，星空6P稳定供货](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBjMFJMYld2ckJkV1oyTkZ5ZkpCbUI0VjBOU0NwWlJuakVIZFpya2oyQVFxMXFYWDFvekprRUVQaGlkYkFpOWw2RkxkaXVGcmdGMHdFcEJVcnNqaHc?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (25)</summary>

- 📰 2026-12-18 [270kW单电机，配灯语大灯与激光雷达，AIVA ME7将盲订](https://news.google.com/rss/articles/CBMiW0FVX3lxTE14MXJkUFlMVjNHUUhHUHhRLWNaWS1hNkl5WE93VURMZG1pc2ZFOWVtQ3FkTElsVDVUNWM0RXlzRElaSzhuaDZOcFExVWVTM3UzbjVwWE9jOEFaLWM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-17 [赛力斯代工纯电SUV，4999mm宽体5座，配元戎启行智驾](https://news.google.com/rss/articles/CBMia0FVX3lxTFB2Q200V2JvOW9QeHdxbllSa1o5UWZSenFGUjNBWVlKd3J4dzhLZkNOMk1lSlBNc2piR3o0UUlGWV9TVWlqaHpYcnFSZU1ka3RuM25QQVVIclFnbFpma01sVmtrUS1IMzFyU0gw?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-17 [元戎闪耀国际AI顶会 携手港科大拿下nuReasong Challenge双项大奖](https://news.google.com/rss/articles/CBMiWEFVX3lxTE5SZzg1TW1HN3JhSF9JNkNkMzJrYm1FNFBPVnJhTm9JaDF5bkZneFprQ1FHNkJnRWFWWkt4VE5TQ3A2YTQ3b0JwV1JnNGZ2Vnc2dkhmb3BZM2I?oc=5) <sub>驱动之家</sub>
- 📰 2026-12-16 [瞄准YU7！赛豆ME7实拍，撞脸保时捷+571马力，配豆包屏+天际屏](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBIdl9VWUtlOV9ldHZKUzlUM0RPTzUyNzU2czUzQW43RTNDWVdZMWNsWnlUalowVFhxT05ySWRfVFhUSjZqa3ZHb244b1o0RXJ2NUlpRFlralBqOE0?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-16 [又一全新SUV将上市，问界M7同线生产，配豆包大模型，能走量吗？](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBZUkh2SnBDbkRQVzNMMWJsWVk5VE84dTRzU1BVVGJuLXZPUkhiZHFuWlkzTVRGODg1dVVxWE92dEdZdVVXSjREM1Z5dTdlZXpZVHlpLXhtOGd2MkU?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (20)</summary>

- 📰 2026-12-17 [Mobileye SuperVision — Hands-Off City Driving in Denver](https://news.google.com/rss/articles/CBMirAFBVV95cUxNZzRfRmtGX2xONFQycTl6MEh2SFoyZkJIT25HcEZJeHczMkRfQWFTYWpXbkMycmhjUUZ0YzVmYTdhRG5QZUxsemFxU2t2OWVOcWEybEpZUVZzQnN3a0l3MW9oM3EtUHQ2bjlsNmpVM3FvTjQ1c1NoR2hKOWt0YWJvMWxFd0JsZFNQMDQwZEFQaEhub2VlUGl4a3M0VW85OURhNVJNZjlFMUhfUFY3?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-17 [Musk: “Tesla Has Superhuman Vision.” A Robotaxi Crash in Round Rock Gives Tesla Bears an Opening](https://news.google.com/rss/articles/CBMiugFBVV95cUxPWElFcXljYU5MZF9ySXNFbUJ0RmEzZXB2UnVMWFhtU2ZJUm11cWU5cEc0S25nX015X3RCUlQzVnF5RFJjNFNrZFJ3Z2JuSU10c2d4VEhNTkNGdWJ0ZUVHY2N3VHhUa0ZRcTUzMkJOMFZyQ3AxRVdtVmF0ZFp0R2N5UndUQXlwNS1ZQWl0MU5QLUpwSDg0dF9xWmpCWktfZDR4Z25nekxhbzBtVzJlaGVwanQzbFJvcmhTQVE?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-17 [Nuro — 2026 Year in Review](https://news.google.com/rss/articles/CBMigAFBVV95cUxNMTBRVmFjd2EwS2ZZLWlwbXRnMG0tUk5leFU3XzRVbDlod3JoT3RVam9jYUFxMzMtM0dkMi1lcFltbGx6QnduWGdWU1VMWHFSWnFLYmp5eEVmLTZGWVJ4RHdBTGZSNmhKUEw5THAteFBiQXZYdks3d0xVRVNpMU9yNg?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-16 [Musk Thanks the EU, Which “Voted Overwhelmingly” to Approve FSD. Is Europe Worth $1 Billion a Year to Tesla?](https://news.google.com/rss/articles/CBMixwFBVV95cUxQQURjZml0WFVRc3pocE9BRExyX3pTeEpFbFVCNUQwbllSOVF3YUxtczBKQzVQaW1yWkdGYXZuSklmaEJJRDhYTEVVRmN6M3I3N3dGVjBnWnJFX0M5RjJ1RHJvQ3EwRzBjN3NFN0NabnNzOVBEQ0hoSFd5dlkwYmlhNzhFTzRjR3JzQjhGclFCWUR2bEZybGVUMnpQcTgtOWEyN0g1cFNPQ2lGRjJQcEc5ZmRkQmNzNklzOE9Pbm5pcTl0UjdYTFg4?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-16 [Qualcomm Completes Acquisition of Hungarian Autonomous Driving Software Firm aiMotive, Filling Virtual Validation Gap in Snapdragon Ride](https://news.google.com/rss/articles/CBMidkFVX3lxTFA5WjJoV2RBZTl5TGhvUVVkSHdjU0pSQlpwZkVnbUdPLVNrRzM0Rk42eUlDXzR4dkgxUlBMblJUWDM0TnlzZ3VMRGJaRHlGa0JxeHNEZlJuTmQyUXJUb0FuV0tCQnNTdnJvZ2l3ckk1Y1ZRMG90MUE?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>Aurora</b> (45)</summary>

- 📰 2026-12-18 [Kodiak launches driverless IKEA deliveries with a single truck](https://news.google.com/rss/articles/CBMigwFBVV95cUxNeUlIblZTdm40S0hsVEFTRjRBTnZSbW1HSXFlSkN3R2VPVHhRNTNQYVkwaERHQmtBenI1TWNKZ0d1R2l0b18xdElTcU1lOUxrY3hWZWFpV1VTM25NMmtKM2Vpb1VjU0owN0tnTGRieG05a0dOeEJmV2xNZDlwRU1naWpKOA?oc=5) <sub>The Rundown AI</sub>
- 📰 2026-12-18 [A law firm is investigating whether Aurora misl...](https://news.google.com/rss/articles/CBMiqwFBVV95cUxNa3M0N2VYX1Z0Y2xZa0MzeTBSS2EtLXVWVXB3RUk3ZlUzMzFfZmQwVmdjRFVkQ2c1cnI0RnBSTzVpcEcwN2VfRkFib2cwSlZJQWQzUUdpTnFiMjZXeklmdi1jSm5Hem53QnJpLThJRVBVLWR1QjVudm10SnlyZGZuV0J0dnNBMVpBV3RqRDJmdTRoTkp0aF9jak5IWWloUGRpMnNwU20tX2JBN2M?oc=5) <sub>Pluang</sub>
- 📰 2026-12-17 [Kodiak Runs Driverless IKEA Trucks: 219 Miles in Texas](https://news.google.com/rss/articles/CBMijwFBVV95cUxQVUUyWlhFLThSdFZ5WTlReWh4X042ZElKR0FtU2g0d1drb191MThxVXlTcHUwWHZkTEdfQXJ6VzZHWE1DZVJ0UW5DdFZsLWI3M2NBbHBLbHllYU8xQkxJaWtLUlJuSDV6UWlSMmZubkVWYWExX3NwQmFXT3NINWI0YV96ckh0ME0xNWhmbHkwQQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-17 [Waabi autonomous trucks delivering cement for Crusoe data center project](https://news.google.com/rss/articles/CBMitAFBVV95cUxQbU5xd1lIbk1RUVlmMG5SUXd6SEFhZmVtejFvRUVoYllBamtYZGRlS3NjdWlwMS1lVTFrcExXM2NNcnNZNjYxcFRBRERJWHdNNFl6bkdZUlNNY3RoWVZ2bThKMm9rWjBhcWhmUGFzb0oxZ0NwWTdlcVFnN3dzRXhnWnhyemd6Y1VZX19xMjNjcHFVU2wzNEFKbFlWbjE4MDduRlpaVEtTbHhBd3BxUmZta3FOMEE?oc=5) <sub>Trucking Dive</sub>
- 📰 2026-12-17 [Aurora Innovation Rises 8% Despite Shareholder Investigation Notice](https://news.google.com/rss/articles/CBMiggFBVV95cUxQSkd4b1dmRXVlc2JvRk9CVmpYY2pMTkE2MEp1d19EN2VYQXlpRFk1TlFtdWN2dXBCbWhVUG9Wb2FXNi1aOEtNZ1NKblFvTldXazVfTjlFZ1laMkxvRnJUbFdCeks5SlUtRC1peHZocGNpaFoxeEk0QTdJR25RQUdHZDZ3?oc=5) <sub>Timothy Sykes</sub>

</details>

<details><summary><b>Zoox</b> (97)</summary>

- 📰 2026-12-18 [Verne and Pony.ai Expand Driverless Robotaxi Fleet in Zagreb](https://news.google.com/rss/articles/CBMitAFBVV95cUxOZXFtUmJteXVnczNkYlBqNUJxQjFlMG42cjRwOE9LU0R3aktxU1UyYmFOc05OcFRHTXlWSEpnQ2U5dFVrWFBta29CODB2cVNCdzU2SnlqZzhRT3NnZFBlUGVoNkctMTNqMENoaWJwVkp3WGNGeTZCNFJJam5lLUNXR0lIRDlMMnlWdVVyM2tvRTRURklNOGpIZE8wV3pPMlc2X2NyVmp0Y3phbEpocVRIMW5BLUo?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [Tesla Seeks California’s Blessing to Test Driverless Cars](https://news.google.com/rss/articles/CBMic0FVX3lxTE9PUUZpLXpLMFJWaGpkcGZJX3l3NmxwZGRFUmp5QjByUHAwZk1JaEw5aG5KNW5KSGNYZUN6dkpja3AyMzhXVm41aEJXNlFfZVZNWTU5Ym9KWjZKZGRaaGk4Wk51TzJETFNmemE4eVNUVWw5dzg?oc=5) <sub>Claims Journal</sub>
- 📰 2026-12-18 [Tesla Finally Asks California to Let Its Robotaxis Drive With Nobody Behind the Wheel](https://news.google.com/rss/articles/CBMivgFBVV95cUxOSjRRNEZmd2tXYTJhaGc2SU5LZE9MT0w4c1c4N28tTURMRkY2Wlp4bmN2X2dUNkFTc0gwUXRtTXlaeWkxaE9oYzl6alE5WEZFWDQzQ25IR082X2NnajRfY3Q1M0xYYWhiXzJ0REpCTTdrdUFuLXgycHUzbnZoUlk5UmlqVFBVUXF0cEN3MjhyanluUUltY1Znc1BsNmsyMVF0dWcwR2d0U2dzLTZMMGNLLWJYOG5rX0pZVzlkaGt3?oc=5) <sub>The Auto Wire</sub>
- 📰 2026-12-17 [Nuro — 2026 Year in Review](https://news.google.com/rss/articles/CBMigAFBVV95cUxNMTBRVmFjd2EwS2ZZLWlwbXRnMG0tUk5leFU3XzRVbDlod3JoT3RVam9jYUFxMzMtM0dkMi1lcFltbGx6QnduWGdWU1VMWHFSWnFLYmp5eEVmLTZGWVJ4RHdBTGZSNmhKUEw5THAteFBiQXZYdks3d0xVRVNpMU9yNg?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-17 [Mobileye SuperVision — Hands-Off City Driving in Denver](https://news.google.com/rss/articles/CBMirAFBVV95cUxNZzRfRmtGX2xONFQycTl6MEh2SFoyZkJIT25HcEZJeHczMkRfQWFTYWpXbkMycmhjUUZ0YzVmYTdhRG5QZUxsemFxU2t2OWVOcWEybEpZUVZzQnN3a0l3MW9oM3EtUHQ2bjlsNmpVM3FvTjQ1c1NoR2hKOWt0YWJvMWxFd0JsZFNQMDQwZEFQaEhub2VlUGl4a3M0VW85OURhNVJNZjlFMUhfUFY3?oc=5) <sub>eletric-vehicles.com</sub>

</details>

<details><summary><b>Motional</b> (67)</summary>

- 📰 2026-12-18 [Verne and Pony.ai Expand Driverless Robotaxi Fleet in Zagreb](https://news.google.com/rss/articles/CBMitAFBVV95cUxOZXFtUmJteXVnczNkYlBqNUJxQjFlMG42cjRwOE9LU0R3aktxU1UyYmFOc05OcFRHTXlWSEpnQ2U5dFVrWFBta29CODB2cVNCdzU2SnlqZzhRT3NnZFBlUGVoNkctMTNqMENoaWJwVkp3WGNGeTZCNFJJam5lLUNXR0lIRDlMMnlWdVVyM2tvRTRURklNOGpIZE8wV3pPMlc2X2NyVmp0Y3phbEpocVRIMW5BLUo?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-18 [Xiaomi SU7, YU7 and SkyNomad — Extreme Cold Range Test at -35°C](https://news.google.com/rss/articles/CBMisAFBVV95cUxQMko4a2FmQ2M4azVwaEhwbFRTVzJzZHVsV3ZRdHhFcHQ1Q2ZnMXJKV2ZqTE81VjdfUVRTTXZJa01PMVZ6d1BEY0JGMEpGbncxTmdyNjFhRlNEeWVFTUxNZHdYb2tNZXVKQU03OEprN1FqaWpPQ3BTQnpud1drNDlwOHVQT3RsRHhyY0dZVldVcDdaeFNOVDBiQXI4TmszUThtSWZ6amNFOWJQN2xZTkRGZA?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-17 [Nuro — 2026 Year in Review](https://news.google.com/rss/articles/CBMigAFBVV95cUxNMTBRVmFjd2EwS2ZZLWlwbXRnMG0tUk5leFU3XzRVbDlod3JoT3RVam9jYUFxMzMtM0dkMi1lcFltbGx6QnduWGdWU1VMWHFSWnFLYmp5eEVmLTZGWVJ4RHdBTGZSNmhKUEw5THAteFBiQXZYdks3d0xVRVNpMU9yNg?oc=5) <sub>eletric-vehicles.com</sub>
- 📰 2026-12-17 [Hyundai Lands $1.3 Billion Loan to Buy 20,000 GPUs for Self-Driving AI](https://news.google.com/rss/articles/CBMiqgFBVV95cUxQOU1oN0ZGd09KT1ZpMFc4U2Rja1VWZktWci1wVkZkSG1CR3RTcFQ3MXRoUG5RLXZxUm54SEhLck11LUwyUnpkYWMtcGZRSUZkeU5wQnJYb045STJ2YTZWN1dHTUZfRnhKTmZtWlF4MElYU0x0YzFlcTZrc3hsR1BRZkdkUlp6dWM3MnV4Yzl3VkFKVzUtR2ZDVkpKSGpyTXFsSGUtMTVPSU5GQQ?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-17 [Rivian Holiday Mode 2026](https://news.google.com/rss/articles/CBMigwFBVV95cUxQNzZIZDN1ZDVlNkZMcldoLXQ2ZG5LcVgxZmViblhOaTc3Q3ZJbEdjRVhmWWtCZ3BHUUJDajlKdF9QcGUzNk1XMFowRFVHNmx2TEpDUWhSZUtFSnNjU29rR3dLVU1YdVhqbjBMcThxUnZGV0ZtcHg3TnkxVmc5M2t5MmVRSQ?oc=5) <sub>eletric-vehicles.com</sub>

</details>

<details><summary><b>comma.ai</b> (23)</summary>

- 📝 2026-12-15 [openpilot 1.0](https://blog.comma.ai/1.0release/) <sub>official blog</sub>
- 📝 2026-12-15 [openpilot 1.0: Model Card](https://blog.comma.ai/1.0release-model-card/) <sub>official blog</sub>
- 📰 2026-12-18 [Founders Fund’s Delian Asparouhov says 2027 will be the year AI leaves software for the factory floor](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9kM1phT2w2WTIxZ1I1dk02dFgyc0ZNcVE3SzVYQ2l2bnFqckxNRnVhOXloNjc2YnhHYWpuR3ExemxYMEdtSl9RUDB2X1F5YllfMFlSd0ZiWTBLejg?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-17 [Embodied-SafeWorld tests 23 robot AI models on 21,600 hazard tasks](https://news.google.com/rss/articles/CBMijwFBVV95cUxNNF96Rks1WTVkdk1lVXZKaVRfMG1PT2VrRFIwUER0MEJRRHpwaVpHblotVXl0V1VHRXZrcG1ZbHdUSW1lTldVWGlTbnJLVkpQTVN2alZXZnkwYk1DWkExVkdZMXYyRWxMUTdkWTNTeTJoWGMyUXRxdVpMNXVSYUEybXhZeWtEVVduUlc0MnhrVQ?oc=5) <sub>MLQ.ai</sub>
- 📰 2026-12-17 [openpilot 1.0 Unifies Driving Model](https://news.google.com/rss/articles/CBMieEFVX3lxTE0xSnloVktaQWlid25MX2JnTDRTNUJaNUxGSDJxdUtodEhscGdQOVVIRWMxNV9tR3YyM3VmTXhWTjJreXpLTW9TLWNXRDZuX2RQVkRQMC1XX3hrczVSVUU2SDZ1OGpRSXZmd2NRVUpGYlVHT3FPTzNIMg?oc=5) <sub>App Developer Magazine</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
