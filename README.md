# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-13 · 1,370 papers tracked · 46 curated.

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
- [Perception: BEV, Occupancy, 3D Detection, Mapping](#perception-bev-occupancy-3d-detection-mapping) (7)
- [Motion Prediction & Behavior Modeling](#motion-prediction--behavior-modeling) (1)
- [Safety, Robustness & Evaluation](#safety-robustness--evaluation) (1)
- [Industry Tracker](#-industry-tracker)

## VLA / VLM for Driving

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Teaching Vision-Language-Action Models What to See and Where to Look](https://arxiv.org/abs/2607.01658)<br><sub>Yuguang Yang, Canyu Chen, Zhewen Tan et al.</sub> | ECCV 2026<br>2026-07<br>📑 5 | [⭐ 38](https://github.com/ShivaTeam/DriveTeach-VLA) | Vision-Language-Action (VLA) models have emerged as a promising paradigm for end-to-end autonomous driving |
| [SafeDriveVLA: Navigation-Conditioned World Model Dreaming for Conflict-Aware End-to-End Autonomous Driving](https://arxiv.org/abs/2610.20609)<br><sub>Shaoyuan Xie, Zihan Zhang, Jingxuan Wang et al.</sub> | CoRL 2026<br>2026-10<br>📑 3 | [⭐ 38](https://github.com/ASGuard-UCI/safedrive-vla) | Vision-Language-Action (VLA) models are gaining attention in autonomous driving, inheriting commonsense priors from large language models (LLMs) and widening the navigation interface from a fixed command set to free-form… |
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 52](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 1 | [⭐ 5](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA](https://arxiv.org/abs/2612.04922)<br><sub>Canyu Chen, Yuguang Yang, Jianing Pang et al.</sub> | NeurIPS 2026<br>2026-12 | [⭐ 2](https://github.com/Mashiroln/Coarse2Refine) | Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 4 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 50 | [⭐ 590](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 13 | [⭐ 457](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 487](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 7 | [⭐ 33](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
| [FrozenDrive: Zero-Shot Text-Guided Driving Scene Generation and Data Augmentation with Parameter-Free Frozen Diffusion Model](https://arxiv.org/abs/2606.20110)<br><sub>Yuhwan Jeong, Hyeonseong Kim, Daehyun We et al.</sub> | ECCV 2026<br>2026-06<br>📑 2 | [⭐ 10](https://github.com/daehyunwe/FrozenDrive) | Synthetic data for autonomous driving is surging, powered by diffusion models that promise scalable scene generation |
| [MESSENGER: Memory-Enhanced Sequential Scene Flow Estimation via Autoregressive Next-Frame Forecasting](https://arxiv.org/abs/2610.10759)<br><sub>Jiuming Liu, Jianing Li, Mengmeng Liu et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 0](https://github.com/liujiuming123/Messenger) | Scene flow can capture low-level 3D motion displacements in dynamic scenarios |
| [ASTAD: Asymmetric Style Transfer for Synthetic-to-Real Adaptation in Autonomous Driving](https://arxiv.org/abs/2606.29286)<br><sub>Dingyi Yao, Xinqi Zhang, Lihui Peng et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 2](https://github.com/Dingyi-Yao/ASTAD) | Synthetic data mitigates the data scarcity problem in autonomous driving perception |

## End-to-End Driving & Planning

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [UNIVERSE: Unified Video Action Models for Autonomous Driving with Flexible Mask-Modulated Modality Generation](https://arxiv.org/abs/2607.05133)<br><sub>Mengmeng Liu, Diankun Zhang, Jiuming Liu et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 21 | [⭐ 6](https://github.com/xiaomi-mlab/UNIVERSE) | World Action Models (WAMs) can improve action generalization in autonomous driving by learning scene dynamics through dense future-video supervision |
| [MOJITO: Modal Joint Learning for Unified End-to-End Autonomous Driving](https://arxiv.org/abs/2607.23511)<br><sub>Zhijing Cheng, Xuancheng Zhang, Donglin Di et al.</sub> | ECCV 2026<br>2026-07 | [⭐ 32](https://github.com/mumucc01/MOJITO) | End-to-end autonomous driving systems commonly follow a cascaded two-stage pipeline where a perception stage compresses multi-modal sensor inputs into a compact context and a downstream planner predicts trajectories cond… |
| [DreamStream: Towards Policy-Oriented Generative Simulation for End-to-End Driving](https://arxiv.org/abs/2609.26792)<br><sub>Ziyang Leng, Sicheng Mo, Seth Z. Zhao et al.</sub> | CoRL 2026<br>2026-09<br>📑 3 | [⭐ 18](https://github.com/VAIL-UCLA/DreamStream) | Faithfully evaluating end-to-end driving policies in simulation requires observations that are not merely photo-realistic, but preserve the scene features a policy relies on to make decisions |
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 9](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 33](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 40 | [⭐ 220](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 15 | [⭐ 155](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting](https://arxiv.org/abs/2608.22449)<br><sub>Wen Wang, Ruibing Hou, Hong Chang et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 3](https://github.com/wangwen-banban/EMPIRE) | Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [SUV: Future Scene Understanding as Video Generation for End-to-End Driving](https://arxiv.org/abs/2608.03084)<br><sub>Yibo Yuan, Jiacheng Fu, Jiangtong Zhu et al.</sub> | arXiv<br>2026-08<br>📑 15 | [⭐ 34](https://github.com/ASH-2046/SUV) | End-to-end driving requires a coherent understanding of future scenes, yet existing methods model these scenes using task-specific heads and output formats, with limited scalability |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 2 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 17 | [⭐ 92](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 8 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
| [OSWAM: An Effective World Action Model with One-Step Action Generation](https://arxiv.org/abs/2610.35850)<br><sub>Guowen Zhang, Liyi Chen, Xu Hu et al.</sub> | arXiv<br>2026-10<br>📑 6 | [⭐ 27](https://github.com/PolyU-VCLab/OSWAM) | Direct-policy World Action Models (WAM) have demonstrated the benefits of decoupling action generation from explicit future visual prediction for efficient inference in autonomous driving and embodied control |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 246](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

## 3DGS / NeRF Reconstruction & Sensor Sim

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [MCSplat: Multi-View Photometric and Geometric Consistent Feed-Forward Gaussian Splatting for Driving Scenes](https://arxiv.org/abs/2610.25345)<br><sub>Yifei Wang, Wei Tian, Wenhua Bao et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 2 | [⭐ 17](https://github.com/yfwang0824/MCSplat) | Driving-scene reconstruction via feed-forward Gaussian splatting from sparse multi-view images remains challenging due to two factors |
| [Pocket-SLAM: Rendering-Area-Aware Pruning for Memory-Efficient 3DGS-SLAM](https://arxiv.org/abs/2606.24796)<br><sub>Leshu Li, Jie Peng, Yang Zhao</sub> | ICRA<br>2026-06 | [⭐ 16](https://github.com/UMN-ZhaoLab/Pocket-SLAM) | 3D Gaussian Splatting (3DGS) has garnered significant attention in Simultaneous Localization and Mapping (SLAM) due to its advances in capturing fine-grained geometry features and synthesizing novel views |
| [NIDAR: NIR-Guided Intrinsic Decomposition for Scalable Scene-Agnostic LiDAR Intensity Reconstruction](https://arxiv.org/abs/2609.36878)<br><sub>Junjie Zhang, Jie Yin, Kefei Qian et al.</sub> | IROS 2026<br>2026-09 | [⭐ 25](https://github.com/Zjj587/NIDAR) | LiDAR return intensity provides complementary surface-response cues for robotic perception and state estimation, yet many simulation pipelines omit it or reproduce it using reconstruction methods that require real intens… |
| [MM-TRELLIS: Point-Cloud Guided Multi-Modal 3D Vehicle Generation in Autonomous Driving](https://arxiv.org/abs/2606.24301)<br><sub>Hongli Xiao, Youjian Zhang, Yucai Bai et al.</sub> | ICRA 2026<br>2026-06 | [⭐ 11](https://github.com/HongliXiao/MM-TRELLIS) | Recovering realistic 3D vehicle models from autonomous driving scenes is crucial for synthesizing training data and building simulation environment |

## Perception: BEV, Occupancy, 3D Detection, Mapping

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Horizon3D: Sparse Radar-Camera Fusion for Long-Range 3D Perception in Autonomous Driving](https://arxiv.org/abs/2606.31096)<br><sub>Geonho Bang, Geunju Baek, Dongyoung Lee et al.</sub> | ECCV 2026<br>2026-06<br>📑 3 | [⭐ 26](https://github.com/geonhobang/Horizon3D) | Long-range 3D object detection is critical for safe autonomous driving at highway speeds, yet existing radar-camera fusion methods remain limited at extended ranges |
| [DRS-VPT: Directly Relocalizing in a Scan with Vision Point Transformers](https://arxiv.org/abs/2609.12557)<br><sub>Lanke Frank Tarimo Fu, Maurice Fallon</sub> | ECCV 2026<br>2026-09 | [⭐ 35](https://github.com/ori-drs/drs-vpt) | We present DRS-VPT, a feed-forward transformer architecture for foundational image-to-scan registration |
| [PointLAM: Local Attentive Mamba for Efficient Point-based 3D Object Detection](https://arxiv.org/abs/2609.21780)<br><sub>Xuanming Shang, Weijia Zhang, Chao Ma</sub> | ECCV 2026<br>2026-09 | [⭐ 6](https://github.com/XuanmingShang/PointLAM) | 3D object detection from LiDAR point clouds faces a fundamental dilemma: voxel-based methods achieve efficiency at the cost of geometric quantization, while point-based methods preserve fidelity but suffer from prohibiti… |
| [PriorMaskMap: Robust Online Vectorized Map Construction with Biased Priors](https://arxiv.org/abs/2610.39283)<br><sub>Haoming Xu, Wei Li, Yu Hu</sub> | ECCV 2026<br>2026-10 | [⭐ 2](https://github.com/healenrens/PriorMaskMap) | Online vectorized map construction provides autonomous vehicles with essential, real-time semantic and geometric scene understanding |
| [LExUS: LiDAR Outlier Exposure for 3D Unknown Segmentation in Autonomous Driving](https://arxiv.org/abs/2612.07716)<br><sub>Alessandro Marinai, Shyam Nandan Rai, Carlo Masone et al.</sub> | RA-L 2026<br>2026-12 | [⭐ 4](https://github.com/vandal-lab/LExUS) | LiDAR panoptic segmentation for driving scenes is challenged by the presence of instances of unknown classes |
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

<details><summary><b>Waymo</b> (218)</summary>

- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-13 [U.S. Waymo Has an Overwhelming Driving-Data Edge; China's Pony Has Far Greater Price Competitiveness](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9WVFoyWXpFSDBnWEJPVVNsMmJvcExLcVBxMXB1SHFJMFNrOHYwalVvUG1JY19XX0VMbC1OZTRiZGJzNnZLd19QVU1qbTY4MjZNNzhJ?oc=5) <sub>매일경제</sub>
- 📰 2026-12-13 ['China’s Waymo' Has Around 3,000 Robotaxis ... Roaming Guangzhou’s Streets and Alleys](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9ucG9oZ19SSXVBcW1qYXdicERFNmg3N2RKUUpRckV0cWhUQk1yZDM5bUxyUWlJTUNEN1owQTg1eGZqNmk1cENWRHh5ZXpyX3N5Z3Jv?oc=5) <sub>매일경제</sub>
- 📰 2026-12-12 [Nobody Can Agree On What A Robotaxi Should Look Like](https://news.google.com/rss/articles/CBMidkFVX3lxTFBWNzI0bDJYOHo0d2w2OW5TZXFXTDJTcHZnQm9UazN0QUZDTlk1aEVfN21sN2lDWU55ajdlelZPSk1oc2JULWtWUk1JQ0FFcDR4bVBTN1Q1al9mWEFndmFjTG5uRnFMUDFCdkJzNzhHVlE4b3ZZWFE?oc=5) <sub>InsideEVs</sub>

</details>

<details><summary><b>Tesla</b> (350)</summary>

- 📰 2026-12-13 [Tesla Robotaxi & Optimus: $25K Bet After SpaceX Deal](https://news.google.com/rss/articles/CBMipAFBVV95cUxPSmtwOURGSWx6UTUzQjRJRGxVMUt4OW1FdHEzS2s2MDVpZnBULVBPTG1Kb3QxcUFrZFE4TWQzQl9EWU1vMTZkMVBkV3V2Mk5yV1B2RDk3eXlYbzBzRGh2N2ZTOWRvTElBTzBmLUJBMXZrSkZYN2FvTmNaLTZBQ0d2ZGhCb0ZzVXZ1UHN5SlhDT0pDY1FTNWFrRE9iRTlZM3E2VlFGYw?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-13 [Rivian’s Claude Push, Tesla’s FSD Vote and More: This Week in Mobility](https://news.google.com/rss/articles/CBMijAFBVV95cUxQaWFHSnlQM2NPR24wTU1VWkRGbEIzbTdSOVRfSmZvZ1h1VWxPX3EwTmZfQ2tDTmFaWmNQRktTMHFfVU5hZWJsOXp1RVZRX0dfSHdydklwaG5KWjdwU0wtRDNTeG56eTVwV2RIUjBiVU1Cc04yVkVkbVBaR3JHckJzdVkycEFMMjNkemF3dg?oc=5) <sub>Benzinga</sub>
- 📰 2026-12-13 [Tesla (TSLA) launches Cybercab robotaxi in Miami with a $5 flat fare and a 300-car fleet](https://news.google.com/rss/articles/CBMiwwFBVV95cUxObUxleERHZW9OQUgyRFhGREFNeGhGZS1tR1pwT1k0VFJZUEV5dTRWQ1hrU04zTTlHbUpaZm8yOWI5RTYycUhSRTc3TkZaUXlqbjVRWFQ4azlCWHN4QTA0LTB5NlJIUENOdHpfM1d6ZENrUWctZm53Y09sM2tDUS1uaFpsQ3YyallqUUlGOHRRTjNLQ3RuZkUtWlhCVDJTa3ZIb2VGMHd3c3JrZkNtSWZwZThCckJ3QUdZM2pRNXg3U2dxTFk?oc=5) <sub>Tesla Oracle</sub>
- 📰 2026-12-13 [Tesla's 'Cybercab' robotaxi is here, and yet still so far away](https://news.google.com/rss/articles/CBMiYkFVX3lxTE52UmhVdkhuZHZzeUdxUGZGUWU5Ykhvay16a0liU3ZDYVRkUkNGbjlfYjYzRDUzUTFTUTM2eWJvaHNXNmM1MHRneWs5cHZvUzZYcEQzb0VRUDN5LTA0OUxsRkln?oc=5) <sub>Mashable</sub>
- 📰 2026-12-13 [Korea Presses Tesla on FSD: 183,407 China-Made Cars Wait](https://news.google.com/rss/articles/CBMimwFBVV95cUxNcFdVR1JfOE5qaHdJaUdRTHRnd2VRNFU4dk9ubzdnX09WRFQ3WHEtV1VIVzRNMkhKaEN0bUhqSmY3T2ZiVzJPRkMtZXhuRXMydHhwaFI0LU9IMjlkVGdralI2RXc5TUhXTXhLUGlnc19JTXdBbXZZYlRUaWxMbzNnNUp2NzNrV0hwZEhrYWJqSVJEWEwzVnF6LTZKMA?oc=5) <sub>shattered.io</sub>

</details>

<details><summary><b>NVIDIA</b> (233)</summary>

- 💻 2026-12-09 [NVIDIA/halos-safe — NVIDIA Halos SAFE is a safety evaluation framework that accelerates autonomous vehicle validation with simulation-based NCAP, DCAS, and SOTIF test suites.](https://github.com/NVIDIA/halos-safe) <sub>GitHub</sub>
- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 📰 2026-12-13 [Open-Source Nouveau Driver Seeing NVIDIA GV11B Support With Linux 7.5](https://news.google.com/rss/articles/CBMiY0FVX3lxTFB3M0Vva2lnbkt2M0VOZk9RMF9EUXhXTTUwLXYxVUk0Z09USDVTSWJNRnVYdUFJWl84RVE3azVrYVUyY2tUNUJidkhzU2Z4bnRMRm9NWmJzODQ5aGVQeHdzM2hBbw?oc=5) <sub>Phoronix</sub>
- 📰 2026-12-13 [Lynk & Co 900L seven-seat PHEV SUV hits market, starting at 309,800 yuan](https://news.google.com/rss/articles/CBMixwFBVV95cUxNdWF4cVVIOXo4OVRJU1VPNFNtV2pfVXoxQmVlS2JpbWNwTnBwekVtTWlXS2Iyak5tb2JwU3hwd1o1U0JidHBRelhmOHVzMDZ1U3BhT1JZcDFIRktUZlM0WmtPczgtaGxHd3pKUUJOYmd3MDE1cTU2cTU1UXNqY2pfR1kxcE5tbEN4ZkVkTzY0MGlUUTFFbzZ0QlZwOEdKelBuMnhhZXlwY1kzUDlfV1BBSjdEWVlGejVOTEROUzBjT1J0T3d5QVB3?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-13 [Volkswagen weighs CNG entry in India, keeps EVs on longer-term roadmap](https://news.google.com/rss/articles/CBMi3AFBVV95cUxNMmY4ckpKbVV4dUJTNUhBeWtkVVBFUjR6Ri03MXp1OVpycDVwbWUxdHljMUNSY2tWZm9zOUxFcmR0Wmw5Z00tb1JHb3Zad1d5RzhvZ3lPNl9VbU50VktQOEk2b0ZER3NSRXVnNmZCeDN0QnNJYm00SEVtTFpsaG9TSWoyQVpXRGVDVzBXY1RGN1VPem0wS3BwVHljMVEzaGNhSDRhNXBUMU5IUHUzaVdWX1QySUhwRjh1Q2hwRzB0UHhvMEpWc2RJV0ROUnJFQ2VOMHdIN3JLQl91V1R30gHiAUFVX3lxTE5IUXFYeW9xUXpiYnJZY0hfN0ZSMHZLdVFWTGl1bklvRnFuWlZZSVhaVmk3MzZEUk5wVk5KQ2MxX0ZzLVMxNUtvTE16SWpDVUxMbm5xTl9fenJuQ3g1UktYV0FBRF8waFQ5cDVJWlRxQ1FEMkxEeTFYZy16SmR6Z3Q5dllUQXhEMVlfcXhQUEhBT2p6S0FBcWlSVGt6ckZPRzA5OEtYY3NUdUVkaXl6X0JDM3RRMFNWNU15YlFmNWEtSmRsdVNabWxKbzlKcWd1S2l6a2psSWN6SDI0SHhqbXp2T1E?oc=5) <sub>ET Auto</sub>

</details>

<details><summary><b>Wayve</b> (32)</summary>

- 📰 2026-12-12 [Wayve and Valeo Build the L2++ Stack OEMs Can’t Ignore](https://news.google.com/rss/articles/CBMijwFBVV95cUxQUDRrd185OFNTeHRGa1dxVUliWjdGZXl2UnA4YzB2bzJHV09UNVlUNEpGMVBBSDhKUFpYVXU3bVZsbGc2VU5OYW9XNEpSbGJTeFc2T1NrYXZpZzJITFhYZTNFUnZtUTl0ZzlHeFNBQUMtZHVfVVRtUDRiNDFNaGtlME1KTFVpWGJKQjRQNVhrbw?oc=5) <sub>The Futurum Group</sub>
- 📰 2026-12-11 [Uber Faces Downgrade as Robotaxi Competition Grows](https://news.google.com/rss/articles/CBMirwFBVV95cUxPSmlRVk5uYlhrbFNyWXY0M3ZGWGNTRXdsTW4yWDZZeHFIWjJJa2I2dU4zVHFSN3RST09aOEJ2OHNRekJyUU9fR3RfbnQ1dlBXbWVRYUNQMzBLaVRia3BUTFVlai15cFZsdTAyQVBlSzJDc3JMSlFiSDBhN0hKdktmUFNia0tPeHlIdE9iU1hQWXo3eklYV0U4bHQyMEF3d3B2WDhLeXZGQmt3UHUxWTRN?oc=5) <sub>TradingView</sub>
- 📰 2026-12-11 [Valeo and Wayve Partner on Mass-Production AI Driver Assistance Combining Driving and Parking](https://news.google.com/rss/articles/CBMidkFVX3lxTE83Y0lveHRRLVhHV2EyVWVnVjVJN0V5QnhLMzJfci1iM2g1R0otd25VblZDUTI1bFdvckZXMEtWbEdjT3ZocVJXSGZhZVBsX2ExaWpMWlJncnhHWHQxOENPc2poNFU1OXIzbVdOWlFQNHJYZjdxNXc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-10 [Deep tech investment surges as UK startups attract $33.2BN in VC funding in 2026](https://news.google.com/rss/articles/CBMirwFBVV95cUxNSUFzbkFKOGx1U2hwdVlZWmxlWHZ0R3FSZ1k0MEc5Uy1SbTNRdHVmcHRBRzZQcWRKQzZrZVZwblNwdjdqZzB4T1hQeVpHM3NueFJVaHNhWGdoSVozTmtSWGtzV05RWG9WUkcwUHdqcmEwZXVVdGx6MU9KalVVRnlwa0FDNWhFcEt0TjlZSzJzWDFBczRRMUV1SnJvY1ZrQ3F4LXJpcTR2cjRONUptYWhN?oc=5) <sub>Startups Magazine</sub>
- 📰 2026-12-10 [Valeo and Wayve Partner to Deliver Production-Ready Point-to-Point Driver Assistance & Parking Software to OEMs](https://news.google.com/rss/articles/CBMi0AFBVV95cUxQM1c2OVpTREhGZVh3OTJfa09VcE1tb1Y4TWFDbi1rRmxOWFZoVjVXd2xoNDRtRlBBWjJfT19lY3U3Umt3NklBZXhYNHRkdzZhd1pIZlhFZXNwNlp3TW1KTWIzZjB5NXJCMzF3NkhEbUxRT3FIUk5DVnVqOFYxNFFvM2ZpQlZuM0N0RTQ0NmpGbmNzNTJIbmQ4eVRQVlA1eVBBd1hXM24tbVdRR3FjM2EwRDFBbURxcVV0Rzljai12bkY4RGt5d0xqSjB6Y0M2ODlq?oc=5) <sub>Valeo</sub>

</details>

<details><summary><b>Momenta</b> (187)</summary>

- 📰 2026-12-13 [凯迪拉克XT5 PHEV值得买吗？3个维度说清谁该闭眼选+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE5ZdGxDd3RPY0lfRVdIRnJuXzJpOVBNaGtmcGxndXk4QVllZnQ1ODY2czlQYnVUMlB1bllvcGNWd1FFZEZzeFg3blZjTnpESXN2dGNDMDFfbFpwWHVORHJaNml0eU1uRFhHakZCSVB3X01oQQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-13 [昊铂S600仅17.99万起，标配激光雷达+空悬值得买吗？3个维度说清+FAQ](https://news.google.com/rss/articles/CBMidEFVX3lxTE40TVN6dlViTWhUU3hUZjlFaktIQXBMNjk1WUlQTC1RM0VtNW5mclJvSnNpNWhrZTdhUjRXWEh1NGw3NmJXTEhROU9PRXR2akJNSk81SUYzTE5jcXdjdlRCY2VGVnctdTFrNUZTYUMzZTRvb2ly?oc=5) <sub>新浪汽车</sub>
- 📰 2026-12-13 [家越07评测值得买吗？3个维度说清+FAQ\|试驾评测\|suv评测\|新能源\|荣威\|上汽集团(荣威)_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTE51dUdzTXg0NDJibDVjMHMzSWh2dS1RVGg2MTBqMEhCMTRGUlV4Y2M3R21YdWhnaXFnRG5PajZBaTFkX1NDZ0czeXEzNjFqcDJtMDFqZ2dIdUJVLWs5RGtZ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-13 [智己LS9三激光版预售价33.98万值不值？3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE8xNkhFa1JIcElSOUV0dnRIcDRMRUlsR1llMXdIRF9HRkRNNzl6enRISXkyUkgzVzNPdTVMQ0xZZDFySUhxaXVxYkpud21taXFYZDZySFhIdWpYblFFdHRn?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-13 [12万、15万、17万：三台刚上市的大五座，钱差在哪](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9Qa0M1d09CYWZhMmZYVEc5cVFRaHV2U1VqR2dVbjBsQXV6NUlEY004SmQ0OEN0cFRBX0ZqNHZaYk9Wa3FRSnhNUmNFMjNVdXMtUkdGSlBMUTVVVFU?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>XPeng</b> (347)</summary>

- 📰 2026-12-13 [Tesla's driverless Cybercab hits Miami streets](https://news.google.com/rss/articles/CBMiiwFBVV95cUxObzJuQnVGRXlZQV9KcDQ0NndHS25oUmRDNnM4Qy1zYkhucFhnbmdZLXFua3BiLUE4Y0xTUFFIMDllNHg2WlBoZXJLNFZXWmlNOHFCTDAtMGcyQ045OTVWb2JMMGhJMWpRemtWcDdPUkFTTHJTYTlHV2ZIeUl2VzYzbXNYOUpJcHBnaHQ4?oc=5) <sub>ArenaEV</sub>
- 📰 2026-12-13 [Did XPeng's 56% Drop Catch You Out? What Investors Missed](https://news.google.com/rss/articles/CBMiuwFBVV95cUxNQUt5UGZBV2Vvb1QwbGZZYlp0eVo5WEM2aEVfQi1tZVNGdm10OGRHWGVJRXNWcU5EdkJBY2JaOVhoSmgtb19tdk5PN2lFdV9YdFRWVDd0WVFjSm9oWk5KLXJxa2ZZTU5yV3pxNVVZREpHU1VPRDlZa0lIclZmV2E3SkZvM0dMWHNhT2pOV1JZaE4yaGNLekxuNExOaUdxUVBnUjRzcGFESlpOalZJUmUzUnp2anM1c0lwdy1N?oc=5) <sub>Simply Wall St</sub>
- 📰 2026-12-13 [15万预算全家出行，4款大五座SUV谁把空间和智驾做透了？小鹏MONA L05对比零跑C11深蓝S07海狮06+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9qTFJvMHhERGY4YkxvV19nMDlwcnhGbU8ySHA0bkROMVo2VGUtMkswVEFrOHBnTHV2WVdUNWJQTHpKSElsQTNrTGh4eDJiOFVBSzFYSlRLeUhOdDRWQlVv?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-13 [三款2026新大五座SUV横评：13.98万起的小鹏MONA L05，座椅、智驾、空间到底什么水平](https://news.google.com/rss/articles/CBMiX0FVX3lxTE15TTNtWnZ2YXk2QmoyTC1uZTlWOGtIYi1OLW1pYTBsYkhnLXhCRXY4VURjVTZoOVpfSlBPdzFlZ1YtZlAwZnQyX2pDOTJNYlhEaHZHbW52SW8wWDI5cWhZ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-13 [全家出行不将就：小鹏MONA L05对比2款15万级大五座SUV，空间续航智驾谁更均衡+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBXVmx1Q2lXZ01jdlV3UWtXRzY3T09tN29UQVhpbjgyZ2xYeWlhRk5DTVBxVWV0QTU0akU2eTdScEtzbzVjVzRxZkV4TVZuVFQzNWsxZTk1T25Tdkw2b2NV?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Li Auto</b> (182)</summary>

- 📰 2026-12-13 [Li Auto L8 Livis moves German car reviewer to tears in Cologne](https://news.google.com/rss/articles/CBMilAFBVV95cUxOdFhKOTd6MEkwQTUwMlIwN1RJOHI0eTh1ajNTMHNnWk10MjR3LWo1cy1kSElldFVud0RoNUNid0lwYWo5LTFPb0tFN2swblhmT0x5ZGR5ckE0cG0zaWMzWThTRHB0TVRsMWllMzdBWmJWcV8tUmxJLVJfWjZnZUJPakRJMW5qcTZXTE91ZXhDdDB2RUFC?oc=5) <sub>Pasquale Pillitteri</sub>
- 📰 2026-12-13 [Li Auto builds SUVs whose petrol engine never turns the wheels. Here's every model it sells, from USD 37,300](https://news.google.com/rss/articles/CBMic0FVX3lxTE1mNHRBSndqX0JnVXhrUGNRdU1wcHUtWVNBcTFxWEpZZUlJSEFXcTNPTDNBamNpeEhrSXNHQ3JOMWpFX0VTSlBqVl9NQ090REJ1aWlkaTc1bi13Wmk1aE5acWtXV2hMUDg0dmgwMUhyNVJySVU?oc=5) <sub>Techish Kenya</sub>
- 📰 2026-12-13 [【视频】同样30多万，宝马X5 VS 理想L9！#宝马x5#理想l9#精品二手车#汇海](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5rc1hRdUFYQ1FYODJHUXROUm1Cei1vOVV0d3M4RDhBTmdFX0E4ZS1zZjhidUxoOEg3OEF2RTBZZWVlWVZfaEJWWTVxeGF0Rm0yNVA3YzZkLWQyUzA?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-13 [理想MEGA 2025新款值得买吗？55.98万Home版3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBVNUltUGkyMVdUWEZJWGxKMGFMaGJYY0laNXBvR0I2YWZZS2tKYWh4ZUh3OVV3X0JiQVpJRGtIa3pIeXpGTzZ3dGJNakVjX09Ra1EyUHBVN2haVDQyRGdn?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-13 [理想L8试驾视频真实感受：五座版爽到不想下车？3个维度说清值不值+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1LVGtJT1N6bjJtVV9EdGFwTWFiS3dWdlpDT0lxYlM4bVl2VXVCNFg1M2VVWE5kNi0zS2YwUjAtZ2pGQy1CakxZTDcyTG80Nm5DSmJ4M3BQTy1MTEluY3JJ?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>NIO</b> (244)</summary>

- 📰 2026-12-13 [40万以上智能配置高的车怎么挑？盯住3个硬指标，4款热门车实测说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE56cGVZQkRyaDBBcmVJWnZ2b2hneDl6NTRYMDdKVGJqalN4NmtLME4zN2t1WnN0MUdobUVmN2FLOU1JcDBwMGVoQjRfZGY0OVNpN045RXRLMmxVUnZCWmpr?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-13 [【视频】一台40万级纯电SUV，凭什么卖出17万台？](https://news.google.com/rss/articles/CBMia0FVX3lxTE82SVc4b1Zza2RYdXNnUVRpTzd0T3BCWkJUVl9QZ0EydU5WNEZZX1MzcGRkeEIwYURuT3lWUVZNM0c4R3pLbGdJdFcyeWlFTlJnMjBSN3czcjcxVVZuUHE5SS1Td2pIMDYxZEZN?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-12 [【视频】2019年蔚来ES6,交车成功，性价比高就是卖得快！](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBhOVJSUVNhY2lrUTZGUmpOY1RVS2JwMEtDNDZHSnpHMUlHbEpnYkVkY2NXSFB3V3E4V3BROXFhT3QtQ0ZFTTR3SktsLTdyeENqNGM4aElFVENIOHM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-12 [Nio Firefly launches Glow Rod collector's edition limited to 3 units, sells out instantly](https://news.google.com/rss/articles/CBMilAFBVV95cUxQWnNVaVMxbGpBYUVDV05VOEVPMW5jNV9uSlpiNVRpdjJlc3hfR1E0VEdmWDFwZnJ4aXFoODhlOXpWaFI5MTJDUFpaRGw3bkNKY3JCLU43Y09ydjEwUW1JX1FqLWVHWUxyV0REZWxTS284X0NTanRKU292ZlVjM2J4SVlFb2plbkl5amN5U2czUFpyVklz?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-12 [Beijing Launches China's First Dedicated Insurance Policy for Automated Electric Cars](https://news.google.com/rss/articles/CBMiXkFVX3lxTE53eE96VWR1VTFKSHFVYzVYc3N6cnhtanFvMEVyZUt3RnBKc0JhRTFUR2xRZFhvWVV6NWtEd1dvMmlndEozdV9OQnJTZU4xRFlIVVRGMno1WWVPOG1jSGc?oc=5) <sub>ইন্স্যুরেন্স নিউজ বিডি</sub>

</details>

<details><summary><b>Huawei</b> (336)</summary>

- 📰 2026-12-13 [Ascend Says Its Software Ecosystem Is Now Largely on Par With CUDA as More Model Makers Work With It](https://news.google.com/rss/articles/CBMinAFBVV95cUxPOUF5NjNXSm9ZVGt0ZzVCMmNmUmdQdlZXS3ZGSV9Mb0pKS0JvcFlmZnF0a0daYlV5ZGQ5cFV4X3QwcmZPNS1aQlB5OWt4V0J4TXE3b1gxMjdqeVRjeUhYdUU5R2NxNzJGc2hHc2E5RVJoZWZmU3g5aHdBVmd5YnM1alhxdi1hNi1Gd0EyeFJGcEJtUnVrd1lkaFl6WGI?oc=5) <sub>Pandaily</sub>
- 📰 2026-12-13 [Huawei’s first glucose monitor sends a reading to your wrist every minute](https://news.google.com/rss/articles/CBMihAFBVV95cUxNNWxicEdiOUFncDhhZl9lN0xSSzlEOGJ3LVlCM2tfZVpqVWxwcEljbDF3UFZfMFRyWmRFWEk4UmF1QmtnNzJ6Q2cyWklHNVVrMS1jTGlzMlhOUW95NmE0aWtwMnh5WjBaQVZlYy1DU0RLbTJjdzVxaVVTOWZ0T04yQ1lNU1E?oc=5) <sub>Antigua News</sub>
- 📰 2026-12-13 [Huawei Claims Ascend AI Software Ecosystem Now Matches CUDA in Functionality](https://news.google.com/rss/articles/CBMiqAFBVV95cUxQZUJGeElLeUZId2V1cUozdHowdVpTcEVZWFNUd1lTVEpRYUxOaTFHaG9VTzl6SGsyY25PWjZaVFFCV2xNUDNramNvTFFacFY3U0xZSjdaLUl6TkhzOFZLSENSSXczR01sVmxHOS1ielBxRWstaUhsOW8wZV9oQVhYNlZZX1NDc1Y3UzZrcFdPLVJicEc3WG42YjhTUllIS3Q3QzZyMnVING4?oc=5) <sub>news.lavx.hu</sub>
- 📰 2026-12-13 [Rokid Color Takes on Meta Ray-Ban Display With 4K Capture and Gesture Ring](https://news.google.com/rss/articles/CBMiqAFBVV95cUxNUG9kc1hWX2lOVWlrOWhKWlJUSC1lRXlKd0d1akY0NWlSMW1UbWFTQzc4QnMwMXhaQ3RpNVdYX21WdmJnbDhxRTVyR3RrYUh5TW9sWTdpc1J3bU1LMldybm1XZmhYNnNSSThFZnZ1czlpRmh1LXZZeUxiRU1UQmxpanlodFdqSmpTMGxRcnZ1WEN3cWQ4eHZCN3oxMmF0NHJTeHRIM1JrSmk?oc=5) <sub>YugaTech</sub>
- 📰 2026-12-13 [Apple iPhone Duo Survives 1 Million Folds in Durability Test, But Hinge Shows Wear](https://news.google.com/rss/articles/CBMisgFBVV95cUxNbFlWck8wYkNSSDhBSjVrd1ZOQXRpVDAtdVp3cGpGZzcyY0lmYUV3aEdxdnRxQm9fOWZvQU1rLU1hYUwwVkxxNUxVUDh2WEhXMGFNZDgwa0dfTndoLXNXR2NSdEYwVjZzcmV1cnlCbkhGd0MzNTdfZGk5emZBclFyM2dLcjFHdlNPV05PV01kanZXUVFuSkt6N0FVX2ZXVGRnQVlkZ1dHcWVsaHZUZTV5Y2F3?oc=5) <sub>YugaTech</sub>

</details>

<details><summary><b>Baidu Apollo</b> (35)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-12 [1.9 元运费跑20 分钟？这无人车是来送快递还是搬家\|萝卜快跑\|货拉拉\|无人车_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTFBTNHFkWHc1UzNQOGctYTR5MjVjeDAyUTBUaWV2bWVDcW5PNE9rbVhla2R0VXE2cExueW1HY01CWjJvU0FfNVU1WU92c0tucjhLVGxyMXJhX1NiQXhPYlo0QzlUbw?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-12 [Aseon Labs Pods Offer Fast Cleaning and Charging to City Robotaxis](https://news.google.com/rss/articles/CBMif0FVX3lxTE1ldUdOS1cxaGlCWkpWQWYzSHUtcXBNdThQR2h3MHB4TnpLelZFMWdNTVdtOWlPcjFuTGNPY1pEVWNBZ1VOdDl6NWp1STlDa2E5S3g4S3JENVlITDdhU0dGcmpvSnpBZUIzeHZnWmZFU2lWaGRPSXVvdFhSZGNQM0k?oc=5) <sub>TechEBlog -</sub>
- 📰 2026-12-12 [自动驾驶新能源汽车将规模应用（解码“十五五”专项规划）](https://news.google.com/rss/articles/CBMiaEFVX3lxTE1udUFxTTRQcXByT0NBUE1sWUJJbFJpSEtkNTlrNm9VRU5rQzBGRmJHcF92UTk5SHpPZGd5Y0g2aHE1Wk5HcXhwdmpsQ1R3c1JyU0pDS3dXSjRTUjhnS0ZiU2FORE9kclYz?oc=5) <sub>中国新闻网</sub>
- 📰 2026-12-11 [它石智航完成股改 百台机器人进安波福8大工艺](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5hYkdSUWRhQ0NRY1JxQUlHRXZpUGhuemJFckhjSEZjdkZMSEZ6czRyQWdjQlE2N25SRXRGankxRjdfMnNmMWc4a0s0M0lZQ3Z2UUZwSklucFlNZGs?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Pony.ai</b> (152)</summary>

- 📰 2026-12-13 [U.S. Waymo Has an Overwhelming Driving-Data Edge; China's Pony Has Far Greater Price Competitiveness](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9WVFoyWXpFSDBnWEJPVVNsMmJvcExLcVBxMXB1SHFJMFNrOHYwalVvUG1JY19XX0VMbC1OZTRiZGJzNnZLd19QVU1qbTY4MjZNNzhJ?oc=5) <sub>매일경제</sub>
- 📰 2026-12-13 [Why Chinese Robotaxi firms are teaming up with ride-hailing platforms in Europe](https://news.google.com/rss/articles/CBMi1wFBVV95cUxPMm5BNENCTzJ2ZlZueTM4c3ViN2hBMWtMS1I1cUtiY0pNSUJZUFlycEUwVkRnTldPTjVfT2xmU0Y5Z2s1bGdHRWU0MUZfTkJmZzdwVXRsWmZuY0ZOUUxDVVNQcVc5OHFZLTdTOGNrUWNIQVl3aWFfYjNGaHhiTTlyNHBqTFZNa3NFdUFURGRLaUstZVV4bDhzdi1CREdCQWNZdmxUZkFoU3ZnelJQbGl2cVdPSVpqSUJKMmozMTJ4WXpOZ0xBTU9sZlBGbDhxdHQ2WGZUNDl1UQ?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-13 [Opinion: “30 Is a Fair Value” for Tesla, per George Noble. Bulls Have to Answer His Revenue Math](https://news.google.com/rss/articles/CBMiuAFBVV95cUxPakg0WDdqS2NJZlVxSDJLNFpHSzczcVNXUFRnWVZTakNYWnBLcHpqVWJhZlJzOUxHdmJuLUh6WkJ0SkZvYkxobHlHVnFIaG5hbG1vMHc5NWV5emZJWG5MZGZIZGtCVldEbFZ0Tkg1dmVhYjRiTXBQLTdlbFFjR3RRV2w0Zk44Q2hRMTdGTklYYU9VTTBacjFBZm10aWpIcFdzVm54VW1KcUFaYjI4NFhfQzFRRUxVZHlt?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-13 ['China’s Waymo' Has Around 3,000 Robotaxis ... Roaming Guangzhou’s Streets and Alleys](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9ucG9oZ19SSXVBcW1qYXdicERFNmg3N2RKUUpRckV0cWhUQk1yZDM5bUxyUWlJTUNEN1owQTg1eGZqNmk1cENWRHh5ZXpyX3N5Z3Jv?oc=5) <sub>매일경제</sub>
- 📰 2026-12-13 [美国Waymo拥有压倒性的行驶数据，中国小马智行则具备更强的价格竞争力](https://news.google.com/rss/articles/CBMiU0FVX3lxTE5YVnlaOVBHdG5TUmZZemNlUzV3TmthcjItbE9FU3lnOGZlb1RPWUpnT0RDdjhOb3F3aGZlQnBOZmx2ZmNxS0NNRHBQWERDTUJhdkpr?oc=5) <sub>매일경제</sub>

</details>

<details><summary><b>WeRide</b> (174)</summary>

- 📰 2026-12-13 [Why Chinese Robotaxi firms are teaming up with ride-hailing platforms in Europe](https://news.google.com/rss/articles/CBMi1wFBVV95cUxPMm5BNENCTzJ2ZlZueTM4c3ViN2hBMWtMS1I1cUtiY0pNSUJZUFlycEUwVkRnTldPTjVfT2xmU0Y5Z2s1bGdHRWU0MUZfTkJmZzdwVXRsWmZuY0ZOUUxDVVNQcVc5OHFZLTdTOGNrUWNIQVl3aWFfYjNGaHhiTTlyNHBqTFZNa3NFdUFURGRLaUstZVV4bDhzdi1CREdCQWNZdmxUZkFoU3ZnelJQbGl2cVdPSVpqSUJKMmozMTJ4WXpOZ0xBTU9sZlBGbDhxdHQ2WGZUNDl1UQ?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-13 [Dubai’s self-driving taxis: Who comes to your aid if a technical problem occurs mid-journey?](https://news.google.com/rss/articles/CBMi3wFBVV95cUxONkVtWHBlMW85RDNFM1Utei1fd3hDT1dtdW1nQ3F5V2t1WXNWbk5aQU41c2RvODduSVlUSTZNY0NtcHZnM0lSV1pvNl80ZEU2Y0dCREIwTmZuQk1GVHU1RjE2MmZIMUxMVUxMQ0hZanZuTmkyN0lFdjRDbnFXd21oNzUzOEdFQ1JMd0J6WGhYV3UwYmpVbFQxUGRYa2JkbWxUYmVKUXh6Szd3Z1hVQzJnTldkMW50VDdUSGZxay1FdEczbkI5cThPYm5pcEt4TmdmV0k1ck52dk1kZDROSDJJ0gHyAUFVX3lxTE9paHNqSXZIaXEtSzVqeGpDcjg0ZjEtaGp2ZF9vMlo0WDVlV0t1UjZsdGZaZlV0R3Zjd3c5SlhWaDY1d2JrVGtleXhoV3RzOHNUb3JZRDNTakRLS21oeEZjWThJRUI3VG5nUTdKbURYRk5mem1hZ29BQ01ZdTlFOUkzeW03X1Q4NWQyREwxSzljbTVwOU5hanNWa0dJeXIteDN3ZGd4MVRONnp3R3RCZGs2Y2RaVU9qeHBkRndFenJxcXlPVU1Oc0dmdHMxbDhCb3NhaFlMeHBtdXBHM1liaWEwczZvYnJ6b0Ezb0pnei1DWGln?oc=5) <sub>Gulf News</sub>
- 📰 2026-12-13 [CIBE 2026第十五届上海国际客车展在沪举办](https://news.google.com/rss/articles/CBMiY0FVX3lxTE03YnA0eWxMMEs3LTR6VFE4dUtVTFFXWEJWM2t4QVNJLTNzb0h3cDhKVXh4bXMzSEwyZm9vdTQzUGtjTVNZLUQ0N1dleWNoV3BvcmNYUC1FN2dreGVVSUZvaXU0WQ?oc=5) <sub>http://www.jingjiribao.cn/</sub>
- 📰 2026-12-13 [记忆泊车哪个品牌做得最好？2026实测5款车型数据说明白+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBYYmN4aHVKbFUteE1hejNEaXFfcmhDUGxUYTV4T2FfX1NZc3IyZnZSNTM5YU52QlVBbUpYUzg2d2xNQWVyU2h0eHZ4Tm5Pc21IRkVuMHBxQ1g1bXJOam9R?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-13 [埃安Ray7 2027款值得买吗？13万级配192线激光雷达，3个维度说清+FAQ\|行业新闻\|限行\|国产\|新能源\|埃安_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5aWjVMcWZLbDVEZktDcGU1YWJJWHpycFpQdVBYYk1aMnVINXA1RVd5Q01BWUw4d1NBMGZnWkZ2NGVxcU80R2dPSWdOOHdEVlpVVTlQbjkzZTlvaUVybVFr?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Horizon Robotics</b> (112)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 📰 2026-12-13 [【视频】探店岚图泰山！5.2 米车长+3.1 米轴距，大六座空间绝了](https://news.google.com/rss/articles/CBMia0FVX3lxTE1WaWx3c01PQjV0NmlqdThQWWxvZmxrMDNrMzdRSEhOeloySUtXcVVtZElFUTJjYkdFQWVqdHM1RGR3dGtYS1Q2SUlEdVRCektmOHJQc0VwRzlxa2JMczJaaTlaWFNtY0hqY0U0?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-13 [仰望U9将登陆极限竞速地平线6](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBxbTBFVFVvcFhiWWNseVpCTng2Z3IwVE40VmY3UVhDRm50MXM1aXhnd0FySFZYM1dBVktEeXF0aUZhWEtwQkVqWDloQkdwRzVJQUJYaGdCdGIxa2s?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-13 [【视频】MotoGP车手教骑摩托车？本田赛道学院这是……](https://news.google.com/rss/articles/CBMia0FVX3lxTE9GdXJBemR3UDdYUkkzS19KU0NVd3ZaX196SmVjRTJoYU5fb0p1ZTFtRHBncnUxMFdRdWd5dnp2NUJmUE5YSlZKcV82QmlmNTNPTnRqYTY1VVZEMkJCLXJReUYweHBOVWFqalY0?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-12 [四款方盒子SUV智驾横评：高速NOA与城区NCA兼备，旅行者7把好用落到配置表](https://news.google.com/rss/articles/CBMiX0FVX3lxTE0yNlRYZjAwdzZCTkl4YnhYSVlqYUZQcjg5WTlUT2s5Q3RNWU9Lb0RVeUhvMUdNM0F2U2w2S0xKNG1OSG1vMVVBdmd6cW1lTEE1QkkxVTFKMzNQaVZCbkd3?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (20)</summary>

- 📰 2026-12-11 [哪些车有VLA模型？小鹏/魏牌蓝山等4款量产车3维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5NbU1MYXpERVM5T0U3VHFqY3NOZ1dyc1FzS3Z0eXdrbnA5Q1JkdzF2eENwbHk2TXhLdE5EMmZ4Ti1tclZuOUZTMU1XbV9FVzRuUDRGeHFnZVdoYXlPOUFF?oc=5) <sub>新浪网</sub>
- 📰 2026-12-10 [【视频】原版原漆一手车，零出险，查博士报告双S](https://news.google.com/rss/articles/CBMia0FVX3lxTE41SDR2ZkxyQ1hpSUpNWlFPWC1NMDkza1Y3V1JzYXlqS3hvNlpBRkx4OFZGZ04xYmRtakkyWHJoa3IteVctYUhBWDVUQ2hnVllKZ2dLSnZJMWNFT1dadEJfbm5SMjVyMGRldEYw?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-10 [哪些车有VLA模型？从10万到50万，这5款车型值得看+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBrbVlzV3VJdDVjTVUxTTNjaEp6TTdlc2IzUG5NUHAzRzFzcWZZVllYSkVrbEh1b3N6SW5VSGpBS0FmVE1JTTU5R1V3dGFERDJNMW5oRzVCMkI2cTgwUFE0?oc=5) <sub>新浪网</sub>
- 📰 2026-12-10 [DJI大疆发布Osmo Pocket 4P增距镜，拉近远处精彩](https://news.google.com/rss/articles/CBMid0FVX3lxTFA4YTB0WjFybmZZckRUV2thLW1EVzBSbmprM3J2cGhWclZKSXJLWFNxdUhyQTBBSVVPYnFjQ2R3ZE1haUdQZnEwaFFhZEROY0JCNXFmczNJRzJSVUhrTTFmWHZKLU9KNDNNUEFyWGkwZDR4VzFqTW9B?oc=5) <sub>雷峰网</sub>
- 📰 2026-12-10 [特斯拉 FSD 悄悄入华测试之后](https://news.google.com/rss/articles/CBMiYEFVX3lxTE5Nb3FWNG51QUpJX3lzRm1Ed0FkR0ZhdXVMd1N5dU55M0k2V0NIcmxlWjFXd0U0LUgwdlRYekpZTDBOY3NVaXdNSWZ5bTlzdXRUZngyV2pvNEd5Wk9NRUNoUw?oc=5) <sub>信息化观察网</sub>

</details>

<details><summary><b>Mobileye</b> (16)</summary>

- 📰 2026-12-11 [Buying a Car That Can’t Drive Itself Will Feel Like Buying One “Without a Steering Wheel,” Says Rivian’s CEO](https://news.google.com/rss/articles/CBMi2gFBVV95cUxQSWhqWnRpc21rT0pZQ2NvMkh0SkxyVUs3QXljaVplcFlmZ0tXYnBTbmR6UkRPbWJmN1lFU3hnUzYwSHBNaWhuc3hITC1fOERzVTNiVGU0WnV5TFpxSXNYcDJRYTJWc1J5RUd6TW93RGh3MGVoN1V1a0w0VzFQNXN1dV9TcXlVSFdWOEkzdkZTUmk0QW5td3g2UUsyZEJHakVicU51eklyaFEzSTJjLXVnV2hoVlphZFk5UGNYY05aSGxIMDR4SmxUT2Q2TVJ0RGIxMEl2TlltQW5BQQ?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-11 [By “2031, 2032,” Carmakers Without Autonomy Fall Behind, Says Rivian’s CEO. Ford and GM Have a Deadline](https://news.google.com/rss/articles/CBMivwFBVV95cUxQSTVjUGlEUkZQMWVIM3o4SHlqWmt5anFCOERXREVXOFRCeWg1ZUVaazhUSnhwZ2FEVXRYbk5KYjltWGtnU0RIUGk1Um1kR0tVbUVMRm1zcnZha2FXRllMMHh3Y1FTeW00LURGWkxIMzlJdk4wbjVHTzFTWm9LdWVrd21xU2xlbVlQaXBvbF9hUmx1aUI4MDc0RnprNmRZQllJTjFIa3FOOGVfWWYtU0ctcTFtYklyUjZ6aFd1aFZnQQ?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-10 [Germany proposes reforms to accelerate autonomous vehicle services](https://news.google.com/rss/articles/CBMilwFBVV95cUxPVDV6QmFkZElZWGdnREJPWl9say1iekxkSXlJdGhsWnRhWEpiaFFUMWtvekhvR09sUjRfQ3BVQmNuOWt5eUNrcHFia2JaWTRicGZ1ajU1cllqWEtzOGMyUW9wTDJQWDY3RkVwclB3a3JzN3N0Mjh1dzRqaHA2U2NuZG9rTHZxTDhkVk9MOWROUW9URUM0NlZR?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-10 [Ziv Aviram Net Worth: $1.4 billion (December 2026)](https://news.google.com/rss/articles/CBMiXEFVX3lxTE5NUjIzdjFKVFJib0RrMWJSSmlmMVBBMVppVmVWcjdTcGVsLXJyVVNqNHV1aENoa1FhOExqLTBPM09PbjBKLXk5NGo0ZWhUVXY3SUVJU3JDdmFfdEll?oc=5) <sub>CEOWORLD magazine</sub>
- 📰 2026-12-09 [Mobileye’s higher-value driver-assistance syste...](https://news.google.com/rss/articles/CBMifEFVX3lxTE4wTFg0MlRMNXBPYUJ1T2U0czZTV0V1LURoYl9IMk41Ql9wcXlvdHQ0d1ZpdDFmcEFPOHZHZmVkTlNQcTIzOFpjR0ctNGoxcHhnbnhoLTFiS2VJNnJyYU1SYnh0eTJwcW9JTWh6cUYzN2lWaE1lQ3h3VW84Ujg?oc=5) <sub>Pluang</sub>

</details>

<details><summary><b>Aurora</b> (32)</summary>

- 📰 2026-12-12 [Kessler Topaz investigates Aurora Innovation af...](https://news.google.com/rss/articles/CBMioAFBVV95cUxNaXBDN0NWV0g4Z0pyQjk5Z0R2R2xBYU1teDZRd29TVk9GSm9FOXBreU90alVZdUJhTXpvY3lxODAyVTVjNmdpVmp0Q3RFMmpwaEtDb040R0hadmRvd1lUSXRiSW1WQmcyM2hvV0FWbHNnWDl1aDRIcE85TGQyQ2FtYkQ5eHV1WFlpNkJJMDF3ZFFRdkdwR0FsRTY0MklGVHFF?oc=5) <sub>Pluang</sub>
- 📰 2026-12-11 [One Fuel, One Infrastructure Part 3](https://news.google.com/rss/articles/CBMijgFBVV95cUxOeXA5djRGTmhScnZVaGp5S0t6NXBJcWhVT012UFlTLWdIazFRcjUyWGlGUTdVMzVzaE0xODZ2cms1WWlmQ3ZLRzlNRXBOYzRldy00VXhRTGhETVltVHR5V0VHMG1Fd05fSjNjY0NmVmxBczdwamhCTjZ2bV9ENGtXUzNZYnFlVFdVSjdqM1BB?oc=5) <sub>Railway Age</sub>
- 📰 2026-12-11 [Global Level 4 Autonomous Highway Trucking Market Will Reach USD](https://news.google.com/rss/articles/CBMiogFBVV95cUxNd0M1R2tUMGdxekpzS050SThjS0lMVlp6bjdVZlJDU0dic0otUEhjNVFQZFJMR1AyVnpOTjNaRVlHdC1wX1MtVm9nNTFIVnJ2WUJiM2lXQ2dWLVRNdVdDdnRrTlhtSjFMcTNPYnJieHZZRmJCSV9WRHMyS0pILUxOMjBOUnJ0SXBmTlZDOUVRcTBDWXpHcHp4ZU1PT01qWW9GQkE?oc=5) <sub>openPR.com</sub>
- 📰 2026-12-10 [Waymo, robotaxis and driverless trucks: how fast can they go?](https://news.google.com/rss/articles/CBMiigFBVV95cUxPLTlXYWU0QWt3SE1saGY5UGV3eE1QbXhLRFZ5RXBXX2YwS29kbDB2dmZNTEo1WDdnRWhBMTBmTWlNZWFpdjBOb0RNZTc5ZmxFWHRCc09LTjZNelBZM2NnTmsyQ2VZZ3gwQWZYLVJrSmw2RFpQZ2xPSjVHYjgxXzVadGtWM1A3RE1jOHc?oc=5) <sub>Chron</sub>
- 📰 2026-12-10 [Aurora Innovation Falls 6% Toward Its Yearly Low](https://news.google.com/rss/articles/CBMifEFVX3lxTE5nTV9sLXY4Q3lWczVWRlJzQmhqRUJidUNMUHduUFR2dU4zNWQ3QVk4ZlBHUVdSdnlNazFHNk9DbHBZb1ZMbGVUbGRUWHU5SzY3dTdLVXg5dm9mYnlIN0dHSjJvUVV5Q2ZqbUhfNThFemR0U0E2SW1MVGdldGQ?oc=5) <sub>Timothy Sykes</sub>

</details>

<details><summary><b>Zoox</b> (97)</summary>

- 📰 2026-12-13 [Alex Albon’s Wife Lily Muni He Turns Heads in a Zoox Robotaxi With No Steering Wheel](https://news.google.com/rss/articles/CBMiswFBVV95cUxNMFQ2M2xBNVpxbW40RWdlNEZLMnRER2ZzMlVGb0x4cFFJZWNmWENmQm9WWllRYkVCQ2RZaHBPQUhJS0tzVVUwcmtSXzVwa0hrNGZPWGpUMGstZTlsRVpnYzFPLXRXRUVIUXU5dV9SdzhzZG12RS15OXhuTnlwVDVJdFRxaTlxczZmN1pPczBHV09YcWFjakgyNER4cDB0NmpnbVI0RkdNRnZ1Rm5qSjByN1FxSQ?oc=5) <sub>MotorBiscuit</sub>
- 📰 2026-12-13 [Golfer Lily Muni He Promotes Zoox Robotaxi Ride in Paid Instagram Post](https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDBaUDZMYkpEYi1qVFUxTHB5cmpLV1lFZElBbWo2eW1pQnRhVl95OTJIMTR5UmVnVzBnRUR2RzE4YVpCT3J4Z2lJUmZmRzhXdWpTRUkwRkMxckJzQ2JZUDllX1hLSTBieVdVMU54REZFVnFsOU1URUxxc1hLZ2xpMjdaQkFOdGN6UTBXRHZvV2dua2RFM0dzWWhveTE?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-13 [Las Vegas Police Officer Fatally Shoots Man Stabbing Ex-Girlfriend Near the Strip](https://news.google.com/rss/articles/CBMitAFBVV95cUxObzdGNURvaElGeWwzZlU1VWowaGRrUkZMZWhTYm5OQVNKYlZVSmp1VVdKSVIwQXBjNkVZc0ozcG1lVDJ3WlVUVm1tMEp1QUF3SWFzOENjNmFEYklLYjFIN1ZqMUVnOWdzbC14aGM1cDlybHM3bkhKeVN2TXpTd2FIMUIzLWU3STRlbndEX0E5anJNdHlCa0tocnZwLWZHUXpkbFVtcHZ0cmMtTUhNZ3czRVBPVjY?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-13 [Two-Vehicle Crash Closes Southbound Nellis Boulevard in Las Vegas](https://news.google.com/rss/articles/CBMioAFBVV95cUxPbmNieDdrTUNsTE1HUmozVFRYUEdHTVhRbGg1YWh3VUx5U0tSYWhNckRaRFZ6ejNBYkR4dEU0Q3pRc3NSajBFMkdmWGprNXVHVWg3N0sxZ2hrTmVWVEtOd0d3bGkxVXRrVVFubVVWQmdmZ0FBdjBFRXZVRVpmcmZMdEtmRG1lNnlrdnNyMy1kSXo0OGRUTVJsSE9idmQ4SE5q?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-13 [Safe Santa Event at Boulevard Mall Gives Away Free Helmets in Its 10th Year](https://news.google.com/rss/articles/CBMimAFBVV95cUxNNEtZUHhFN0F4ak9PWVRMdmxIUEg3NlNzUXJtZi1Oelk2YmFVZ0pGY2p3aXRHUXB2b1M4bGMyaXFHd21iR1UtcjhrVzVKLU1wLV9PbUphTzZOUUtEYVZyeHgxLTQ5Q050RnFwVElVQWdGbmxEODlJREpLRHpTNlNIaG1OTmZJMGIxb2lSWEpaMGVBSkE2YTUxVg?oc=5) <sub>Wisevoter</sub>

</details>

<details><summary><b>Motional</b> (110)</summary>

- 📰 2026-12-13 [Why Chinese Robotaxi firms are teaming up with ride-hailing platforms in Europe](https://news.google.com/rss/articles/CBMi1wFBVV95cUxPMm5BNENCTzJ2ZlZueTM4c3ViN2hBMWtMS1I1cUtiY0pNSUJZUFlycEUwVkRnTldPTjVfT2xmU0Y5Z2s1bGdHRWU0MUZfTkJmZzdwVXRsWmZuY0ZOUUxDVVNQcVc5OHFZLTdTOGNrUWNIQVl3aWFfYjNGaHhiTTlyNHBqTFZNa3NFdUFURGRLaUstZVV4bDhzdi1CREdCQWNZdmxUZkFoU3ZnelJQbGl2cVdPSVpqSUJKMmozMTJ4WXpOZ0xBTU9sZlBGbDhxdHQ2WGZUNDl1UQ?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-12 [Nevada Transportation Authority Approves Up to 1,000 Uber Robotaxis Statewide as Las Vegas Drivers Voice Concerns](https://news.google.com/rss/articles/CBMi4wFBVV95cUxQOTc5OE9VbVdwWDc0SGNEYkpCeHE1UVlNYzVVVVRiQy1FRWpaTnVJV0J3Rzk1VXgtUldVRU4tUFJzeGJmLTV6MFk2aGZqdW4yaURNb0pzUkVZNkdSaXB0dUF1c0swbFZZUUV0NnBtbUlWV3VzYjhWUl9lTVRDYWowMDZhLU5pOUY1NFNIekFPeUJTMUl5akJSVmJRUlEtUTkxMjJtX0ZsVmxJcVFCOFJCZTFsN3lGV1dFcVhhbDdNTmVpWWlidGY1Qi1NckhhWjQySmJLY1FaOWlrSWdTNHBNOTFVRQ?oc=5) <sub>Nevada Globe</sub>
- 📰 2026-12-11 [How do rideshare drivers feel about new robotaxis?](https://news.google.com/rss/articles/CBMiiwFBVV95cUxQeUJvQnZZU3VHVHM4NWFSZ0QxVXktYVZJSXFkZlM4OGM4ODI5c0QxQXAtbG8zeGltMnpINlhRYWp2aUpPRzY4ZjZyenFBcklMVUt0NlRCNndOUHFMb1FXUUtZdUlEcjcxUXF4a2tBRmtmUEYyS0FERzRIbnVCSXRpeElzQTlCaXFSTG13?oc=5) <sub>Nevada Public Radio</sub>
- 📰 2026-12-11 [Uber Brings Motional Robotaxis to Las Vegas as Rideshare Drivers Warn of Lost Income](https://news.google.com/rss/articles/CBMikgFBVV95cUxNV3ZONFFTR1J1WUxvQTkzUm1jSjcyYUVjdklSa0w5TUxPSUFyZEktbzlWcEJfa3V1VWdhWjZvbFVOZ0xjQm9OS2o1WG02YnJLT1ZZQldGRjNDSTg5M0ZuZFZ5OTZrdU1pZ0M2eFBMc0k1UEFDSFpXX29UOGNBdVF5UTQ2bm0zU0hIbm5GdTZvcEJXQQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-11 [No Driver, Same Price: Motional Robotaxi Rides Hit Uber Las Vegas 🚕](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPWFEtdkdld05OdDk2OTc3S3l5amNtVnI4S0dGM19acmc4Q2RMTUViWnpPZm5lUmVqYmM3dWVkN2g5aVVBWUlZQ0wwckE3X2FrRlNlcHpUdi0wQ215U19fTkZPdDYtWmM1NjVra0VFUzBPc2MzTVY0bDBVZDBLUHZSVm1PemxnTzlH?oc=5) <sub>Korean Car Blog</sub>

</details>

<details><summary><b>comma.ai</b> (11)</summary>

- 📝 2026-12-05 [balltoss](https://blog.comma.ai/balltoss/) <sub>official blog</sub>
- 📰 2026-12-10 [South Korean Researchers Develop CoMMa AI Model to Mimic Multidisciplinary Cancer Care](https://news.google.com/rss/articles/CBMigAFBVV95cUxQVF9GY25xMUR0T19pQ1I4SnFESDliYlNWc2NtNkxQVmdwT1JYYnU1LU54ZUxzVEVMbEpCd2NoTlBnSUFVMzJSai14aGRuMXZUbWxCYUdMdGxUbmdhX2VFalF0RHlIVlFVS05EbURuZFZqVy1QQ0VIN0Z4NDlBeDZNLQ?oc=5) <sub>스포츠조선</sub>
- 📰 2026-12-10 [What openpilot sees in Mumbai](https://news.google.com/rss/articles/CBMiO0FVX3lxTE1HT2V4T0I0WF9HbnM2bVBQS1ZaLTU4bnp3bTgydFNfdHE4R0dGZFpiNjVndWh2R3Q5eDlJ?oc=5) <sub>Howl.Link</sub>
- 📰 2026-12-05 [George Hotz Says AI Is Now Smarter Than Him](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBIWDdodWhjT3RpejRkOGFEWHdEb1ZDa3JKSk1HLTN0WjNxOVJzeFhLRl9Wb0Y2Z09OU1lLZ0tJSEFuSF9tUXZWcEJhQ2hjbGtobjB5d2xuZnZyWlp0NUVnUGtBdkFFS3Vx?oc=5) <sub>ShiftDelete.Net</sub>
- 📰 2026-12-02 [Teen Hacker Who Cracked iPhone at 17 Changes Tune: AI Has Surpassed Me, Liang Wenfeng Is the Hero of This Era](https://news.google.com/rss/articles/CBMidkFVX3lxTFB5aDBPbnNqMjgwSGxsWnRLM0NZR2Z5RGpXcnpidlk3c0F4YmZEd1hsckpKUkN2LWtGLUtMdmNNcXQ0MFhESDhpUXBpaFZ0OURTQkV5M25MaEpYQTZNTFpLWVdJXzRwamdjX3ZzcGU1RW81eEh5WEE?oc=5) <sub>BigGo Finance</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
