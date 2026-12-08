# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-08 · 1,357 papers tracked · 43 curated.

**Selection rule.** A paper is listed only if it (1) is primarily about autonomous driving,
(2) has public code, and (3) shows at least one strong signal: accepted at a top venue
(CVPR / ICCV / ECCV / NeurIPS / ICLR / ICML / CoRL / RSS / TPAMI, or ICRA / IROS / AAAI / RA-L),
≥200 GitHub stars, ≥3 citations / month, or a well-known lab with traction. Papers are then ranked by a
composite score (venue, stars, citation velocity, LLM rubric for novelty / rigor / impact, SOTA claims)
with a per-topic cap. See [`scripts/rank.py`](scripts/rank.py).

📅 [Daily digests](daily/) · 🗓️ [Weekly digests](weekly/) · 📦 [Raw data](data/)

## Contents

- [VLA / VLM for Driving](#vla--vlm-for-driving) (13)
- [World Models & Generative Simulation](#world-models--generative-simulation) (4)
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (13)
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
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 49](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 5](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 11 | [⭐ 456](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 40 | [⭐ 589](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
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
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 7](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 33](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 15 | [⭐ 153](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 35 | [⭐ 217](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [SUV: Future Scene Understanding as Video Generation for End-to-End Driving](https://arxiv.org/abs/2608.03084)<br><sub>Yibo Yuan, Jiacheng Fu, Jiangtong Zhu et al.</sub> | arXiv<br>2026-08<br>📑 14 | [⭐ 23](https://github.com/ASH-2046/SUV) | End-to-end driving requires a coherent understanding of future scenes, yet existing methods model these scenes using task-specific heads and output formats, with limited scalability |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 1 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 17 | [⭐ 91](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 7 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 246](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

## 3DGS / NeRF Reconstruction & Sensor Sim

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [MCSplat: Multi-View Photometric and Geometric Consistent Feed-Forward Gaussian Splatting for Driving Scenes](https://arxiv.org/abs/2610.25345)<br><sub>Yifei Wang, Wei Tian, Wenhua Bao et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 2 | [⭐ 17](https://github.com/yfwang0824/MCSplat) | Driving-scene reconstruction via feed-forward Gaussian splatting from sparse multi-view images remains challenging due to two factors |
| [Pocket-SLAM: Rendering-Area-Aware Pruning for Memory-Efficient 3DGS-SLAM](https://arxiv.org/abs/2606.24796)<br><sub>Leshu Li, Jie Peng, Yang Zhao</sub> | ICRA<br>2026-06 | [⭐ 16](https://github.com/UMN-ZhaoLab/Pocket-SLAM) | 3D Gaussian Splatting (3DGS) has garnered significant attention in Simultaneous Localization and Mapping (SLAM) due to its advances in capturing fine-grained geometry features and synthesizing novel views |
| [NIDAR: NIR-Guided Intrinsic Decomposition for Scalable Scene-Agnostic LiDAR Intensity Reconstruction](https://arxiv.org/abs/2609.36878)<br><sub>Junjie Zhang, Jie Yin, Kefei Qian et al.</sub> | IROS 2026<br>2026-09 | [⭐ 25](https://github.com/Zjj587/NIDAR) | LiDAR return intensity provides complementary surface-response cues for robotic perception and state estimation, yet many simulation pipelines omit it or reproduce it using reconstruction methods that require real intens… |
| [MM-TRELLIS: Point-Cloud Guided Multi-Modal 3D Vehicle Generation in Autonomous Driving](https://arxiv.org/abs/2606.24301)<br><sub>Hongli Xiao, Youjian Zhang, Yucai Bai et al.</sub> | ICRA 2026<br>2026-06 | [⭐ 10](https://github.com/HongliXiao/MM-TRELLIS) | Recovering realistic 3D vehicle models from autonomous driving scenes is crucial for synthesizing training data and building simulation environment |

## Perception: BEV, Occupancy, 3D Detection, Mapping

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Horizon3D: Sparse Radar-Camera Fusion for Long-Range 3D Perception in Autonomous Driving](https://arxiv.org/abs/2606.31096)<br><sub>Geonho Bang, Geunju Baek, Dongyoung Lee et al.</sub> | ECCV 2026<br>2026-06<br>📑 3 | [⭐ 26](https://github.com/geonhobang/Horizon3D) | Long-range 3D object detection is critical for safe autonomous driving at highway speeds, yet existing radar-camera fusion methods remain limited at extended ranges |
| [DRS-VPT: Directly Relocalizing in a Scan with Vision Point Transformers](https://arxiv.org/abs/2609.12557)<br><sub>Lanke Frank Tarimo Fu, Maurice Fallon</sub> | ECCV 2026<br>2026-09 | [⭐ 35](https://github.com/ori-drs/drs-vpt) | We present DRS-VPT, a feed-forward transformer architecture for foundational image-to-scan registration |
| [PointLAM: Local Attentive Mamba for Efficient Point-based 3D Object Detection](https://arxiv.org/abs/2609.21780)<br><sub>Xuanming Shang, Weijia Zhang, Chao Ma</sub> | ECCV 2026<br>2026-09 | [⭐ 6](https://github.com/XuanmingShang/PointLAM) | 3D object detection from LiDAR point clouds faces a fundamental dilemma: voxel-based methods achieve efficiency at the cost of geometric quantization, while point-based methods preserve fidelity but suffer from prohibiti… |
| [PriorMaskMap: Robust Online Vectorized Map Construction with Biased Priors](https://arxiv.org/abs/2610.39283)<br><sub>Haoming Xu, Wei Li, Yu Hu</sub> | ECCV 2026<br>2026-10 | [⭐ 2](https://github.com/healenrens/PriorMaskMap) | Online vectorized map construction provides autonomous vehicles with essential, real-time semantic and geometric scene understanding |
| [Vernata: Self-Supervised Learning of LiDAR Point Representations](https://arxiv.org/abs/2608.06919)<br><sub>Oliver Lemke, Alexander Liniger, Abel Gawel et al.</sub> | IROS 2026<br>2026-08 | [⭐ 23](https://github.com/rai-opensource/vernata) | LiDAR serves as a primary sensing modality for robots operating in outdoor environments |
| [LExUS: LiDAR Outlier Exposure for 3D Unknown Segmentation in Autonomous Driving](https://arxiv.org/abs/2612.07716)<br><sub>Alessandro Marinai, Shyam Nandan Rai, Carlo Masone et al.</sub> | RA-L 2026<br>2026-12 | [⭐ 1](https://github.com/vandal-lab/LExUS) | LiDAR panoptic segmentation for driving scenes is challenged by the presence of instances of unknown classes |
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

<details><summary><b>Waymo</b> (215)</summary>

- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-08 [Waymo robotaxi involved in Woodland hit-and-run crash](https://news.google.com/rss/articles/CBMingFBVV95cUxPbHpHM0NkR2JScWJnSlRfS0lBU2lPYXNpRk9LdXZ1SjV1VWg0dEtnQUNlSjFMYXQ0NDgzWEFzUTZ1TlRnZ0w4a1V5UjJiM01YbHdsdGxCNE84ZUZ6RE10UjBTRVpxMFRJSDlqOWU1QVJWN29ZdFo4OGVxWW9aZy1GNlQyejQ4SFNLQjltT1h0UUxnNFJlQUNqaHM4REw5QdIBowFBVV95cUxPZGo5d2tEMDVpOEdsMkp0OUZoZ2JaNkM4VVVveU1sd2lkUWYyTXljclZwNXF6ZFlIX0JpYTJodHo5Smo2dTU1aU5IZ1FfckdTN25PQkxJV0FDQW83TEJ1SzU3Wlptb2VyR3NZcHNqUGdYVHFJZUYxWHJsakhETXBIcmFacFZ5NkwybUJTNmRfTm53eWFkRHp4dE03VlBYTFFzUThn?oc=5) <sub>FOX40</sub>
- 📰 2026-12-08 [Waymo vehicle struck in I-80 hit-and-run crash in Davis, CHP says](https://news.google.com/rss/articles/CBMibEFVX3lxTE1LcTNVRXdrdFZzcGdmbEIwM3VOSHRDYXdZZ0pTU3g2UERQVUZKdV9wNjY3a2ltbldQTWNMU3RuR3kzYVZncVFwZG0yTDNXVlhvZU5iWmJndDQxbzAwalRsOTNSdXBxbGt3cnRhQQ?oc=5) <sub>KCRA</sub>
- 📰 2026-12-08 [Miami-Dade neighbors say Waymo self-driving vehicles blocked access to homes](https://news.google.com/rss/articles/CBMivgFBVV95cUxQdHdzTm5oWUNMUnI4cVpqX1RTVWg1eWVUUDZxMXlEcDMwbUZJX21oaHB5czhkMXFFWEJSWF9iX2JzRUdhU2VmSHhlWDUxcTViVzRqN0pISGpmaDJZSnR4MlhrMXhSY0d5YWFHRm5DWkU2YzNtZlVoc1A4dmg1SUVUSUtEcEZxRDdabnVKRVNmUkVyRkh6MGVqR29kZ25RRmNza1A1Z25RTVVJRVp6Y3pzcWNQcmxHVWZKbmFLM1pn0gHGAUFVX3lxTFBhdmJHRWpnWm5HLTRIc2E4R1ZEZzhEa2x3dkJUY25QNWJpdEZyU0w0QnB4ZjFldU5MeVd4UkFndXpXZzFxbHp2c2VvaUlIM0hYLXBhYzRFZjJvVl95blJ4TU1FSjBtT2dvZ3FzMTdSWm9udTNmcGN3cFpudnJTMFVBeTJRWmNkZTRUdEx5XzBEZlE1RmxUOU5aTFotajlCRE9uOTcxU1JBc2VBVEdpV1dnUjA0SlRJY1BwekZ6eXQ2akJVTVVTZw?oc=5) <sub>NBC 6 South Florida</sub>
- 📰 2026-12-08 [Waymo vehicle crashes on Interstate 80](https://news.google.com/rss/articles/CBMiywFBVV95cUxQMGl3eGNCcUJWbUhOWl96cWU1WC1SeUFMcWVZWmptV2VVbnF4WER4Q0NDYWk5elJwemNUVnJOOGlibzBZaG9kaVFWMTZGOGNrN2dhX01mM1ZCWnhMWHI5M0ZSUlp3ajhyV2g4U2kwMTgteW5VV1FQV1UxVXZNWnZqUjZsMFlhZGJkRXptdFN1anUwQ3AzbGNVX2J3OEJISDM3ekxoZEhqNi1UcW1NVm1WS0t5Zk45dkw2QllhNVVBOF9aTl9FS2pINU9ONA?oc=5) <sub>ABC10</sub>

</details>

<details><summary><b>Tesla</b> (349)</summary>

- 📰 2026-12-08 [Elon Musk Says Tesla Vehicles Are Becoming More 'Sentient' — Here's What FSD V15 Did in a Parking Lot](https://news.google.com/rss/articles/CBMi4wFBVV95cUxQZzUxS2ZpcGlsa0Z2dkRHODR6dUF4bVA2SVBKZWk4ckVmMzVHVDRnbE9zc293OVNxU19HN05GS1dMRWlfQWF5enhqVWJBcDVQSTF4M1dqbFJDYzdzT0p1WkZOSjVRdkFEUlc1bTZ5SDVrZ1ZHYXhwcTVZSGtfbU1CaldSQ0NrTEFXZkJrbC1iWmRCc3k2bWtvUmpmQXNOZlN0bE1SYV9YaUVkWE4zcE1aX3puVmtQUTRRSGM5NTZtMEJMU0diOVc5VnNmM0FwSS0tUDJscGJkUWZaRnl4bVlYWm9rNA?oc=5) <sub>Benzinga</sub>
- 📰 2026-12-08 [Tesla FSD trips over pillars and red lights in China debut](https://news.google.com/rss/articles/CBMijgFBVV95cUxONi1aNVJlUDNmSnFid2YwZGNKeXN0TFFZTmZzX3Q0Q01pT05TMzhNSVlDWjhVWjBHM3ZpNWFSVlpJMlVNRlJybXQ1aWJBbGNlZDIyQWtqTk1uM0VmNUVhN1QxMnE1Sm5CRENmMlp1S1d2cmtXeEp1NU5MQzYzUUVjQ0QxWjl1bjNPZjJDa0hR?oc=5) <sub>AI Weekly</sub>
- 📰 2026-12-08 [Tesla’s battery production chief exits amid push to boost output, report says](https://news.google.com/rss/articles/CBMic0FVX3lxTFAzZTMzbkxSaHVEUU42Qk03X0lZLXlZUmlQX00tSzd5SGNnNTBSRmg5WkxxQUNCZF9uZ3p5dXFVWk5fZjI4aHExTklPeDNGbVdqY3dCZDdhX1Z5UExfUFkycHJtSjd5NmxKOWNFRXR1RkNvNnM?oc=5) <sub>Automotive News</sub>
- 📰 2026-12-08 [Tesla's Robotaxi experience in Miami is taking things beyond self-driving by bringing Grok along for the ride 🔥 Passengers can chat with AI, stream music and personalize their cabin settings while the car handles the driving. Tesla's Robotaxi service is already](https://news.google.com/rss/articles/CBMibEFVX3lxTE9PdlVyeUh1VXVBUTZINDY4ZnM4RVdCaTdOWTdnaVlGYWY5bTAxVmpHQ2ZIY3kyTGJ5d1hQa09zc3NNV2hHandNdHM5ZGZNWVc1dmtYZmpfdlV1MmlXSXJHbWVPTmFtS2N0UHNLcw?oc=5) <sub>X</sub>
- 📰 2026-12-08 [Musk Pitches Tesla Owners Renting Out Their Cars Like “Uber and Airbnb.” Hertz Should Pay Attention](https://news.google.com/rss/articles/CBMi0AFBVV95cUxNWVRlU052M2FWYl9Ya1pxR2Z3eU5EeXpuSHVETm1mQVNsa1QyU0cwR0RuR2xIeFo3MVJrMTA3LUpGMlc2czdXVnoyNjYwZXNIb0R3WWRfR0ZKZmhSdTNkRVNoTWNBdHVxQjQybWtaVHRvTkkxRm56R0pLN0xsVVZYNWdoRGxnTnlsZlN5SjNBd3RUQURIMHN3Y3p2S2pDbjF5Snlfekk0SE1VbDhENi1iY3FsWWZQb0o5SjRZV21GSGZqWmN2LVJuNWFuazNuNnRQ?oc=5) <sub>TIKR.com</sub>

</details>

<details><summary><b>NVIDIA</b> (220)</summary>

- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 💻 2026-12-03 [NVlabs/alpamayo2-edge-robotics](https://github.com/NVlabs/alpamayo2-edge-robotics) <sub>GitHub</sub>
- 📰 2026-12-08 [Takeaways from Nvidia lawyer’s testimony on China chip sales](https://news.google.com/rss/articles/CBMioAFBVV95cUxPdzdiMzhTRGR6OGI3am9lQndMbG43Y2FoWTQwQUhzU1ROQmU4UWVCWks3ZE81M2x2dW40VElGX1dtT2wzekg4MzBnamJGUlliZWltSlRoaFhUamhkUHBPdWUzV1lkZ2RYY0s5UXZGdG9xT3NjWjAwUFd3OHB6MEwxaEIyUVdmT2wzbURESUN2dlhiOW5MVFllRmhoQk52bEg1?oc=5) <sub>93.3 The Drive</sub>
- 📰 2026-12-07 [Moore Threads jumps as record 20,000-GPU cluster goes live](https://news.google.com/rss/articles/CBMiwwFBVV95cUxPcnM1QzRYcUFpQ0xxdnFScnB2bDJLU1dfdE1pU0g3ZGpoM1p0QlFZdUZzd0xGZmtYUmowdGgxR0stSEdxV0V1aTR2ZU13aUlHem1MTi0tRFNCUlYySmFNMVhLVm5hVU45eHptcnVXZzI3aHpJdkN3ZFVxUXg1ZXpNYzk5WDY4WWota2lrY0pGRjhLYzJaUHRKU0dueTUtQWNvUGhnS0lubUMxNHM5aGhVbGlGMGplYUtfVjlHNjBtaHRTR1XSAcMBQVVfeXFMTnpSaWN0TUNDd3dkb3h6WkxzcFI0bUVNX1FCeUtYT0Y0QnpCTU9nbnZIVU1aTzA5UzI0ZTR3eDhodHdNUVBxXzBUcFBUVkx6VHJYLXRzbWE1RXNqbFpQMTNQcTMwQU9taWprWXZsM2dCbFBBUFR1NW9Sa2FRdk9BYjZiUWFrQUZlcE9MWm11cEhJMU5IODZBSnhQazA4OXBpRTJWX24xLVo0U2x1bllQa0FnbDVPQUdpQllFQ1pQak5OcnZV?oc=5) <sub>South China Morning Post</sub>
- 📰 2026-12-07 [Nvidia GPU driver project for Windows is in early planning](https://news.google.com/rss/articles/CBMiaEFVX3lxTE9SSnVCZ3d3V2NQVXJ2bVhtUmlCNDZEamNKX000d1pkMmZPWmhZOFhtSFB4eVpOMXd1VTBTSDNUWFhjdWZCck5LTUU5ZkNwb3RvUUhsalBxRFJHZzNraGJFenBQTlF4YXdJ?oc=5) <sub>Tbreak UAE</sub>

</details>

<details><summary><b>Wayve</b> (21)</summary>

- 📰 2026-12-07 [UK, UAE, Germany and Japan Fast-Track Autonomous Vehicle Testing](https://news.google.com/rss/articles/CBMingFBVV95cUxNMG5IMEZqY2NWMW5EUGgtT0VlZ0REajhJYU1kQ25ocEU0aXhpMFlFdHNmX0htbDA0YktPMEIzTWxOSkVaVkMxd2JRMlp2RHZEc1Z1ZkpGZzI1dFkwNUI4dERhYXBmZ3BMcEt0M0NSZXF3ME93S2dJcEs4V3V4bGVubTlfZFRQNjkwc2JNNlZZMnNwa2x5WFExMm1pZUx6QQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-07 [FILE PHOTO: Wayve demo highlights UK push as countries vie for autonomous vehicle industry gains](https://news.google.com/rss/articles/CBMingJBVV95cUxQLVdQejAybWRHTURHT2RHMU81dkx2YUVqemxuT1pqWVd1dXR4cTdSalpyLWdVQ3NaWGlkdG1aaU4wUjJpQzN3NF9mUEkzSHlTU2szUENxZmVGMmNsVVZaaUVMMTJBNTFaUTl6RllFcEJvaHlwdDg0Mk9QS0VrdXVFTFlsSURjZzRFb0xzSER6WEhEVzBQN0xrTkNjQnJQUjhRLXY3eGZSUXF2N0xycENPMS10WUs3YzFMLVlDTXJqMnZXcFMzRmg5MThYVFFCakVxcF9ROGlqUmZ1LTVHaWRDclNJZUd5QnBRR2lmNE4tZlpTMEQyUlNPOXdSQUw3THV0MGgyclBCMUFqVWJ1WlNwVDFjLVU4aGlmWXRGVjZR?oc=5) <sub>The Lufkin Daily News</sub>
- 📰 2026-12-07 [Small club of nations chases a piece of the self-driving industry as US, Chinese giants expand](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBPc1BuRkxib1VvSTdmREg4eFhUOEtLOGFyTGIxN0NkSkNIeGlMZFV1eXpVOGlQM2I3UU1qTXYtWTAyZVJEamlxa2R1cUV3MDUyYVVzTVlCa09EaldWNUVqVUpXR0tCaUxG?oc=5) <sub>Macon Telegraph</sub>
- 📰 2026-12-06 [Major countries build robotaxi ecosystems as Korea faces calls to act](https://news.google.com/rss/articles/CBMilgFBVV95cUxQaG0wNVZTZmt1T1ljNUQ4TjVQXzd4alg2VlJrbTMtN0RiNElFc1lQMFIyb2VXZUJqZmxaRkhXSlhxd0xiRlc0NXQ5UVE0SzRabXRLQVk4OTNiaVNpMGg2SExBYkUyM3BPUlRJektWOFdtTXo3cDZxQ0lVUTQxczFyUjcxMjcyam15TEZ6UndUT0dlNWhsRHfSAZYBQVVfeXFMUGhtMDVWU2ZrdU9ZYzVEOE41UF83eGpYNlZSa20zLTdEYjRJRXNZUDBSMm9lV2VCamZsWkZIV0pYcXdMYkZXNDV0OVFRNEs0Wm10S0FZODkzYmlTaTBoNkhMQWJFMjNwT1JUSXpLVjhXbU16N3A2cUNJVVE0MXMxclI3MTI3MmpteUxGelJ3VE9HZTVobER3?oc=5) <sub>Chosunbiz</sub>
- 📰 2026-12-06 [KAMA: "Now Is the Time to Design a Robotaxi Ecosystem... Korean Model Should Be Expanded"](https://news.google.com/rss/articles/CBMiZEFVX3lxTE50b3VZYS1rM1dmOWtzSzVtbEVvX2kwbGhnYVd0V09nQkV4RVlabVUyUHM4Q3ZYN01BcG82bTZZWXhQU2s2SUhjaFNQQWxZQm02c05UM0tYeEYwYWFrTWxuWHJrTEw?oc=5) <sub>아시아경제</sub>

</details>

<details><summary><b>Momenta</b> (165)</summary>

- 📰 2026-12-08 [AUDI E7X secures L3 autonomous driving road test permit in Shanghai](https://news.google.com/rss/articles/CBMixgFBVV95cUxPMW93VVRZajYyLUFMcG9RTjcxeGpNN1UtMG1MM0VsOGxndkw2V1NwekEzV0ZNSHJCS3UtRkRaaExPWl9ULUQwcmtpTC0wWG1tQ1U1ZnIzR2lpSnBNSjFubV9YZHRPT0RwRk5kb2NKS05jb3NuTm1ibjV3LTZQMEpSRHU3dEdlNXFTZlloZENvVnZVMUREdWFTT1lXNWE5NU1mMEh3SlFrYmxsekhwaFNHZXAyeDZyR2xmdVVJbFlJTC03TUhLeEE?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-08 [Mercedes-Benz Begins MB.OS 2.0.0 OTA Rollout; Momenta R7 World Model Enters Mass Production](https://news.google.com/rss/articles/CBMi4wFBVV95cUxOLWQzeEVDRGp1dVlBbFc4ZUFjb014UDdPSzR4elI0OGhDbndRV2d5WEVwSm43SjJMQnZRWV9iano1WjJhU29Fb3FwWlc4SzBydUlheUdwZTRzakFDaDV2a3pEemZna1VUdUNFU3lFZ3lxOENqUEN2bTRUTlRYNFJLVDVad0RvRHZ1RjlpaEMtR1d4Wl9QenJWcHNnbWV0ZlRJTDNveHc2OXBWdTlKUzRhdFdRVEo1YVlIVzAyZ3BDWldpUVBRWkxCNms0M0liWnFCanZoNW8yazlZNG14QklWaGxEVQ?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-08 [凯迪拉克XT5插混版智驾值得买吗？Momenta R7还是Super Cruise一次说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5mWlJlTWxhWU1vQV9JOWpnWmNid2xidmtrSGV6MFhPQVZzb0tHamRzdUl3ajVXUkpGVEplOElhVDgwa2NwTmg3Mkd5Q2prYVNPZl96OEI5d0lfX3BWZHpR?oc=5) <sub>新浪网</sub>
- 📰 2026-12-08 [【视频】晚高峰全程0接管的日产NX7](https://news.google.com/rss/articles/CBMiW0FVX3lxTE54MkkwQ0x6Qlp4dWpLWmtBREQteVJ4WVVMaUxNbjdoRy1SLWtXSE5ZdHplNmNoRWZxQ0s2LWU4M0d3SW0tek9vSUs5bVY4eUIwTmp1d0x5ZkpQZDA?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-08 [MG07 EV 845激光雷达版真实续航打几折？14.69万值不值+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5lanZVeC0yUjJ5WktiRG81SkM0U1ZKcGdUbWRGbVNlOWpCQ01Kbm5id1YyV2tob2ZZU3JiTExMSnpVZDFJakh0anlhRDhYRDZRNmFveFZ0RUZUMTc1UFln?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>XPeng</b> (336)</summary>

- 📰 2026-12-08 [Nio, XPeng, Xiaomi Get China’s First Driver-Assist Insurance in Beijing](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPVnp3YVV1T2NqRW5OdXNWWDhhSjhEajMxTDdaN3g2RWd6TWpsMGNOUm5id1dVZnpSSXNPYmEzaXdNZHRVaFZWd1NOMWROSV9yQ2dNTDNSYUk0OVliT003TkxmbHE2NE50Qk9ralJacmNhLTVhYV9RT0h4cnNsM29BeUoxQWUxNGhFQ2kwWEhnb3hFZUgxVnZ2UVVOYlY0bGtZel96MTVyLTk?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-08 [Xpeng launches Mona L03 in Egypt, secures over 200 orders in 10 days](https://news.google.com/rss/articles/CBMib0FVX3lxTE1vcm5QVTIxYll1QlNnTlNLWENrVjBKQjdSejl6QWFNamhwazZjdDVyNExQWjAyeWxTYVVlTVBMTmpPV3dpYUNYR196UFNYM3pyOGMyMG9ibWZJX1dTLUh6SDltMHg2ZUowS0FtcjM1MA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-08 [Tesla and SpaceX End Merger Talks; Audi E7X Approved for L3 Autonomous Driving Road Testing License](https://news.google.com/rss/articles/CBMiYkFVX3lxTE9nRG50Um93QkRTZElrYXh0Wm95RGxzMGJXc0dzbWE5clNTalNHUXB4dVlrX2VSazRNRXdyTHZKbldTN2VfckRjTEMzX0dXVWZjUE1RMWk0b1BBQm1VS3FEbUNB?oc=5) <sub>网通社</sub>
- 📰 2026-12-08 [Tesla FSD trips over pillars and red lights in China debut](https://news.google.com/rss/articles/CBMijgFBVV95cUxONi1aNVJlUDNmSnFid2YwZGNKeXN0TFFZTmZzX3Q0Q01pT05TMzhNSVlDWjhVWjBHM3ZpNWFSVlpJMlVNRlJybXQ1aWJBbGNlZDIyQWtqTk1uM0VmNUVhN1QxMnE1Sm5CRENmMlp1S1d2cmtXeEp1NU5MQzYzUUVjQ0QxWjl1bjNPZjJDa0hR?oc=5) <sub>AI Weekly</sub>
- 📰 2026-12-08 [Tesla and SpaceX End Merger Talks-](https://news.google.com/rss/articles/CBMiYkFVX3lxTE55QmtCSWYySU5WWjNKMkJsVEN4Njd2b0lXZnZ6WVJBeWgxMGFpOE1wS01OQVMzc1pTUUdNSmpodENzTTNFTVkyV1JGWG43OFpxZEdSb3pweEx1a29TNFlUaW1R?oc=5) <sub>网通社</sub>

</details>

<details><summary><b>Li Auto</b> (182)</summary>

- 📰 2026-12-08 [Nio, XPeng, Xiaomi Get China’s First Driver-Assist Insurance in Beijing](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPVnp3YVV1T2NqRW5OdXNWWDhhSjhEajMxTDdaN3g2RWd6TWpsMGNOUm5id1dVZnpSSXNPYmEzaXdNZHRVaFZWd1NOMWROSV9yQ2dNTDNSYUk0OVliT003TkxmbHE2NE50Qk9ralJacmNhLTVhYV9RT0h4cnNsM29BeUoxQWUxNGhFQ2kwWEhnb3hFZUgxVnZ2UVVOYlY0bGtZel96MTVyLTk?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-08 [China's Smart-Driving Race Shifts to Training Loops: Three Tech Routes Converge as Data Scale Stops Being the Only Barrier](https://news.google.com/rss/articles/CBMidkFVX3lxTE8xdHNFRGx0aHBMVXZGTlhBZEQ2Q19ORDBCNHBMREt6Yk85LTQ3SlkzT0lXNlV4eXNaMV9Zb0ZJLXZIcFdTS3gtc2RlRHlSdWxMa0hMMll1cTNWYW9TUWtCbVRnYmhSei1IeDdQUXlLUWN6eXRkT3c?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-08 [New U.S. Export Rules Hit Roadblock: TSMC, Samsung Said to Pause Advanced-Node Automotive Projects for Chinese Clients](https://news.google.com/rss/articles/CBMidkFVX3lxTE9XTW83M2pwSGhsNlgzRjczZUdOMUpUM3pBbDJlT0ViMmdFTURja0JhMEg0Z3RiSXFTLVdYdl9fd2N2dTBzRWxaLWZadzZzblZoUlVtbFFUOVR0TjhjXzROZHJGU1M2Q1FzSkMxejFGdTZuTndMRlE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-08 [Xiaomi Auto delivers record 51,254 vehicles in November as Sky Nomad N90 tops 20,000](https://news.google.com/rss/articles/CBMigwFBVV95cUxPSkw2Vmt6blNXQld4YnVfRjhxZGhTbW1jN1lEN2Ryd3YwRDJXcFV2VnJfZzhpMkJrYU5UQ0I3dHVRRDV5MlVkNGtsdjVCUXh1R0VibU9EeGl1SDBZVkRzSFVVMFdzRTR3OGpoTVJMVnNxWGdicnB6WHdkUDlCdHVqSTFvdw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-08 [【视频】24年理想L8 Max](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1PdkRTV00wMGxQejFPY2F3Y180R1NaR0R3UDRVdVdhQVdyNUZQM0tGencyN0c1U3BQTlREQjhtVHdBN1ZNWkdKTFMxNkZYdFVRNU8xTFdFZExxek0?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>NIO</b> (245)</summary>

- 📰 2026-12-08 [Nio, XPeng, Xiaomi Get China’s First Driver-Assist Insurance in Beijing](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPVnp3YVV1T2NqRW5OdXNWWDhhSjhEajMxTDdaN3g2RWd6TWpsMGNOUm5id1dVZnpSSXNPYmEzaXdNZHRVaFZWd1NOMWROSV9yQ2dNTDNSYUk0OVliT003TkxmbHE2NE50Qk9ralJacmNhLTVhYV9RT0h4cnNsM29BeUoxQWUxNGhFQ2kwWEhnb3hFZUgxVnZ2UVVOYlY0bGtZel96MTVyLTk?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-08 [Nio November deliveries breakdown: ES8 and ES9 see sequential declines, Firefly becomes group's best-selling model](https://news.google.com/rss/articles/CBMidEFVX3lxTE1BNm9jQnJsZUZhUXZtYVVGUXJIS2RINW4wVHg4NjctT0pfc2V4dWFNSUxFWDNCT2J3M09MUmY1YXlGejdHVEFUcUFUR0R2cmtqNld0U01GbUdUcDFBZ2JFQ0MyM3BJOFl2X2lJQ1VCU2g2Tkdf?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-08 [New U.S. Export Rules Hit Roadblock: TSMC, Samsung Said to Pause Advanced-Node Automotive Projects for Chinese Clients](https://news.google.com/rss/articles/CBMidkFVX3lxTE9XTW83M2pwSGhsNlgzRjczZUdOMUpUM3pBbDJlT0ViMmdFTURja0JhMEg0Z3RiSXFTLVdYdl9fd2N2dTBzRWxaLWZadzZzblZoUlVtbFFUOVR0TjhjXzROZHJGU1M2Q1FzSkMxejFGdTZuTndMRlE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-08 [TSMC, Samsung reportedly halt some Chinese automotive chip projects as US tightens export controls](https://news.google.com/rss/articles/CBMimwFBVV95cUxQcFBCM1o0RkMzUGp0bWdxWGJxNlpkSnlaRVBzUWVtVXR1SzJZcmNacUdnVXg1d0xET0FKUkE2eDNqNzR4aXlrZkZrNVZvc0hoTm1TcWktd1EwUklJYS10Vmhoc05wOU5Dekt5TDRjYlJNbDMwNzBIdnlMRWlLX0F4bVpEZXUzSmdsZlhOVkhQTWpPLThhZWdKS1pvOA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-08 [China's Smart-Driving Race Shifts to Training Loops: Three Tech Routes Converge as Data Scale Stops Being the Only Barrier](https://news.google.com/rss/articles/CBMidkFVX3lxTE8xdHNFRGx0aHBMVXZGTlhBZEQ2Q19ORDBCNHBMREt6Yk85LTQ3SlkzT0lXNlV4eXNaMV9Zb0ZJLXZIcFdTS3gtc2RlRHlSdWxMa0hMMll1cTNWYW9TUWtCbVRnYmhSei1IeDdQUXlLUWN6eXRkT3c?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>Huawei</b> (345)</summary>

- 📰 2026-12-08 [Voyah launches 2027 Taishan all-electric SUV featuring Huawei's latest smart driving system](https://news.google.com/rss/articles/CBMibEFVX3lxTE9zZFFNRWZlUW9aRXZvNWltSmt5dHpVbzNfSHVGZzV1RExwa2hyLVpWVkFzWXRQbkI5ZWs0aUJBa2pHV3ZTQmRvbXAwYnhQUHgzbUtEVUNod2xKR3dRU1pDMlFRbVd0azZ3MVl3NA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-08 [Smart Cockpit & L2+ ADAS: Redefining Mobility as an Advanced High-Performance Luxury Sedan Brand](https://news.google.com/rss/articles/CBMi1gFBVV95cUxNakVxNVRqQmVqcGdtaHVjbFZsOXB5NERQbV9IV2ZYZDZYSjRJN1V3NUJXZ3JtQ2c1LWpzS1RXM05OYm0td2lGbXZ3cmtod04tYVNISFFfMlhJVk9wd3VGVEZsZkdRVzNGVkVQWXFERjNfbndvcHduZzdjd1k5THpOTWYtMWhRZ0I3MjhTVjduNUxabUhzNjE1b2pEcF9ubWJVd1ZqS3VXUWJLOU5paDVQSDd4eERnQ2xiMVhBMW9iMk55UUotZ2FQdHRYWFJPY1hYVG9DQ2dB?oc=5) <sub>EIN Presswire</sub>
- 📰 2026-12-08 [China's Smart-Driving Race Shifts to Training Loops: Three Tech Routes Converge as Data Scale Stops Being the Only Barrier](https://news.google.com/rss/articles/CBMidkFVX3lxTE8xdHNFRGx0aHBMVXZGTlhBZEQ2Q19ORDBCNHBMREt6Yk85LTQ3SlkzT0lXNlV4eXNaMV9Zb0ZJLXZIcFdTS3gtc2RlRHlSdWxMa0hMMll1cTNWYW9TUWtCbVRnYmhSei1IeDdQUXlLUWN6eXRkT3c?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-08 [Voyah launches 2027 Taishan BEV in China at 64,500 USD, following market's turn toward pure EVs](https://news.google.com/rss/articles/CBMiyAFBVV95cUxQc1JDbG5wNk9Cd0xVSXdReE0zTm1KY3JkQ0NSc0VVV0tVUWFuNjhLN1NOLW03X21HbmRTRjhaQTM3Y0dJYlhxdkplX2pTc0EzTEEtVURrNF80RDF5QkJ1T2pvSkNMQ0s3R1FldWY0dUFrSkpFOWgtUUotcGlGM0JkMjZjN0hiY2pzRHJLZWdrck5CSWhqRnhUSDlaWUxtRmdKU2F3d1V2aFdkUzlYcW1JdkR6WlRsQVNDTlBNdllCSjhOMDJoR1VhOA?oc=5) <sub>CarNewsChina.com</sub>
- 📰 2026-12-08 [FORTHING at Auto Beijing 2026: Innovations from a China Top High-Quality Electric Vehicle Manufacturer](https://news.google.com/rss/articles/CBMi2wFBVV95cUxQU0llREdRWk9TaWdobWxrVVc5cnY0bXlKR0p3SVJXOGsxczZycm5jWHllWk1ESm5OZkRVVGF2NzdOMVZJckV2QmVhNm5JSUNjblhnX3JIV1QyZW01YnhZSlhBbDUzUDFxQnppOUhaOUo1cmJScWt4UzdrNVVQNGRsRzhhc2dJOEI1UTU0YWw0eWJCbTlPRXpCa1dwUTd1OU43LUx0V3ZSZDNzR1gtc3pESm54ZHhyTHhFTFd1ZkdBRjk2SGhSd2RFSk1qS1haMFQ3NWFXS1EwSkctcUE?oc=5) <sub>EIN News</sub>

</details>

<details><summary><b>Baidu Apollo</b> (28)</summary>

- 📰 2026-12-07 [Small club of nations chases a piece of the self-driving industry as US, Chinese giants expand](https://news.google.com/rss/articles/CBMiwgFBVV95cUxNcVZZa1NwR3F5ckZNMm5fZGdWTngtMW11d3RqUDlBa2tZN1p3N3J4SkZIX29Dd0hqeW5tMGdhY2NKZ2pWVkJicVdPZW4wSVM0ekVqWU4yVGJheHBKaVJCOG43TTNETTVLd1JNbGx2M1JjNGlqcEUtQ0RncjRwUTMta2dxWEhTSXdoaDAyYmdOQ2RRRWpBUmxwa3hZalRhY1pyd2VlRFI2UUtQczVVQ3F0OXp6Slg2dnJHNGoxN2VERGRXUQ?oc=5) <sub>WTVB</sub>
- 📰 2026-12-05 [全球L4自动驾驶行业深度：技术路线、产业链、商业化进展及相关公司解析](https://news.google.com/rss/articles/CBMia0FVX3lxTE1PakJHbFNLNnZ4YmxsQTFjajFOR0U0d2RhTTJFQzFCdTlONHkyZzRQSnBVNVF2aWpqa1FfTXZKUEFNSVhiVlNXQWtjeGJYMHFaS1U0bGtwVEh4QW10M1ZlbmJEX0lSWmxjYWpN?oc=5) <sub>财富号</sub>
- 📰 2026-12-04 [AI该不该抢人饭碗？李斌替司机喊停，雷军让机器人进厂连干8小时](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1hU3hrNkVCb2tISjFtZnNtRWpxZFBFdTlBWWxySXR1cTlJVEIzcEtueFhiV2k3cGxSRm1qYTI0cnlyUVktR01ob3N1czRkejR3LXBBMTZiVi1tRmM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-04 [奔驰、标致、雷诺等，密集赶来武汉！有品牌16个月至少来了13趟寻求合作，“放在30年前没人敢想”](https://news.google.com/rss/articles/CBMicEFVX3lxTFBac19uX2phazhkd1hrZXM5YVVKclU2WnNPMzhidFJxdGNsa3VfeUJJZ29fZ29OZXd4bXltNlJzOTk2UV9vdDNnU3JYRS1fRXBjamhlZUt1dDlsTC1vUTJiOHZxdG00Y2hkdEhqUkVwM3Y?oc=5) <sub>新浪网</sub>
- 📰 2026-12-03 [Uber & Motional Launch Las Vegas Autonomous Rides: A New Milestone](https://news.google.com/rss/articles/CBMi4gFBVV95cUxQSmRrZV84eEt5UmdXcXd5ZE0wODhDZW1ld3hMS3MtWnFKZUpZMi1sTkQ5djV2ajJIQ2ZQWUZTZXJaRnJjWHBBcGRvNV9wSGk0Yzl2Rk5CZUc5WFYyclVRX0lxdktRWVJLZURFNFY2MXNoaDdGamtQU2swdE9uSGdjZkpVU0p5aS1FS01TX0pXNmJjRTBVSGhIVUZuMFVHT2t6Ny1ST3NoNy0tNU9vektVS1BiYVVGNHlNZGFLRXA5U1AyanZFV2VsVVJJNXlsNk5RZXlxOWFtLVBYZlV1dE5ZeWxn?oc=5) <sub>The Globe and Mail</sub>

</details>

<details><summary><b>Pony.ai</b> (139)</summary>

- 📰 2026-12-08 [中金首次覆盖小马智行，给予目标价35港元及“跑赢行业”评级](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9weG9DeTM2c1NCb19QYWJ4LUgtN1lUby1vYnY5REVIYWpFWG1tWklzbTZlN1ZiYTRJQ3BaYzZrTjJfUkVCSGM4RUUxZVNiWG5TLUMtMDdBWHZSdkU?oc=5) <sub>网通社</sub>
- 📰 2026-12-08 [中金：首予小马智行(02026)“跑赢行业”评级 目标价35港元-证券之星](https://news.google.com/rss/articles/CBMiXkFVX3lxTE9OVHRidGxLanJVNFg5RmllaFVkT2YwT09UaDBMWVBFS0NKVDhiOUl1cl9OYV9XTGpWS2Y3bGd5c3ZDWmdscWJvZUtqNjNGUmM5ZWY0SFBWak51YmFrc1E?oc=5) <sub>证券之星</sub>
- 📰 2026-12-08 [【视频】3000万辆产销背后，长安用500万公里实测换来的底气](https://news.google.com/rss/articles/CBMia0FVX3lxTE1WcW1EYnlzaVJqWVRzT0l2LUV0X0t1UkE2bXZQcHR3OUU3RGNPVExmX29CZzlfSlJGRFZ5SnQwR0tfd0NGc0dLVXFaWFhGNUVPNW91ZnlVbEtvOHlaOC1zNGZQWjRkcnVNYjc4?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-07 [鹿明机器人完成数亿元A+轮融资](https://news.google.com/rss/articles/CBMiU0FVX3lxTE1pbXJzZUg4cndRV2h5cVdPajRvSmlpU05iUEhQVlNUbUJoRGE1RXJVRVp5NmVmcXVIZFBwWWJRVlBIdTA1OWQ2S2hJRG1MUzFOeTdn?oc=5) <sub>大河财立方</sub>
- 📰 2026-12-07 [UK, UAE, Germany and Japan Fast-Track Autonomous Vehicle Testing](https://news.google.com/rss/articles/CBMingFBVV95cUxNMG5IMEZqY2NWMW5EUGgtT0VlZ0REajhJYU1kQ25ocEU0aXhpMFlFdHNmX0htbDA0YktPMEIzTWxOSkVaVkMxd2JRMlp2RHZEc1Z1ZkpGZzI1dFkwNUI4dERhYXBmZ3BMcEt0M0NSZXF3ME93S2dJcEs4V3V4bGVubTlfZFRQNjkwc2JNNlZZMnNwa2x5WFExMm1pZUx6QQ?oc=5) <sub>Wisevoter</sub>

</details>

<details><summary><b>WeRide</b> (153)</summary>

- 📰 2026-12-08 [Thrun表示，交通的未来将不再局限于道路](https://news.google.com/rss/articles/CBMiogFBVV95cUxPUXVlemJVUVd1ZVFIWmNiM0ptdFJ5dVlXSU40el9OZ3hOcVRGeG05T295TGxxMTBrdTZXYXJuLWc4Z2dVWWxDRC1GYzdia0pKNFNpcVFzR2xncDNaRWIxYkt2WXdYc3ZPUmVramlIZXNWQ1ptM1Zvc0wwM3hjQ2NHNWwxY0VzMzdfY0p2RWxoZW9tRU9RczhZVUJELTVHdEFkTEE?oc=5) <sub>富途牛牛</sub>
- 📰 2026-12-07 [UK, UAE, Germany and Japan Fast-Track Autonomous Vehicle Testing](https://news.google.com/rss/articles/CBMingFBVV95cUxNMG5IMEZqY2NWMW5EUGgtT0VlZ0REajhJYU1kQ25ocEU0aXhpMFlFdHNmX0htbDA0YktPMEIzTWxOSkVaVkMxd2JRMlp2RHZEc1Z1ZkpGZzI1dFkwNUI4dERhYXBmZ3BMcEt0M0NSZXF3ME93S2dJcEs4V3V4bGVubTlfZFRQNjkwc2JNNlZZMnNwa2x5WFExMm1pZUx6QQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-07 [Guangdong and Other Regions Accelerate L3 and L4 Autonomous Driving with New Policies and Tech Breakthroughs](https://news.google.com/rss/articles/CBMikAJBVV95cUxQVmdkVDFCMGgzZWEwdTZMUHVwc2MzemZHcVUxMmJsOVRnaVZCeGlOR1hBTGEtWHM0YS1BYnJPaGxDbmxra3pHdDdXRE81SHRyc0RrY1N0aE5LTVRwZnVYR3dpVlZ6SG5nNDdWRnYxV0FlOVgteEc4V3MwQ1g4eWszV0FEZkNmMjBzQ3EzN2xYT0VXcEJXay1VVkd2eHZfQ2hNYW5BMUU1UW9pbjM4cmhMMGhpbDdMaGNzVjF1d2VKbkVzMzduU0FBOFFhU3dsaHROYmxEUG51U1N6QUVJTHhaSEQ0ZmNrcGpENHJnZVROVkRHTks3bEpaOFBGNU1GakIwWVg1WU5sYk5oWGxRdnFlbg?oc=5) <sub>Shanghai Metals Market</sub>
- 📰 2026-12-07 [首尔市长吴世勋深圳考察：2028 年汉江开通空中出行\|小马智行\|吴世勋\|优必选\|亿航\|人形机器人\|自动驾驶_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE5sazJ3RkpuUTZTRnE4UTA5d0FfdUxvRXowRlY0OUw5WkRMeTkzQmt3UXdzTWxNMUNBWW9zZTJUeHhtUW1XNGg1RlZkY3hESW55ME1UMWVLOFFuMXdOTUQycS1oRQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-07 [Tesla FSD HW3 Refund Push as Robotaxi Tops 10M Miles](https://news.google.com/rss/articles/CBMipwFBVV95cUxPZnJ1Z1J5Z3dhSmgyZE1xa3p0ZFRKcWZ6SUR5RkdZa3BSeWE3S1FlbG1iYk9KWDVPV1I4bTM1dXl0a3FJbXhidkZnOHo1MUtqQjc0bUk5S2dCaU02WUdrUXE5SEloN3pueC1WOHFET1hNcnhHc0FHeHIzMnoyQWZYOU9vX1JGNW9Ob2hqM1ZIaXdTczMzMzRhdmwtOU5Pb1BsZUh5U3dtUQ?oc=5) <sub>shattered.io</sub>

</details>

<details><summary><b>Horizon Robotics</b> (125)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 📰 2026-12-08 [Will Robots Create New Opportunities for China's Domestic Chipmakers?](https://news.google.com/rss/articles/CBMiyAFBVV95cUxNMEhMNkJqY2E2dV83Vm1YbENONWpKeEJYSTYxcmhNN2s2TmFBMTZ5UDVpeXg5MGxHaFJvekZvc1RqZi1qU3B4OE42WWgxZ0hrcFZBOEJWSzh6UGw4WmNrRjctdVhOUUhyNENhaFRjaDdFUkFxcGZYZnBvY1M4bTA2RHo0cHZYNzY0UFgzMGl6Ui1Eclh5dUJCWERmNWo2Zy00clljNkxrRUxlamFramIwTWl0RkV4emE1a3ZtaTNtMVd6TEZuS3JMZw?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-08 [New U.S. Export Rules Hit Roadblock: TSMC, Samsung Said to Pause Advanced-Node Automotive Projects for Chinese Clients](https://news.google.com/rss/articles/CBMidkFVX3lxTE9XTW83M2pwSGhsNlgzRjczZUdOMUpUM3pBbDJlT0ViMmdFTURja0JhMEg0Z3RiSXFTLVdYdl9fd2N2dTBzRWxaLWZadzZzblZoUlVtbFFUOVR0TjhjXzROZHJGU1M2Q1FzSkMxejFGdTZuTndMRlE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-08 [MG4 530智趣版智驾值得买吗？3个维度说清9万级L2+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1RbHpnNUtxaUp5WGVlNkZaSkk4dWxXUjlkRGFNbTJ3MndlTlRWZUxidWxzNnZNMEJGaFRfRE1RU01IRERnZFB6YWpWaHZGQ1ZqeDdTc19NTWpqNnpCVjlZ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-08 [市占率持续8个月攀升至26.3%！地平线10月装机量大增17%，稳居前二](https://news.google.com/rss/articles/CBMia0FVX3lxTE9yUE5iY1lCTzhmdU42QmRKVFJ4aG1EZm1wMGQ0WnhXb3I5UWozT08wREQ1TEF2QUlWZkdNTVN4RGNtTWx6NkNsbk1Na3N1eDg1QXlYTGZPczFLc1djRVktb0lscmNaVnZhU1JJ?oc=5) <sub>TradingView</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (18)</summary>

- 📰 2026-12-08 [China's Smart-Driving Race Shifts to Training Loops: Three Tech Routes Converge as Data Scale Stops Being the Only Barrier](https://news.google.com/rss/articles/CBMidkFVX3lxTE8xdHNFRGx0aHBMVXZGTlhBZEQ2Q19ORDBCNHBMREt6Yk85LTQ3SlkzT0lXNlV4eXNaMV9Zb0ZJLXZIcFdTS3gtc2RlRHlSdWxMa0hMMll1cTNWYW9TUWtCbVRnYmhSei1IeDdQUXlLUWN6eXRkT3c?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-08 [【视频】极氪001 2021款 001 长续航双电机WE版](https://news.google.com/rss/articles/CBMia0FVX3lxTE1xQVR3NHhLcnpUVHY5NjFJUXdrbmJkS29oaElFUEFlMGYzbG9RcDJndHEwTnRycklTVHJIM1RubVdvMjh0LXNEVmozRFd1N3RKMzlNS3ZjWDh1WnBvS1gxdkhkcUVxQmNGeFJ3?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-08 [【视频】一个多月的等待，给北京大佬定的碳素灰猛禽大R，终于到港拆箱啦](https://news.google.com/rss/articles/CBMia0FVX3lxTE5WeFRxSWY5QW1Md0tqbWFCMVVaVFQwY1d2cXZrYy0zNTJ0b09ERU1rXzNYZGVqWTh0akk4a0hfNVJ4ci02Vng2Z2c5OVFpQzJDbVBkck5MVXByMm9QSmlkWTdYMlMwc0dHVEtN?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-08 [【视频】一文看懂ID.ERA 8X四款配置差异](https://news.google.com/rss/articles/CBMia0FVX3lxTFBQTkRqWERia2lkSERvelU4XzkwclZwdE14UTdTeERlSlFwVjVkRU1HMkZibzNBZWJ5X0tITndDV2tJRHVndHY0VnVSTnQ3WWR2Z1V6eHNYLUc3RlQwSkdkZkY3YmFrOXItZENz?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-08 [自主品牌份额冲上74% 合资销量暴跌](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5xaWdsQ2FQekhXSmxxOHhCYjlpejRCNXRqalhENjdab09qYmEteWNaWFZNX2gyUE1NM3JPeDcwT1ZrczJlV2JBNUhzZTliZFlxZ2FiQmpNV1Y4SnM?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (18)</summary>

- 📰 2026-12-07 [Musk Says Tesla’s Hardest FSD Training Job Is Finding “Anything That It Does That’s Wrong”](https://news.google.com/rss/articles/CBMisgFBVV95cUxPQml0YmR4eUlzSUttVl94WkRPM0pkLVhNTjZWRDk4WlVQck42bXlNLXM0LVIwaXFaV3pJaFZpbTM5M3p0UERLWFVFbXNUY2p6WFFwWVVtREluQU1tZFBncmlPSlowcC1wY0M5UDI1ajJ3YW9jWTI0WFczT0lWME5hQ3BpWm1JaFlnRmpUV1p0VTd6UUNjT2VaN2tCVnpVNmxaZV9LQ1NKcEthdnp4ZHMteTRR?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-06 [Enabling Drones to Navigate and Land Safely Without GPS](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNS2R6WjFNLVNEYi1tNzkzUHdxV1plbC1VMWxHN1VOTFMxTU9YZmQzZ0MwNV80UlFHRlZaai1DZUZic0FIY1BIQzNNLTNmb1pyTEQ3WDV2Mko2YnBYVXE5VnZ5MnFodmpNR3hDeDdFRF9odVotRnlZSGFNcVprXzdGMWZkZ0dldHI3bnVCM0NweDZFMnRETjdCdl9jLXpoTnhXSE1lOXlzMVQxN3JYZU55S3dEUG92alB6cGk5dGswaEpBUERFRzh3bHZOM2hvZTEtMWxVYkxGMFhWVkpWOENIZVdKVkpwQWh6eFhxVWgyeDRnQQ?oc=5) <sub>Haaretz</sub>
- 📰 2026-12-06 [Musk Says EU-Wide and China FSD Approval Could Come “This Month.” That’s a New Front Against BYD](https://news.google.com/rss/articles/CBMiugFBVV95cUxPVHBhUlRKSTRYMDdneklnRlhrREZLWW55NU1pVzF6aFdhX21PUEo3ZXZpRjFDWnNDOWpFdGt2NlNGLTg4bE90Ri1CcEVDYjdvbWppZ3g4THlBMkNaSjc2dTBEckx1TVBTSVJWdU8xb3Z4aHdIYndSQk04OWItZ3hCY01ST3FiVFV6ZEZfYlBudEthUVJvRm10dnFOeGppb3B1N1hPNVB3MGpCTFk0Q1Q2eVJkcU83OFB5Smc?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-05 [Hamburg autonomous electric shuttle trials start in 2027](https://news.google.com/rss/articles/CBMivgFBVV95cUxPdFZ0cllvMFl0QVdqZmRRandxdno4ZFAybkJCNW1CQlc4akxlVkdRNTVyZk5aLWctTk9UVVZwa2p2VHpkaHd6enFENUtXN0ZuOXM4ZTJ4UFBLTWFKYkppVV9RYWJIcXBfb2tnRENOU1NpRG5Ma2dWVHRBQmx5UGtXUkFxVG5FX1lJNXhaUElxM3h5WTRjMlQ3REl1OTFpNlZrUlBJZFVVdno3dFB6b2dndEM4OU9jTjBLRnh6XzhR?oc=5) <sub>KarloBag.eu</sub>
- 📰 2026-12-03 [Ford's $28K Fathom to feature new, in-house built hands-free driving system](https://news.google.com/rss/articles/CBMi0gFBVV95cUxOT3c4Rnh5SVhlM3NIZzhKa3lvTGF0VEdyX0Z1b25hVlUzZG1EU1pnWm5CYUMtUTNHeTVKU1llSmlyUWEwb0J5aWRFaHNadExCcXBQamIyVHZyU1VtWTNDMkNOUmN5SU9TWWxwREFrUzV6Vm9qYTJGZjVYelpwY3RMWW9aM2lNVEt2WVBtTHFOa3dIRDhOQUI3akZJbC1VX1RVUXh2RE1PZlRjbjFIbjItMjhZS0ktc0ZfNXhveS0zN3lXSV9pc1JKdmk1VkJJV3Vma2c?oc=5) <sub>Yahoo Finance</sub>

</details>

<details><summary><b>Aurora</b> (28)</summary>

- 📰 2026-12-07 [T2 Licenses PlusAI Technology for Autonomous Trucking in Japan](https://news.google.com/rss/articles/CBMimAFBVV95cUxQLThudUoyaEt4cE9NMFE3WUZXaHRpYXNnX09HR0FxWV9GdG5sZE50Skg3M2ZnTXJScWhHbndoSXRFcFFIc1VTQ2dNMjcxbGxibkZyd0hJX1IxQTA3MS1RNGtQdVl5dHQ4QmFlcjF0b3g2TE9wUzh3Q19naU9UWnl3ck13T1AyaU1lQktDd2k3WjdOUVZfZnZubQ?oc=5) <sub>Advanced Clean Tech (ACT) News</sub>
- 📰 2026-12-07 [Aurora Innovation Falls 7% As Technology Stocks Sell Off](https://news.google.com/rss/articles/CBMifEFVX3lxTE4yRDYya3c5R1VfZndFaVltSm5LRnNMejFrU0djbEgtNU5CbmhpS2lxcWpudWNwNjI2MEM1WV81TV9hakFhVTVSb1lWUHdIT0ZvZzJqU2RfakJzSDBPcTljampNY3ZUYjJ0RlREUDZOX2V4cV84elFEeWdPMjc?oc=5) <sub>Timothy Sykes</sub>
- 📰 2026-12-05 [Samsara adds autonomous trucks to its safety and ELD tools](https://news.google.com/rss/articles/CBMicEFVX3lxTE1tSEN0WVJiTTlhM2RCajFVTGduQmVDa1lCTmpIUjVtZjd0cEtRVkhFNjNWQ2tCdXl0TWRCWXpWaHd3REVTeURBcGtvOWRPeDVVbXU3RTVWSVNMYlhKeWhBQVdkanVPZXI1NXJMTk5rUHY?oc=5) <sub>FreightWaves</sub>
- 📰 2026-12-05 [Samsara Extends Safety and ELD Tools to Driverless Trucks](https://news.google.com/rss/articles/CBMiogFBVV95cUxNWkx4VlVOODBwRlI3R0JQdmI1YU45S283TW9Wc2xsTU9XRTZsRkcxY0F6MFhLQUphNXNCeTZQdFh3SWM1Z2k3SVFkN3RZVHVCaVVVX2Z6M3hPeWIzQzAtS0NrR3F3SWswcldYc0Q4T2tYeVpMMjBybEIyWXQwbG9YNFhxbXJTd29UUUlGVGZQVFJTYy02OS1wYk1ENzBFWnZBRWc?oc=5) <sub>Dosya Haber</sub>
- 📰 2026-12-04 [How Is Samsara (IOT) Turning Autonomous Trucks Into A Bigger Fleet Software Play?](https://news.google.com/rss/articles/CBMixgFBVV95cUxPclFXdlhBcllrR0V3Qm9vaXp3U1BnTFRwaGEwWFFqWGJMX3pEMUFONHJZX2hMM1V4Qno3RHJVN2R1ZWpvNkVqdklETlBLS18xZTlyZGRkVnpWbjd5bV9xcDFvbG5zMXBRU185ZWRmdk5lMUpFMDhEWV9sWVk2alZUOFlzcGhEOUY4Y21iV3N5V01Ua2RfbWU3VTlfaGFURHpxMWcwRXV2WG5mNnpya1BEUmtVUENyM2ZIaWZwbDM5emh4NUpZa1HSAcYBQVVfeXFMT3JRV3ZYQXJZa0dFd0Jvb2l6d1NQZ0xUcGhhMFhRalhiTF96RDFBTjRyWV9oTDNVeEJ6N0RyVTdkdWVqbzZFanZJRE5QS0tfMWU5cmRkZFZ6Vm43eW1fcXAxb2xuczFwUVNfOWVkZnZOZTFKRTA4RFlfbFlZNmpWVDhZc3BoRDlGOGNtYldzeVdNVGtkX21lN1U5X2hhVER6cTFnMEV1dlhuZjZ6cmtQRFJrVVBDcjNmSGlmcGwzOXpoeDVKWWtR?oc=5) <sub>Simply Wall St</sub>

</details>

<details><summary><b>Zoox</b> (78)</summary>

- 📰 2026-12-08 [Zoox expands robotaxi service into more areas of San Francisco](https://news.google.com/rss/articles/CBMingFBVV95cUxQZDNjaWJrNWhnMVpQRHp4Tk55RUJSMGRtTl9GNzhScGt2QkhCaXItRmlEdnZRRmF4a25tano1SDZhTlVzMkIxNjFXb2hMYlNHQTRrajBNdTNrZkFaY0ZHQVBDQmhiY2tPbzlwcmhEelZna0xZMmJUal9rXy13U195UTFCYlNPSHA2SkNEaFFLWmRGZ1lBNmxEeE0ycmhpQQ?oc=5) <sub>CBS News</sub>
- 📰 2026-12-08 [Singapore Launches Report to Track Autonomous Vehicle Safety](https://news.google.com/rss/articles/CBMimgFBVV95cUxPVk8wdGk0cnJHQ2JoSzdSbnUwdTF6V2tsSF9BblFYVXdkUEVUaDB3NTNHR1NGcHFHMzRPLVpfWm0yeWFBaGVqMGE4cE9yY1hTU3BIX0NkUHNxdzBpaDJhZXJ5cHNWTkM4YklKc1g3dkU2c0tuQjRhQ0VSd3lRSnZxRWpUb255NjdZT2Y5ZzliR0Q0U1FlWi14aFdn?oc=5) <sub>Future Transport-News</sub>
- 📰 2026-12-07 [Amazon-Owned Zoox Expands Robotaxi Service Across San Francisco](https://news.google.com/rss/articles/CBMimAFBVV95cUxOamNsZjVNeVVkVFJ4Q1EtekxnLTBZTE5XQ3NwNWVYZWVSZ1FBVU82Wm50VXI3QmctVDhKZEhLUndnanBhdnZUNFRJeFN6NFpWVHpFOHZoRGkxaHE4ekFXeWdqT0tIZm1LWk1ZV2kzQndnRER5ZjhWSmEyZTYweHh6Q25CTkxBR1JXdGY5MDh1Q3RqMngwRkxpMw?oc=5) <sub>SFist</sub>
- 📰 2026-12-07 [Zoox Expands Robotaxi Service Across San Francisco](https://news.google.com/rss/articles/CBMijAFBVV95cUxPYkhWbmNpb2o3QUdMWlFhZFduVnRSSkFxc1dVNzAwLTJfNGlhRS1TUnB4bEMzaGljRHFJWGJfdWFJX3Qza1J3U1M4d3R6OHE0bjVDS055Ry1VTkF1dEdTcHdUd0dOLWRhdEF5UTBVeHoxUFpJQkRScFFNbjRvVGh3V1VmTFFLRTVXX1FVNg?oc=5) <sub>Future Transport-News</sub>
- 📰 2026-12-07 [With Motional, Uber Offers Driverless Rides in Las Vegas](https://news.google.com/rss/articles/CBMimgFBVV95cUxQckhEVWxRTWFxekV2T3JWMkhmaDU2OVpYTWJ2dmEwdmExZlV6MDZ5RHJDbkw0a3hyUWFzT0VLTGhFOURtUmszNXpuQlB5eXU4N3ZiWVhmaW5RS1RuXzk3MFJPYV9HZEJfVkpvNUMyZzJQN1cxR1FJbF81Zno4a0NJeHhiclpEdV81c0RWSVZhUXdrQU5vcVotNHBn?oc=5) <sub>GovTech</sub>

</details>

<details><summary><b>Motional</b> (100)</summary>

- 📰 2026-12-08 [Motional goes driverless on Uber in Las Vegas](https://news.google.com/rss/articles/CBMinwFBVV95cUxORGh6dF9CLWpBODRfdkFWWTc1VXpFM2pWa3c4Nk1OUUFMUkxzX0h6T0NvU0VrbE56Q0g4endTZW5VbVhOTWFZY08td2NPbjMyS1RTRFM4ZEg0VWdBNmtiWXc4VHlWU2ptM05LSERreU5WWDhLd2l0MnRqRXc1WGV6dlRzSUVXbVpSUXpna1Vhc1FLWV9na1BHbUpoU1N6NE0?oc=5) <sub>Transportation and Logistics International</sub>
- 📰 2026-12-07 [Chung's Self-Driving Bet: Motional Hits the Gas on U.S. Robotaxi Rollout](https://news.google.com/rss/articles/CBMimgFBVV95cUxPRW5CNUpFOV9zQ0lUdXVuUXNQMk92VDRvOTRjTG5xYTRDUWRWQl84VGVXQUMzdlBNUWZCMDJoY3lEUFVkLXhYWDRkSDhwZEk2b2o0XzZ0RGxjWW9ia01qM2Q1OWhEeDU4SDc2dGZVaXlKRUoxdmZjdHFCaTJYOTI3U0xPT2Z5ekxmSHoxTXhYcVhpMnZ0cWlvZ1pn?oc=5) <sub>Seoul Economic Daily</sub>
- 📰 2026-12-07 [Inside Motional’s road to driverless robotaxis with Uber](https://news.google.com/rss/articles/CBMikAFBVV95cUxNOEdERXVtZXB1b1RIclZvUzZENWtpNDRtRWtZYWtZQVJNVVEtQ04yNFhCeUJUaEhIajQ3NThIM0VVamllR3hTdnQ2WkpEUWl3eE1GT2RkU3VhSmE4OVVMN00yY1E5a3JtR3B2WTlaUkUzekZuSW84RVY0bHZLM1BZeTdKMXpuSldpU0tvWFFFMzY?oc=5) <sub>The Robot Report</sub>
- 📰 2026-12-07 [With Motional, Uber Offers Driverless Rides in Las Vegas](https://news.google.com/rss/articles/CBMimgFBVV95cUxQckhEVWxRTWFxekV2T3JWMkhmaDU2OVpYTWJ2dmEwdmExZlV6MDZ5RHJDbkw0a3hyUWFzT0VLTGhFOURtUmszNXpuQlB5eXU4N3ZiWVhmaW5RS1RuXzk3MFJPYV9HZEJfVkpvNUMyZzJQN1cxR1FJbF81Zno4a0NJeHhiclpEdV81c0RWSVZhUXdrQU5vcVotNHBn?oc=5) <sub>GovTech</sub>
- 📰 2026-12-07 [Your Next Uber Ride in Las Vegas May Have No Driver](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPRzdnRVA1aVdGWTl4RFNFenNOeWVWSjlkam9CMTY5dUtwcjEyTEZsd2g3cW9jbVkySmQwbmstNnU1QjZ1ZURPcXE0c0pjdTE5Y2xjbmZNOWJsZGxlYlhJMmlUS29rQjByb2E2VDdXN0JqLWtab1NHVzhoWm5JQlBNejFLemI2MlRD?oc=5) <sub>Autoblog</sub>

</details>

<details><summary><b>comma.ai</b> (9)</summary>

- 📝 2026-12-05 [balltoss](https://blog.comma.ai/balltoss/) <sub>official blog</sub>
- 📰 2026-12-05 [George Hotz Says AI Is Now Smarter Than Him](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBIWDdodWhjT3RpejRkOGFEWHdEb1ZDa3JKSk1HLTN0WjNxOVJzeFhLRl9Wb0Y2Z09OU1lLZ0tJSEFuSF9tUXZWcEJhQ2hjbGtobjB5d2xuZnZyWlp0NUVnUGtBdkFFS3Vx?oc=5) <sub>ShiftDelete.Net</sub>
- 📰 2026-12-02 [Teen Hacker Who Cracked iPhone at 17 Changes Tune: AI Has Surpassed Me, Liang Wenfeng Is the Hero of This Era](https://news.google.com/rss/articles/CBMidkFVX3lxTFB5aDBPbnNqMjgwSGxsWnRLM0NZR2Z5RGpXcnpidlk3c0F4YmZEd1hsckpKUkN2LWtGLUtMdmNNcXQ0MFhESDhpUXBpaFZ0OURTQkV5M25MaEpYQTZNTFpLWVdJXzRwamdjX3ZzcGU1RW81eEh5WEE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-01 [George Hotz Says AI Now Beats Him at Code and His Plateau Call Was Wrong](https://news.google.com/rss/articles/CBMiogFBVV95cUxQdmZZU25fRUNCdUFFeUtmaWFaVF80TGtmc1dPYzNZOFBkV1BJRTRFY1J5NFJKQTdNbTRySmFOM2owVDJrQ0dvTTlfUmljYVk3SnczODVkVUFKNFJCcEJYYUZ4bVloeFVMTlNtbjNpdmptM1ZMYnJ0WGZ5YXJodi1EMHJUNm9BUDE3ZWZkbGttRmhteXJmc0RuQi1pZzYzX3drQkE?oc=5) <sub>Startup Fortune</sub>
- 📰 2026-12-01 [George Hotz: AI Models Now Surpass Human Programmers at Micro-Tasks](https://news.google.com/rss/articles/CBMimwFBVV95cUxNb0Q4Qm5nMlpLX3dsRGVQcTZrTk9wbnkyb2pCbWZ1MmdmR3czWGQtQlhLUER5cnRPcnp6ZFRqZDJlYlRRbV9ac01tckp1ZzFuMGZ4d29QRnhHRGJ1U3BFNTBpTTVDc1VqSTRmYjBnWmhkMEgxUnVQcUl5TTFQRWY5N0lCOVhyekdoLXZ5YmRaNUMyZDl0Z0dZV0k2cw?oc=5) <sub>news.lavx.hu</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
