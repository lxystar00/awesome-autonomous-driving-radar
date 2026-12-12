# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-12 · 1,373 papers tracked · 46 curated.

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
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 38 | [⭐ 220](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting](https://arxiv.org/abs/2608.22449)<br><sub>Wen Wang, Ruibing Hou, Hong Chang et al.</sub> | AAAI 2027<br>2026-08 | [⭐ 3](https://github.com/wangwen-banban/EMPIRE) | Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [SUV: Future Scene Understanding as Video Generation for End-to-End Driving](https://arxiv.org/abs/2608.03084)<br><sub>Yibo Yuan, Jiacheng Fu, Jiangtong Zhu et al.</sub> | arXiv<br>2026-08<br>📑 14 | [⭐ 23](https://github.com/ASH-2046/SUV) | End-to-end driving requires a coherent understanding of future scenes, yet existing methods model these scenes using task-specific heads and output formats, with limited scalability |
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

<details><summary><b>Waymo</b> (216)</summary>

- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-12 [Nobody Can Agree On What A Robotaxi Should Look Like](https://news.google.com/rss/articles/CBMidkFVX3lxTFBWNzI0bDJYOHo0d2w2OW5TZXFXTDJTcHZnQm9UazN0QUZDTlk1aEVfN21sN2lDWU55ajdlelZPSk1oc2JULWtWUk1JQ0FFcDR4bVBTN1Q1al9mWEFndmFjTG5uRnFMUDFCdkJzNzhHVlE4b3ZZWFE?oc=5) <sub>InsideEVs</sub>
- 📰 2026-12-12 [Opinion \| With Waymo mapping its path, Mass. faces a policy-making challenge](https://news.google.com/rss/articles/CBMilwFBVV95cUxQUUxCbkZpRW50eGowcXU3NlFfQXhrRXp5YjE0cTAxa3pjR3dwUGhNYUpIWlJzNW8yXzlzcEJ0QmY4eDhKRFJvUXlmSzFxdFYyN2hpMWw0VGU1NGJwYUp6OEs2eHJnU3BZS0FXaXFndUJ1aThTWkRPaHY4Z01OaGM1WTZLa2xZNVY2bDJfOHNYcjh4M0k4eXM0?oc=5) <sub>The Boston Globe</sub>
- 📰 2026-12-11 [Wells Fargo Downgrades Uber, Lyft: $64 and $14 Targets](https://news.google.com/rss/articles/CBMimgFBVV95cUxQbzB3d2FLZXlHWTg5NmpOeGY0N2dhZVpKMTBiSWtpUU1ZZWVYTFp4THc0cHBCSl9CSXRWN1I0emtXT2ltTUdYeG1ySlFlR0Y0ZjZiZnRNV1pGOGpHQ3g2MDNaLUNEMnpWT0RxcTNMS2thbEpqM2FPUTFQRlUxU05ERldOYnpQcXFlWkZWYUk3b0xfMm5nM3pqU0JB?oc=5) <sub>shattered.io</sub>

</details>

<details><summary><b>Tesla</b> (349)</summary>

- 📰 2026-12-12 [I tried Rivian’s Tesla FSD challenger. I'd choose Tesla, but Rivian's progress is impressive.](https://news.google.com/rss/articles/CBMilwFBVV95cUxOaDg4VklDSjNmdVppNDdLRmVJeF9xODRVaEY5ekxoTzYtTWllalo4Mm9MVHFPM0xhT1dmOFZlWE5mVDRuTVpfcFQteUtzSHNXTUtIRmJicU5DZWJHUXU5eGd0T1dqcWtOVDV4Nm5TY1RBX2drdWZiRUIyN3hoemFxRUNvWkRURHRDY2d3S1NQYmhqcThxZE1V?oc=5) <sub>Business Insider</sub>
- 📰 2026-12-12 [Tesla Says FSD Coming ‘Soon’ to Four South American Countries](https://news.google.com/rss/articles/CBMimwFBVV95cUxPUnM4VDU0bTFoZzZfMV84ZGN1TF9zVU5hWS1FQzVsWDF6ZEphb01adDFfZGNOS1NrdWM1RG1sajhoWEFJYzdMUi1VNjRITE1Eam1ZSXhRM1lsS0NlQWl4dWlEekFHSlZzaXdDXzYtVHV4TVNwbk5CS28xQ1k0SllrTkNPUEVmWnhWdkxOSVBVTHpySGg5bll4NldtWQ?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-12 [Tesla Austin Robotaxi Fleet Hits 2,295 With 335 Cybercabs Added](https://news.google.com/rss/articles/CBMinwFBVV95cUxObmxQX2x5V2o1Tk8tal9ocFlRYS11UmdGT1BQUzVVbmpqWDZKTEVONE83T1lMUlVIQW53UklnNFRkLTVzSzd2Y0p6TXNWRlBDTWtQYkxpZGY0RXRsTFQtd0U3MnBZQXJ0Y01Qa2Q1UTJpVDVzWFdEemJMZUdKaGh1b1MyWDJJQXI0RDVPN1ZyQmRMZkFIb0E1X09QWC1UR1k?oc=5) <sub>BASENOR</sub>
- 📰 2026-12-12 [Tesla Cybercab Launch: 2 Seats, No Press, No Stream](https://news.google.com/rss/articles/CBMingFBVV95cUxOTGMwaG5RREVhc2hLMXZEbW9sVkF1bGhfbTVJdmNDek5RMlI2bGx5YWtxeTBkOE9jYnJQMW54TGlnVDBENEIxOUY4NEJ6Mm5KSHdfeWVoMVlrS2NYTHozTXF3dW5NaUE2RTVyMjM4d3N5OGQxeWI4R3BPYUFOanBpbm1Eb3VzZGxJbzdWRF9ORFVpbUNIRXFiUWZzMHF1UQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-12 [Wells Fargo Downgrades Uber and Lyft Over Tesla Robotaxi Threat](https://news.google.com/rss/articles/CBMiwAFBVV95cUxQeGF3Y2xVOVJ3VHl0S3VoRElCbDdpMUhxZlE0S2xkWHR3czlaYVAzWmRzU3RkaEtLNzBFdFRKZE1YQld2QTJFMUZvYnRhNlI1TzQtZ3lGS2NsSnNUNVBHRVNFMVloTURxa0ZUN3hlSlRFNnYwVXBqakF3WDg3U2xkbUZGU2dQZU9DVjNWejRHdW5XN2JGdGJfeXh4bXEyUDJsYmtEMFU3aHo1U0pjR19TdGl0aUhlOHRBMTI5YzVONEs?oc=5) <sub>TradingView</sub>

</details>

<details><summary><b>NVIDIA</b> (232)</summary>

- 💻 2026-12-09 [NVIDIA/halos-safe — NVIDIA Halos SAFE is a safety evaluation framework that accelerates autonomous vehicle validation with simulation-based NCAP, DCAS, and SOTIF test suites.](https://github.com/NVIDIA/halos-safe) <sub>GitHub</sub>
- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 📰 2026-12-12 [Nvidia's latest Geforce driver was eating my SSD alive until I stopped it](https://news.google.com/rss/articles/CBMipwFBVV95cUxQTE5PWWZTZTlTUU1meXRnYXR0TDdLQkhLd0dRcHJOREpUWWc1b1lEaWdpUmRSbGRYbVhRZVQycW9jYjBZY2E5NkJRa1hHb1E5cEJNR05YS0RCRlFOUlU4Z1ZuRFF6SmVjWFpyNzIwazZUY3VIMW9leXhneHpuUkN0QnpNdmNZeFZtNnNoX29sZndUR1dqWDFUUjR2b292cGJpSGw4bXZfQQ?oc=5) <sub>XDA</sub>
- 📰 2026-12-12 [Developer Rewrites Counter-Strike 2 From Scratch, Achieves A Mind-Blowing 945,000 FPS On A Single NVIDIA GPU](https://news.google.com/rss/articles/CBMixwFBVV95cUxOT2l4c3pBVFJQR3dVUGN1RzlKUktIQzFCSmxISzY1YnpLdktmd3locWxKbmYxd1B1c0QyS1VCdW5sTmszRDhRSUh1TFY5X0I5eUtHTHF3akhKVE5ISUg3OUM0bC11MzM0Y296RGFqR2NJWlV1ck9jNnNCUHBCSjVYbDMzRXY4OEkzaTFTUXI2c3Nzbmc4bmRRTjZPVTV6SWpCSzR0QWdfYkc4akxaOTdfNVFnUklwZDIydFRvdnZRX1VOQWJ2emdN0gHMAUFVX3lxTE1YV1lYeHF2X3VDZVctcTBSU2RyRU13LThjYWZDTVowZkI0XzhCMkhNTWlCSTdjOERfemQwLXJzRnROUUNrNUhFVW5zWlRoMm9qOXJYT1JrYzhHdlRkVVpSd2pLV2ZkT3NqRGNqZWJSNnQ2bTZ2ZzYwT2JuRk5BTWE2TnlVeTdrUFVFNGdfbnVENmpvX05EOG9iM0Z5UlpkLVMwLUd2LTJuWVMtUHJxdXUyWTVGQjZaY2pYVnlYVU9fYXNFdi1LRG0xU3JPdg?oc=5) <sub>Wccftech</sub>
- 📰 2026-12-12 [RTX 5090 vs 4090 Power Draw: 573 W vs 420 W Measured](https://news.google.com/rss/articles/CBMihwFBVV95cUxQRk5pZ0hOSWNOMzU5elR6UWZfZ2RrU2pkelNacjd0RGpoTW5qOHl1ZXlaWTd0M202WHFXWUVmSGhDbGJTMDdiaW1Gd2JfREViZHREbDVUSzdtQmxyNzRHNVZLcC1iaHVLeE9sRkdPYkZXb3ozQjV6aE02U205WHFhTHJNcjZqMFE?oc=5) <sub>shattered.io</sub>

</details>

<details><summary><b>Wayve</b> (33)</summary>

- 📰 2026-12-12 [Wayve and Valeo Build the L2++ Stack OEMs Can’t Ignore](https://news.google.com/rss/articles/CBMijwFBVV95cUxQUDRrd185OFNTeHRGa1dxVUliWjdGZXl2UnA4YzB2bzJHV09UNVlUNEpGMVBBSDhKUFpYVXU3bVZsbGc2VU5OYW9XNEpSbGJTeFc2T1NrYXZpZzJITFhYZTNFUnZtUTl0ZzlHeFNBQUMtZHVfVVRtUDRiNDFNaGtlME1KTFVpWGJKQjRQNVhrbw?oc=5) <sub>The Futurum Group</sub>
- 📰 2026-12-11 [Valeo and Wayve Partner on Mass-Production AI Driver Assistance Combining Driving and Parking](https://news.google.com/rss/articles/CBMidkFVX3lxTE83Y0lveHRRLVhHV2EyVWVnVjVJN0V5QnhLMzJfci1iM2g1R0otd25VblZDUTI1bFdvckZXMEtWbEdjT3ZocVJXSGZhZVBsX2ExaWpMWlJncnhHWHQxOENPc2poNFU1OXIzbVdOWlFQNHJYZjdxNXc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-11 [Uber Faces Downgrade as Robotaxi Competition Grows](https://news.google.com/rss/articles/CBMirwFBVV95cUxPSmlRVk5uYlhrbFNyWXY0M3ZGWGNTRXdsTW4yWDZZeHFIWjJJa2I2dU4zVHFSN3RST09aOEJ2OHNRekJyUU9fR3RfbnQ1dlBXbWVRYUNQMzBLaVRia3BUTFVlai15cFZsdTAyQVBlSzJDc3JMSlFiSDBhN0hKdktmUFNia0tPeHlIdE9iU1hQWXo3eklYV0U4bHQyMEF3d3B2WDhLeXZGQmt3UHUxWTRN?oc=5) <sub>TradingView</sub>
- 📰 2026-12-10 [Deep tech investment surges as UK startups attract $33.2BN in VC funding in 2026](https://news.google.com/rss/articles/CBMirwFBVV95cUxNSUFzbkFKOGx1U2hwdVlZWmxlWHZ0R3FSZ1k0MEc5Uy1SbTNRdHVmcHRBRzZQcWRKQzZrZVZwblNwdjdqZzB4T1hQeVpHM3NueFJVaHNhWGdoSVozTmtSWGtzV05RWG9WUkcwUHdqcmEwZXVVdGx6MU9KalVVRnlwa0FDNWhFcEt0TjlZSzJzWDFBczRRMUV1SnJvY1ZrQ3F4LXJpcTR2cjRONUptYWhN?oc=5) <sub>Startups Magazine</sub>
- 📰 2026-12-10 [Valeo and Wayve Partner to Deliver Production-Ready Point-to-Point Driver Assistance & Parking Software to OEMs](https://news.google.com/rss/articles/CBMi0AFBVV95cUxQM1c2OVpTREhGZVh3OTJfa09VcE1tb1Y4TWFDbi1rRmxOWFZoVjVXd2xoNDRtRlBBWjJfT19lY3U3Umt3NklBZXhYNHRkdzZhd1pIZlhFZXNwNlp3TW1KTWIzZjB5NXJCMzF3NkhEbUxRT3FIUk5DVnVqOFYxNFFvM2ZpQlZuM0N0RTQ0NmpGbmNzNTJIbmQ4eVRQVlA1eVBBd1hXM24tbVdRR3FjM2EwRDFBbURxcVV0Rzljai12bkY4RGt5d0xqSjB6Y0M2ODlq?oc=5) <sub>Valeo</sub>

</details>

<details><summary><b>Momenta</b> (176)</summary>

- 📰 2026-12-12 [广汽传祺向往S7 PHEV推送OTA 7.0，同级首搭Momenta R7世界模型智驾再进化](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1MSl9NYWltZWpwa2ZwNk1zY2dndmxCeTNMaFZBR1hlY2FiRHdYdFQ5dFdZNlFQbE0yNkNQMV9Kc01YSE1zM195TzB2V0JSc0F6cjdBSWtPVjBWRXM?oc=5) <sub>网通社</sub>
- 📰 2026-12-12 [【视频】13万三车横评：NX7、家越07、Lafa5，谁的短板你能忍](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5PSV9fM3VlVnI2R0xubjV5TGZlRVlacHpPa1pYOTlCbjZ4aEZMR3lRUkM5c3ItaUVUcWFuMjkyTlctd1lfQ1cwWDB0VjhyZ25Id29sZ05pOTU0ZjA?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-12 [上汽大众ID.ERA 9X测评值得买吗？3个维度说清德系增程旗舰的真实实力+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE9WWVEyZUNtX3lnOEFNczAwM1hjZFYxSnhtQVhtaDNEMWlqUTM5MUZrWHNHR2lUTG5obFdZOXZzczFiX3NESG1YWU03QUpsUlE4dE51VGFoaHRUNC1wV0k0amNJOFBUbWhiSmxGQ1VXRGlfQQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-12 [差价各1万，日产NX7三款配置怎么选](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9lb2M4VkQ5a0JsYXJZYkMzNjN3aGcwVGxNdlhJRmI2YVNMbmNsNENwN2lYTUdjTDRQcTlmTDhDeUxjOHlPNFJfdF8yNDVhaklkdGE5Q2c3MEdTa3M?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-11 [全新智己LS9首任车主，智驾终身免费！](https://news.google.com/rss/articles/CBMijAFBVV95cUxQZ2Q5cGFoOVdPeFZmT3JqNV9BSVhOSjcwRTRKU1dOakRqSm9MS2VJTHUwSlk1T3UzV2dKQkJkeng2SklsNE5pdEpVdEJaVDlqNGVFRjUzMVhEQ0hUaDZFSzZ1eHdJM0YwMzROS3p3SXBRUTVDZ1BKcl9pWVo3YlRGZ3o0YU53R29tNm5LbQ?oc=5) <sub>Sohu</sub>

</details>

<details><summary><b>XPeng</b> (341)</summary>

- 📰 2026-12-12 [Beijing Launches China's First Dedicated Insurance Policy for Automated Electric Cars](https://news.google.com/rss/articles/CBMiXkFVX3lxTE53eE96VWR1VTFKSHFVYzVYc3N6cnhtanFvMEVyZUt3RnBKc0JhRTFUR2xRZFhvWVV6NWtEd1dvMmlndEozdV9OQnJTZU4xRFlIVVRGMno1WWVPOG1jSGc?oc=5) <sub>ইন্স্যুরেন্স নিউজ বিডি</sub>
- 📰 2026-12-12 [XPeng Opens Hong Kong R&D Centre at Hong Kong Science Park to Focus on Robotics](https://news.google.com/rss/articles/CBMifkFVX3lxTE5scjFXWWtmMjcxSWUxU20wbGt4Z2p6dlQ4UkUyaDF1SEYtQ0U2emt0bzZIc09lRVZLenQyaFBxWFlEZ1NYdnNQa0RFdEFSSXFZSV9xUE1hR3RGamdsU2FJN1FodWlsQTR3THh1bEg0b19DR0ttRnBVMXNTZUM0QQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-12 [多家车企智驾开启收费，订阅模式或成主流，L3更有“钱景”](https://news.google.com/rss/articles/CBMiYEFVX3lxTFByal82NGJfSzh3WHhWZnNWRm1ta19mcDZZSXVWa3V3Y3ZpMi1HdjZTUzY2cGxTa3pDWmNoSTlwVWRfc0ZtOFBQaFRYbnRTNGxTZUpPUnpMR1FValFtdTdsVw?oc=5) <sub>东方财富网</sub>
- 📰 2026-12-12 [13.98万起的大五座怎么选？小鹏MONA L05与深蓝S07、零跑C11、别克至境E7四车实测思路+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE9vcS05Z2dNdnRtQWVrODRha2JRNFFDcXJsRTdLenFiQmtUTjlKQXhwWUNlUWxYb1F1dmNXbVdsVTVUWFdBaXdQRmtGVGtiZmFuWEV5Wm5XZUJwaDI5RTM5aTZCc3BxQncxdFZ1X2ZsMzhVZw?oc=5) <sub>新浪网</sub>
- 📰 2026-12-12 [预算15万想买全家大五座？小鹏MONA L05、零跑C11、比亚迪海狮06三车空间智驾横评+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1wNUhpLTllaEZ4dHNwLXhsc0pwUzdmT0xNS3EwMGtlV19iZVZJeE96SHFudE81RG9lMExYMkJsYjVSZWZJSUxmS1RsQm45MTBKN2pZRDRNaGlGRC1fWlZN?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Li Auto</b> (178)</summary>

- 📰 2026-12-12 [Beijing Launches China's First Dedicated Insurance Policy for Automated Electric Cars](https://news.google.com/rss/articles/CBMiXkFVX3lxTE53eE96VWR1VTFKSHFVYzVYc3N6cnhtanFvMEVyZUt3RnBKc0JhRTFUR2xRZFhvWVV6NWtEd1dvMmlndEozdV9OQnJTZU4xRFlIVVRGMno1WWVPOG1jSGc?oc=5) <sub>ইন্স্যুরেন্স নিউজ বিডি</sub>
- 📰 2026-12-12 [理想L6全能四驱SUV，日常用电省钱长途加油说走就走](https://news.google.com/rss/articles/CBMic0FVX3lxTE1JUkt1RE5mRXZEZEZLcTNlNmxRSmttUTRYemVjQ2hkNG05R3RZbm5UUWxrOV9wQ0RmVlhNNTYyTjEtRkR3dEt5ZnVGR3BzS3BtWWU1Yml4N0tNV1JhSHlUNjU1VUhPLU9TcFVKalNQNVFVSTA?oc=5) <sub>新浪网</sub>
- 📰 2026-12-12 [25-30万自驾车推荐哪款值得买？3个维度说清家用SUV怎么选+FAQ\|多车导购\|suv导购\|新能源\|理想汽车\|问界_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBmS0lIMGR6amRibHFNN1FQcEdjOTl0WFJUVjR5VXdhQkdvSDduTnNPZFNWRkxPZ3pYaDRwd1AzZVJmZ2xIeF9XYkpNZVpsV3cyMXhIWDU2VVNhYThpMjhR?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-12 [理想ONE停产了还能买吗？2026年配件售后与二手选购3维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE54NWRPNDZuTnlqOTBXVUlvMlY4OG9SeHJNS1dKR1RPY1ZXaHlXNW5Pdk9Fb09feVNISEtGYi1MRDFqb0Q3Y2NmcFpwb1JJdktVOFREVHlNb3k4ekx3anBV?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-12 [30-40万车机流畅的车怎么选？问界M8/理想L8/蔚来ES6实测横评+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5VeWpKOTNGb1NiVUlKSWxudUw4dDk2TEs1MlRGQTV4YlhTLU9ZTTJkZC1vMHBEYVRUaFZVN2llRFdHTFR0OXdjMmxRTlhRSFFfdHRYVGFGTXBWZllQdTdr?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>NIO</b> (246)</summary>

- 📰 2026-12-12 [Nio Firefly launches Glow Rod collector's edition limited to 3 units, sells out instantly](https://news.google.com/rss/articles/CBMilAFBVV95cUxQWnNVaVMxbGpBYUVDV05VOEVPMW5jNV9uSlpiNVRpdjJlc3hfR1E0VEdmWDFwZnJ4aXFoODhlOXpWaFI5MTJDUFpaRGw3bkNKY3JCLU43Y09ydjEwUW1JX1FqLWVHWUxyV0REZWxTS284X0NTanRKU292ZlVjM2J4SVlFb2plbkl5amN5U2czUFpyVklz?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-12 [China summons GM and other US automakers, criticizing firms that benefit from ties yet make harmful remarks](https://news.google.com/rss/articles/CBMieEFVX3lxTE5YTlVtNm9CQWtZMzkyNTMxYzJTY296d1FDb183OUVua3VDMHk1WUlFRnFKRlF1dmtBaVROLUVOcWxkU0JiT1V4RHRiV0laNHpoNTQ0TkJjdDNtMUFwbkxBS1JVUEJBLVk0NHpqQWVWanF3cXhnNFNQVQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-12 [Beijing Launches China's First Dedicated Insurance Policy for Automated Electric Cars](https://news.google.com/rss/articles/CBMiXkFVX3lxTE53eE96VWR1VTFKSHFVYzVYc3N6cnhtanFvMEVyZUt3RnBKc0JhRTFUR2xRZFhvWVV6NWtEd1dvMmlndEozdV9OQnJTZU4xRFlIVVRGMno1WWVPOG1jSGc?oc=5) <sub>ইন্স্যুরেন্স নিউজ বিডি</sub>
- 📰 2026-12-12 [Lynk & Co launches flagship 900L 7-seat plug-in hybrid SUV in China starting at $43,200](https://news.google.com/rss/articles/CBMic0FVX3lxTE5rQ3FYS2tPMGRjMHhvam9ZSV93R0lXTlJoNEw1Y01XeVBHN3g4UXdpREl1cWtPNmtMUEVFQVM2ZS00dnRSRmV0Um1NMFBVWlg1ZURPQUVHUEZkcDhZM2lqRGZjX25CcGVqR3Bzc2w4MG1BTUU?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-12 [【视频】买断ES六。五万多选配稀有，在大Np智驾买断！值得推荐！](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9xQjNldXl1UEt5TnNPLTRRMFpmMnV0SFFwRjk4aFI2R0txeXF2cFJhMWw4STlRZ2lCVmlFQ24wUlFFM1FVYnhtUHNsdDRWTkh5STMxQ01MS1VaLVE?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Huawei</b> (339)</summary>

- 📰 2026-12-12 [China summons GM and other US automakers, criticizing firms that benefit from ties yet make harmful remarks](https://news.google.com/rss/articles/CBMieEFVX3lxTE5YTlVtNm9CQWtZMzkyNTMxYzJTY296d1FDb183OUVua3VDMHk1WUlFRnFKRlF1dmtBaVROLUVOcWxkU0JiT1V4RHRiV0laNHpoNTQ0TkJjdDNtMUFwbkxBS1JVUEJBLVk0NHpqQWVWanF3cXhnNFNQVQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-12 [Nio Firefly launches Glow Rod collector's edition limited to 3 units, sells out instantly](https://news.google.com/rss/articles/CBMilAFBVV95cUxQWnNVaVMxbGpBYUVDV05VOEVPMW5jNV9uSlpiNVRpdjJlc3hfR1E0VEdmWDFwZnJ4aXFoODhlOXpWaFI5MTJDUFpaRGw3bkNKY3JCLU43Y09ydjEwUW1JX1FqLWVHWUxyV0REZWxTS284X0NTanRKU292ZlVjM2J4SVlFb2plbkl5amN5U2czUFpyVklz?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-12 [Lynk & Co launches flagship 900L 7-seat plug-in hybrid SUV in China starting at $43,200](https://news.google.com/rss/articles/CBMic0FVX3lxTE5rQ3FYS2tPMGRjMHhvam9ZSV93R0lXTlJoNEw1Y01XeVBHN3g4UXdpREl1cWtPNmtMUEVFQVM2ZS00dnRSRmV0Um1NMFBVWlg1ZURPQUVHUEZkcDhZM2lqRGZjX25CcGVqR3Bzc2w4MG1BTUU?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-12 [华境S五座版12月18日上市：华为乾崑加持，重塑大型豪华SUV空间格局](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9VaFZJV2hiUGxkc0JoRGZuRXhoOW1Mc3R6aG9BQ1RMQmhBbGdueEJWWERFR3RldGpiQ01SOXFoN1ZwRUtCcFl4WHdGUWZZS2NuUmU1U0JqMlE3Wkk?oc=5) <sub>网通社</sub>
- 📰 2026-12-12 [30-40万智驾好用的车推荐哪款？3个维度说透华为乾崑与燃油智驾之争+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBnUDVWdVlBVTlIcl96clgwaXJoM20tRWNQbEtuS1lsUF9kOTBFN2llREd2VEN3NnZMZkxjTG9haXd1Zk1jS09nQ1ZQN0xDbk0xZjhEVlpCNG5xOTQ5V2JF?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Baidu Apollo</b> (34)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-12 [1.9 元运费跑20 分钟？这无人车是来送快递还是搬家\|萝卜快跑\|货拉拉\|无人车_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTFBTNHFkWHc1UzNQOGctYTR5MjVjeDAyUTBUaWV2bWVDcW5PNE9rbVhla2R0VXE2cExueW1HY01CWjJvU0FfNVU1WU92c0tucjhLVGxyMXJhX1NiQXhPYlo0QzlUbw?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-11 [它石智航完成股改 百台机器人进安波福8大工艺](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5hYkdSUWRhQ0NRY1JxQUlHRXZpUGhuemJFckhjSEZjdkZMSEZ6czRyQWdjQlE2N25SRXRGankxRjdfMnNmMWc4a0s0M0lZQ3Z2UUZwSklucFlNZGs?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-11 [How India Is Mastering Complex Smartphone Manufacturing: Ashwini Vaishnaw Explains](https://news.google.com/rss/articles/CBMi7AFBVV95cUxORGFjWFE5YzI4NzBRbWVRNEdpVmFaZ2tsSEpjZ09MY0NJOEt6WWo5VVJUSFoyTkZrYVR3MlZMMEFZdEkxdGtnb0swRG1QS21qLVp3SS13TWJzLW5JRFhUUGZteWxjTlo4TDMwTEpEclJSSkV2UHRxV2hFUjkxN00tNGNQVnJoTGdYVm52b1pURS1OS3daRUtuNmRMd1NzRmZ0MVFqWnRWUExCRTEzdHhrd25TdnFWOHhGM3pBOWdhMWVCMDlGVF9yVVBNVFpIUzVuejRGTDZPN3RKdUVva2xaTU1TeFZOc05rZnQxTg?oc=5) <sub>Business Today</sub>
- 📰 2026-12-11 [钛媒体「最佳AI产业公司」揭晓｜2026 EDGE AWARDS](https://news.google.com/rss/articles/CBMiY0FVX3lxTFBZSThvcDVSZ3BrVVRTOEdnc1pYQ01BWDBDdm5nbVF2SkFzUnFTTEdRSXZmT21jX2dHOWFtQXBQbDNoVWNBTW4zQjlxV1J4Vk5IU09nRnNkZVFvdGNIZFByYmd5WQ?oc=5) <sub>潮起网</sub>

</details>

<details><summary><b>Pony.ai</b> (146)</summary>

- 📰 2026-12-12 [Abu Dhabi steps up driverless car testing with more than 3 million km on the clock](https://news.google.com/rss/articles/CBMi0AFBVV95cUxNbFRDaTFDTVFXc1d4eGNtREwtTVhLTG1NNUFvbmVaS1dJdzFCTDVRakJVZWctZEM0Tlk0cVZmdDJFOHRoNW9RY2tBODhhNThTc0RRSy0xek03eUJvT3ZRSy1ucVBtakdhOUUwQnh0MnhRN19INFdYRGVkODY0OXQ5cG80SXl0Vl82TW9vYy0zdGtic1lpdTVGR2hCWjNvRTQtanlibWN4MmhsWmYtbnRLSjhqOENQRUlTa0d6Y1FpNjNEeHJINWttQ1pKb1IzZC1N?oc=5) <sub>The National</sub>
- 📰 2026-12-12 [Zhang Yubo Net Worth: $1.7 billion (December 2026)](https://news.google.com/rss/articles/CBMiXEFVX3lxTE1McDIybnRWNzNnZFJvX1hxUU1ZMkxVNmNrX2tvbGVzWm4xTDh1YUhPVldaQmtkZkxDUGNqbmJsUkVxZmhkb3ZneTZWWFQxYzhXS3VDTHlUWUQ2X1l1?oc=5) <sub>CEOWORLD magazine</sub>
- 📰 2026-12-12 [美股科技股大反弹，戴尔科技逆势跌近9%，半导体大涨，闪迪股价巨震，博通涨超8%，中概股走强，爱奇艺涨超13%，美联储官员呼吁继续加息](https://news.google.com/rss/articles/CBMiYkFVX3lxTFBURldmV3p0b09KdUg1ZFlsdXdOTURaSkVnSHk5bUVYM1kySDlma20wRWFybGRUTnFYbnN5VzV5UEZIVVBESWRkYVA1XzFpMmdZcTBqMEhib2hsVGF0NkNScDNB?oc=5) <sub>同花顺</sub>
- 📰 2026-12-11 [纳斯达克中国金龙指数涨超2%，JDZG涨8.33%，小马智行涨6.94%，理想汽车涨6.39%，文远知行涨5.52%，蔚来涨5.44%。](https://news.google.com/rss/articles/CBMiS0FVX3lxTFB3dnlua2xEcVFPaG9aRjVtN0doTWRmNUhkN3lhckVtLTduLWJyVk5vZklsS2hrcEpFY3c0aXZLUENZcmhLdVZyVWFWVQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-11 [广州超500家优质企业携逾1.6万岗位赴鹏城揽才](https://news.google.com/rss/articles/CBMiaEFVX3lxTE12M1hBY0Ewa0ZNcUNyOXFUY2NNQjhpbGF1Y1RsYlp2WGpoZ291blZmV2dJUzRRbDNIcVZETXFLQVFHVmh2dFRfVVlPQ2IyTDZyZVdldXJCSU1ER0stRElrOEx2ZmV6VmZy?oc=5) <sub>广东组织工作</sub>

</details>

<details><summary><b>WeRide</b> (173)</summary>

- 📰 2026-12-12 [Madrid Robotaxi Testing: What Spain’s DGT Lists](https://news.google.com/rss/articles/CBMihgFBVV95cUxQZzFHcWJZb083blFmcHh0dVFWT2dNSGptbzhEMW1WXzVHRlN1eFFJT0h1amVBanZjdXJ5eGYweTNkUXIxajZoRkR4Zm9rQ3VjMU5uTXl4QVlOcjFEb05mVTV6TThvM1BidzB2Y1hnUjNab3ByQzhsVU5VS0lEb2hVYVhwRWpPdw?oc=5) <sub>NeoTeo</sub>
- 📰 2026-12-12 [Madrid becomes a test ground for DGT-approved robotaxis](https://news.google.com/rss/articles/CBMikwFBVV95cUxNTHF1RnNBSmgxaldKbVZIc3JCYmoxX01NT1Y4akJScTZZeVN5TzJDd0lseGI1QmNQY19lS1VtR2hmaFk1UllRMGdSRU5tYXBPdFhpN2NrRy1tVFJNNTI5Z3hCMXBucVBpSUpBTDMzT09NT3d4TzAzb1RDcnI5NXNNYU5yRXRZUnFrY0tMMjE4YVE3dzQ?oc=5) <sub>RUSSPAIN.com</sub>
- 📰 2026-12-12 [15-20万带毫米波雷达的车怎么选？3款满配车型一次说清+FAQ](https://news.google.com/rss/articles/CBMidEFVX3lxTE1tUTdtcDRyN1RUSzUyMjF5eW1YdzU4RVdzVkt5NXZBS1hoRU56RnZaVVFDUzZTcms4dTJWWW11RkU0RlNCNGlQVGdpaGNjUFRIdWJOTkszdldfNWh5MlU3TzlPRloyejZPRm4xOEd0Q0JKUTZy?oc=5) <sub>新浪汽车</sub>
- 📰 2026-12-12 [【网通社快报】广汽埃安2027款AION i60激光雷达版上市三个月累计交付突破20684台](https://news.google.com/rss/articles/CBMiTEFVX3lxTE12V3pZWWZqTENsT0VpTmNWOXFncUY5VFZwR29MeERzaHVDUTNMVHo0SzluT2d4TEs3VUhZRFVCRFlhNXRIcFhzMnR3cFE?oc=5) <sub>凤凰网</sub>
- 📰 2026-12-12 [广汽埃安2027款i60激光雷达版上市三月交付超2万辆](https://news.google.com/rss/articles/CBMiXkFVX3lxTFBwRlZobUF5NWdQTFRxdXNLY2FZUjJ4X2JEckdpWE85Vmc5akZRemx5NGlOdS1JcGIyZVpGNFY0TERSV2Jtd1hsbzVXTEpZOFJ6YW1rMERodzJta2pPUUE?oc=5) <sub>DoNews</sub>

</details>

<details><summary><b>Horizon Robotics</b> (118)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 📰 2026-12-12 [Volkswagen Group to Co-Develop In-House Software-Driven Automotive SoC "Lambda 51°," Turning Dresden Plant into Semiconductor Hub](https://news.google.com/rss/articles/CBMidkFVX3lxTFB0M2FRVnE5d3ZpTEVrc3ZvZ2JsX1ltRWhxTjdtd2RuemZScy1QdHNfVWx6R2xtMkNlUGlPOS1CelBwRXptdG5qMTNBVzVrTHduWXNKcnd1MWtjQnU4TkRnRDVDMnJLR0l6Y2Vfc2dXRV9FQ3lvQ2c?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-12 [#仰望U9加入地平线6# 你喜欢的初号机，哦不仰望U9，现在已经加入地平线6。 ​](https://news.google.com/rss/articles/CBMiY0FVX3lxTE83Znctb2xlVUdacGZqT0t1dU5xWm1XcmlWYVZ5cWtpYkRsVEM0cWYtTmswcWZxRmtXQkl1T0x3Z21BZm1LRVhRNDhyLTJmT0w5NlQwQ2RyelE5clNGV2FpQUxYWQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-12 [标配激光雷达的车推荐哪款？5款热门车型硬核横评+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFByN2pRUXA2OFpvQkhqMVViajJ0VFJ2a2g2V09QZ004eTRPZVdOb2ZNNWR3dG1LWjdNU3pWbVEwT2NQZ2FGMkxLVlVPeG1MbU5BU3lVdXF5dndLSjd3clVn?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-12 [四款方盒子SUV智驾横评：高速NOA与城区NCA兼备，旅行者7把好用落到配置表](https://news.google.com/rss/articles/CBMiX0FVX3lxTE0yNlRYZjAwdzZCTkl4YnhYSVlqYUZQcjg5WTlUT2s5Q3RNWU9Lb0RVeUhvMUdNM0F2U2w2S0xKNG1OSG1vMVVBdmd6cW1lTEE1QkkxVTFKMzNQaVZCbkd3?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (21)</summary>

- 📰 2026-12-11 [哪些车有VLA模型？小鹏/魏牌蓝山等4款量产车3维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5NbU1MYXpERVM5T0U3VHFqY3NOZ1dyc1FzS3Z0eXdrbnA5Q1JkdzF2eENwbHk2TXhLdE5EMmZ4Ti1tclZuOUZTMU1XbV9FVzRuUDRGeHFnZVdoYXlPOUFF?oc=5) <sub>新浪网</sub>
- 📰 2026-12-10 [【视频】原版原漆一手车，零出险，查博士报告双S](https://news.google.com/rss/articles/CBMia0FVX3lxTE41SDR2ZkxyQ1hpSUpNWlFPWC1NMDkza1Y3V1JzYXlqS3hvNlpBRkx4OFZGZ04xYmRtakkyWHJoa3IteVctYUhBWDVUQ2hnVllKZ2dLSnZJMWNFT1dadEJfbm5SMjVyMGRldEYw?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-10 [哪些车有VLA模型？从10万到50万，这5款车型值得看+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBrbVlzV3VJdDVjTVUxTTNjaEp6TTdlc2IzUG5NUHAzRzFzcWZZVllYSkVrbEh1b3N6SW5VSGpBS0FmVE1JTTU5R1V3dGFERDJNMW5oRzVCMkI2cTgwUFE0?oc=5) <sub>新浪网</sub>
- 📰 2026-12-10 [DJI大疆发布Osmo Pocket 4P增距镜，拉近远处精彩](https://news.google.com/rss/articles/CBMid0FVX3lxTFA4YTB0WjFybmZZckRUV2thLW1EVzBSbmprM3J2cGhWclZKSXJLWFNxdUhyQTBBSVVPYnFjQ2R3ZE1haUdQZnEwaFFhZEROY0JCNXFmczNJRzJSVUhrTTFmWHZKLU9KNDNNUEFyWGkwZDR4VzFqTW9B?oc=5) <sub>雷峰网</sub>
- 📰 2026-12-10 [特斯拉 FSD 悄悄入华测试之后](https://news.google.com/rss/articles/CBMiYEFVX3lxTE5Nb3FWNG51QUpJX3lzRm1Ed0FkR0ZhdXVMd1N5dU55M0k2V0NIcmxlWjFXd0U0LUgwdlRYekpZTDBOY3NVaXdNSWZ5bTlzdXRUZngyV2pvNEd5Wk9NRUNoUw?oc=5) <sub>信息化观察网</sub>

</details>

<details><summary><b>Mobileye</b> (15)</summary>

- 📰 2026-12-11 [Buying a Car That Can’t Drive Itself Will Feel Like Buying One “Without a Steering Wheel,” Says Rivian’s CEO](https://news.google.com/rss/articles/CBMi2gFBVV95cUxQSWhqWnRpc21rT0pZQ2NvMkh0SkxyVUs3QXljaVplcFlmZ0tXYnBTbmR6UkRPbWJmN1lFU3hnUzYwSHBNaWhuc3hITC1fOERzVTNiVGU0WnV5TFpxSXNYcDJRYTJWc1J5RUd6TW93RGh3MGVoN1V1a0w0VzFQNXN1dV9TcXlVSFdWOEkzdkZTUmk0QW5td3g2UUsyZEJHakVicU51eklyaFEzSTJjLXVnV2hoVlphZFk5UGNYY05aSGxIMDR4SmxUT2Q2TVJ0RGIxMEl2TlltQW5BQQ?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-10 [Ziv Aviram Net Worth: $1.4 billion (December 2026)](https://news.google.com/rss/articles/CBMiXEFVX3lxTE5NUjIzdjFKVFJib0RrMWJSSmlmMVBBMVppVmVWcjdTcGVsLXJyVVNqNHV1aENoa1FhOExqLTBPM09PbjBKLXk5NGo0ZWhUVXY3SUVJU3JDdmFfdEll?oc=5) <sub>CEOWORLD magazine</sub>
- 📰 2026-12-10 [Germany proposes reforms to accelerate autonomous vehicle services](https://news.google.com/rss/articles/CBMilwFBVV95cUxPVDV6QmFkZElZWGdnREJPWl9say1iekxkSXlJdGhsWnRhWEpiaFFUMWtvekhvR09sUjRfQ3BVQmNuOWt5eUNrcHFia2JaWTRicGZ1ajU1cllqWEtzOGMyUW9wTDJQWDY3RkVwclB3a3JzN3N0Mjh1dzRqaHA2U2NuZG9rTHZxTDhkVk9MOWROUW9URUM0NlZR?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-09 [Mobileye’s higher-value driver-assistance syste...](https://news.google.com/rss/articles/CBMifEFVX3lxTE4wTFg0MlRMNXBPYUJ1T2U0czZTV0V1LURoYl9IMk41Ql9wcXlvdHQ0d1ZpdDFmcEFPOHZHZmVkTlNQcTIzOFpjR0ctNGoxcHhnbnhoLTFiS2VJNnJyYU1SYnh0eTJwcW9JTWh6cUYzN2lWaE1lQ3h3VW84Ujg?oc=5) <sub>Pluang</sub>
- 📰 2026-12-07 [Musk Says Tesla’s Hardest FSD Training Job Is Finding “Anything That It Does That’s Wrong”](https://news.google.com/rss/articles/CBMisgFBVV95cUxPQml0YmR4eUlzSUttVl94WkRPM0pkLVhNTjZWRDk4WlVQck42bXlNLXM0LVIwaXFaV3pJaFZpbTM5M3p0UERLWFVFbXNUY2p6WFFwWVVtREluQU1tZFBncmlPSlowcC1wY0M5UDI1ajJ3YW9jWTI0WFczT0lWME5hQ3BpWm1JaFlnRmpUV1p0VTd6UUNjT2VaN2tCVnpVNmxaZV9LQ1NKcEthdnp4ZHMteTRR?oc=5) <sub>TIKR.com</sub>

</details>

<details><summary><b>Aurora</b> (31)</summary>

- 📰 2026-12-11 [One Fuel, One Infrastructure Part 3](https://news.google.com/rss/articles/CBMijgFBVV95cUxOeXA5djRGTmhScnZVaGp5S0t6NXBJcWhVT012UFlTLWdIazFRcjUyWGlGUTdVMzVzaE0xODZ2cms1WWlmQ3ZLRzlNRXBOYzRldy00VXhRTGhETVltVHR5V0VHMG1Fd05fSjNjY0NmVmxBczdwamhCTjZ2bV9ENGtXUzNZYnFlVFdVSjdqM1BB?oc=5) <sub>Railway Age</sub>
- 📰 2026-12-11 [Global Level 4 Autonomous Highway Trucking Market Will Reach USD](https://news.google.com/rss/articles/CBMiogFBVV95cUxNd0M1R2tUMGdxekpzS050SThjS0lMVlp6bjdVZlJDU0dic0otUEhjNVFQZFJMR1AyVnpOTjNaRVlHdC1wX1MtVm9nNTFIVnJ2WUJiM2lXQ2dWLVRNdVdDdnRrTlhtSjFMcTNPYnJieHZZRmJCSV9WRHMyS0pILUxOMjBOUnJ0SXBmTlZDOUVRcTBDWXpHcHp4ZU1PT01qWW9GQkE?oc=5) <sub>openPR.com</sub>
- 📰 2026-12-10 [Aurora Innovation Falls 6% Toward Its Yearly Low](https://news.google.com/rss/articles/CBMifEFVX3lxTE5nTV9sLXY4Q3lWczVWRlJzQmhqRUJidUNMUHduUFR2dU4zNWQ3QVk4ZlBHUVdSdnlNazFHNk9DbHBZb1ZMbGVUbGRUWHU5SzY3dTdLVXg5dm9mYnlIN0dHSjJvUVV5Q2ZqbUhfNThFemR0U0E2SW1MVGdldGQ?oc=5) <sub>Timothy Sykes</sub>
- 📰 2026-12-10 [Waymo, robotaxis and driverless trucks: how fast can they go?](https://news.google.com/rss/articles/CBMiigFBVV95cUxPLTlXYWU0QWt3SE1saGY5UGV3eE1QbXhLRFZ5RXBXX2YwS29kbDB2dmZNTEo1WDdnRWhBMTBmTWlNZWFpdjBOb0RNZTc5ZmxFWHRCc09LTjZNelBZM2NnTmsyQ2VZZ3gwQWZYLVJrSmw2RFpQZ2xPSjVHYjgxXzVadGtWM1A3RE1jOHc?oc=5) <sub>Chron</sub>
- 📰 2026-12-09 [Samsara expands platform to manage autonomous trucks](https://news.google.com/rss/articles/CBMikgFBVV95cUxQRXBZSEkxdFlneFQyWFpTTGN5R2s4MXcxRW1mWHUxYnFxSXdVVEdvNjZtNHFucVNnUTg0MnlSRXFXQmZVWFpVbkxYWXRybEVPM0JFUHgxWUhzMzVRcC1qamxYYzN4Y2s3UWxKY0ZuX3NacUFMZjJ1TnpxTW1VZ0ZPSkU1aDRmaXVTWkNRVVVFUGI5Zw?oc=5) <sub>Truck News</sub>

</details>

<details><summary><b>Zoox</b> (80)</summary>

- 📰 2026-12-12 [Nobody Can Agree On What A Robotaxi Should Look Like](https://news.google.com/rss/articles/CBMidkFVX3lxTFBWNzI0bDJYOHo0d2w2OW5TZXFXTDJTcHZnQm9UazN0QUZDTlk1aEVfN21sN2lDWU55ajdlelZPSk1oc2JULWtWUk1JQ0FFcDR4bVBTN1Q1al9mWEFndmFjTG5uRnFMUDFCdkJzNzhHVlE4b3ZZWFE?oc=5) <sub>InsideEVs</sub>
- 📰 2026-12-12 [Zoox Is Expanding Its Service in San Francisco](https://news.google.com/rss/articles/CBMijAFBVV95cUxQdjlLenpJYVBQeVR4VzlrSDBwSEEyaE5tbzljeFM4WkwyQ01ZX0VFckZqX2oyc2ZGZVFXdmVWNDJPMEF1UDU4M0R3MGgzMy1YQ0gxWUE5R3BfVVc2aUdwdkN3cy1lYllwOGtDckJDbWtCQ1ozMko0ZVpaMFd2SkJMbXFoSzYzTE1pTmd2cQ?oc=5) <sub>CleanTechnica</sub>
- 📰 2026-12-12 [Zoox co-founder’s newest project is a shape-shifting delivery robot](https://news.google.com/rss/articles/CBMiowFBVV95cUxQTE1mWGdYcFlzeTJLUGlockd3dmwybXBRSXNZTHlLUkl1UGF2R1VBOGRNc0V1Wng5ajBIN1NuWmZqSi1pM2Ftbk9BQnItZmtLaTUta0RGZXQ4TmVTcWppYlNER24yUzkzby1QbDVfTWhKaS1NbF9ROUUzR1dYVEIxYW8zd1pIVGNDWlRhOFV3MGRqY1hKSmhxLTVfQjZhLVdjTWtv?oc=5) <sub>TechCrunch</sub>
- 📰 2026-12-12 [Tesla Cybercab Launch: 2 Seats, No Press, No Stream](https://news.google.com/rss/articles/CBMingFBVV95cUxOTGMwaG5RREVhc2hLMXZEbW9sVkF1bGhfbTVJdmNDek5RMlI2bGx5YWtxeTBkOE9jYnJQMW54TGlnVDBENEIxOUY4NEJ6Mm5KSHdfeWVoMVlrS2NYTHozTXF3dW5NaUE2RTVyMjM4d3N5OGQxeWI4R3BPYUFOanBpbm1Eb3VzZGxJbzdWRF9ORFVpbUNIRXFiUWZzMHF1UQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-12 [Zoox Co-Founder Tim Kentley-Klay Launches Roobot Delivery Robot With Zero Customer Fees](https://news.google.com/rss/articles/CBMidkFVX3lxTE42elA4Q3Y4blR5a1NUbjBmSk9SWXNTNG1RMWVnT2FPeTBKYjNqMU9JSnRLQ2k1NjdpZTU2OEktWUx6R2lRZjVRMTZETl9vMWlhMlZQSXlWUVdnNlFPLU9GNXlCbFR0Q2xDZFFpSEZGMWZBUlgzb0E?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>Motional</b> (107)</summary>

- 📰 2026-12-11 [How do rideshare drivers feel about new robotaxis?](https://news.google.com/rss/articles/CBMiiwFBVV95cUxQeUJvQnZZU3VHVHM4NWFSZ0QxVXktYVZJSXFkZlM4OGM4ODI5c0QxQXAtbG8zeGltMnpINlhRYWp2aUpPRzY4ZjZyenFBcklMVUt0NlRCNndOUHFMb1FXUUtZdUlEcjcxUXF4a2tBRmtmUEYyS0FERzRIbnVCSXRpeElzQTlCaXFSTG13?oc=5) <sub>Nevada Public Radio</sub>
- 📰 2026-12-11 [Uber Brings Motional Robotaxis to Las Vegas as Rideshare Drivers Warn of Lost Income](https://news.google.com/rss/articles/CBMikgFBVV95cUxNV3ZONFFTR1J1WUxvQTkzUm1jSjcyYUVjdklSa0w5TUxPSUFyZEktbzlWcEJfa3V1VWdhWjZvbFVOZ0xjQm9OS2o1WG02YnJLT1ZZQldGRjNDSTg5M0ZuZFZ5OTZrdU1pZ0M2eFBMc0k1UEFDSFpXX29UOGNBdVF5UTQ2bm0zU0hIbm5GdTZvcEJXQQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-11 [Uber’s Las Vegas robotaxi service: How matching works](https://news.google.com/rss/articles/CBMigwFBVV95cUxNLVJSeE9HMmZEOXdONXgya3AwYjJMX3VacDFRYzdEWWFLYTdtaDA1N2xKdmdYNmZrZkJNSjU0Szl1Zy1OSFUtcFRUaGVDcHY4djJsQ3JHM0N5T1NkaVhfUEV3YUhYWHFTSUJ3YkpSWHVDMENEd21COGc4RFpTSnI0RFBEcw?oc=5) <sub>NeoTeo</sub>
- 📰 2026-12-11 [No Driver, Same Price: Motional Robotaxi Rides Hit Uber Las Vegas 🚕](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPWFEtdkdld05OdDk2OTc3S3l5amNtVnI4S0dGM19acmc4Q2RMTUViWnpPZm5lUmVqYmM3dWVkN2g5aVVBWUlZQ0wwckE3X2FrRlNlcHpUdi0wQ215U19fTkZPdDYtWmM1NjVra0VFUzBPc2MzTVY0bDBVZDBLUHZSVm1PemxnTzlH?oc=5) <sub>Korean Car Blog</sub>
- 📰 2026-12-10 [Hyundai Motor Group Showcases Defense Technologies at K-DEX 2026](https://news.google.com/rss/articles/CBMiowFBVV95cUxNWjhGV2Y1Y1hodFZNRGt0YXdhdENCQ2F5NlFDRVIxaHRHRnk2aW9LY2JWazZJbUQ4UnVDZkZXWHkyRFBJRVJfNTVzTml2SnZ6WHFMQmlXSkJ6UDhHUFFNYWdLN3ZDaW9lU25ydzFkdFgwSTBzNzRvRnh0a3lUNS12ZkFYU25HdGRPNDU1bkp5cnBabVdkVGttWGVkVWpTdHlPaEFB?oc=5) <sub>Hyundai Motor Group</sub>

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
