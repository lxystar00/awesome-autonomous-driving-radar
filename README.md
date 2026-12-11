# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-11 · 1,381 papers tracked · 45 curated.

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
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (14)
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
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 5](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA](https://arxiv.org/abs/2612.04922)<br><sub>Canyu Chen, Yuguang Yang, Jianing Pang et al.</sub> | NeurIPS 2026<br>2026-12 | [⭐ 2](https://github.com/Mashiroln/Coarse2Refine) | Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 4 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 45 | [⭐ 590](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 12 | [⭐ 457](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 487](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 6 | [⭐ 33](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
| [FrozenDrive: Zero-Shot Text-Guided Driving Scene Generation and Data Augmentation with Parameter-Free Frozen Diffusion Model](https://arxiv.org/abs/2606.20110)<br><sub>Yuhwan Jeong, Hyeonseong Kim, Daehyun We et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 10](https://github.com/daehyunwe/FrozenDrive) | Synthetic data for autonomous driving is surging, powered by diffusion models that promise scalable scene generation |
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
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 15 | [⭐ 155](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 38 | [⭐ 219](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting](https://arxiv.org/abs/2608.22449)<br><sub>Wen Wang, Ruibing Hou, Hong Chang et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 3](https://github.com/wangwen-banban/EMPIRE) | Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 2 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [SUV: Future Scene Understanding as Video Generation for End-to-End Driving](https://arxiv.org/abs/2608.03084)<br><sub>Yibo Yuan, Jiacheng Fu, Jiangtong Zhu et al.</sub> | arXiv<br>2026-08<br>📑 14 | [⭐ 23](https://github.com/ASH-2046/SUV) | End-to-end driving requires a coherent understanding of future scenes, yet existing methods model these scenes using task-specific heads and output formats, with limited scalability |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 17 | [⭐ 92](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 8 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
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
| [Vernata: Self-Supervised Learning of LiDAR Point Representations](https://arxiv.org/abs/2608.06919)<br><sub>Oliver Lemke, Alexander Liniger, Abel Gawel et al.</sub> | IROS 2026<br>2026-08 | [⭐ 24](https://github.com/rai-opensource/vernata) | LiDAR serves as a primary sensing modality for robots operating in outdoor environments |
| [X-MOS: A Heterogeneous Cross-LiDAR Generalization Framework for Moving Object Segmentation](https://arxiv.org/abs/2612.10540)<br><sub>Minjae Lee, Ilhwan Ha, Sang-Min Choi et al.</sub> | ICRA<br>2026-12 | [⭐ 2](https://github.com/MinChoi0129/X-MOS) | Moving object segmentation (MOS) is foundational for autonomous vehicle safety |

## Motion Prediction & Behavior Modeling

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Flow-ERD: Agent-type Aware Flow Matching With Entropy-Regularized Distillation for Diverse Traffic Simulation](https://arxiv.org/abs/2607.06957)<br><sub>Seulbin Hwang, Kiyoung Om, Dae Jung Kim et al.</sub> | RA-L<br>2026-07 | [⭐ 0](https://github.com/seulbinHwang/flow-erd-project-page) | Realistic and diverse traffic simulation is essential to autonomous driving development |

## Safety, Robustness & Evaluation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [CCFM: Collision-Constrained Flow Matching for Safety-Critical Scenario Generation](https://arxiv.org/abs/2607.04451)<br><sub>Ke Li, Kaidi Liang, Yuxin Ding et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 5](https://github.com/KELISBU/CCFM) | Evaluation of autonomous vehicle (AV) planners in safety-critical closed-loop simulation is essential for real-world deployment |

## 🏢 Industry Tracker

Latest 14 days of news, official blog posts and new open-source repos from tracked companies. Full daily feed in [`daily/`](daily/).

<details><summary><b>Waymo</b> (218)</summary>

- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-11 [Wells Fargo cuts Uber, Lyft on Tesla, Waymo robotaxi threat to U.S. rideshare](https://news.google.com/rss/articles/CBMiygFBVV95cUxQcEhUekNycXFGWDNEdGtVU3dTdi0zbG5xQ0pyX2RrWlVSQjU4MHVqSXVUc3JERGFibl9hUTNSNTdaVWlwSnpNQVhUd05KWlBvdGRwaWlJNXJ4eWNkaTVqYmZ2aGZOS0x0V1p0Vl9YU1FFS05DUFUzVFVNbHd5ZC00czU3VWJyTzRhNDJkak5HZHV5OVNDYnlkcDF2S1dQZzdPTTFsZkh1cll1RVRMWDBqdDJNYkNtU1hIczJtbmZUWldSOHJWLVNtYV9n?oc=5) <sub>Investing.com</sub>
- 📰 2026-12-11 [Waymo expands self-driving robotaxi service across central Houston](https://news.google.com/rss/articles/CBMidkFVX3lxTFBzRUxGR2ZIM0cxa3VZdHJzX1ZORS1aQzRFVEpqRnZqREdETm9ZV05IcC1jYlo4alRfWjMyYVZDOTZNUU90bUc5TDVXUkFjelFfSFlvTjF0MmJQaEhPRDRKVTlPSHZEMEF3a2tTSkdibHFaVEwyUHc?oc=5) <sub>InnovationMap</sub>
- 📰 2026-12-11 [Wells Fargo Downgrades Uber, Lyft: $64 and $14 Targets](https://news.google.com/rss/articles/CBMimgFBVV95cUxQbzB3d2FLZXlHWTg5NmpOeGY0N2dhZVpKMTBiSWtpUU1ZZWVYTFp4THc0cHBCSl9CSXRWN1I0emtXT2ltTUdYeG1ySlFlR0Y0ZjZiZnRNV1pGOGpHQ3g2MDNaLUNEMnpWT0RxcTNMS2thbEpqM2FPUTFQRlUxU05ERldOYnpQcXFlWkZWYUk3b0xfMm5nM3pqU0JB?oc=5) <sub>shattered.io</sub>

</details>

<details><summary><b>Tesla</b> (352)</summary>

- 📰 2026-12-11 [EXCLUSIVE: Europeans split on Tesla's self-driving tech as EU vote nears](https://news.google.com/rss/articles/CBMivAFBVV95cUxNNU11RmpmeFRWdVRjbHR2VFVlNmE3X2tjQnA2WHZ1VzN2ZVUxelVNcEFteDVTaU9YcUtWLTlzRzRLdEJjTnFCYldOeFNuMW5vS3Mwb0JVa29EbEF2REoxOXdEYkZwa3Ytdkg3OHpvaldCVWJpd25mVkxMcEo1bWpBNk1ydG50ZjR5cVRhd2hmTjJxLUFPUE1fZzFtZ0J3Yk1ZMEZpWUwyNU9EN3haWXVRdEZtU3ZKV2xxOE1VTQ?oc=5) <sub>Reuters</sub>
- 📰 2026-12-11 [Survey finds only half of Europeans back Tesla FSD rollout](https://news.google.com/rss/articles/CBMinAFBVV95cUxQR1p5MDFwYTU5U0w5MFJSbzNJR0JMUm5kd1ZzTDNGZWRUdWxVWWNuSEk2ay1BbTR6cTBaaGRWLVNfdEtxTDVqUHNuRUFvVHdPNlhYNnRfRlRoVDg5dUFVTXc5elg5U2l5UF9oRW4wWlFCVTFRMkV6aElKUHc0dXBERXdLenpHSmNFUGVaTXZPUDlhbkJOSzRyYkZueGU?oc=5) <sub>Automotive World</sub>
- 📰 2026-12-11 [Watch Tesla FSD v15 dodge a T-bone crash from a red light runner](https://news.google.com/rss/articles/CBMifkFVX3lxTFBUSFRQdnlQcF94WE5RRGNRTWt1SmpWTFVVbnJuQ01fZS02NTFwQm1pd0VBMlJZYmtaX2duNjVDOFJHamVLNEw4WFJ5a2N3Und6MmdPRDNJZU5PQlVrS010bmo2MVRfUk5tWjk3ZG00M1BPNmhHdVhBYjZPVVhmZw?oc=5) <sub>Teslarati</sub>
- 📰 2026-12-11 [Wells Fargo cuts Uber, Lyft on Tesla, Waymo robotaxi threat to U.S. rideshare](https://news.google.com/rss/articles/CBMiygFBVV95cUxQcEhUekNycXFGWDNEdGtVU3dTdi0zbG5xQ0pyX2RrWlVSQjU4MHVqSXVUc3JERGFibl9hUTNSNTdaVWlwSnpNQVhUd05KWlBvdGRwaWlJNXJ4eWNkaTVqYmZ2aGZOS0x0V1p0Vl9YU1FFS05DUFUzVFVNbHd5ZC00czU3VWJyTzRhNDJkak5HZHV5OVNDYnlkcDF2S1dQZzdPTTFsZkh1cll1RVRMWDBqdDJNYkNtU1hIczJtbmZUWldSOHJWLVNtYV9n?oc=5) <sub>Investing.com</sub>
- 📰 2026-12-11 [Wells Fargo flags Tesla robotaxi threat, downgrades Uber and Lyft](https://news.google.com/rss/articles/CBMixgFBVV95cUxQQW4xSXZKSk43WjRaNzV4VGoxOWtLeV96ZUFDYkZGSlU3cWJrWTNMdjZhc2ZjajVvZEQ5S2JaR29PYUpQREhRN0VFOVdOUG5kaF9hZWk1MjdxQmtJbGNqbE1odTIxeHRRUnl1VlVHTzVGWllrU0xuN1pDcDRTYU5aNkFqWU5RZmdKUEJrS2VzZEhhLTd1VkJITnlZeWx1Qy1LeXM1Q1A5cU93UWJzaThELVVYWlJ0WU5mbUM3cDlQdjdZTm1oT0E?oc=5) <sub>TradingView</sub>

</details>

<details><summary><b>NVIDIA</b> (228)</summary>

- 💻 2026-12-09 [NVIDIA/halos-safe — NVIDIA Halos SAFE is a safety evaluation framework that accelerates autonomous vehicle validation with simulation-based NCAP, DCAS, and SOTIF test suites.](https://github.com/NVIDIA/halos-safe) <sub>GitHub</sub>
- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 📰 2026-12-11 [Texas A&M Drives Drug Discovery Breakthroughs With DGX SuperPOD](https://news.google.com/rss/articles/CBMicEFVX3lxTE1sTEswUEN4N3AtTUV1eDNsNXJjY21IakhCQVJvdFR0QUQzRlB2bDF2Y01XUjVmYm1jSEZ3UlVodXpqQkF4UFZ2czJSVUNCUFVTamNUNjhQTHEybGhKZUVUMFpVR0o0QnpKWV93V3liRHM?oc=5) <sub>NVIDIA</sub>
- 📰 2026-12-11 [Renault, Geely expand partnership across Argentina, South Korea and Brazil](https://news.google.com/rss/articles/CBMi4AFBVV95cUxPUktTUTROODBzZmxpM2IwU003dWJab3FqTWY3NWN4S05oNHhzREJ4akpkS2Jra1JwY3JzbVdtZ3ZIaldHc2ljY3ppYk5SN2VFaDRycmhqeWVsa1p2MTRmSEpISFhWUUFjMkdWOF9UZklNV3V3N2c1bU0wTTJOVVNuZmx1RmVKWW1FMHBTMHB6X1d2R3oyZmtyR2xwTmVhQ0p3NjZXQ1F0TnJsY085RHlRWVF1NGN6bzF0WjFYcDRQQUJpbmk1VUhNb1ZEVXY3WWFsSnVYcWd1Wjl6V1I0NEYzStIB5gFBVV95cUxOOFVjRUZvVzZSUkdoM2NfUW4wZlZuTEViLWQxZGE5MXQ3czhhRVp0UTRYWGJBcDUxOXVYQjF0NUluRHFjY3o3TWZwQVJiMzAyVlVZVkpDU2RoT2lrV1RueDVHRjBMV0x5cm13d1RqRVhFc1dGVHFKSmV6WHJkMFJPcFZvSGducG5ZNm5tYzgxWjcxdjZwODA0aE8zbm9vV0FCVzJxUW05MEduWjU4dFJqeXJUSGpMT1VDX0hyc2hIMWN4MXoxNHptdVFLbk8xaENVLTV3RFNLUk00RUY3R0JFUU9XNE5adw?oc=5) <sub>ET Auto</sub>
- 📰 2026-12-10 [NdotLight Officially Lists 3D Assets on NVIDIA SimReady Central, Expanding Physical AI Ecosystem Collaboration](https://news.google.com/rss/articles/CBMiogFBVV95cUxNaUdCaGdiNTlpaGVyekswQ2t3N25QU1E1YWg5aDBTVWJfTk9aQUdSZGpqOENlRGJJRTVydldxZ1BMV213WjlVRS10TlFRQTBJNDRFWnFuc3lqaUd6c3VhUkViODRTSkduVE1KVzBCdTVzUm1VMjU1cm5IQlJpZG85X1doVTQ3b1pFajgtNG53UTdDV25Bc0N1LXZ2YlI0VkpJZUE?oc=5) <sub>Yahoo Finance</sub>

</details>

<details><summary><b>Wayve</b> (31)</summary>

- 📰 2026-12-11 [Valeo and Wayve Partner on Mass-Production AI Driver Assistance Combining Driving and Parking](https://news.google.com/rss/articles/CBMidkFVX3lxTE83Y0lveHRRLVhHV2EyVWVnVjVJN0V5QnhLMzJfci1iM2g1R0otd25VblZDUTI1bFdvckZXMEtWbEdjT3ZocVJXSGZhZVBsX2ExaWpMWlJncnhHWHQxOENPc2poNFU1OXIzbVdOWlFQNHJYZjdxNXc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-10 [Deep tech investment surges as UK startups attract $33.2BN in VC funding in 2026](https://news.google.com/rss/articles/CBMirwFBVV95cUxNSUFzbkFKOGx1U2hwdVlZWmxlWHZ0R3FSZ1k0MEc5Uy1SbTNRdHVmcHRBRzZQcWRKQzZrZVZwblNwdjdqZzB4T1hQeVpHM3NueFJVaHNhWGdoSVozTmtSWGtzV05RWG9WUkcwUHdqcmEwZXVVdGx6MU9KalVVRnlwa0FDNWhFcEt0TjlZSzJzWDFBczRRMUV1SnJvY1ZrQ3F4LXJpcTR2cjRONUptYWhN?oc=5) <sub>Startups Magazine</sub>
- 📰 2026-12-10 [Valeo and Wayve Partner to Deliver Production-Ready Point-to-Point Driver Assistance & Parking Software to OEMs](https://news.google.com/rss/articles/CBMi0AFBVV95cUxQM1c2OVpTREhGZVh3OTJfa09VcE1tb1Y4TWFDbi1rRmxOWFZoVjVXd2xoNDRtRlBBWjJfT19lY3U3Umt3NklBZXhYNHRkdzZhd1pIZlhFZXNwNlp3TW1KTWIzZjB5NXJCMzF3NkhEbUxRT3FIUk5DVnVqOFYxNFFvM2ZpQlZuM0N0RTQ0NmpGbmNzNTJIbmQ4eVRQVlA1eVBBd1hXM24tbVdRR3FjM2EwRDFBbURxcVV0Rzljai12bkY4RGt5d0xqSjB6Y0M2ODlq?oc=5) <sub>Valeo</sub>
- 📰 2026-12-10 [Rivian D2 revealed as driverless electric SUV, to roll out with Uber in 2028](https://news.google.com/rss/articles/CBMipAFBVV95cUxQSmZlZFo0eHBNaDZ6ZHUxMWtlZGlqNnF6MHJhUHJlQ1pRd01VV0g3QWdBdE4wM2hsQmE5NnQ0bEt5TWFPcDc5d1VaV1VaeS03c1FXMlBuWlB1VV9fbG1tMG9RbEtaTmREdmR4SE1aamFPYTA5MlRtVUlnQmxjOVhlekM5N3dNRk5wYjBhX09JTTlubTdIRmlielRtWHFVQWNXMnF1WA?oc=5) <sub>ElectricDrives</sub>
- 📰 2026-12-10 [Tesla Supercharging veterans raise $20M to power EVs, robotaxis and AI data centers](https://news.google.com/rss/articles/CBMikAFBVV95cUxOeTdqWk9ReUxWeG90bmswaGphUDFyRzVyV1lmaGRqaHBSUC16Z0hwTjZDREVfX2dfNmZTMVlZakpmZC16VWswaXdOc3E1aTRvemlxTHdMS0pQY045Wms0aHUzTFNsSjAzakVqZVBhdUUyUXFNX3VBQ29oS0twLUw0MEpzUXlWcjlUa1J0cTF1Snc?oc=5) <sub>Yahoo Finance UK</sub>

</details>

<details><summary><b>Momenta</b> (187)</summary>

- 📰 2026-12-11 [Mercedes-Benz, Momenta and LUMO Achieve End-to-End Ride Experience for Luxury Robolimousine Service in Abu Dhabi](https://news.google.com/rss/articles/CBMi3AFBVV95cUxOS2c1anJBejczT05DN1pMSElBZm1qdFdqbzFKdWlpZk1QMzRPc1RTZkQ3aE0teXZmMFlsaFJ4NW04UUhkWmhybzdkU0d4eldLNUJpUnFQcXIyNElZaGpoRWdxOFJYeDFuWUpEY3lBTFZ6bUJ6RHVIMGl0UFRCa0lVUVo5Q0JBd0Vya3VMb29aaGMxYXJMSUdINndsUWxXZ3pLRWtqRUVjNmRPNWFWWmRjcU1CZ0V6aTluR20zWE9Hb192dk1yR2liVEZZRFRzTTcxYXZic3BhWlhZYjNu?oc=5) <sub>Yicai Global</sub>
- 📰 2026-12-11 [China's Momenta joins Mercedes-Benz, LUMO to launch robolimousine service in Abu Dhabi](https://news.google.com/rss/articles/CBMizgFBVV95cUxQOE5HRFpNTXRlMDUzT2kxWGhyR3NQU1ZtT1JnMmtValpWeG03cDZ2MW1tVWlCSFdqSklESlRSTVc5OUV2dkhjbWh5eXpvRGtZU3VTUUZYVnRaYmxIRXlSTWdlM29XTlZfTGxZcl9yZE5ndXl6cmtBelYyZnJPZnktZEZhN0tRSGdOQnoyLUxSMEN5b3VVYWtET0VweFY1VDE0bE1oaHI4VUtvLVkwbVp1V2JLRUU2R3RQenNxUF80U3dSQ0llZWxGNXFNS1ZvZw?oc=5) <sub>Reuters</sub>
- 📰 2026-12-11 [【视频】别克至境L7城市领航体验，Momenta智驾系统够智能吗？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE53OXdScTRHVXBVdm5tMW1KdW5md0Y0LXptZlRfcmNqRHFZQ1dHQjFFT0lCVFE4RFBZZFBySUVZY3hxZ25keVYyNFZMd0tFby00SEtuaVVrcVk4SlU?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-11 [21对话｜顾功尧：技术范式收敛，智驾出海谁先抢到船票？](https://news.google.com/rss/articles/CBMijAFBVV95cUxOZmI5V3paTUkyTlk4M2pJRl9neGJMTVMzV0VCNkZ0bklvbENTS3pUV0djQ2FJZlRvaEcyb18wN0xBcGs0SW0wQjNhU0tCa0Y3MGNKcGk2YnlFeGpHTlhZYUNaaUljbGZKOGN0V2FGUlNRd2FZQUc4ZlNLUU04bW5tY0VqcVBTTDZMUzh2dg?oc=5) <sub>21财经</sub>
- 📰 2026-12-11 [上汽奥迪E7X推送AUDI OS 2.2.1，Momenta R7世界模型实现车位到车位智驾](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBJWTNIODB4X2U1YkM3eUdxMHVQQjZzV0VEY2wyUWtmbmttR0xaX2JSSnlGR3doODhUajZpYlkxY2Y5TUxfbTlnbVM0MXVaemplY19ON2dUdlRVRVU?oc=5) <sub>网通社</sub>

</details>

<details><summary><b>XPeng</b> (340)</summary>

- 📰 2026-12-11 [Nio, Xpeng and Li Auto move to calm fears over access to advanced driving chips](https://news.google.com/rss/articles/CBMi2gFBVV95cUxNUDVsWm13cnVjT2dtMTlxRWd5QkJ1YzFfbzJMRTBnNzZHazQyYTlST3paQ0lrT1c2MWlzTUJRNDZSMTFHcGpPRTA0Y1otWlpSVDRpWXBMUWhVTkpJcUV2UmdWNmVoVXhqbXhFTi00VE4tWFN3a2tUZFRQc2FqLThpYlVBN0k3anVJYUNoUW1NREJ5MWFrS2pWSTBjdkpJZW55WnN6WmlFa2dBcm5WQXpVV1pWWnIxbU8zZVl6WHR3cU0tdWpxSlNKN0F5bmlEY21MVFRUbmJhNHk5UdIB2gFBVV95cUxPTmxRc21EQzgwZHYzcnMwM3VYd1VMdzVrV285ZGdvM01aaWIwamhVWEN6MXRuTUt4cmp3aVRwTV9YdVpyWUFtTF9BUDUtX29yN056WHh0d2lYYUxzcXBQQi1LbEVKX3M2Sl9Gb2E4aXV3NV9QazhvdjFjV0Rfa0JmLXdVZGQ1Ni1zbnJHQXZMc2JHUE02UDRZMFpPZUE4MGpCc2MtLXRKSUt0MEV5UUQyRWJ0YnBISWlnR3ZuZzN2blp3RW5UYXcyWFpkd2FTTFFYdGNYUlNOUDRmQQ?oc=5) <sub>South China Morning Post</sub>
- 📰 2026-12-11 [China’s Smart Driving Debate Takes a New Turn: Subscription Fees](https://news.google.com/rss/articles/CBMiswFBVV95cUxOQ1JPVHRYRVBfR3J1OUVtZHJMWHEtWFlwQVpKc3lTTk4tNTAtc3NwS0JoajRDSWw2UEtsb3BiZl9TT2ZLdklxVGh0YkFGZWlRUjEzNnpSekxFTjMwaGJhbWNSTEJUODdvNFBTd2ZzRGpKbmRZdmt4NlJEVE9KYVhOQkdPRm1CYy1ySmp1Zi01anFicExmT0hCMGhqMUFxR01KWTVXMGRHNm04OUphWHh4T0pRbw?oc=5) <sub>Sixth Tone</sub>
- 📰 2026-12-11 [Xpeng launches Mona L05 in Thailand as first overseas stop, set to enter Europe in January](https://news.google.com/rss/articles/CBMijgFBVV95cUxQQ1RyajhOU04zbk1rei03emd3VUVPLU1rLXpzTFVmc0dOWk42STZqcHZRbENCd1A4ZHpCNy1JbDBXemZKWnhRZTBJZktYTDBCcFBDdnVpNndZVHF4dnlGUmhLR2o5VXIxNTFCbUtBYmVjcm10YnpqWUltY1k1R0ZEd3JlVnJodExXNU5tMm9R?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-11 [XPeng (Unlisted): What Will the G9L and Self-Driving Subscription Bring to Australia?](https://news.google.com/rss/articles/CBMivAFBVV95cUxNU0JoT1k1c21NbHFySlVRWkZ1S29DSGdNOVNlVU5JUkt6cVVLQVl4ZG1HNXhyWFF2Wk5PX200QWRZbHp0V2FmWmg2S254YWRFdUtYVlVLcy0zYi1QWVF4NTROZmU3OFZSaEVGSkZGSUNrYjlHX2lfR0wtbWtVWHpLaC0yR25ya25QdkEwZlFSMWpETElFRzBJSHBVQU0yeklyZmppZEVFeVBORGx6TDNfc2tMekhOQ0pSTDlQWA?oc=5) <sub>Kalkine</sub>
- 📰 2026-12-11 [XPeng's November Deliveries Top 60,000 for Record High; Changjiang Securities Keeps Buy Rating](https://news.google.com/rss/articles/CBMidkFVX3lxTFBGMU1hRmQ4QV8tTnptTnRFb1dXdXdiWXRNemhXaUkySU9FRzMwUnd4eUtYNm8zWDhTRDFHcTIyczdIdVY3UGFrZGlYdnk4VXhVYW9TdUpCb1NJcGtNLVltc2RDNDFGQ2lITUowdXF6MXFaZDZzZ3c?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>Li Auto</b> (181)</summary>

- 📰 2026-12-11 [Nio, Xpeng and Li Auto move to calm fears over access to advanced driving chips](https://news.google.com/rss/articles/CBMi2gFBVV95cUxNUDVsWm13cnVjT2dtMTlxRWd5QkJ1YzFfbzJMRTBnNzZHazQyYTlST3paQ0lrT1c2MWlzTUJRNDZSMTFHcGpPRTA0Y1otWlpSVDRpWXBMUWhVTkpJcUV2UmdWNmVoVXhqbXhFTi00VE4tWFN3a2tUZFRQc2FqLThpYlVBN0k3anVJYUNoUW1NREJ5MWFrS2pWSTBjdkpJZW55WnN6WmlFa2dBcm5WQXpVV1pWWnIxbU8zZVl6WHR3cU0tdWpxSlNKN0F5bmlEY21MVFRUbmJhNHk5UdIB2gFBVV95cUxPTmxRc21EQzgwZHYzcnMwM3VYd1VMdzVrV285ZGdvM01aaWIwamhVWEN6MXRuTUt4cmp3aVRwTV9YdVpyWUFtTF9BUDUtX29yN056WHh0d2lYYUxzcXBQQi1LbEVKX3M2Sl9Gb2E4aXV3NV9QazhvdjFjV0Rfa0JmLXdVZGQ1Ni1zbnJHQXZMc2JHUE02UDRZMFpPZUE4MGpCc2MtLXRKSUt0MEV5UUQyRWJ0YnBISWlnR3ZuZzN2blp3RW5UYXcyWFpkd2FTTFFYdGNYUlNOUDRmQQ?oc=5) <sub>South China Morning Post</sub>
- 📰 2026-12-11 [China’s Smart Driving Debate Takes a New Turn: Subscription Fees](https://news.google.com/rss/articles/CBMiswFBVV95cUxOQ1JPVHRYRVBfR3J1OUVtZHJMWHEtWFlwQVpKc3lTTk4tNTAtc3NwS0JoajRDSWw2UEtsb3BiZl9TT2ZLdklxVGh0YkFGZWlRUjEzNnpSekxFTjMwaGJhbWNSTEJUODdvNFBTd2ZzRGpKbmRZdmt4NlJEVE9KYVhOQkdPRm1CYy1ySmp1Zi01anFicExmT0hCMGhqMUFxR01KWTVXMGRHNm04OUphWHh4T0pRbw?oc=5) <sub>Sixth Tone</sub>
- 📰 2026-12-11 [XPeng opens a Hong Kong R&D center it aims to make its largest outside the mainland, dedicated to humanoid robots and world models](https://news.google.com/rss/articles/CBMi9gFBVV95cUxPSTlSSkZNRUNPYXQwUWt0cHBMcFVqUHV1UmVsQ3JjNlI1OUJSNUhFWW1fUFAzaDU1TVZhRGdPT0JYUGJHRVJNRE5FVlZocXNVNGR3amJLQTQ4Q1oxaDFwRVFqRHBBOWV3Tk41UWtlWGdHLVFNQ3lHT0Fic3UwZ29sQ3hBNU52enNhQ19fb3ZsUElxRGpTS0lBbXhPUExaX1duQkpGXzZxSVA1RktpUHV0b3BUZlhtSzBicnlSRUEtUy15Q2k3VFQtUFJYQ0JaeGd5R0NZVURNempCcVFZeExsN3JvQjRUOXlCLTdydkFnbmkyckJPVFE?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-11 [智驾与机器人双线催化，港股通汽车ETF易方达涨3.04%](https://news.google.com/rss/articles/CBMijAFBVV95cUxNd21KcURCZlpGTHlaRllOblM3RXlsMUhCczRlN3ZRd09CN3VVMXVzQzY4RUZ6ZGFBbmdicXphcm1DVTV3cm9KbUdSbUx2Z3VkSktYWm1yZkdHRHd1ZFJHZWdwN1Jad3QtY2NFZFZ4YkxvbTlHTUpxNFZrMG9YdGI4WE1wajJ2ZmZaR19IOQ?oc=5) <sub>Sohu</sub>
- 📰 2026-12-11 [40万以上带娃方便的车怎么选？3个维度说透理想L9、问界M9、腾势N9谁更香+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5hSVhPVzQ1SUR1c0ZXbXJkalhLeGpRcFBWa1JRQ0FIdTBxaFZ2WlUtTEdIZmhOS2t1SjRwNFY2QmZuWF9rUmtwSzF0VXNXVk9jZWFUTUlVUGRCeFFweFAw?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>NIO</b> (250)</summary>

- 📰 2026-12-11 [Nio, Xpeng and Li Auto move to calm fears over access to advanced driving chips](https://news.google.com/rss/articles/CBMi2gFBVV95cUxNUDVsWm13cnVjT2dtMTlxRWd5QkJ1YzFfbzJMRTBnNzZHazQyYTlST3paQ0lrT1c2MWlzTUJRNDZSMTFHcGpPRTA0Y1otWlpSVDRpWXBMUWhVTkpJcUV2UmdWNmVoVXhqbXhFTi00VE4tWFN3a2tUZFRQc2FqLThpYlVBN0k3anVJYUNoUW1NREJ5MWFrS2pWSTBjdkpJZW55WnN6WmlFa2dBcm5WQXpVV1pWWnIxbU8zZVl6WHR3cU0tdWpxSlNKN0F5bmlEY21MVFRUbmJhNHk5UdIB2gFBVV95cUxPTmxRc21EQzgwZHYzcnMwM3VYd1VMdzVrV285ZGdvM01aaWIwamhVWEN6MXRuTUt4cmp3aVRwTV9YdVpyWUFtTF9BUDUtX29yN056WHh0d2lYYUxzcXBQQi1LbEVKX3M2Sl9Gb2E4aXV3NV9QazhvdjFjV0Rfa0JmLXdVZGQ1Ni1zbnJHQXZMc2JHUE02UDRZMFpPZUE4MGpCc2MtLXRKSUt0MEV5UUQyRWJ0YnBISWlnR3ZuZzN2blp3RW5UYXcyWFpkd2FTTFFYdGNYUlNOUDRmQQ?oc=5) <sub>South China Morning Post</sub>
- 📰 2026-12-11 [Nio Firefly unveils new 'glow rod' edition limited to only 3 units](https://news.google.com/rss/articles/CBMieEFVX3lxTFB6alhNTTFFb2x4YTdScHJkNm9OMVBWdUdqQXJ5bkstUm44NTFuSUxPX3U0NGlyVVFyanBhOTJDUmxmVzk3eEdodC1zMVFVb2tzTXB2RzZsVzJFQzAwRS16OE5zYUpLZXppTW1aSjBxekFRcXE0VWJ6Sg?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-11 [BYD’s Du Guozhong: God’s Eye Software Standard Across the Lineup, No Subscription Fees](https://news.google.com/rss/articles/CBMi2wFBVV95cUxOVDJRQnJtamJKVUhmRjdqUjFvbldmZFdfWGdJYkhjOFFuM1drZllJb2d5Z2lCbTBhdVFWXzFZTkp3M2dST1dobXdlNDgwMGxqQ2xCazRxZXhuT0d5UDBRMkczaEJMakVpRlpFb01PNFU0REVobVgzX0QwT013ckc5bU1LQUhlZ2tpUUVUZDZLNkNXNmZzaXVFX2ppUHAyZkZnVTRueGdXV2ozOVJ5U0tZNUtsdC1zcE42N1FvSHZHU1pvS2ZpVmxRVFZKbmpKMHJTT056a1NFeFlwT0U?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-11 [CATL, Changan sign deal in another million-vehicle battery swap partnership](https://news.google.com/rss/articles/CBMihgFBVV95cUxOb0UzeGhqOUVuVktRMDBkZGMwalE2MW5fcUhEZ0d3c2szamhfeHB3aHV0ZlNzV1lJQlIxMFFTMzBZRjFjVkZVa3Z5alRJNnFJaDF3elJhUENQZURnTUxCX2ZaNVktYkg5RHh0czJ4SkpXdXQ4Mlc5MGRhVktycDVVclI0OWlxUQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-11 [BYD to launch third-gen Qin Plus EV on December 16](https://news.google.com/rss/articles/CBMifkFVX3lxTFBpbUlVdXpDaFlXMDAzUWVLTmRQaGMya29JYnNHbUN0WE5yUFlWV1dfRDJPMmFaWTNnMHR1QmdMRHFvSThvRHBLMnZzbmpaNDVoNjNNOUktZG0xMWlaeXZmcnl4dTVJdnAxQ2g2Ui14M0I0XzZHdTFINDNucUx5QQ?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (355)</summary>

- 📰 2026-12-11 [Maserati plans to sell its China EVs as Maextros under a revival deal with JAC, Huawei's HIMA and Yinwang](https://news.google.com/rss/articles/CBMi1AFBVV95cUxNbHFjZHdGbWR5azZTWXJfZW9vdm91a3ZqRUhfUXZsUmZGODVXVklsSExiRjlFaFIxNUVyYXFNcHo3M1NhdkgtUHgwRkI3MXlnUV9uenBaQlBnMGQzSEhHc1F3WjJZaXBFRzgzSi16MTZjcmp1NjdDWGlHdXl4b2lLX09UNHFaS0huRjNXdXM1d18tR3BkYXZVcU91RGdzVkpjSEJQaXJFVGVzNFNBVE5MSE05WUJNY1hYXzUzQzRtSjNfbGJFX09WY1g4TGg1SDFBMDBSYQ?oc=5) <sub>GlobalChinaEV</sub>
- 📰 2026-12-11 [Nio Firefly unveils new 'glow rod' edition limited to only 3 units](https://news.google.com/rss/articles/CBMieEFVX3lxTFB6alhNTTFFb2x4YTdScHJkNm9OMVBWdUdqQXJ5bkstUm44NTFuSUxPX3U0NGlyVVFyanBhOTJDUmxmVzk3eEdodC1zMVFVb2tzTXB2RzZsVzJFQzAwRS16OE5zYUpLZXppTW1aSjBxekFRcXE0VWJ6Sg?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-11 [CATL, Changan sign deal in another million-vehicle battery swap partnership](https://news.google.com/rss/articles/CBMihgFBVV95cUxOb0UzeGhqOUVuVktRMDBkZGMwalE2MW5fcUhEZ0d3c2szamhfeHB3aHV0ZlNzV1lJQlIxMFFTMzBZRjFjVkZVa3Z5alRJNnFJaDF3elJhUENQZURnTUxCX2ZaNVktYkg5RHh0czJ4SkpXdXQ4Mlc5MGRhVktycDVVclI0OWlxUQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-11 [BYD to launch third-gen Qin Plus EV on December 16](https://news.google.com/rss/articles/CBMifkFVX3lxTFBpbUlVdXpDaFlXMDAzUWVLTmRQaGMya29JYnNHbUN0WE5yUFlWV1dfRDJPMmFaWTNnMHR1QmdMRHFvSThvRHBLMnZzbmpaNDVoNjNNOUktZG0xMWlaeXZmcnl4dTVJdnAxQ2g2Ui14M0I0XzZHdTFINDNucUx5QQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-11 [Xpeng launches Mona L05 in Thailand as first overseas stop, set to enter Europe in January](https://news.google.com/rss/articles/CBMijgFBVV95cUxQQ1RyajhOU04zbk1rei03emd3VUVPLU1rLXpzTFVmc0dOWk42STZqcHZRbENCd1A4ZHpCNy1JbDBXemZKWnhRZTBJZktYTDBCcFBDdnVpNndZVHF4dnlGUmhLR2o5VXIxNTFCbUtBYmVjcm10YnpqWUltY1k1R0ZEd3JlVnJodExXNU5tMm9R?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Baidu Apollo</b> (35)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-11 [How India Is Mastering Complex Smartphone Manufacturing: Ashwini Vaishnaw Explains](https://news.google.com/rss/articles/CBMi7AFBVV95cUxORGFjWFE5YzI4NzBRbWVRNEdpVmFaZ2tsSEpjZ09MY0NJOEt6WWo5VVJUSFoyTkZrYVR3MlZMMEFZdEkxdGtnb0swRG1QS21qLVp3SS13TWJzLW5JRFhUUGZteWxjTlo4TDMwTEpEclJSSkV2UHRxV2hFUjkxN00tNGNQVnJoTGdYVm52b1pURS1OS3daRUtuNmRMd1NzRmZ0MVFqWnRWUExCRTEzdHhrd25TdnFWOHhGM3pBOWdhMWVCMDlGVF9yVVBNVFpIUzVuejRGTDZPN3RKdUVva2xaTU1TeFZOc05rZnQxTg?oc=5) <sub>Business Today</sub>
- 📰 2026-12-11 [钛媒体「最佳AI产业公司」揭晓｜2026 EDGE AWARDS](https://news.google.com/rss/articles/CBMiY0FVX3lxTFBZSThvcDVSZ3BrVVRTOEdnc1pYQ01BWDBDdm5nbVF2SkFzUnFTTEdRSXZmT21jX2dHOWFtQXBQbDNoVWNBTW4zQjlxV1J4Vk5IU09nRnNkZVFvdGNIZFByYmd5WQ?oc=5) <sub>潮起网</sub>
- 📰 2026-12-11 [它石智航完成股改 百台机器人进安波福8大工艺](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5hYkdSUWRhQ0NRY1JxQUlHRXZpUGhuemJFckhjSEZjdkZMSEZ6czRyQWdjQlE2N25SRXRGankxRjdfMnNmMWc4a0s0M0lZQ3Z2UUZwSklucFlNZGs?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-10 [The driver's seat is about to empty in Korea, and the taxis won't be Korean](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQOTZaOXl1bUlldHQzN3JDbXd5Y0Q5WjRlYlo1dVVBQkF1ZkU0U2VmVFNSSzFZUVpPTTFMV1FSQllINWRzdUxEd1ZvT2UtMmZuSHpsUWJJd1NkWFZFbll2U2MtOUxkbHVlSnMwVlFDd2RFNGQ0ZDlwSXFBcklKWkFUMWZQNFNCdmJMOU5rck0weFljSGJsNmRsSG9GSUJPRU5FN3RhTEdjb3hwY2syLVNWTjFVTG1JZWFSZ3pJWmtvWGMyVVk?oc=5) <sub>Korea JoongAng Daily</sub>

</details>

<details><summary><b>Pony.ai</b> (152)</summary>

- 📰 2026-12-11 [Wells Fargo Downgrades Uber, Lyft: $64 and $14 Targets](https://news.google.com/rss/articles/CBMimgFBVV95cUxQbzB3d2FLZXlHWTg5NmpOeGY0N2dhZVpKMTBiSWtpUU1ZZWVYTFp4THc0cHBCSl9CSXRWN1I0emtXT2ltTUdYeG1ySlFlR0Y0ZjZiZnRNV1pGOGpHQ3g2MDNaLUNEMnpWT0RxcTNMS2thbEpqM2FPUTFQRlUxU05ERldOYnpQcXFlWkZWYUk3b0xfMm5nM3pqU0JB?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-11 [热门中概股爆发，理想汽车、蔚来、小马智行涨超7%，百度集团涨近6%](https://news.google.com/rss/articles/CBMijgFBVV95cUxQQWRqeGJ3d29Zcmd3akVkOWNvY0FQVXgwWjRIdWV1ek51c2lRRmtEVWpjeThiWEJ4aVZoaElCSE9ockp2M3RqYTJja2NLVEU4clZNVkZLc0ZmSEZkdjlIWjFicnVPWGgySTJGWmFKQW9hV0s2ZTdFUnRYVDZXRmhITnFNYXJqY0lkVzRWRnRn?oc=5) <sub>21财经</sub>
- 📰 2026-12-11 [纳斯达克中国金龙指数涨超2%，JDZG涨8.33%，小马智行涨6.94%，理想汽车涨6.39%，文远知行涨5.52%，蔚来涨5.44%。](https://news.google.com/rss/articles/CBMiS0FVX3lxTFB3dnlua2xEcVFPaG9aRjVtN0doTWRmNUhkN3lhckVtLTduLWJyVk5vZklsS2hrcEpFY3c0aXZLUENZcmhLdVZyVWFWVQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-11 [热门中概股走势强劲，理想汽车、蔚来、小马智行升逾8%，百度、小鹏集团升5%，京东、拼多多、](https://news.google.com/rss/articles/CBMiowFBVV95cUxNQUFCZnpiVmpuTFc3bWlxNWNyTUkzZDFBY3FtQVRVTzVHQmR6UUtRenVod2JrWWowX2t2REtIQlN5OG53c29EekZZS2s1SzRaR0Q3UmJZMGdvanY1b1B3dmlzQlNNdGJsNE1YQmU4VWRmZ1dyRVprLVh1VHd6WFRNUzhRZkhOZGlxLUpkc2wtX3RvWlI4ZXBDU0V3MW5uYWdzbXpn?oc=5) <sub>富途牛牛</sub>
- 📰 2026-12-11 [北京北汽极狐阿尔法S（L3版）率先获批准入，规模化上路试点累计里程超20万公里](https://news.google.com/rss/articles/CBMiV0FVX3lxTFBmNTlYX1llRjI3YUlsSS14QXhNMEVWTVZpaHJUQmcwS0kxbUJKMG50UGVsRTVTSmxYaURranVmS0dGb0NINDNzSGhBTGtkcmh4ZzRfNGpTSQ?oc=5) <sub>国际充换电网</sub>

</details>

<details><summary><b>WeRide</b> (163)</summary>

- 📰 2026-12-11 [WeRide Partners with Four Parties to Launch Robobus LQR](https://news.google.com/rss/articles/CBMitwFBVV95cUxNVThvMFBVb0ZXVk40TTZBZFZpSHZiNjJMX3hZaTViQlNjbzI4NDBWOU9JRmF3Q0tpNjFLeTNkbFQtZzB0UVhRREJVeVVSWTcydEtTZWwtVFpaNzViNXV4a0U2QUFMeXVfQmZjSGxyVFBNOFJyZDJLc1RQaXUtNjAwWEJIMnFKUVoyLXl0VFlLR2lNQ0hPU3Fac0h0NWl0cF82QTFaVkxxQlhOOWhjc2JuNlA1SFp5bWs?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-11 [文远知行发布WeRide GENESIS 2.0世界模型，L4 Robotaxi适配周期缩至最快3个月](https://news.google.com/rss/articles/CBMiXEFVX3lxTE5hUkoyWkpFV3VxSGF3c0Rva0NwdnVNSmRRY09teXpwbzVhUjRUNWk1MllQSTJLc0d3alRUMERQZzFhR1puZU0zcTAyXzFEQ0FCUVBocTZINU1ZWlMy?oc=5) <sub>网通社</sub>
- 📰 2026-12-11 [文远知行8.5米L4级无人巴士LQR登场，广州公交要变天了？](https://news.google.com/rss/articles/CBMia0FVX3lxTE5MWWRJOWJlanJVaWo0amlJcWxvNUhzamVKdThMcHRiTWZnMGVIYlcxVmU2TFVGSDV4c0RWRUhUdUVsOE82YWNhYzRxdTFpQk84UlVpVmF1cFdxM3NrSnhPTlFXcUJ3LUFpY3Zv?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-10 [文远知行发布8.5米L4无人巴士 搭载8颗激光雷达](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1Tc3I1MmhjbkR4RUZ6R250QWpMb1c1c3NrWnRuR3RQTVJmeWduVXNCenVabmtocWlINF9QSU1lZ2JXWTV2ekVPQWdOaEtHMGZub2dkWDBYSlJoc1k?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-10 [8.5米无人巴士文远知行Robobus LQR发布](https://news.google.com/rss/articles/CBMiW0FVX3lxTFAzNFBZYnk0QXFHa0ZWN0hkZERsRzM0Ny1pUzhJY0hjSHFGR05UTlFKMnROQ2R4T01fZ1pRSUhzSmQ4VzgyNE12VXRURkMxWDZfN1U0SWVpR0lIREE?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Horizon Robotics</b> (118)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 📰 2026-12-11 [Nio, Xpeng and Li Auto move to calm fears over access to advanced driving chips](https://news.google.com/rss/articles/CBMi2gFBVV95cUxNUDVsWm13cnVjT2dtMTlxRWd5QkJ1YzFfbzJMRTBnNzZHazQyYTlST3paQ0lrT1c2MWlzTUJRNDZSMTFHcGpPRTA0Y1otWlpSVDRpWXBMUWhVTkpJcUV2UmdWNmVoVXhqbXhFTi00VE4tWFN3a2tUZFRQc2FqLThpYlVBN0k3anVJYUNoUW1NREJ5MWFrS2pWSTBjdkpJZW55WnN6WmlFa2dBcm5WQXpVV1pWWnIxbU8zZVl6WHR3cU0tdWpxSlNKN0F5bmlEY21MVFRUbmJhNHk5UdIB2gFBVV95cUxPTmxRc21EQzgwZHYzcnMwM3VYd1VMdzVrV285ZGdvM01aaWIwamhVWEN6MXRuTUt4cmp3aVRwTV9YdVpyWUFtTF9BUDUtX29yN056WHh0d2lYYUxzcXBQQi1LbEVKX3M2Sl9Gb2E4aXV3NV9QazhvdjFjV0Rfa0JmLXdVZGQ1Ni1zbnJHQXZMc2JHUE02UDRZMFpPZUE4MGpCc2MtLXRKSUt0MEV5UUQyRWJ0YnBISWlnR3ZuZzN2blp3RW5UYXcyWFpkd2FTTFFYdGNYUlNOUDRmQQ?oc=5) <sub>South China Morning Post</sub>
- 📰 2026-12-11 [VW to develop its own chips to cut costs, secure supplies](https://news.google.com/rss/articles/CBMikAFBVV95cUxQZ3pLV3QxMmZ0d29PZVQtX20wNEZWRTFVbklURFM4aDF2RUF2TnYtS1N2NTgtWDdjQ2ZsbFJIYkp0Vm5JVGxQSGZvMFVFRjVrRmJQMzFqU2RwX0RGUXNOd0hzVlFEbDlvUnlKX252dUx2WVFaR0RYS0ptZnc3NXpqYkFaRmstN3NQZWRLYUZHREY?oc=5) <sub>Automotive News</sub>
- 📰 2026-12-11 [Volkswagen Pushes Into Chip Design in Global Race for Car Computing](https://news.google.com/rss/articles/CBMirwFBVV95cUxOYWc1UjZOWG5JX3pGeXdHM2VWMmEwOEEyM20tRGYtcG5Fd2JwRDZlRktvM0VvdUdlVTVkUHdsajZPeHR1dWRjWVRFemN2aElHcFNfSHZqSmtreE41cWFIMzk5S3VIU2R6ZHpBNEhQTjg2blRJRG9nTDNjODZQTy1rTDFzaEk0Rkt5UWN1WEdFNmQ2T0xoU3JCdXBhRkRxT251Q0djdVlrWWRzcFczM053?oc=5) <sub>Bloomberg.com</sub>
- 📰 2026-12-11 [MG4宁德时代版值不值得买？8.98万530km+21分钟快充，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBhTUkyZ3NEbUROS2c4ak04YnhkN0JNMHBzQVpaWVNpRzNVNFFqdUhaYU1BVkR2QnpYekF4S2VnY0FtdEt6NDduZEw2VjVwQ3kzdXNOOGh1WVphOFNsaE1r?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (21)</summary>

- 📰 2026-12-10 [【视频】原版原漆一手车，零出险，查博士报告双S](https://news.google.com/rss/articles/CBMia0FVX3lxTE41SDR2ZkxyQ1hpSUpNWlFPWC1NMDkza1Y3V1JzYXlqS3hvNlpBRkx4OFZGZ04xYmRtakkyWHJoa3IteVctYUhBWDVUQ2hnVllKZ2dLSnZJMWNFT1dadEJfbm5SMjVyMGRldEYw?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-10 [DJI大疆发布Osmo Pocket 4P增距镜，拉近远处精彩](https://news.google.com/rss/articles/CBMid0FVX3lxTFA4YTB0WjFybmZZckRUV2thLW1EVzBSbmprM3J2cGhWclZKSXJLWFNxdUhyQTBBSVVPYnFjQ2R3ZE1haUdQZnEwaFFhZEROY0JCNXFmczNJRzJSVUhrTTFmWHZKLU9KNDNNUEFyWGkwZDR4VzFqTW9B?oc=5) <sub>雷峰网</sub>
- 📰 2026-12-10 [特斯拉 FSD 悄悄入华测试之后](https://news.google.com/rss/articles/CBMiYEFVX3lxTE5Nb3FWNG51QUpJX3lzRm1Ed0FkR0ZhdXVMd1N5dU55M0k2V0NIcmxlWjFXd0U0LUgwdlRYekpZTDBOY3NVaXdNSWZ5bTlzdXRUZngyV2pvNEd5Wk9NRUNoUw?oc=5) <sub>信息化观察网</sub>
- 📰 2026-12-10 [哪些车有VLA模型？从10万到50万，这5款车型值得看+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBrbVlzV3VJdDVjTVUxTTNjaEp6TTdlc2IzUG5NUHAzRzFzcWZZVllYSkVrbEh1b3N6SW5VSGpBS0FmVE1JTTU5R1V3dGFERDJNMW5oRzVCMkI2cTgwUFE0?oc=5) <sub>新浪网</sub>
- 📰 2026-12-08 [【视频】一文看懂ID.ERA 8X四款配置差异](https://news.google.com/rss/articles/CBMia0FVX3lxTFBQTkRqWERia2lkSERvelU4XzkwclZwdE14UTdTeERlSlFwVjVkRU1HMkZibzNBZWJ5X0tITndDV2tJRHVndHY0VnVSTnQ3WWR2Z1V6eHNYLUc3RlQwSkdkZkY3YmFrOXItZENz?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (15)</summary>

- 📰 2026-12-11 [Buying a Car That Can’t Drive Itself Will Feel Like Buying One “Without a Steering Wheel,” Says Rivian’s CEO](https://news.google.com/rss/articles/CBMi2gFBVV95cUxQSWhqWnRpc21rT0pZQ2NvMkh0SkxyVUs3QXljaVplcFlmZ0tXYnBTbmR6UkRPbWJmN1lFU3hnUzYwSHBNaWhuc3hITC1fOERzVTNiVGU0WnV5TFpxSXNYcDJRYTJWc1J5RUd6TW93RGh3MGVoN1V1a0w0VzFQNXN1dV9TcXlVSFdWOEkzdkZTUmk0QW5td3g2UUsyZEJHakVicU51eklyaFEzSTJjLXVnV2hoVlphZFk5UGNYY05aSGxIMDR4SmxUT2Q2TVJ0RGIxMEl2TlltQW5BQQ?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-10 [Ziv Aviram Net Worth: $1.4 billion (December 2026)](https://news.google.com/rss/articles/CBMiXEFVX3lxTE5NUjIzdjFKVFJib0RrMWJSSmlmMVBBMVppVmVWcjdTcGVsLXJyVVNqNHV1aENoa1FhOExqLTBPM09PbjBKLXk5NGo0ZWhUVXY3SUVJU3JDdmFfdEll?oc=5) <sub>CEOWORLD magazine</sub>
- 📰 2026-12-09 [Mobileye’s higher-value driver-assistance syste...](https://news.google.com/rss/articles/CBMifEFVX3lxTE4wTFg0MlRMNXBPYUJ1T2U0czZTV0V1LURoYl9IMk41Ql9wcXlvdHQ0d1ZpdDFmcEFPOHZHZmVkTlNQcTIzOFpjR0ctNGoxcHhnbnhoLTFiS2VJNnJyYU1SYnh0eTJwcW9JTWh6cUYzN2lWaE1lQ3h3VW84Ujg?oc=5) <sub>Pluang</sub>
- 📰 2026-12-07 [Musk Says Tesla’s Hardest FSD Training Job Is Finding “Anything That It Does That’s Wrong”](https://news.google.com/rss/articles/CBMisgFBVV95cUxPQml0YmR4eUlzSUttVl94WkRPM0pkLVhNTjZWRDk4WlVQck42bXlNLXM0LVIwaXFaV3pJaFZpbTM5M3p0UERLWFVFbXNUY2p6WFFwWVVtREluQU1tZFBncmlPSlowcC1wY0M5UDI1ajJ3YW9jWTI0WFczT0lWME5hQ3BpWm1JaFlnRmpUV1p0VTd6UUNjT2VaN2tCVnpVNmxaZV9LQ1NKcEthdnp4ZHMteTRR?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-06 [Enabling Drones to Navigate and Land Safely Without GPS](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNS2R6WjFNLVNEYi1tNzkzUHdxV1plbC1VMWxHN1VOTFMxTU9YZmQzZ0MwNV80UlFHRlZaai1DZUZic0FIY1BIQzNNLTNmb1pyTEQ3WDV2Mko2YnBYVXE5VnZ5MnFodmpNR3hDeDdFRF9odVotRnlZSGFNcVprXzdGMWZkZ0dldHI3bnVCM0NweDZFMnRETjdCdl9jLXpoTnhXSE1lOXlzMVQxN3JYZU55S3dEUG92alB6cGk5dGswaEpBUERFRzh3bHZOM2hvZTEtMWxVYkxGMFhWVkpWOENIZVdKVkpwQWh6eFhxVWgyeDRnQQ?oc=5) <sub>Haaretz</sub>

</details>

<details><summary><b>Aurora</b> (33)</summary>

- 📰 2026-12-11 [One Fuel, One Infrastructure Part 3](https://news.google.com/rss/articles/CBMijgFBVV95cUxOeXA5djRGTmhScnZVaGp5S0t6NXBJcWhVT012UFlTLWdIazFRcjUyWGlGUTdVMzVzaE0xODZ2cms1WWlmQ3ZLRzlNRXBOYzRldy00VXhRTGhETVltVHR5V0VHMG1Fd05fSjNjY0NmVmxBczdwamhCTjZ2bV9ENGtXUzNZYnFlVFdVSjdqM1BB?oc=5) <sub>Railway Age</sub>
- 📰 2026-12-11 [Global Level 4 Autonomous Highway Trucking Market Will Reach USD](https://news.google.com/rss/articles/CBMiogFBVV95cUxNd0M1R2tUMGdxekpzS050SThjS0lMVlp6bjdVZlJDU0dic0otUEhjNVFQZFJMR1AyVnpOTjNaRVlHdC1wX1MtVm9nNTFIVnJ2WUJiM2lXQ2dWLVRNdVdDdnRrTlhtSjFMcTNPYnJieHZZRmJCSV9WRHMyS0pILUxOMjBOUnJ0SXBmTlZDOUVRcTBDWXpHcHp4ZU1PT01qWW9GQkE?oc=5) <sub>openPR.com</sub>
- 📰 2026-12-10 [Aurora Innovation Falls 6% Toward Its Yearly Low](https://news.google.com/rss/articles/CBMifEFVX3lxTE5nTV9sLXY4Q3lWczVWRlJzQmhqRUJidUNMUHduUFR2dU4zNWQ3QVk4ZlBHUVdSdnlNazFHNk9DbHBZb1ZMbGVUbGRUWHU5SzY3dTdLVXg5dm9mYnlIN0dHSjJvUVV5Q2ZqbUhfNThFemR0U0E2SW1MVGdldGQ?oc=5) <sub>Timothy Sykes</sub>
- 📰 2026-12-09 [Samsara expands platform to manage autonomous trucks](https://news.google.com/rss/articles/CBMikgFBVV95cUxQRXBZSEkxdFlneFQyWFpTTGN5R2s4MXcxRW1mWHUxYnFxSXdVVEdvNjZtNHFucVNnUTg0MnlSRXFXQmZVWFpVbkxYWXRybEVPM0JFUHgxWUhzMzVRcC1qamxYYzN4Y2s3UWxKY0ZuX3NacUFMZjJ1TnpxTW1VZ0ZPSkU1aDRmaXVTWkNRVVVFUGI5Zw?oc=5) <sub>Truck News</sub>
- 📰 2026-12-09 [Pomerantz is investigating possible securities fraud at Aurora after the company cut 2026 revenue guidance by 40%.](https://news.google.com/rss/articles/CBMikAFBVV95cUxOT3NXb2JwcE5mOFNxT3JuTG5ISnB2Tng1dEQyWVhrVDRaUXNnR2hVeFMybjByZ1dfMTJFUHNoWFJZVlNfX1ZGajNLTWFaMXFkWjRUV2FlZmJyVFJXQnprbjc2ZDhfcGxPUTczNTVIYjdYX3J3YzNQamxOSWhYdkFxWVViSmNGY0xsVFNOWDNJMV8?oc=5) <sub>Pluang</sub>

</details>

<details><summary><b>Zoox</b> (76)</summary>

- 📰 2026-12-11 [You can now ride across Miami in a driverless Tesla Cybercab for only $5](https://news.google.com/rss/articles/CBMibEFVX3lxTE9HUmpwVy1MYm1BaGYwdVRHd0c1djIzUUxOc0hJR0ZsZ0x2RzI4WkJRdEh1bGZfMC1NR0NjNFhaNU9YaTFpX2x6RnVNa0paTlVCc2xRLXFvX3I2TUhpV2wxdlVTcmVoamVqUHlPYQ?oc=5) <sub>Secret Miami</sub>
- 📰 2026-12-11 [Hyprlabs Introduces Roobot Delivery Robot for Roads, Sidewalks and Indoors](https://news.google.com/rss/articles/CBMisAFBVV95cUxOSFBaOWRydTdmTnZCMDRwdk5fYmpQNGlGQnZlbmxjQWhoWl8zUHlMOWg2b0ZVSVdib05HMnFtUTY5TVVqVUpjcjZQYlF0cWlBZzY2Mlp6QWpERUR2UkxSSHBhYVFybHVjNndqVFF3U1ZPbWJkazl4WXBlbDZIOVBGUlNYbm9xUkpJVkFIUEVTam5KalpoamtQbGl4WVNVS1V5X0dJQUU5aWxjalNDZmxRRA?oc=5) <sub>AI Insider</sub>
- 📰 2026-12-11 [CPUC requires public robotaxi ODDs despite Tesla objections](https://news.google.com/rss/articles/CBMingFBVV95cUxPeHhiX0dpWDNrNm1iNUtjTktnemlEb3hBcWI1eHpvMFpDQ3MtYmcya0JZd1pLRzlkaFY4RFB5UzF2bWwtZTkyOUxjcHhQZ3pOZWtqU2Y1M1hOcU56NHJzWFZtSHhMdHBMdUVoVDNSYlB5NzdiX2hqUFloVlJ3MjJLS3hWZVpEU2h2WlU1M3YtWUVaY3MweHFycXBoaTdMZw?oc=5) <sub>Automotive World</sub>
- 📰 2026-12-11 [Tim Kentley Klay’s HYPRLABS takes aim at food delivery giants with Roobot](https://news.google.com/rss/articles/CBMi4AFBVV95cUxOdFBaOXd1OFh2VTVELVVqVjgxNVB2Z1VPdlZEcUU2UVdvVzQzMzhCdGNLT3IzWEt6V1NIVHdDNkZTWEpQdWdDU2RQUG4xUFJSbHhzWXZmaGJLR3RCTXlhNEF1RTlBaXQtSkpDVkxyTzJDOHFKaVZRNEpkdUo3VUhTZFVLZzVpWmNEYUVLQmxyeFZ4N282bVR3VUpqUEVydWZkZnM1akhpUWhSUXF5bnVBaVZJWnppVFZWdElIT3BFMnAzM1J4NXVxQldhRzBzWnhZcGg3d21PRDU3d25laW15Rg?oc=5) <sub>Capital Brief</sub>
- 📰 2026-12-10 [Congress Holds the Keys to Unlocking Driverless Cars Across America](https://news.google.com/rss/articles/CBMipgFBVV95cUxOdGNGRnlMLWFCUVdpVHdxRElzTGh1R2k0VjVFS1prdkUtcm9xcVQ1ZkRoQWV5Y1Y3MlVKaUxSREZSMTFpN2tkcWdwaS00WW5fX3lTRDZ4YzV4T3NCTDB4dExFajZuNHhnOG5henFkdnJfck1qbzJZSGJQWUNnVk9uNFNTSk1FNTN4U3NMbXhwRUtJbE83QWo0VkxxLXdFY1hyVkNVSUt3?oc=5) <sub>Center for Data Innovation</sub>

</details>

<details><summary><b>Motional</b> (106)</summary>

- 📰 2026-12-11 [How do rideshare drivers feel about new robotaxis?](https://news.google.com/rss/articles/CBMiiwFBVV95cUxQeUJvQnZZU3VHVHM4NWFSZ0QxVXktYVZJSXFkZlM4OGM4ODI5c0QxQXAtbG8zeGltMnpINlhRYWp2aUpPRzY4ZjZyenFBcklMVUt0NlRCNndOUHFMb1FXUUtZdUlEcjcxUXF4a2tBRmtmUEYyS0FERzRIbnVCSXRpeElzQTlCaXFSTG13?oc=5) <sub>Nevada Public Radio</sub>
- 📰 2026-12-11 [Uber’s Las Vegas robotaxi service: How matching works](https://news.google.com/rss/articles/CBMigwFBVV95cUxNLVJSeE9HMmZEOXdONXgya3AwYjJMX3VacDFRYzdEWWFLYTdtaDA1N2xKdmdYNmZrZkJNSjU0Szl1Zy1OSFUtcFRUaGVDcHY4djJsQ3JHM0N5T1NkaVhfUEV3YUhYWHFTSUJ3YkpSWHVDMENEd21COGc4RFpTSnI0RFBEcw?oc=5) <sub>NeoTeo</sub>
- 📰 2026-12-11 [Uber Brings Motional Robotaxis to Las Vegas as Rideshare Drivers Warn of Lost Income](https://news.google.com/rss/articles/CBMikgFBVV95cUxNV3ZONFFTR1J1WUxvQTkzUm1jSjcyYUVjdklSa0w5TUxPSUFyZEktbzlWcEJfa3V1VWdhWjZvbFVOZ0xjQm9OS2o1WG02YnJLT1ZZQldGRjNDSTg5M0ZuZFZ5OTZrdU1pZ0M2eFBMc0k1UEFDSFpXX29UOGNBdVF5UTQ2bm0zU0hIbm5GdTZvcEJXQQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-10 [The driver's seat is about to empty in Korea, and the taxis won't be Korean](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQOTZaOXl1bUlldHQzN3JDbXd5Y0Q5WjRlYlo1dVVBQkF1ZkU0U2VmVFNSSzFZUVpPTTFMV1FSQllINWRzdUxEd1ZvT2UtMmZuSHpsUWJJd1NkWFZFbll2U2MtOUxkbHVlSnMwVlFDd2RFNGQ0ZDlwSXFBcklKWkFUMWZQNFNCdmJMOU5rck0weFljSGJsNmRsSG9GSUJPRU5FN3RhTEdjb3hwY2syLVNWTjFVTG1JZWFSZ3pJWmtvWGMyVVk?oc=5) <sub>Korea JoongAng Daily</sub>
- 📰 2026-12-10 [“Autonomous Driving Is Going to Be Its Downfall”: Uber Is Down 13% in a Month. Is the Selling Overdone?](https://news.google.com/rss/articles/CBMi9wFBVV95cUxPOGNmck1CS2dDNnRlWlc4NDVnTGRhNHAza0lZOFgxZjR0QzBIU3RnWU4wM05PSVl0TWRrQm91bWYzMlRldmpIbmxOcHhXLXRRbl90T2N3eGdSeUtTRmYtajMtMWhrQkZkNDFhNTZmVmpkOE1tRHl6TlJMaWp6emlxNVRtVjB1R2dFM0szRFRKUDVNTHRuS0VuTUVsZTdKUllIRVJFdTB0Q294dHV0cHBCdTJkUEVWNFdORzU3Rlg0TmFRMUNLOHl2RkVOaFVKcHkyQW95Y3BoX2Z4djE2eFFsZ2k4cUNOelQxemMzcU9PbVA5bnF5bnJz?oc=5) <sub>TIKR.com</sub>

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
