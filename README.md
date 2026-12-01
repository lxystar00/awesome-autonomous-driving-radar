# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-01 · 1,301 papers tracked · 42 curated.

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
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (12)
- [3DGS / NeRF Reconstruction & Sensor Sim](#3dgs--nerf-reconstruction--sensor-sim) (4)
- [Perception: BEV, Occupancy, 3D Detection, Mapping](#perception-bev-occupancy-3d-detection-mapping) (6)
- [Motion Prediction & Behavior Modeling](#motion-prediction--behavior-modeling) (1)
- [Safety, Robustness & Evaluation](#safety-robustness--evaluation) (2)
- [Industry Tracker](#-industry-tracker)

## VLA / VLM for Driving

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [SafeDriveVLA: Navigation-Conditioned World Model Dreaming for Conflict-Aware End-to-End Autonomous Driving](https://arxiv.org/abs/2610.20609)<br><sub>Shaoyuan Xie, Zihan Zhang, Jingxuan Wang et al.</sub> | CoRL 2026<br>2026-10<br>📑 3 | [⭐ 37](https://github.com/ASGuard-UCI/safedrive-vla) | Vision-Language-Action (VLA) models are gaining attention in autonomous driving, inheriting commonsense priors from large language models (LLMs) and widening the navigation interface from a fixed command set to free-form… |
| [Teaching Vision-Language-Action Models What to See and Where to Look](https://arxiv.org/abs/2607.01658)<br><sub>Yuguang Yang, Canyu Chen, Zhewen Tan et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 38](https://github.com/ShivaTeam/DriveTeach-VLA) | Vision-Language-Action (VLA) models have emerged as a promising paradigm for end-to-end autonomous driving |
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 47](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 5](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 1 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 3](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 2 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 28 | [⭐ 581](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 5 | [⭐ 452](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 487](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 3 | [⭐ 32](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
| [FrozenDrive: Zero-Shot Text-Guided Driving Scene Generation and Data Augmentation with Parameter-Free Frozen Diffusion Model](https://arxiv.org/abs/2606.20110)<br><sub>Yuhwan Jeong, Hyeonseong Kim, Daehyun We et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 10](https://github.com/daehyunwe/FrozenDrive) | Synthetic data for autonomous driving is surging, powered by diffusion models that promise scalable scene generation |
| [MESSENGER: Memory-Enhanced Sequential Scene Flow Estimation via Autoregressive Next-Frame Forecasting](https://arxiv.org/abs/2610.10759)<br><sub>Jiuming Liu, Jianing Li, Mengmeng Liu et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 0](https://github.com/liujiuming123/Messenger) | Scene flow can capture low-level 3D motion displacements in dynamic scenarios |
| [ASTAD: Asymmetric Style Transfer for Synthetic-to-Real Adaptation in Autonomous Driving](https://arxiv.org/abs/2606.29286)<br><sub>Dingyi Yao, Xinqi Zhang, Lihui Peng et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 2](https://github.com/Dingyi-Yao/ASTAD) | Synthetic data mitigates the data scarcity problem in autonomous driving perception |

## End-to-End Driving & Planning

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [UNIVERSE: Unified Video Action Models for Autonomous Driving with Flexible Mask-Modulated Modality Generation](https://arxiv.org/abs/2607.05133)<br><sub>Mengmeng Liu, Diankun Zhang, Jiuming Liu et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 18 | [⭐ 6](https://github.com/xiaomi-mlab/UNIVERSE) | World Action Models (WAMs) can improve action generalization in autonomous driving by learning scene dynamics through dense future-video supervision |
| [MOJITO: Modal Joint Learning for Unified End-to-End Autonomous Driving](https://arxiv.org/abs/2607.23511)<br><sub>Zhijing Cheng, Xuancheng Zhang, Donglin Di et al.</sub> | ECCV 2026<br>2026-07 | [⭐ 31](https://github.com/mumucc01/MOJITO) | End-to-end autonomous driving systems commonly follow a cascaded two-stage pipeline where a perception stage compresses multi-modal sensor inputs into a compact context and a downstream planner predicts trajectories cond… |
| [DreamStream: Towards Policy-Oriented Generative Simulation for End-to-End Driving](https://arxiv.org/abs/2609.26792)<br><sub>Ziyang Leng, Sicheng Mo, Seth Z. Zhao et al.</sub> | CoRL 2026<br>2026-09<br>📑 2 | [⭐ 18](https://github.com/VAIL-UCLA/DreamStream) | Faithfully evaluating end-to-end driving policies in simulation requires observations that are not merely photo-realistic, but preserve the scene features a policy relies on to make decisions |
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 6](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 32](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 14 | [⭐ 151](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 27 | [⭐ 216](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 1 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 13 | [⭐ 91](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 7 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 242](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

## 3DGS / NeRF Reconstruction & Sensor Sim

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [MCSplat: Multi-View Photometric and Geometric Consistent Feed-Forward Gaussian Splatting for Driving Scenes](https://arxiv.org/abs/2610.25345)<br><sub>Yifei Wang, Wei Tian, Wenhua Bao et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 1 | [⭐ 17](https://github.com/yfwang0824/MCSplat) | Driving-scene reconstruction via feed-forward Gaussian splatting from sparse multi-view images remains challenging due to two factors |
| [Pocket-SLAM: Rendering-Area-Aware Pruning for Memory-Efficient 3DGS-SLAM](https://arxiv.org/abs/2606.24796)<br><sub>Leshu Li, Jie Peng, Yang Zhao</sub> | ICRA<br>2026-06 | [⭐ 16](https://github.com/UMN-ZhaoLab/Pocket-SLAM) | 3D Gaussian Splatting (3DGS) has garnered significant attention in Simultaneous Localization and Mapping (SLAM) due to its advances in capturing fine-grained geometry features and synthesizing novel views |
| [NIDAR: NIR-Guided Intrinsic Decomposition for Scalable Scene-Agnostic LiDAR Intensity Reconstruction](https://arxiv.org/abs/2609.36878)<br><sub>Junjie Zhang, Jie Yin, Kefei Qian et al.</sub> | IROS 2026<br>2026-09 | [⭐ 25](https://github.com/Zjj587/NIDAR) | LiDAR return intensity provides complementary surface-response cues for robotic perception and state estimation, yet many simulation pipelines omit it or reproduce it using reconstruction methods that require real intens… |
| [MM-TRELLIS: Point-Cloud Guided Multi-Modal 3D Vehicle Generation in Autonomous Driving](https://arxiv.org/abs/2606.24301)<br><sub>Hongli Xiao, Youjian Zhang, Yucai Bai et al.</sub> | ICRA 2026<br>2026-06 | [⭐ 10](https://github.com/HongliXiao/MM-TRELLIS) | Recovering realistic 3D vehicle models from autonomous driving scenes is crucial for synthesizing training data and building simulation environment |

## Perception: BEV, Occupancy, 3D Detection, Mapping

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Horizon3D: Sparse Radar-Camera Fusion for Long-Range 3D Perception in Autonomous Driving](https://arxiv.org/abs/2606.31096)<br><sub>Geonho Bang, Geunju Baek, Dongyoung Lee et al.</sub> | ECCV 2026<br>2026-06<br>📑 3 | [⭐ 26](https://github.com/geonhobang/Horizon3D) | Long-range 3D object detection is critical for safe autonomous driving at highway speeds, yet existing radar-camera fusion methods remain limited at extended ranges |
| [DRS-VPT: Directly Relocalizing in a Scan with Vision Point Transformers](https://arxiv.org/abs/2609.12557)<br><sub>Lanke Frank Tarimo Fu, Maurice Fallon</sub> | ECCV 2026<br>2026-09 | [⭐ 33](https://github.com/ori-drs/drs-vpt) | We present DRS-VPT, a feed-forward transformer architecture for foundational image-to-scan registration |
| [PointLAM: Local Attentive Mamba for Efficient Point-based 3D Object Detection](https://arxiv.org/abs/2609.21780)<br><sub>Xuanming Shang, Weijia Zhang, Chao Ma</sub> | ECCV 2026<br>2026-09 | [⭐ 6](https://github.com/XuanmingShang/PointLAM) | 3D object detection from LiDAR point clouds faces a fundamental dilemma: voxel-based methods achieve efficiency at the cost of geometric quantization, while point-based methods preserve fidelity but suffer from prohibiti… |
| [PriorMaskMap: Robust Online Vectorized Map Construction with Biased Priors](https://arxiv.org/abs/2610.39283)<br><sub>Haoming Xu, Wei Li, Yu Hu</sub> | ECCV 2026<br>2026-10 | [⭐ 2](https://github.com/healenrens/PriorMaskMap) | Online vectorized map construction provides autonomous vehicles with essential, real-time semantic and geometric scene understanding |
| [Vernata: Self-Supervised Learning of LiDAR Point Representations](https://arxiv.org/abs/2608.06919)<br><sub>Oliver Lemke, Alexander Liniger, Abel Gawel et al.</sub> | IROS 2026<br>2026-08 | [⭐ 23](https://github.com/rai-opensource/vernata) | LiDAR serves as a primary sensing modality for robots operating in outdoor environments |
| [Towards Compact Autonomous Driving Perception with Balanced Learning and Multi-sensor Fusion](https://arxiv.org/abs/2606.02979)<br><sub>Oskar Natan, Jun Miura</sub> | arXiv<br>2026-06<br>📑 47 | [⭐ 9](https://github.com/oskarnatan/compact-perception) | We present a novel compact deep multi-task learning model to handle various autonomous driving perception tasks in one forward pass |

## Motion Prediction & Behavior Modeling

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Flow-ERD: Agent-type Aware Flow Matching With Entropy-Regularized Distillation for Diverse Traffic Simulation](https://arxiv.org/abs/2607.06957)<br><sub>Seulbin Hwang, Kiyoung Om, Dae Jung Kim et al.</sub> | RA-L<br>2026-07 | [⭐ 0](https://github.com/seulbinHwang/flow-erd-project-page) | Realistic and diverse traffic simulation is essential to autonomous driving development |

## Safety, Robustness & Evaluation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [CCFM: Collision-Constrained Flow Matching for Safety-Critical Scenario Generation](https://arxiv.org/abs/2607.04451)<br><sub>Ke Li, Kaidi Liang, Yuxin Ding et al.</sub> | ECCV 2026<br>2026-07<br>📑 1 | [⭐ 3](https://github.com/KELISBU/CCFM) | Evaluation of autonomous vehicle (AV) planners in safety-critical closed-loop simulation is essential for real-world deployment |
| [CADET: A Modular Platform for Evaluating Distributed Cooperative Autonomy in Connected Autonomous Vehicles](https://arxiv.org/abs/2606.04072)<br><sub>Pragya Sharma, Brian Wang, Mani Srivastava</sub> | ICRA 2026<br>2026-06<br>📑 1 | [⭐ 0](https://github.com/nesl/cadet) | Deep learning models are increasingly central to autonomous vehicle (AV) pipelines, yet their integration has traditionally followed a monolithic design where perception, planning, and control execute on a single onboard… |

## 🏢 Industry Tracker

Latest 14 days of news, official blog posts and new open-source repos from tracked companies. Full daily feed in [`daily/`](daily/).

<details><summary><b>Waymo</b> (248)</summary>

- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-01 [Waymo Taps AMD Chips to Power Its Autonomous Driving System](https://news.google.com/rss/articles/CBMirwFBVV95cUxQX09iUUdEV256cl9FRndXZjlsZzk4UGxQRWpSU3BjYkUybC16R1JxYVhVQVZMM0NmR2JhWVhYWHhQblNlaDBmcGE5dHFlY240UFhlZGQtZjRUOTFmZ1FrcTgxeUljdFhBdkNQdENiS3BhTFNvRndTWUZIZzRreko5dnFWZ1lzenRaWHU5QWxiWnVlYkRyaGItbXVfLU91NXBaNDBaZ0NrRE14bnUyakJz?oc=5) <sub>Bloomberg.com</sub>
- 📰 2026-12-01 [Waymo Picks AMD Chips for Its Robotaxi Driving System](https://news.google.com/rss/articles/CBMikAFBVV95cUxPV1pOWUF2cnVrZHVwWEVxQVN3dG1Gck5yYUNPdnZfYk5WR21KNnRRMng0aEtqSl8tcFhpMlF1SG83WUZIT1J3bkNmaXQtOEdkMWhFZEczb29UNUlRX0VhVlFZMEJUUHJ1bmZwNjZNUjVZaXhnM2l1SnJoeksyRkFCbjc0WllrMTB2aHl0c2FUd2I?oc=5) <sub>The Defiant</sub>
- 📰 2026-12-01 [Zoox, Tesla, Waymo: A guide to Miami’s self-driving taxis](https://news.google.com/rss/articles/CBMinwFBVV95cUxObDNXUjlVaE1BRXp0RWc4VVVxNk1EY1RPeFJQSzlTYXJWSG5ZOXh2ZnFWWl9WYzRMNW1BM0pwRTlFakpaMl9aZmYzcElhWlhCS0ZaTmJvOFJ1TXRzdjZSZHNBbjZjSXpHYU5VSWFxU3N6MWN0SDhNWUgtT1NGemFDUTVUOVlXZjNkYTAwMGdDbW9EdHBoeklfaVNXTDM4emc?oc=5) <sub>Miami New Times</sub>
- 📰 2026-12-01 [Waymo Taps AMD Chips for Robotaxi Brains in Multiyear Partnership](https://news.google.com/rss/articles/CBMiowFBVV95cUxQSW5FRjFxLTREeGdlcnFYU0dpWVUzaC1jQ0w0V2VmbFNZdWxyOThGWTJEUG9XMm1RT1Y1SzlkMHd2V1JZa0pHN01tZ0MtT1B0eEpSeFJlVmpQRGVzRWZqdWptUWw2N2c3TGRlNk44enAxc0hOdmI4OVVGcEZuRmNILVhtUmd6OFZkOVUzanZFamtYaWlYRnJIQUNPZjVRcHhhNDk4?oc=5) <sub>Electric Vehicles</sub>

</details>

<details><summary><b>Tesla</b> (381)</summary>

- 📰 2026-12-01 [Tesla to Open a Charging Station for Its Robotaxis in Tampa](https://news.google.com/rss/articles/CBMiZEFVX3lxTE1nZ2lWUF9sVHdqaUtxbFBLcEJXR2NIUUthb3BhR2Y4QVptbUw3M3ZlZ0ltS2t1YzV4UXB6czJMRjhkNlBZS3lRRlhqeFAtLU0zREFMQnJCR1otR2RNT1JYTDJxLUg?oc=5) <sub>TBBW</sub>
- 📰 2026-12-01 [Tesla Registrations Surge 479% in France, but Norway Sales Drop 30% as EU FSD Vote Nears](https://news.google.com/rss/articles/CBMi1AFBVV95cUxQRVFQbTNIeG0wWTVFZkw0ZDR5TUtLXzNMSU5JYmM1WGZKcEVNeWo0OW12YVpRSXFGYjFGQWY3dTB1N2E4WTE5WmltQUs0V1lVUHBQTFpkQzhwUGxxTVdSRk1STElXcFhGNHF1ODlJcVpQT0tqS2ZRYVhWYUFsUlVxTFk3M0tta21ZRzJpS2I2N3FVRVBMLU84UHdpY0tCVHNqckZKUlM0azIwVlliR0VyOEZ0blJaYWZnSUhJdlBkUDZTLV9JOHlQWURTTzJZSWtMXzkxRQ?oc=5) <sub>Benzinga</sub>
- 📰 2026-12-01 [Tesla new registrations in Denmark rise 40.5% year-on-year in November](https://news.google.com/rss/articles/CBMipwFBVV95cUxOLWhfbW45N1JXTUdhSkF5SVk1aUY3dEpiN0NQSzlpcU91STBnNjROQUNqN3dxQVhNa3hKS0pfd3hXc1JmQjNrQUM0azJ1QTdaeXpoLWk1eERvVTYyUGNURTgyN2d4VmR4SmlsNTFyb2t4VUNtQ3N6c05EYnRvbmNQWk9pWnpiYl9Qdmh2MTFndWVzejNRWDBKWEpuOG83SUNmcjBvOXdrWQ?oc=5) <sub>Reuters</sub>
- 📰 2026-12-01 [Tesla opens Semi Megachargers in Texas, Illinois, and North Carolina, delivers 50 trucks to HMD Trucking](https://news.google.com/rss/articles/CBMi2AFBVV95cUxPaThnOUFfNmR5XzBZQ2FncHViNWF3SXlVVnV1aUpRbEp2Z0VNTDZqdE5sY25BMmVUeU5UUVcxcGRiazQtQVhRVWFzWmlOSUJqb205OER4a3RPSHAwb2l3S0hTVm43UEJORDl3LXBPb0o3d1FMOXZiYzNtSnlyaWV2NFY5MjhEby1QQ3FsNVM1MmtYblNlWjg4Q29Fb2FlU21aUnJLc1pMSDQxWlRnS3JqbTJ4bTNQWUtYM1ZNZ0hRVFNNZ0U1OUVPOGVGNEJXZjNnXzBxZmNibDc?oc=5) <sub>Tesla Oracle</sub>
- 📰 2026-12-01 [Zoox, Tesla, Waymo: A guide to Miami’s self-driving taxis](https://news.google.com/rss/articles/CBMinwFBVV95cUxObDNXUjlVaE1BRXp0RWc4VVVxNk1EY1RPeFJQSzlTYXJWSG5ZOXh2ZnFWWl9WYzRMNW1BM0pwRTlFakpaMl9aZmYzcElhWlhCS0ZaTmJvOFJ1TXRzdjZSZHNBbjZjSXpHYU5VSWFxU3N6MWN0SDhNWUgtT1NGemFDUTVUOVlXZjNkYTAwMGdDbW9EdHBoeklfaVNXTDM4emc?oc=5) <sub>Miami New Times</sub>

</details>

<details><summary><b>NVIDIA</b> (244)</summary>

- 💻 2026-11-29 [NVIDIA/model-risk-bench — Companion repository to Risk Management for Open-Weight Models in Enterprise. Hosted in the NVIDIA org.](https://github.com/NVIDIA/model-risk-bench) <sub>GitHub</sub>
- 💻 2026-11-19 [NVIDIA/nvidia-linux-utils](https://github.com/NVIDIA/nvidia-linux-utils) <sub>GitHub</sub>
- 📰 2026-12-01 [Will NVIDIA DRIVE Integration Boost Serve Robotics' Autonomy Push?](https://news.google.com/rss/articles/CBMiqAFBVV95cUxOdGdXWnNyaW1DM1NqOF83Y2JXYkhtcnFGd0NhZ28zSWpyNWYwb0RBWGVyRUwtb2hpM1hfdi1TU0ZhSTNkSmxtV0FsYkg2WGgxUGdtOVVLN0ZtM01yWTZTLURLbnAyN3c1MUV6bnFVZ2ROZWt0SHl0TWtfVWp2WWRVR1VjRGRIMkcyYlFvZ1EycXJuV1R1QVRSeXl4eEtNczRNeWxTQzlCUXY?oc=5) <sub>Zacks Investment Research</sub>
- 📰 2026-12-01 [NVIDIA Open Models Advance Frontier for Enterprises and Industries](https://news.google.com/rss/articles/CBMiowFBVV95cUxObVJzXy0zMTJHN1VweTBiNDBFeHVvd2lncE5SVmNKYno1VGtHeDBBaEk3WW1tOHZOSVptNE43U3QySjVFelU5ME9Wa3pTVzR2V3l1NnFETDdqY01tdk9rbWxQbmt0R0trYkZmeVZkODNWQkl2TXA0al9YRFk1V2VWSmtXdEk0SXM0TVFyemp0UU9LZmF3eFdwOEdjOTFYMTk3aTgw?oc=5) <sub>NVIDIA Newsroom</sub>
- 📰 2026-12-01 [AI-Assisted Open-Source NVIDIA Driver Aims To Strip Away GPU Software Restrictions, Boosts Tesla V100 Memory Bandwidth By Nearly 27%](https://news.google.com/rss/articles/CBMi5wFBVV95cUxOc01CZVBQZ0RoT0FxNGZVbklBODkzYlhoc2doNE96MXpSd3BEZ1pfQWZCNUdCczRTQ09OSG1wc09PWDhBdjJBdUYwY0p3Y0xSa2VPR0NDT3hrZTJ5Q3VIX1l5OXplN21JN2dKY0tRMGw1dTFRTUxrNFNGSi14alpnc3ZsRWdvRHM3WEZwMWUzT2JxS282OUZhbzRKUmpvczVzV2J2MlhUaGtUVHpiOHZGbmJrX040ZWZ4NlNHVWpuQTFzLUxEWUxvaUZRcGE4N1prc2JYLTRoekxFajA0RzJ5c09BR1c3RW_SAewBQVVfeXFMTnRWVDY2X051cU1qREtpQjByY2t2VVgySG9TMjQtY01VQ29Ya2tZU0pyNWgyeHlIczdKYmxIYjNTWnJNUWNGcE5OSWRBazNUYmVSU3MzN2lOUkJVT1pXZGRlaE1DZ1NFX1Zua0lMSXNUX3NQa2w1SWJiYVpMNmI3TW5iVmpfT3JYSVBRSElCb0FOT1NTZmpNNFhJWUVlalNyWGNTUDNDUHVTdGJtSWdSRHR6ZndYbDFnYlpvVUFGb2VWRktTWWRaZUxUWmo4M3V4ZUFwZWRVdWJGYncxbl9IS3VGWEc3SVk4d2hvSlI?oc=5) <sub>Wccftech</sub>

</details>

<details><summary><b>Wayve</b> (23)</summary>

- 📰 2026-11-30 [Will robotaxis replace taxi drivers in the US and UK?](https://news.google.com/rss/articles/CBMikAFBVV95cUxPYUd6NDNYVDNxSmdEVVVYbU9uWG1nVFEyNGZtOWZpN1JZT2VKSEtVYVlHWG9rYTB1ZUxXVXBrNGJ0emlmSzBOOW9qZjd6bi1FVkpod0N3LWItQWZnSkVtOVRVYS1YZjY1YlFjTm05TndDSFNhdWN3ZV9MVTVVQTNIVzdiSEVxQm9zRTFOd0F4Rnc?oc=5) <sub>Pasquale Pillitteri</sub>
- 📰 2026-11-30 [Top AI And Machine Learning Startups In The UK To Watch In 2027](https://news.google.com/rss/articles/CBMimAFBVV95cUxPaFp2WnJIU1VZTjI5UnplMTRkLUtaUEM5SWhzSEpTLTFMNy1mSVYxM1JGSjdsVGZZbXkwX0VuemJSTndUWTdtNFJMM0kxQnJsZHhtWXpCa0FqcnJEdDB0OUgyODBjUlJUR2N3VThONHFzeEpWaDBBWC1FYmkwa1BiZzBQVEU0Q1hidm5tODdKNjJxVV9DSV9SRg?oc=5) <sub>TechRound</sub>
- 📰 2026-11-29 [Book an Uber and ride in a driverless car. Science fiction? No, reality. In which cities are robotaxis available?](https://news.google.com/rss/articles/CBMi8gFBVV95cUxPdHBKMUVrMWMtMGZKTWVoV2ZjS2ZvVUFNUUo4bjR1ejY3SmpiNnJndW5SX3NQUDEtNGU0eE1ROS1uUWtjZlROcFNhYmJOSTBIV21BRnFGbVRUazVVS1BkNHRrVG9zUW9mX0hZU0diQlFWYXVjOW80RTV4WGVFT1NmaUxXdG50U3lTZHlYQ2dMclpOX0t0VFJUT3hLU0o3M0xocGVYb2JDVG1vRk1jQVVGZk8tRVdNWjZWWnBGVi1NZThmQ2lTSEstSVR4Q3JwRXZNUnNHLWlMVVhpWnZ6NFhwZmZfNkhRMDRnVkgtT2NiemhPZw?oc=5) <sub>The Flight Club</sub>
- 📰 2026-11-29 [UK Robotaxi Debut: 15 Cars, 1 Network Problem](https://news.google.com/rss/articles/CBMijAFBVV95cUxOajhaU2M1dlo2ajdMZm00T1p3X1RzWjktQ3h4VC1Gei0wQjJJdnQ1dU5lWXdnNDJVUmV5RzZvRTdJcDhvcU9jR0dndlFxdlRmOHZWNy05RzZ1dDVnS3VwRk9oWkVQYmtjWWFEd2o3RURnX0poOS05eUFMVWg5ajVtZHN4UnVibW9RQTA5Rw?oc=5) <sub>shattered.io</sub>
- 📰 2026-11-28 [🏗️ Sunnyvale Architecture & Engineering Roles with Several $200K+ Jobs](https://news.google.com/rss/articles/CBMi1AFBVV95cUxNSko1ZWtKZTI1Q1hOOG92a0VYYlF4bUhqU2pVdHNzTWloX0g5amV0NUJPTzBEa0NaU04yR3M2MzcyTUFhT084ZlJMV0Z5LUJyeDAxVWxza0lkVDVrRzlJYVZXbG1PTmxseXZ6V3lHMjc5b3llS1RkWGQ0ZWtsbHVCU1VPNHJndm8tak5ETngyT1RZbkhoUFNpZXJKVjFkUE0tOEE5VjhwZlVUYkZZYlBjUVZ3Rkh6LUl0YllVNmpXYldiMF9uWmhhTjc2RDlqUEZHYlFxWA?oc=5) <sub>NewsBreak: Local News & Alerts</sub>

</details>

<details><summary><b>Momenta</b> (140)</summary>

- 📰 2026-12-01 [New BMW i3 Hits Market at Auto Guangzhou 2026, Starting at RMB 249,900 with Standard Momenta ADAS](https://news.google.com/rss/articles/CBMi7gFBVV95cUxOVzEtRFZybjBJRHdqTWRBZGQxRHp1TkJKX2ZwVTJMRmM4ZU9fVkJPMW9hWk1IaWxBWS0wUU5oblZWNGhFLXB1Z0xXalYxc0pqTVRzRWE5emhfZk55SmRncXhKdHdJSXEtVDFldmt6TnhPaWRob1RBa1VxRXEza0NSNldpX0djXzAzcFRtUVdJSzl0cTEwZkVVakR6TGduX0gyX2FXcDZ1SWRhVFlZcnhzNlM2dWotMXRRY0NPQWpvdWNzdWgyWDhkUFdXTzN3amZDcGY5dnRKOTJ2c3VIVUVaY2MzTjh1RGRGS2xiZTZ3?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-01 [Tesla Robotaxi Valuation Needs $78B in Free Cash Flow](https://news.google.com/rss/articles/CBMiogFBVV95cUxQVC1yMUlTMmV2NDVCT3ZCYzBfeWJRY2hDNHhRdm5va1RvNUp5N0xYVHJnN0prXzFTZnI3cVBQaUFBLUNYbzRPRjktMk5EQWJfTk02TDVJMVlQU2U3UTFBS2VwUExyYlc5WHAwcGFuTHNuY0N5M2N3Yk5qOEVwcVp0Y3JMUDhEOVJibldoVS1RM3VUY2ozYWhDQ0dlb3VNOTVWVWc?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-01 [The Next Battle for High-End Intelligent Driving Lies Below RMB 150,000](https://news.google.com/rss/articles/CBMizAFBVV95cUxQWTdsOXg0QzJ6SDJ4YUJJdDNDazRzZ3loUkxtYzJjWFhLejVUUkhhMXFuSW9QZDdKMW5PVlhldHR2RGN0ZGl3SnF0U3pFYUY3UzJidndmenhFNnV2TnptSE5KVVBpRlpjdVJ4NDFsTk9aOVNhU2JiN0xTRHd6TVEyd0poR0lBWkpyNDlfQW5ZVWZFREpZN241X2Y1RkxWU1ZmV2hOWkVpZVZjdlA5WDRSbkJDT21oN0ZvNTJNb3RiSkRrR2h4M0M1ZXNTOWc?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-01 [Nissan Guns For Tesla Model Y With Arizon EV SUV](https://news.google.com/rss/articles/CBMie0FVX3lxTE9ZRmpPMUdKNTVZNDBiUEx1QXRvTkEwMWw4M1F0bjZPdWNLWHlwOEo4MDVSVHllMWNVMGZDVjNjcVVsVXdsY2k0SVlzN0FvRWhZSkxjal9iNU5mcGNOLXctMnEwY1U1bXdjWmpiTnZsX3l2aXg2QXdkQTB3NA?oc=5) <sub>CarGuide.PH</sub>
- 📰 2026-12-01 [东风日产NX7正式上市：搭载Momenta R7智驾，限时价11.99万元起](https://news.google.com/rss/articles/CBMickFVX3lxTE1jZWp5bWJmN0paQm11Z1ZjWVl5YmFQS0JLY0VZVE9tT1VaYm84MGhhb1IyazNxbk9QcFFuLTk4d2F6WDlxY3gtY3ZzV1VwYVZMSkJWd1VKS3ZBbW9MdU9JQUQycEw3UDh6QWN5YjdIYlh3QQ?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>XPeng</b> (265)</summary>

- 📰 2026-12-01 [XPeng Seeks to Monetize Self-Driving Technology With Robotaxi Partnerships](https://news.google.com/rss/articles/CBMiugFBVV95cUxPVVJ6NlBjYU13dTItNWdPdE1wZGFNNXRrSlNIRk1TRXZLMDk5S0hLV2t2MkhRUWVZdGQ1Y2JNWFZ3MHpad0gtc3BVWVlhbTlwR3lVUGpQejFHTHg1WDBMX0ZwZHNTNnA5VFEyNkhjMndvbS1EWWtsNWRUcWJnNHhYbW1DRGlBUFJ2UDB6XzgwcHRCMDlrWWFXa0xiV25wdHNfUk5vd2J3a0I3SzdzbVZ0X1o2Ykl0alNnUkE?oc=5) <sub>WSJ</sub>
- 📰 2026-12-01 [XPeng Sells Robotaxi Tech: YoYo-01 Due in 2027](https://news.google.com/rss/articles/CBMikgFBVV95cUxPOEk2N2tHc1VTNHRGc09NZW05eno2RWNzME51QllENlUyQmx4YzNXOExDQWtOOWpfcEpabDVmSzJocHhucDgwelBZMkFxVEdwM3NOYmRhQ0RvQzlrQ2RCMjVIOGpnLWoxdXNBXzlsSDRXZXZEbU9qcFB2aVFKZHN6QUJ3UGJvTkpWbmUtbmZTSnoyUQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-01 [Xpeng says its own chip now powers every car it sells — and eyes sales to rival robot, EV makers](https://news.google.com/rss/articles/CBMicEFVX3lxTE81bTFVaEc0cG04bkxoUk1VNGZJcXJPZTQ2aE5XRkhjUkd0V0kzenhsM1NXMnRvWXJDSlpHOGc5ZEJ3Z3BydmZfZklzdkstTzVOaFhVVTg2aHFwTjI5VV9lRkNySlRDdDRrbzhXTEJNOGvSAXZBVV95cUxNVU1DQjQtOWIwTXdDSkhGcExmT2FoUjFxY21YZFZIeVlPSGxja2xJeFl2NHVrMU9vWVgyYlo4OUtzdS1fUWNVZ1BicUhpTHdtN3ZyNjBSNUZFUl9sRjBCanFyb0dmRTI1UURaQmc4SUMzMTk4TzNn?oc=5) <sub>CNBC</sub>
- 📰 2026-12-01 [XPENG Says Turing AI Chips Now Power Its Entire Vehicle Lineup](https://news.google.com/rss/articles/CBMijAFBVV95cUxOcnBUeEVpUG10SGlqcU1Zd1hETVRvOFFod2lDV2tDNXZtTVgtcGRQQnhadG5IVlVtSjVIUWRER1BMRGZTeGNLLUtMLXRjUVE5dThmNlZiZ1ExMV9TY2FvYV9rTEpocVk4NEZnTE1sczBTWUNlcFd6S1RPY2VZT3gxekhkUUdSNGlnYXBnaQ?oc=5) <sub>Unite.AI</sub>
- 📰 2026-12-01 [Xpeng Opens Turing AI Chips to Rivals in Bold B2B Play](https://news.google.com/rss/articles/CBMikAFBVV95cUxQR0ttVl9qYVVFdW41NmhmNWdUOW15bVJfZ2xWcjR0WkpxcF9OZ1EwNFFxaU93LWQwalZuYlVlRmhjYVRwQlh2V3pmWTd5U2ktY3NIRDNEWm5xTnpOLWJvMzh3UlBzX3hyUU51LTkyd3c2S0IwbHlZVXRPdmZXdWJjb3RwOVlJcFQ2VUhqajQ5dWU?oc=5) <sub>The Tech Buzz</sub>

</details>

<details><summary><b>Li Auto</b> (182)</summary>

- 📰 2026-12-01 [Li Auto delivers 45,250 vehicles in November, highest in nearly 2 years](https://news.google.com/rss/articles/CBMibEFVX3lxTE9Ua2NIa21hS3BUd1JmamJFWE16VEg2d21LZXRMc3RheXRKRzVrdndFblZyNnB5SF9vcjdJRFpKcGlSa0xYTFZMc3FMSHBOX3RCTlBLVmFqbTlLRGVkZnZuZVVuTDVjakhJNjN3RQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-01 [Roundup: November 2026 deliveries by major automakers in China](https://news.google.com/rss/articles/CBMigwFBVV95cUxOblp4Mm9FTTJOeVdKN05fc0Jta3djWUNvc1dJb04tM1ctblc2c2l1aS1sWWJYX2lCWHV4eXVMYUFvUmhsVVp0MzI5VGtGSkxuaGl2cHNBSEFNQnRnQkoxY282ZkVWY3RlcVpibGgxUDZCbmUtSDZPLVVHN0tiWXNxRDVwaw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-01 [Li Auto Posts Best Month Since December 2024 as Refreshed i6 Tops 20,000](https://news.google.com/rss/articles/CBMipwFBVV95cUxQQWR5NDh4aDhjSXVNQTBRdlV2XzBXeU44XzFuQ1BVZ2VYNDRpWk5Hc3JBenhMc1o0SEQ5QkpyWkszZGhEMnRjTTFMMGpuSFRCaXE1M0ZxaHRMNzdFejU5RDNOXzh2Z1hqYU9nVm5GYU80QnFfYTdpNkU5RHhLeDRaY0tWOHJHc2ZURzBqRW53M2JWdy13MEZhOEVSWTVUd0plVUhwdDZpWQ?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-01 [Nio Slides 7% as Weak Fourth-Quarter Outlook Overshadows Earnings Beat; Li Auto Drops 3%, XPeng Declines 2%](https://news.google.com/rss/articles/CBMi3wFBVV95cUxQSlN5STd5ZTdjTjFoaTFRZGxhWDhIX0RpQzB4VFQ1dXROX2pMdmxKWk1ja2VqNEE0TTg5LXpaTFJpU2xIelFjM0lnZDNpZ09BUXhZSWtFQzVsS3JGWk1FWlFEZHRabVE0NGxiRGNHUG50YW03alQ2Q2t3SXZjdTJxSlMtNVpOa1RxRGtFQzdhSndtRFM3TFZ0NVZJYkotNXVPYUROTlBJRnJDUWpVT0JkcXF1ZUt0bTdqeTVIMGlhM2U5aWs2NU5nRERfMHhUVzFNQmZ0T3ZIN2lIZC1QTkhJ?oc=5) <sub>24/7 Wall St.</sub>
- 📰 2026-12-01 [Xiaomi Auto deliveries remain above 50,000 in November as EREVs support growth](https://news.google.com/rss/articles/CBMickFVX3lxTE1MeFhVXzBkUFNMOE56cFl4STA2ZnNNU3F5Z1E5RjlZU1g1bTg2dWVJakNhS3dNbUN5YldBX1h6NjdHUkwtd29nUllyTGZkOG1BZW5zV3lFYVpxOXhnck1FR0JJNWo3d1I3NjdFcDdXdFpSUQ?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>NIO</b> (226)</summary>

- 📰 2026-12-01 [NIO Inc. boasts 32.7% YoY rise in Jan.-Nov. 2026 deliveries](https://news.google.com/rss/articles/CBMitAFBVV95cUxQSFlCcUNCUEpKSDdGRWllc1RlVWtSSXl2aDRSZlJRdDdSelNhdmJ3VmJqYTNoTzJVQWNWM09MUmtWTDZPLXpuWlpuSEI3S283ckFfNEQ4YlhzN3R2WjZxaGdBbHRRREdWSldWbU02Ym9PaTRhTkh0SGNNWmk3Ykp1WnZzVlJVb1ZGb0hhNk5qMjVuWEJseXp6VVp3NzdYWDctbU5qQnF6WmFKa2ItWk5pRUZFdFc?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-01 [Nio posts record adjusted net profit in Q3 as GAAP net loss narrows sharply](https://news.google.com/rss/articles/CBMiY0FVX3lxTE56b2ptOHBHS18xejE4eEpicUw0LU1zemtoLU5xNEZmOWxZdS1QbXA4bU96UzdnaGlTNVloM0x4MEtoTFVEVEdNTVVDa05zRGp2MW1YLTg0dU1NdGpwV2o2dDlUcw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-01 [China's automotive industry steps up focus on substance](https://news.google.com/rss/articles/CBMifkFVX3lxTE9rQkktSU50RDZ6eDNBR3JCa1VOMnhGMXBaMDZhZVVJOGRYTzUySGxWamlPV05IRWdERTlCOWdKOVhCWTk1ZFVsa2NxWUNUVGdmQzZibW5sVXpKaDlyNVFhNXdYQzBpRG1rZmJIekZLZ3NpZTk5ZVhYLUlnRzk2dw?oc=5) <sub>China Daily</sub>
- 📰 2026-12-01 [Roundup: November 2026 deliveries by major automakers in China](https://news.google.com/rss/articles/CBMigwFBVV95cUxOblp4Mm9FTTJOeVdKN05fc0Jta3djWUNvc1dJb04tM1ctblc2c2l1aS1sWWJYX2lCWHV4eXVMYUFvUmhsVVp0MzI5VGtGSkxuaGl2cHNBSEFNQnRnQkoxY282ZkVWY3RlcVpibGgxUDZCbmUtSDZPLVVHN0tiWXNxRDVwaw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-01 [Nio delivers 34,323 vehicles in November as Firefly tops 10,000 for first time](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE5lTk9TZXBKYXdmYlhPLTdXbFpycUh1ZnotOGZfbUVjVnE4YnpEam9LWWItbGRfLWFzc1ZvcFdfWVVoUk9kd3JQbldORG9kd21MVjBjX3IwUUt1VndFQ0FaM3l2dEotTzg?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (376)</summary>

- 📰 2026-12-01 [The Next Battle for High-End Intelligent Driving Lies Below RMB 150,000](https://news.google.com/rss/articles/CBMizAFBVV95cUxQWTdsOXg0QzJ6SDJ4YUJJdDNDazRzZ3loUkxtYzJjWFhLejVUUkhhMXFuSW9QZDdKMW5PVlhldHR2RGN0ZGl3SnF0U3pFYUY3UzJidndmenhFNnV2TnptSE5KVVBpRlpjdVJ4NDFsTk9aOVNhU2JiN0xTRHd6TVEyd0poR0lBWkpyNDlfQW5ZVWZFREpZN241X2Y1RkxWU1ZmV2hOWkVpZVZjdlA5WDRSbkJDT21oN0ZvNTJNb3RiSkRrR2h4M0M1ZXNTOWc?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-01 [Huawei HIMA sees November deliveries rebound sequentially, but year-on-year decline still exceeds 50%](https://news.google.com/rss/articles/CBMickFVX3lxTE9fM2lmdUtfbS1vcjRnNkVnaV9ibHJpbnphYjdJTDZlX1lySEo3ZmVqX3UzakdvX0tWR2Z1bEozTURvUGhUUk1GSlMyUGg1alBQYzNOVnBGYjB0QVMyenJQMk52anhxZzQ3UFItVzNnMTE5Zw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-01 [AITO Showcases Full Model Lineup at Auto Guangzhou 2026, Bringing 'Intelligence Redefining Luxury' to Life](https://news.google.com/rss/articles/CBMiiwJBVV95cUxOZ0xzajZpNTRBLW1GQVg4dldLakplUHRaSVNaLVpWZmlLNFJ0Tjl4X01VNkI3ZlZ0cDdLZUlQSlZXaWt3R182a2JqRi0waDZDQmZTcWJzYTk5UGJwTTAzZ3BvbDN0U0J4d0czWGF2dFRYSHdtbTRoa1VJWUN0aWY3eUJSc1JES2hZTG5yc1VFRHNFRlJ3cWVDb0wzWE5LN0xXaDlreXFicnVVYXV4a3phQUN1eGQ1aHJiTzRSSFVoX3JidmI5bW1wbjBRTndGY3BZdkc3VXk1V1JWdnp5Z3hzcU1LNEU2VWFlRS1rRG1YaDQ5M1RsU01JWnk2TmcyWlFHWVF5MFV2dkY5MFE?oc=5) <sub>TradingView</sub>
- 📰 2026-12-01 [10 Best Cars Unveiled at Guangzhou Auto Show 2026](https://news.google.com/rss/articles/CBMidEFVX3lxTE5GQzAydW54TXZRZ3BCdDdqR0JZOVhNanBvbExueXN0WWNUU3hBQV9nQWpfYUpsdlk0MXRjTkgyU240NHVhUlo2RXpQWVpucndWM3pKLW92bUxtTjJGMzA2eVdZLXgzVGRYRmh3NlFzaHVxUUlu?oc=5) <sub>Man of Many</sub>
- 📰 2026-12-01 [2026 Guangzhou Auto Show: NIO, Xpeng, Li Auto Skip New Car Launches, Rolls-Royce Exits – Carmakers Recalculate Strategies Amid Auto Industry Shift](https://news.google.com/rss/articles/CBMiU0FVX3lxTE5IbXpXT0xtYVJmTzk5dnNPd1ZNLVZEZDBDVk5EWmxyNi10Q192bTJnLWdaYWstU0J2MF95TFY3RXhrOG1XYmJOalZ1UVJPbS1ENTJv?oc=5) <sub>36氪</sub>

</details>

<details><summary><b>Baidu Apollo</b> (40)</summary>

- 📰 2026-12-01 [Baidu releases Unlimited-SVG, turning images into editable SVG files](https://news.google.com/rss/articles/CBMijwFBVV95cUxNMDFtQUpMczB0MXVjbUJYUWFWUFhJUDgtRVVfMjA5N3ZSRWJzdE5oWXM0T0FYYnVuSTk5UGI1YmZmRGtvM0JobHdDLTVncEVPT3k0MEN4VFMtcU1LZTFERFRlZ3dnRDQ3SGxfUzhmREsxQlFzX1FzZzk1cHBNc3dJZEM0UUdqUDZXdzFnRERINA?oc=5) <sub>Pasquale Pillitteri</sub>
- 📰 2026-12-01 [Stupid Radishes, Angry Taitai, and Defensive Code-farmers: AI-nxiety from Below in Xi’s China](https://news.google.com/rss/articles/CBMivgFBVV95cUxPWlFMbDctakxrMzdCd3hjc0RnZTdYN09VYU10OFhHa1lUN21uYzVaeGMwT1hmbkQyOXpxTjJERHl6NUEwZU9DMzY2Rnk1Nm9wOFVKX2pTY2JuVVI5TFVycVcyRFlVNzNPLXFsOTkwQnJVRS1OWUJlR2V5c2VJb3g3ei1oZ2NKYXpuNUZHeEFKWUQ0dVJGYmZ5OV90REgwZEdtdXNxSlMzTVhhbFhINThicjB1NGV6SDVNVXl4cEFn?oc=5) <sub>China Leadership Monitor</sub>
- 📰 2026-11-30 [【第十三届港股100强】李建武：甄别AI企业要区分概念与实质，以长周期视角布局落地场景标的](https://news.google.com/rss/articles/CBMiiAFBVV95cUxOTTVydFZFT2VZV04ySHZOX1Ztamt5eXVqb0UwblBnNVh4Z0Fic1prMWxBelZOeFQ0SVVrdnV4RURqRXdRN01LZXdLQ1VwLXNZaG1rVFBNZVQzLUdIZElUYzBxWThHeGJlQm1CQ2RDa2dic0RvX1ZQd0xqYTg2N2Zmd09xZzhLcWRJ?oc=5) <sub>Sohu</sub>
- 📰 2026-11-28 [L3级自动驾驶正式上路，测试牌照超2万张](https://news.google.com/rss/articles/CBMiXkFVX3lxTE4tYmRNQi1Ea29zZHBYV2hWS2wxemJyb0Jlc1hNVGxZNjM5emNTdlk4bmZVXzJ5NlFaQVlFeTdITDZDcU1IdnJYWGpMcjJJMnRPZUNXQmlrLXFwT095X2c?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-27 [Competitive Analysis of Autonomous Vehicles Market: Waymo,](https://news.google.com/rss/articles/CBMilwFBVV95cUxNQjdpUFNMQzN3REM5ekNZaV9JUlU1TlFZWWtKb28yNTNRaHFHVjNWM1RxVl9NbDA0Yl9TWGJlOVF0WXVPVHV6VE1kSXJOaEVYcFVFb3RYd08xb19JWFhwUENlaElmV1ZVWjJuMzg4WTJRM2piQ3dUSkhrSHQwYjIxNUc0N0IzcWZtdXlnbnFhUW91eXJXYW0w?oc=5) <sub>openPR.com</sub>

</details>

<details><summary><b>Pony.ai</b> (154)</summary>

- 📰 2026-12-01 [Pony.ai secures autonomous vehicle testing permits in Changsha](https://news.google.com/rss/articles/CBMiwAFBVV95cUxNOTcwU09od1l3Y0VCLTJXOWVnb01sdGJZVU9ETjhqeTFXR19faE1PY0w0QmljdGVxdklqVWQxdkhFUkctSjNmeDMwMU9pNlJaRGx2eFVKeVJHT21CS3pEXzN0MGZDSEhHdjRVSFJFMW1wcksxeVpybWlEd3pRbzZqXzZaU2lYM0s3b0ZWcWpKRjVIbk5uU0dzYW9STllwa3JTN2xCcnNZQnl4Tm1UdjBqLXZLdXpEVlpzNURNOUNaeks?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-01 [Pony AI Wins Changsha Road-Test Approval as Analysts Trim Targets](https://news.google.com/rss/articles/CBMi0wFBVV95cUxNRU9sZXZyN2RSeTJ4b2JZU3ZiTEpZUEpiUkFtNkpQSXI3VFd4X3BTeUpHaFlNenpJTEZ0R0JrZ3Bzb25uLWpkUnptdU14ZmJlUlZBWkxBcDMtQWhNM2FyVU5WeVBHYlFDVnZDOWZJVlNEVzJmTGpfbGwxTHBQV3J2YlBNQkxOZUlBZENJREU3endyUUc1VkFVVkFkQTJWT1luTl95aEZRRDdGLWRYdENxWlRXNjVIN250TUM1SmF1MTBUbGNEYXpxcTkyZWF0RnZyU2Fv?oc=5) <sub>ad-hoc-news.de</sub>
- 📰 2026-12-01 [TikTok Shop 2026年全球GMV预计达1235亿美元](https://news.google.com/rss/articles/CBMiYEFVX3lxTE44RDVuckZQWlBfNFhHa3dXMW5QS1NyU0ttTmYwQ2x3QjlNcFZ4MTREWnFuaTVaWnNLOGRXcWE1bHF5dm1wUlV4TkhSY2ZINTNNcTJUaXZUZm1hZldSYzFWdA?oc=5) <sub>电商派</sub>
- 📰 2026-12-01 [绿泡泡短剧月活接近1.6亿](https://news.google.com/rss/articles/CBMiYEFVX3lxTFBhQXhDdmlXaVdSRzlGM0lRRTdCUHNNaDc3UlEtb1RnNnBoTk9GVHdkOUZ1Umc3cnY1Xy1JU2I3UmZJN3UzelhBNXhnZ0NaaUhGbU85UVhKVktSclNRNUNFUQ?oc=5) <sub>电商派</sub>
- 📰 2026-12-01 [京东拟收购Ceconomy剩余股份 推进退市收购要约](https://news.google.com/rss/articles/CBMiYEFVX3lxTE8tUXl4X3N5YTIyN0ZiNHpRREJuTFR1MzJ2OV8xdk83ekpJU0xUNG1HVklkcElSRVVNOE1LbW4zOHNTdFFWOHd4U1luNmU3SHZycnB4bndNQzBSNmZkM1JMUA?oc=5) <sub>电商派</sub>

</details>

<details><summary><b>WeRide</b> (144)</summary>

- 📰 2026-12-01 [Uber Says Its Madrid Testing Isn’t Limited to Zone Dwarfed by Waymo’s](https://news.google.com/rss/articles/CBMipAFBVV95cUxPZENXbXRDZjR5WXYzc2JGU3VXS3J4T0dvdEpwMGViTFhlMGN6MFV2c2hsNE5xbGlUYmhSajBzc1YwZDByUkQzT0pDRk5YNGpISHk1UGF0Z2k2b3hIMjBUalI4TlJkZ2ZIbmRFMlFRaTVQcldMaXhWc21yODRzaE51R3lpc2czYjdhVmZ0MjBqUGVHTDlTZ0VRLVA5aFRKSHEtT3VMdg?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-01 [Q3财报之后，为什么要重新认识文远知行（00800）？-证券之星](https://news.google.com/rss/articles/CBMiXkFVX3lxTE8ycWVILW1NejRLQmd4cnhCZnBOM05VemZQUTU3WHZELUNKOGh4Zl9XNGZaMzdSMmdheE1hQjNfTVhFVnZRaXBsSE9HX3RSb3o3bDZYSkpWazZfTjlPY2c?oc=5) <sub>证券之星</sub>
- 📰 2026-12-01 [文远知行取得自动驾驶OTA国际安全认证，出海再添合规筹码](https://news.google.com/rss/articles/CBMiUkFVX3lxTE84TlR6QnRKWjJnanBfbW1qMFNLbVpvTDc2ZnNYOVpNX2FhN2tiRXlfYUtUbGpQSTlsTG5WSWdtdERQQmowc1BDb1FmV2JoTTE1VXc?oc=5) <sub>Sohu</sub>
- 📰 2026-12-01 [文远知行荣获DEKRA德凯颁发ISO 24089道路车辆-软件升级工程认证证书](https://news.google.com/rss/articles/CBMikgFBVV95cUxPZWRfTGxYOXpkam5mam5uVG0zd1FlaXVxVzhPZ3IwajFTaVl1bG4yYlptc2NSUjk1NE9TTm1HS3FPSExBSENSVEVkVjdSbFlMcXRoNWpweTVrNnhNY0RsUXJzRFNoUE80WUpXNlhhTmlaQ01CQlFUVjJqbHlqb2IwTldYLUF1dVJWS0p1YURIenBRdw?oc=5) <sub>https://m.capwhale.com/</sub>
- 📰 2026-11-30 [全球首个！文远知行获ISO 24089认证：自动驾驶OTA安全再升级_热点推荐](https://news.google.com/rss/articles/CBMiYEFVX3lxTE1zUDdkTnF1THRHVHpHbWVGTHc2S1RMUE5PSkRDTWVoYW1wOGdZaHVzYUc2N1F0WkVmRThfZVB2NmZaMHJBN1NRZ2ZVVVZXS3k5VnZqeFZLNExrbDFUcllrQQ?oc=5) <sub>证券之星</sub>

</details>

<details><summary><b>Horizon Robotics</b> (139)</summary>

- 💻 2026-11-22 [HorizonRobotics/holobrain-0.5-homepage](https://github.com/HorizonRobotics/holobrain-0.5-homepage) <sub>GitHub</sub>
- 💻 2026-11-22 [HorizonRobotics/HoloBrain](https://github.com/HorizonRobotics/HoloBrain) <sub>GitHub</sub>
- 📰 2026-12-01 [Horizon Robotics' Yu Kai Responds to BIS New Rules](https://news.google.com/rss/articles/CBMirwFBVV95cUxOZk1oSW1NdHByYXd3TXRRMFkwellBX1lyVEQwN25WcThpaGhNRjhMZjJKSGxyeWoxZ2VVRzdLeDVzQWpvbFJKekFmdEphS2Y4Y2ZqRG5uT1lPUXQya081MVlvOHJSbUI2amQzSDMwV1p3S21LRDVBWGJadWJ1WFozc18zS19VOVVQYVZMYTJKcURHYXp2UjVQYWFvVFNZX3JtWUFCRndPOVBCbW1yMDlN?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-01 [Haval Dargo, H6L Launch with Journey 6M, Enabling Urban NOA](https://news.google.com/rss/articles/CBMiuwFBVV95cUxNa3ltbUtMeTdpXzRSS0JIV1VSeXlyX0VsalUtSVdBdzRYNlpteGNudlhHcDl1eVlkTGYwUnlCT1UzbjJRUFFQWnpsLTFsc3EyZXZUNjFHX1BqUUwxTG96WUpFRWNPZk95cWlqdUZjWkY0Z2QtMGp2c3AwSl9jbE00UEFaWTY2dFdYeGJlU21COXgxUUFDcEZiOW9taUVFay1Jdk9pNnJPeS0xbVplU0JyZmlhRFFUa2Y0NkFj?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-01 [Horizon Robotics: With Jetson at risk, timely tailwind or sentiment trade?](https://news.google.com/rss/articles/CBMiT0FVX3lxTE5GZ2VfVEdmZDIzMVFkdXA1c2FYajFrbDBtMmRNbjN4UGtVT0VNanpJV0lsTGttdlhBVFlDUkIxd1BvbHhqNG5iU2ZSLW1jNGs?oc=5) <sub>Longbridge</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (15)</summary>

- 📰 2026-11-30 [高阶智驾的下一场仗，在15万元以内](https://news.google.com/rss/articles/CBMifkFVX3lxTE03MGVsNFM4WWJhTGlxOTN3WWYtbXduU2FwdEJzUmFETzFyOWQ2TWdRT0w4ZWlVOGtUM1NpYXBPc0NVMzdpV19UZ1ozU2dSWXNiNUJiYzBMMUlJQURnNU5NYnVtaHdFUHAzWm5WUDdMU2tzWnpQdVJ6TUdZTUtxdw?oc=5) <sub>车行杭州</sub>
- 📰 2026-11-30 [【视频】算清三笔账，奥迪E7X和特斯拉Model YL到底买谁？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1XUU04YTBWc0tvMWRWQ0NTRUVXcWdLT2xJRzYwejBPN1Juc1ZDMk8wdWdGVXRoOW5OUmlrNUt4bzZ3RUdoWHlXUlBVQWJZRUZqSGoxNlVPVWdnLVU?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-28 [顶尖澳门彩098258联名空调亮相：以冠军品质定义智能温控新标杆](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBXWkNXS0UxcFBzX2pVV3dBcGVURVpmVUk1RlVKYkZtWUkwVTRvSDdaSmxTdUVFcE9TaW4waFE3SFpSeHdSWEkxWU1FeENLYXFrUVNZ?oc=5) <sub>集微网</sub>
- 📰 2026-11-27 [元戎启行的这个RV方案感觉已经很接近特斯拉FSD V15了[哆啦A梦吃惊]猜猜看哪个车型会首批搭载？ ​](https://news.google.com/rss/articles/CBMigAFBVV95cUxNU2l1S0NlMGl5NTZ0VTFfbFpmdVd4VlVndU82YkFrRnZYeFR5dmxSakc3OWJqalM3Z21mX2x0Y2xoNzBRRXJpeG55SXlNUU5NTFZBNDNzRDYtelRLY1NqT3ZZdFE0Zi02aWJ6U0lvU0xuLVBIc0k1WktCamd6dnEzTQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-26 [特斯拉Reality View引关注，元戎启行发布深圳街景渲染视频](https://news.google.com/rss/articles/CBMigAFBVV95cUxOWXVweWkyU3RMMW1URnhrSHJBWkdfLWtVbEdUUkRjd0tPZUM2WDFybUVmRjcta3MwWHRWYjA5Z052dG1DTDFrdFJMRURXdE9KeGM0NWF3UUNNTDl6STZnbkRaZjdFRTJ4cS1mZE9EemxUd01kOERvaVUtS3VYWjdraQ?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Mobileye</b> (17)</summary>

- 📰 2026-12-01 [Waymo Taps AMD Chips to Power Its Autonomous Driving System](https://news.google.com/rss/articles/CBMirwFBVV95cUxQX09iUUdEV256cl9FRndXZjlsZzk4UGxQRWpSU3BjYkUybC16R1JxYVhVQVZMM0NmR2JhWVhYWHhQblNlaDBmcGE5dHFlY240UFhlZGQtZjRUOTFmZ1FrcTgxeUljdFhBdkNQdENiS3BhTFNvRndTWUZIZzRreko5dnFWZ1lzenRaWHU5QWxiWnVlYkRyaGItbXVfLU91NXBaNDBaZ0NrRE14bnUyakJz?oc=5) <sub>Bloomberg.com</sub>
- 📰 2026-12-01 [Xpeng says its own chip now powers every car it sells — and eyes sales to rival robot, EV makers](https://news.google.com/rss/articles/CBMidkFVX3lxTE1VTUNCNC05YjBNd0NKSEZwTGZPYWhSMXFjbVhkVkh5WU9IbGNrbEl4WXY0dWsxT29ZWDJiWjg5S3N1LV9RY1VnUGJxSGlMd203dnI2MFI1RkVSX2xGMEJqcXJvR2ZFMjVRRFpCZzhJQzMxOThPM2fSAXZBVV95cUxNVU1DQjQtOWIwTXdDSkhGcExmT2FoUjFxY21YZFZIeVlPSGxja2xJeFl2NHVrMU9vWVgyYlo4OUtzdS1fUWNVZ1BicUhpTHdtN3ZyNjBSNUZFUl9sRjBCanFyb0dmRTI1UURaQmc4SUMzMTk4TzNn?oc=5) <sub>CNBC</sub>
- 📰 2026-12-01 [Israeli billionaire Amnon Shashua in talks to sell One Zero bank to Isracard](https://news.google.com/rss/articles/CBMivAFBVV95cUxPaGxyVk05OGJNUXFFaS15NVVINUhiQnJlbF9YbHl2VEhDRVJ3ME9XTEtaVkpxUVBpQ1FjUWk1amR4OW9XUWFXd3d0YXd1TWJiWmUwTUpzeXdCSDBFeld1alN4VnhVSEFmamxRcUpNSUYtSERnLWY5WkVzaGUyT3luNE04bExfUG91aVhqdldQajBNNmZfbTBwMExjblZBb18xTHRkbnFaM19MMVh0TUxqSmQyRURrNTZhY2MtRA?oc=5) <sub>Billionaires.Africa</sub>
- 📰 2026-11-30 [Beyond Tesla: 2 Analysts Bet on These Small Humanoid Robot Stocks](https://news.google.com/rss/articles/CBMipAFBVV95cUxPOWlLUElUc3p0ZW9YZVBLVmZCSW9HZFl5enlXeUpoYVhiY1cyS1lkcXk2Xzd5RmJPTDVQV0JPMlRUekNDeUZFREdHd2V1MFc1ZWJIdVFwQjZOYnJqd2VOYkRNNDVhUzVaeDFVdXVJVFRQTVNMWmFnX1Qwbm1Kb3NzTXU4dzZHamhUbkpYVHRnUnlKVnhBOFJWQnJrREVXYXEtMm5BeA?oc=5) <sub>TipRanks</sub>
- 📰 2026-11-27 [Why Automakers Are Shifting Autonomous Driving Budgets Toward Edge AI in 2027](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNeTV1TFRGQjVlTkc0TGVaOGJ1YUJxOTFER3RQaFFTU0Fab255RWJlRUFKRjN0MmhjZHFNcVlQbjRTbzNBUnZ1MkxFTF9wY0ZYY0pscXRuWDY2SHFCZG9jakJRN1lUM3lGMmVvaDFLb1ZnNmFraS1CWDc3dnAwVmdfX0Z0Wk1IZlc3ZUd5dXY5MVlLeDlxQjl6MHBzcm5WcUZzbTUtU1NFZmw4dw?oc=5) <sub>The Weekly Driver</sub>

</details>

<details><summary><b>Aurora</b> (31)</summary>

- 📰 2026-12-01 [Kodiak rolls out updated driverless safety report ahead of IKEA launch](https://news.google.com/rss/articles/CBMifEFVX3lxTE1vVmNrSV9waVhHcGRiNG1wZEhqOG14dTlObHp2SU1HanlpRE9aMGgxZllaaUV6MTBFS0RsbVU0aHhZX2JoR1lyemxuR1FobENqcFJTTzM0aUg3NEx6REFLNFRMeHlJLUhWd1hyNmpoUjRwYThBeWpsWUg1TDc?oc=5) <sub>FreightWaves</sub>
- 📰 2026-12-01 [AUR Shareholder Notice: Aurora Investors that Suffered Losses are Reminded of BFA Law's Ongoing Securities Fraud Investigation](https://news.google.com/rss/articles/CBMijAJBVV95cUxNWkloZ1hXNVhuejVfaHI5aXFyaGdoXzNhOFFlanJRRXFuNUxQbWtXOUJnSnVXb3FvOGkwVGZ5VEtMaGdUN3hlSWJRMWJraFN6T05wd3k3M3RMdU8tWDBfSXhEQ2tkTENSS1NQRnZWU3IzVDBORnd0Q1MxSHFqRmlubjVEQl9QTm5zQ2pEeTlaN211endtQmgxaXhwM3pDMjFYZDBBaDhqN3ZGdm9MWWFaSlVDQ2RUazJEWU9sbnZzU0VuTC1nc3U1MlpKOVhPMWxWQXNGaFd1R0hBcXQzYUtQd3Rla0JLNm1vVm9WOTZNNFdwZ0h4VmlrelhuNDc3SUp6VEEwUWtKaHZ0bU85?oc=5) <sub>PR Newswire</sub>
- 📰 2026-12-01 [Kodiak releases safety report ahead of driverless highway launch](https://news.google.com/rss/articles/CBMiswFBVV95cUxNLWRMOE92XzltNVRrN2t2a0R6YWU1a1NyanVUUktGMkhHN1JrekxlYnk4a21RWVM4c2p5Wk55blZxaFh1b1FkNFVDWFIyRWxZNHlpZVVJczgycjRqbWdVXzVDT1AzUXF1Q2dNeF85SXZ0VWpjQndPTGVJVmx6cm95cjROTXZMQ1hneDZSNFNuNWk0RjJwVHNfWDU3REpfZHNHYmRPdkdTYTI4R0haOWlvTWhfSQ?oc=5) <sub>Truck News</sub>
- 📰 2026-11-27 [Driverless Trucks Are Already Here. Is Pakistan Ready?](https://news.google.com/rss/articles/CBMikAFBVV95cUxPanljb0t0eVlZaDV0dWZ4c0FHNTFvcTktTk1pZnpMT3R2T0lXQjlKMkx2N2V6TVNzOU9iRi10b3Byc2RWVTkyYmdTeEZHTjlJX096X3hGcWQwUlF0U182X0E2X0E2dXd1Qjh5SUIwRTlMcndZeUNUTnZzZUtOTGtsWllZNHRjQi1Dc3Q0ZHpsTTc?oc=5) <sub>Pakwheels</sub>
- 📰 2026-11-27 [AUR Legal News: Aurora Faces Securities Fraud Investigation](https://news.google.com/rss/articles/CBMitwJBVV95cUxQbDdxN2hoMm1FVG1vRHNlMGNNMVFfY1B1UnFEeFFhaU1yQTFWbUtKX2QtMDRKOG5XT0dkS0pMVDJHeHdqTDZtcV9WNXpESDkzUzd3eWpVVUhGS3Myd1BmZ2Q0cUZzd25EZXgtbDlYZXZURTNrMDc2Ry1KTk90M0g0NW9yWE05NmxzSzBqcG9tOEQwMWQya05nbmJEdUctWHNVOElIVHJpYktDSHlTa1dmRVB1MFI0NTZnSGY0dUF1Zk1oLU5kZlczRlF1ZWExeXRBOFY3TXdhT1V4RDJoS0V2RDhSTzBYelRWbXhwazE3eXpDODgxTXhrZFp0NWluS1R5Nm5iTlNoRWxLZ2RXTVEyWnZRSWFEcGx5cnAybXhOVGpCRVRZNlhXWE9DcE05V2hyMFFrV3Nsdw?oc=5) <sub>GlobeNewswire</sub>

</details>

<details><summary><b>Zoox</b> (98)</summary>

- 📰 2026-12-01 [Zoox, Tesla, Waymo: A guide to Miami’s self-driving taxis](https://news.google.com/rss/articles/CBMinwFBVV95cUxObDNXUjlVaE1BRXp0RWc4VVVxNk1EY1RPeFJQSzlTYXJWSG5ZOXh2ZnFWWl9WYzRMNW1BM0pwRTlFakpaMl9aZmYzcElhWlhCS0ZaTmJvOFJ1TXRzdjZSZHNBbjZjSXpHYU5VSWFxU3N6MWN0SDhNWUgtT1NGemFDUTVUOVlXZjNkYTAwMGdDbW9EdHBoeklfaVNXTDM4emc?oc=5) <sub>Miami New Times</sub>
- 📰 2026-12-01 [Amazon’s $1.3 Billion Zoox Acquisition Faces Shareholder Class Action Over Alleged Conflicts of Interest](https://news.google.com/rss/articles/CBMifEFVX3lxTFA3M1B0dmE5UXlBajY1bFRwMTBGMDdWdnFEc010S3JFZjBEXzNULXFTYzFrd01uWm9SSHlGdGx6azYyX1N1aDJ6cUZhTWVJeFlPZTJsLWpJeEhGZjAtMWhBT0FJUHNVT3NjXzVTT1pXZTJKQkhEOElaNlhRZDY?oc=5) <sub>Lawyer Monthly</sub>
- 📰 2026-12-01 [Archer Completes First Piloted Midnight Flight in LA](https://news.google.com/rss/articles/CBMijwFBVV95cUxNZVFDVGxWQXNIWHk0bEZ0YVZlRG9VZ0dvTXZqdzJnWDV5TDFlRlRRckRwd0tWRHdaWHVmbmJuODlJQTN6TG85ZU5fNy13WjhGQ0lQMWR6ektTT0pOa0tXcTNtNndOWlU3bkQ4YnhkX1RyUWZNcVY3YXY4SFMwTFhFRXBia3ZJZ21xcmV2Yzd2SQ?oc=5) <sub>Future Transport-News</sub>
- 📰 2026-11-30 [Tesla Promised A Robotaxi Revolution: Here's The Reality So Far](https://news.google.com/rss/articles/CBMiggFBVV95cUxQeUdBMzhFblVNWVQzVkhuSTBzWkRWS2RfS0NHdmRIbWZLWi1NUGNFeXhvZl9JX3hDbmEzd1FYZk5UeUhrdklGaEVySkNNa0k5SFNaYWNmLXk2VDEzT0dXRF9iWTdXcDI2Y1E1Z1h4UENjT1NNbHktOUptR2JyanJtaUJB?oc=5) <sub>CarBuzz</sub>
- 📰 2026-11-30 [Should Driverless Taxi Testing Require Action From Uber (UBER) Investors?](https://news.google.com/rss/articles/CBMi3AFBVV95cUxOOF9yNWVIZFp3UHpTUDJWSHBWUVVER1JXMGVBTHRoaUhrWXJtcWQ4Q3JyZGNmaDZMX0gxY25HbnJpOFVDWFlIXy0wNVdMZ0xxNUJaQkJGNThEOUZ4RzhBcnJpcDVHVUFYdTdha1lLOXAzbmJrVGIwQk9hemhKLVA1Z21WQjlnaWlwTEtDUVRIYlVuaTdRTnRKVkhBb1hQU1VNVWNoQWNDb1VUQ2YxWDhSSm94eXBUTDAzU0ZCU3h3UWJSa2ZvcE1wc2xadHVTdzJ6aGNBZUlhMmVhYUNl0gHcAUFVX3lxTE44X3I1ZUhkWndQelNQMlZIcFZRVURHUlcwZUFMdGhpSGtZcm1xZDhDcnJkY2ZoNkxfSDFjbkducmk4VUNYWUhfLTA1V0xnTHE1QlpCQkY1OEQ5RnhHOEFycmlwNUdVQVh1N2FrWUs5cDNuYmtUYjBCT2F6aEotUDVnbVZCOWdpaXBMS0NRVEhiVW5pN1FOdEpWSEFvWFBTVU1VY2hBY0NvVVRDZjFYOFJKb3h5cFRMMDNTRkJTeHdRYlJrZm9wTXBzbFp0dVN3MnpoY0FlSWEyZWFhQ2U?oc=5) <sub>Simply Wall St</sub>

</details>

<details><summary><b>Motional</b> (29)</summary>

- 📰 2026-11-29 [TechCrunch Mobility: Uber and Nuro enter Waymo’s turf](https://news.google.com/rss/articles/CBMijwFBVV95cUxQODBnc3FJY015ME9ERkdHTkNXRWRlenZId2RENzBqWkFURTFIeGJIY0JwMzFJVEFORFZtZkE2WWw0LVU0WFNjWXU4U3J2ZEZKeEtfbXVLZkY1WDBtMGppY3dEOUlzSEp0dlBmUDkyYnVyQ0RSMmVmNzJpSUFSaWU4WVpkVnBZQzZ5MDlzc2RCdw?oc=5) <sub>TechCrunch</sub>
- 📰 2026-11-29 [Uber and Nuro Test Driverless Lucid Gravity SUVs in San Francisco](https://news.google.com/rss/articles/CBMiWEFVX3lxTE9wTzc2Vy1YLS0wTXJaclRxVzZ2d0Q1TkxiWGFDZUphd0pfNjVTVXZYS04xMWhSTVROUzRqZTdwbDFSUGxBTjVMTElmYzlBYnRRZXZNV2F4YTQ?oc=5) <sub>www.tokenpost.com</sub>
- 📰 2026-11-28 [Hyundai’s Motional Completes Safety Reviews Ahead of Driverless Robotaxi Launch](https://news.google.com/rss/articles/CBMi1gFBVV95cUxPZEthbTFoazR0X0pubWZiNTVrbG1IUEIyaDc1a1k2RVJCNHlEWURWZVlZRG5yUHpXNEdWNnZCSHFUbUlvT3ZUY0JtOG1IbEllakZfSlNWZVBSNzNpWk43UUZ0eTBlbnhsMG1yNC1wa1VTeTJlS1RVX1FJWjlKdDYzVXZwR3ZsNWpaT3RjWTY5UXN1TzRlbzMtSWtmblRxeElmOF9hU0dBcHQyOGtGbVVwbkZ5dmIwTmRUY2Q1d00yVGZqV3FiSk1uaEFna1EyLW5hM3liMTRn?oc=5) <sub>NewsBreak: Local News & Alerts</sub>
- 📰 2026-11-28 [Robotaxi Market on the Verge of Taking Off... Which Korean Automakers Stand to Benefit? [Weekend Money]](https://news.google.com/rss/articles/CBMie0FVX3lxTE9WdExydXRKUXdVXzAwSXdjRTRVX3RDOGM1VFd4MmNRaUNBaFhxVWlnNUNxaTdWRDVYZnd1UzlEbUlKVVlydWlZeFgtNjlPdFF4S0I5aWI5SHBLMEZvejRid0I3OTVrRGFnRm1BLTlTTy1wcDUxRHpnN1RGRQ?oc=5) <sub>아시아경제</sub>
- 📰 2026-11-26 [Hyundai Motor to Begin Supplying Robotaxis to Waymo Starting in the Fourth Quarter : Finance : JKN](https://news.google.com/rss/articles/CBMiYkFVX3lxTE9QTVEzS1B4cFlESWNVbklSTGlEc2RfV05ESzRaVGgxZFhXemNhRWdQaU9vMkdCcTRKWFNvYnFaSnk2NGRGZzFOUmVtQVhvWC1RWmRKa3VQYV9maVdxeXBMRk1n?oc=5) <sub>재경일보</sub>

</details>

<details><summary><b>comma.ai</b> (7)</summary>

- 📰 2026-12-01 [George Hotz Says AI Now Beats Him at Code and His Plateau Call Was Wrong](https://news.google.com/rss/articles/CBMiogFBVV95cUxQdmZZU25fRUNCdUFFeUtmaWFaVF80TGtmc1dPYzNZOFBkV1BJRTRFY1J5NFJKQTdNbTRySmFOM2owVDJrQ0dvTTlfUmljYVk3SnczODVkVUFKNFJCcEJYYUZ4bVloeFVMTlNtbjNpdmptM1ZMYnJ0WGZ5YXJodi1EMHJUNm9BUDE3ZWZkbGttRmhteXJmc0RuQi1pZzYzX3drQkE?oc=5) <sub>Startup Fortune</sub>
- 📰 2026-12-01 [geohot Dec 1: Safety, GPUs, and Building AI](https://news.google.com/rss/articles/CBMie0FVX3lxTE9BdmZ1Q0dsT2hjd2VZaGJSRnB1dVB6OWZlaWh3RmZwZExkU0cxaThLb2hwTnl5M2kwYmRXdDdqQzc4bGxBaWFGTmpmT2R6X1d0elItZnJDLU1XeGpkWUZUQnMyNU5pQjUtZGNpY05PS0NXc0tibFJPLWNRRQ?oc=5) <sub>explainx.ai</sub>
- 📰 2026-12-01 [George Hotz: AI Models Now Surpass Human Programmers at Micro-Tasks](https://news.google.com/rss/articles/CBMimwFBVV95cUxNb0Q4Qm5nMlpLX3dsRGVQcTZrTk9wbnkyb2pCbWZ1MmdmR3czWGQtQlhLUER5cnRPcnp6ZFRqZDJlYlRRbV9ac01tckp1ZzFuMGZ4d29QRnhHRGJ1U3BFNTBpTTVDc1VqSTRmYjBnWmhkMEgxUnVQcUl5TTFQRWY5N0lCOVhyekdoLXZ5YmRaNUMyZDl0Z0dZV0k2cw?oc=5) <sub>news.lavx.hu</sub>
- 📰 2026-11-30 [My Comma 4 stopped working yesterday – what happened / fixes (hopefully)](https://news.google.com/rss/articles/CBMipgFBVV95cUxQWVNncm5qS1ZxTk9XX29yOU9Bd0dGQUZqSkRYTktZaWZFMFV5dk9kUjk5cEpicGRxVmZEQ1d1Wk1CS1NaWS1hdnVOTE02clVBb25pdGRyMmRGZE00UFFFbUNCM0VnSjJqX25xeTZTa2xCa3daN3hIdjB0NkU5dUVQX2R6VmxNMFFkNlFpT2RWNWJEYW5XQVFtdURFd0lCblBaWWJ4Rm1R?oc=5) <sub>Pocketables</sub>
- 📰 2026-11-30 [Winning Comma AI’s PCB Golf Contest](https://news.google.com/rss/articles/CBMifEFVX3lxTE0xU0taVVZ4R3BYdUZZMmNSeFFfNU9Hci15bWRrT0NabnZ5NEZNZTVkVDAzTnJXZ2VyeGNVNDdDb3g0aVdDWDFLcUNtNUE4VEZIYXd1Z2ZVR2JEZS1fTjdfMWllYzVLOXZmMUx1R21uWnBoZmE3Z1ZkS2NYdjc?oc=5) <sub>Adafruit</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
