# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-07 · 1,323 papers tracked · 41 curated.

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
- [Perception: BEV, Occupancy, 3D Detection, Mapping](#perception-bev-occupancy-3d-detection-mapping) (5)
- [Motion Prediction & Behavior Modeling](#motion-prediction--behavior-modeling) (1)
- [Safety, Robustness & Evaluation](#safety-robustness--evaluation) (1)
- [Industry Tracker](#-industry-tracker)

## VLA / VLM for Driving

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Teaching Vision-Language-Action Models What to See and Where to Look](https://arxiv.org/abs/2607.01658)<br><sub>Yuguang Yang, Canyu Chen, Zhewen Tan et al.</sub> | ECCV 2026<br>2026-07<br>📑 5 | [⭐ 38](https://github.com/ShivaTeam/DriveTeach-VLA) | Vision-Language-Action (VLA) models have emerged as a promising paradigm for end-to-end autonomous driving |
| [SafeDriveVLA: Navigation-Conditioned World Model Dreaming for Conflict-Aware End-to-End Autonomous Driving](https://arxiv.org/abs/2610.20609)<br><sub>Shaoyuan Xie, Zihan Zhang, Jingxuan Wang et al.</sub> | CoRL 2026<br>2026-10<br>📑 3 | [⭐ 37](https://github.com/ASGuard-UCI/safedrive-vla) | Vision-Language-Action (VLA) models are gaining attention in autonomous driving, inheriting commonsense priors from large language models (LLMs) and widening the navigation interface from a fixed command set to free-form… |
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 49](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 5](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 11 | [⭐ 455](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 40 | [⭐ 584](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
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
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 15 | [⭐ 152](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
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

<details><summary><b>Waymo</b> (219)</summary>

- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-07 [Waymo Recalls 4488 Robotaxis Over Safety Risks](https://news.google.com/rss/articles/CBMiXEFVX3lxTE1VaWxpdlFaOUUyeXAzWk5uTXF2d3VmZGV4WUdhckcxcDhUcFBmejE5bzdHMGNIVGF3Q0VSOTFNWWJtZ0pwaWxLMGc1ODVmbmUzSWpyeWJGY0ExV0Zn?oc=5) <sub>bsinews.id</sub>
- 📰 2026-12-07 [California Restricts Waymo Robotaxis From Freeways](https://news.google.com/rss/articles/CBMickFVX3lxTE9Md2lFNHdhNlI0SGhCczVoQ1hIVFlFcXdFQldjcW9PeU5DeHlRcTNidllDdEZJLTltcmdyN2pkUjVQNElkUTNtMmp5aW53R2hfOXVkSW5HSXdZV1FxLVU2MnYwOXpiSmFSYXFQVVlablZoQQ?oc=5) <sub>Demokratis.co.id</sub>
- 📰 2026-12-07 [Waymo Recalls 4488 Robotaxis Over Critical Safety Failures](https://news.google.com/rss/articles/CBMiY0FVX3lxTE5WMk9DeXU4X0dzcUUtSFRmZTlCdjFJTUwwZ25HNE1HdG5IZTItVjltWmZPazZWNkR4OHRZbDA0dnVWNXFEZ2RabDJMbXlPTTlLNGd4NEJoUEtVQXl0b2NDVngwdw?oc=5) <sub>Peradaban.id</sub>
- 📰 2026-12-07 [FILE PHOTO: Waymo autonomous vehicle parked during on the road trialling using safety drivers, ahead of an anticipated rollout of the robotaxi service later in the year, in London](https://news.google.com/rss/articles/CBMiogJBVV95cUxQVzJMcXBmWmV2eE5tdjd6Y1EyTElMU2R3NmRadnpoMy11anRDRk5yZlZDQzBwcE5WRng0d3ctb2RvZ3hmOUtMUWtSdFRFRkROMUh2Mmxid1l1TzZZSVoyYkFhNWs2WjZRaUp3UmJYWXU4RVhuNXpZOUF5OTJfaWhQZDdwaGVkdjlUY2toM2FwVlRqVkZzdzE1eHE3UGhhcGozNFhncjNqSjRRXzJ4Z2F2QTJhYmY2YUtHT29ZTVdTZjBzQjA0SE9tdmVVdnFKTkM4eFJzQTZNeGhObEE2M3B2NVgyOWtIa002dDN3eHBJNnFsWHlfd0xVcWJQbDRnMnBudktBN0dpd2N6c01DYUZfTFFqdXVfNWFVWTEyTEx5b0d3QQ?oc=5) <sub>The Lufkin Daily News</sub>

</details>

<details><summary><b>Tesla</b> (355)</summary>

- 📰 2026-12-07 [Tesla FSD HW3 Refund Push as Robotaxi Tops 10M Miles](https://news.google.com/rss/articles/CBMipwFBVV95cUxPZnJ1Z1J5Z3dhSmgyZE1xa3p0ZFRKcWZ6SUR5RkdZa3BSeWE3S1FlbG1iYk9KWDVPV1I4bTM1dXl0a3FJbXhidkZnOHo1MUtqQjc0bUk5S2dCaU02WUdrUXE5SEloN3pueC1WOHFET1hNcnhHc0FHeHIzMnoyQWZYOU9vX1JGNW9Ob2hqM1ZIaXdTczMzMzRhdmwtOU5Pb1BsZUh5U3dtUQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-07 [Tesla FSD China: 10 Configs, ¥64,000, L2 Limits](https://news.google.com/rss/articles/CBMijwFBVV95cUxPLV9GYS14a3NxQ2h0VmNiYndNVkxiYUVNVm9YU3o3cmFEZlEweV9RRS0tbjdQOHdjUFE2ZDQ1TWE1alkySTJBZW96UEstODJsYjRQdGR0UmE2NTdudmgwUTV4NEg4ZkRHT2JYRG54b1hkT0g3eHlVQ0h6MTdlX1U4eU1nYy0zRjBNUXI0eml1MA?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-07 [Tesla FSD Enters China: What Does It Take to Globalize Intelligent Driving?](https://news.google.com/rss/articles/CBMizwFBVV95cUxNZTZqRFJOOFBBY2pfTm9Ea2dlU0F4X0ZDNTI0bXlDcWZ2VzZISzNQdjAxV3llLWdVVjgyWTFqTjIwTGVuN1E3UElDLVMzVnpCZEpWSkdnX1lGUnpYUW5iUFp2OW5YZ1JFOFkxLWFBQU14dmFHekNLUGFNWmF4X096UXlzYS1nam1xMWRVeHdVeC1Zc2RTVEs1NVNnODVuU1pDdnR4ZG9VcWZvWng2Rlp6VFhHYmk4aER2OUtLMTNvZ2JJd3dUQWc3dkwxV2plcWM?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-07 [Tesla Charges $99 a Month for FSD. Ford's $28K Fathom EV Is Getting Its Own Hands-Free Rival](https://news.google.com/rss/articles/CBMimAFBVV95cUxPOHlNR2Y5YjBwVlY1dW5nQkFnQWFIaDZRNVFuUEFPR2p4ZVJlOHdjRG9yVlhOWmFxdnEzaWpMWVRrYjYtblRXMWo2c2NEOXcxdmVjZnVfdFFDcEF2YTFFSUdPd0tsekVoRHhHWkJESVZQdHFWWS1XbFl6QnFXZnNUWGJVT3E0ZzRQRlBDaENmdHlqdHRiOU1JMw?oc=5) <sub>Yahoo Autos</sub>
- 📰 2026-12-07 [【网通社快报】特斯拉Model Y夜间开启FSD遇鹿 车速由116km/h降至42km/h未发生碰撞](https://news.google.com/rss/articles/CBMiTEFVX3lxTE9HWnFLSlh6aFJ3X0pBQ0RBSjdyVXN2WjdnTERtMUhyZjd1LVMyT1Y3dVVyZ0dzNTNjZHZFS1V1QWFNcWl5SjJuZDFrNzE?oc=5) <sub>凤凰网汽车</sub>

</details>

<details><summary><b>NVIDIA</b> (221)</summary>

- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 💻 2026-12-03 [NVlabs/alpamayo2-edge-robotics](https://github.com/NVlabs/alpamayo2-edge-robotics) <sub>GitHub</sub>
- 📰 2026-12-07 [Moore Threads jumps as record 20,000-GPU cluster goes live](https://news.google.com/rss/articles/CBMiwwFBVV95cUxPcnM1QzRYcUFpQ0xxdnFScnB2bDJLU1dfdE1pU0g3ZGpoM1p0QlFZdUZzd0xGZmtYUmowdGgxR0stSEdxV0V1aTR2ZU13aUlHem1MTi0tRFNCUlYySmFNMVhLVm5hVU45eHptcnVXZzI3aHpJdkN3ZFVxUXg1ZXpNYzk5WDY4WWota2lrY0pGRjhLYzJaUHRKU0dueTUtQWNvUGhnS0lubUMxNHM5aGhVbGlGMGplYUtfVjlHNjBtaHRTR1XSAcMBQVVfeXFMTnpSaWN0TUNDd3dkb3h6WkxzcFI0bUVNX1FCeUtYT0Y0QnpCTU9nbnZIVU1aTzA5UzI0ZTR3eDhodHdNUVBxXzBUcFBUVkx6VHJYLXRzbWE1RXNqbFpQMTNQcTMwQU9taWprWXZsM2dCbFBBUFR1NW9Sa2FRdk9BYjZiUWFrQUZlcE9MWm11cEhJMU5IODZBSnhQazA4OXBpRTJWX24xLVo0U2x1bllQa0FnbDVPQUdpQllFQ1pQak5OcnZV?oc=5) <sub>South China Morning Post</sub>
- 📰 2026-12-07 [Nvidia GPU driver project for Windows is in early planning](https://news.google.com/rss/articles/CBMiaEFVX3lxTE9SSnVCZ3d3V2NQVXJ2bVhtUmlCNDZEamNKX000d1pkMmZPWmhZOFhtSFB4eVpOMXd1VTBTSDNUWFhjdWZCck5LTUU5ZkNwb3RvUUhsalBxRFJHZzNraGJFenBQTlF4YXdJ?oc=5) <sub>Tbreak UAE</sub>
- 📰 2026-12-07 [Siemens and NVIDIA are applying AI and digital cloning to improve the quality of electronic circuit board manufacturing.](https://news.google.com/rss/articles/CBMisAFBVV95cUxORzBUcnhSeEQ2dE4tcWRpcm9Hd2NfRXZkY0w0WUNnWGk2cWFYUDRsUURzbFZMUVJUeXl4bnppYkV6cEEtZFZtODl2SzE1R29wa3dFNEdGbUtSRm5qWlZBMUFxRmthN01jSGtfM0FUSVVZbWE2Qy1JNGFyLV9RY0FFN19uNzlUd1dtZ1c3Y3BZZjEzZE5zU1NJel9pUlBESEEwZlFqZ3ptX1ZfMlZTdDA4cg?oc=5) <sub>Vietnam.vn</sub>

</details>

<details><summary><b>Wayve</b> (23)</summary>

- 📰 2026-12-07 [UK, UAE, Germany and Japan Fast-Track Autonomous Vehicle Testing](https://news.google.com/rss/articles/CBMingFBVV95cUxNMG5IMEZqY2NWMW5EUGgtT0VlZ0REajhJYU1kQ25ocEU0aXhpMFlFdHNmX0htbDA0YktPMEIzTWxOSkVaVkMxd2JRMlp2RHZEc1Z1ZkpGZzI1dFkwNUI4dERhYXBmZ3BMcEt0M0NSZXF3ME93S2dJcEs4V3V4bGVubTlfZFRQNjkwc2JNNlZZMnNwa2x5WFExMm1pZUx6QQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-07 [FILE PHOTO: Wayve demo highlights UK push as countries vie for autonomous vehicle industry gains](https://news.google.com/rss/articles/CBMingJBVV95cUxQLVdQejAybWRHTURHT2RHMU81dkx2YUVqemxuT1pqWVd1dXR4cTdSalpyLWdVQ3NaWGlkdG1aaU4wUjJpQzN3NF9mUEkzSHlTU2szUENxZmVGMmNsVVZaaUVMMTJBNTFaUTl6RllFcEJvaHlwdDg0Mk9QS0VrdXVFTFlsSURjZzRFb0xzSER6WEhEVzBQN0xrTkNjQnJQUjhRLXY3eGZSUXF2N0xycENPMS10WUs3YzFMLVlDTXJqMnZXcFMzRmg5MThYVFFCakVxcF9ROGlqUmZ1LTVHaWRDclNJZUd5QnBRR2lmNE4tZlpTMEQyUlNPOXdSQUw3THV0MGgyclBCMUFqVWJ1WlNwVDFjLVU4aGlmWXRGVjZR?oc=5) <sub>The Lufkin Daily News</sub>
- 📰 2026-12-07 [Small club of nations chases a piece of the self-driving industry as US, Chinese giants expand](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBPc1BuRkxib1VvSTdmREg4eFhUOEtLOGFyTGIxN0NkSkNIeGlMZFV1eXpVOGlQM2I3UU1qTXYtWTAyZVJEamlxa2R1cUV3MDUyYVVzTVlCa09EaldWNUVqVUpXR0tCaUxG?oc=5) <sub>Macon Telegraph</sub>
- 📰 2026-12-06 [Major countries build robotaxi ecosystems as Korea faces calls to act](https://news.google.com/rss/articles/CBMilgFBVV95cUxQaG0wNVZTZmt1T1ljNUQ4TjVQXzd4alg2VlJrbTMtN0RiNElFc1lQMFIyb2VXZUJqZmxaRkhXSlhxd0xiRlc0NXQ5UVE0SzRabXRLQVk4OTNiaVNpMGg2SExBYkUyM3BPUlRJektWOFdtTXo3cDZxQ0lVUTQxczFyUjcxMjcyam15TEZ6UndUT0dlNWhsRHfSAZYBQVVfeXFMUGhtMDVWU2ZrdU9ZYzVEOE41UF83eGpYNlZSa20zLTdEYjRJRXNZUDBSMm9lV2VCamZsWkZIV0pYcXdMYkZXNDV0OVFRNEs0Wm10S0FZODkzYmlTaTBoNkhMQWJFMjNwT1JUSXpLVjhXbU16N3A2cUNJVVE0MXMxclI3MTI3MmpteUxGelJ3VE9HZTVobER3?oc=5) <sub>Chosunbiz</sub>
- 📰 2026-12-06 [KAMA: "Now Is the Time to Design a Robotaxi Ecosystem... Korean Model Should Be Expanded"](https://news.google.com/rss/articles/CBMiZEFVX3lxTE50b3VZYS1rM1dmOWtzSzVtbEVvX2kwbGhnYVd0V09nQkV4RVlabVUyUHM4Q3ZYN01BcG82bTZZWXhQU2s2SUhjaFNQQWxZQm02c05UM0tYeEYwYWFrTWxuWHJrTEw?oc=5) <sub>아시아경제</sub>

</details>

<details><summary><b>Momenta</b> (157)</summary>

- 📰 2026-12-07 [Small club of nations chases a piece of the self-driving industry as US, Chinese giants expand](https://news.google.com/rss/articles/CBMiwgFBVV95cUxNcVZZa1NwR3F5ckZNMm5fZGdWTngtMW11d3RqUDlBa2tZN1p3N3J4SkZIX29Dd0hqeW5tMGdhY2NKZ2pWVkJicVdPZW4wSVM0ekVqWU4yVGJheHBKaVJCOG43TTNETTVLd1JNbGx2M1JjNGlqcEUtQ0RncjRwUTMta2dxWEhTSXdoaDAyYmdOQ2RRRWpBUmxwa3hZalRhY1pyd2VlRFI2UUtQczVVQ3F0OXp6Slg2dnJHNGoxN2VERGRXUQ?oc=5) <sub>WTVB</sub>
- 📰 2026-12-07 [UK, UAE, Germany and Japan Fast-Track Autonomous Vehicle Testing](https://news.google.com/rss/articles/CBMingFBVV95cUxNMG5IMEZqY2NWMW5EUGgtT0VlZ0REajhJYU1kQ25ocEU0aXhpMFlFdHNmX0htbDA0YktPMEIzTWxOSkVaVkMxd2JRMlp2RHZEc1Z1ZkpGZzI1dFkwNUI4dERhYXBmZ3BMcEt0M0NSZXF3ME93S2dJcEs4V3V4bGVubTlfZFRQNjkwc2JNNlZZMnNwa2x5WFExMm1pZUx6QQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-07 [【视频】20万内插混还二选一？NX7：智驾和大电池我全要](https://news.google.com/rss/articles/CBMia0FVX3lxTE5QeUZEcFpBOU0zNnFwMzJhNV9DNFJydERYWTc2a0Y5M3pMajRIZVJVMFc3S25hQnVzN3dQdE9pd2VUR2NEejFXdW1NaGM1cWtOYXRjWE5pcFhwaGRxTlpNY2k5Vklwd1laSlJr?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-07 [研报掘金｜华泰证券：首予Momenta“买入”评级及目标价484.13港元](https://news.google.com/rss/articles/CBMiakFVX3lxTE9aWmJSb3Z3OHZhT1hHb2pBV0ZIRUFrN05keUFrdE80YmthbmIxRm9aYlYxaWFUSkxJUmRxalN3R2VBbzFLNkd6WHBiSTltRUxQVWJCblQ2Rk96MnVuLVRmMjg5NWNUelp0a1E?oc=5) <sub>TradingView</sub>
- 📰 2026-12-07 [艾尼氪Ioniq V限时9.99万起值得冲吗？3个价格维度说透+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE55QlBVcmlpdzRTNnN2ZkFGWUxjclFuUV9yM0hET3JUMy05a2N2bTN3MGZabXE1dWVHdEZNTm1QTHVWVkdSMlFvN0Ita1h3d1FJWFhESEFiekJ1SGZzZUJ3?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>XPeng</b> (342)</summary>

- 📰 2026-12-07 [China's Guangdong, Shandong, Zhejiang and Chongqing Roll Out Policies as High-Level Driver-Assist Supply Chain Nears Volume Ramp-Up](https://news.google.com/rss/articles/CBMidkFVX3lxTE8zNVd2U3ZYTHVxYjFMbk9qV2NPV3hsMXotM3owcVc5RkRSRjdzdVVMd2hZaHJvUjNYaDk2Wjg0U1piYnEzdjVfYVA4NEdyckl3MFZYTG1TMUM5QlYyak40VHZfRHZzaFBudFpFZ3d3Rk5aeFh6Q3c?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-07 [【视频】13万多的小鹏MONA L03跑了城区和村道，我接管了几次？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9abnlNUzZESHh3Rzh1SXdSdW9USFYweFZyZjM1UDRocW9ORGJ5VDU2U2ZxX05ZRk81Q0dmOUxjRU9Ed25lOTdGU3VHS05Db2ZqVkxGOUFaNVpaMWc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-07 [Hyundai's 2-track self-driving bid risks losing control of software future](https://news.google.com/rss/articles/CBMiygFBVV95cUxOd3lEOHhnYXp0dWtuT3l2Y1prQldZSnkwcEV5VDhjQ3pXNFJzTkY4Yk92cWg4Wnc5N3lleWdMS0NVLU9wTm9sUkhvY1JWZHR5SjR6THZnNXJ4WlVvcHVLMTQ0YXlhM2FEUmNkS3R4OG9FMkJoMHdHMW5UZUFZSkRNMjdiT1hOMGQ5QXJHbTQyV2xVUkt6S3Q2aGRBRDRDNXBqWGptYVJGdmRmc2Jia2RJQ0dyX3N5UXhUY0NGZzVENnNGcnphZFUteFdn0gHPAUFVX3lxTE9BNGR1dG1VWDJTZzQ5TjBkeEJudUt2eFRCMW04S29rc0VBdkVORmtkaXNXeWhiYUFIbDFXUExQN3AtSTFqNnVmX3JlTFR0WER5dWcwS016d1QzTEMzSlN5Wm5tVkhRVXJiM2djWUsyS0tZVG1ocTBDSW5XSDhUZnFSemFwS2Q3WTFkN1FPYmZRTlAtTjh6YWFZWmc3SWdBTFNadjRmSnA3c2FOQmZaNkM2UHVvM19Dd2gwcDBxUndWNUdHYlFfVmpYQnNWRUJYRQ?oc=5) <sub>The Korea Times</sub>
- 📰 2026-12-07 [4款2026新上市大五座SUV横评：15万级谁同时搞定颜值空间智驾？小鹏MONA L05深度解析+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBscWozbHlGS2theTlPZ290R3JPS0JUY3NJOWY1c241SDJfMUhKMFpFVjJNb1d5dkdJU2VyTzltMHI3bVNyMmxlVGZVOWx6NkhtM1lSZkJBUU1PNlVOYkk0?oc=5) <sub>新浪网</sub>
- 📰 2026-12-07 [全家出行谁更“装”？15万级大五座新能源SUV三车横评：小鹏MONA L05、零跑C11、海狮06+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9EMXBKQVpENE55aGZBZmh0UGRUMmNmRHR0UFFNN05zc3NjTTVrcHkwRFVHanJrRmIteEhDT1VVblFaZTB4R3ZRS3lKSFUtQ2NvelFEZmVjQ0o3NGdMckZr?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Li Auto</b> (180)</summary>

- 📰 2026-12-07 [Mohamed Yousuf Naghi Motors appointed authorized distributor of Li Auto in the Kingdom of Saudi Arabia](https://news.google.com/rss/articles/CBMi9wFBVV95cUxOVUJNckZuSDlOdkpkZTlmVWUtNnVSMFUtdXo3Rlh1NmxVLVAtSkxxTV96cmVYOWFoQVl6eV8tR3pxT0dOYlViRTlhMHNWS1NaQmpERWUwYXVEN2UtSUJVOWxaMnpQRjFleGVUWUJrU0RaeFBndlVWQUIzMUpKMnBST0V5b3p4TzMtVzZxLUJYb0NGc21HRmhuZGo5NFF3d3VGRXBEZTZaZ1lPVU9NcUhZTzFoRkIwcWhRazVZZ0tPOGFkTzRNSFhvQmFFWE5WNFZreFM0SDVqcGlPeFpfekMxUnNDYkhnVmRpelJPQXoxOTBiMFhibWdV?oc=5) <sub>Zawya</sub>
- 📰 2026-12-07 [二手报价16.28万，理想L7，行驶7.8万公里，1次过户](https://news.google.com/rss/articles/CBMia0FVX3lxTFB2ejI1LXdZX3piSzgyWDE4cEVTYVNXemU5ZnJ6RW1TLVJLdDNkSmxDdnVsR0p2ZHZnVnNxX2FyTWtSS0tHUzJ1N2tPUHhUZGRFUmhMc1FjSEdOVU1LLS1TdlFHekwyOTZOQlQ0?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-07 [理想ONE 2020款增程6座版还值吗？3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9jZEQzcTA5enRkVnlvQ3pEblY5RjB6em5DTmdKSlRwMnk4VUlXRlhBbFdjNm9MM0tod3V0RldpODdxMjRKUUpoU2NnSDVtVDRhd1c4UFl1Q0ZJNUQ5VDJB?oc=5) <sub>新浪网</sub>
- 📰 2026-12-07 [15万级带按摩座椅的大五座SUV怎么挑？3款新能源车型横评+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBhWmpTNkhNY1VMcjVoUS1Kc3B6a1VGc0JNZ0lCYXZySS16bUZuTkg5RlpBZEdoSEpVQVIwemE5VUwxTkMtaUxodkVScjlFV05nWU43czllMk1iLVlPUGFZ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-07 [NVIDIA Chips Deprecated: Key Updates, Replacement Solutions & Impact on Tech Ecosystem](https://news.google.com/rss/articles/CBMiU0FVX3lxTFAySWRnYjA0UGFSQVg1Znlxb05YUG13bm1YNlkxVC0zcUJkN3R2RTJTRWFGRjFRYjRIQVVrWUkzVUQtel9FeXA4YlRVZlU4VHBKRVdJ?oc=5) <sub>36Kr</sub>

</details>

<details><summary><b>NIO</b> (236)</summary>

- 📰 2026-12-07 [NVIDIA Chips Deprecated: Key Updates, Replacement Solutions & Impact on Tech Ecosystem](https://news.google.com/rss/articles/CBMiU0FVX3lxTFAySWRnYjA0UGFSQVg1Znlxb05YUG13bm1YNlkxVC0zcUJkN3R2RTJTRWFGRjFRYjRIQVVrWUkzVUQtel9FeXA4YlRVZlU4VHBKRVdJ?oc=5) <sub>36Kr</sub>
- 📰 2026-12-07 [【视频】40万的蔚来ES8此刻值了AEB极限刹停](https://news.google.com/rss/articles/CBMiW0FVX3lxTFB0M1hhaVkwSkY2WDYycGREM3Flc0JIT1ZPUlF6LVo5YU9lTzhPMGJOUjU3QWZqeUpwSlRha3JSb0dtaHBRemwxMXhtYTBpV1l0VnBmSGtQVWstWHc?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-07 [当国产智驾免费时，特斯拉64000元FSD凭什么入华- 科技商业](https://news.google.com/rss/articles/CBMiXEFVX3lxTE15SkpWYTEtTk9Na2Fwc1RqSzRsZWtxdXhrQkpFYlFtTzAxZGhzNkdITDhYQVp0WGN2SVJNUWV6ejJFekU3VkdzUXlaZ1hkS0lvUE4ySHRpRHhYUmJu?oc=5) <sub>BT财经</sub>
- 📰 2026-12-07 [Tesla's Giga Shanghai rolls off 5 millionth vehicle, adding 1 million units in a year](https://news.google.com/rss/articles/CBMiigFBVV95cUxPMTRIYUc1bTZfNy1TTHdHcllucl9ZeXRsN3htSjlRUFBIQ1hGZmRrMTZxb0Zta2RlV2p3cERFZEttekxmdW4yXzBzc0JLN2JKTEgyV3J6Q1RBeHI0UHZvdGJJX3hoOGtNMzlkQkdaRjJYY3dHN2NQWmJFY0pNemRLOE1UTmZZLVp4SUE?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-07 [尘埃落定！特斯拉FSD正式入华，中国智驾企业会慌吗？](https://news.google.com/rss/articles/CBMiUkFVX3lxTE16TldKVlRUR2pCQS1oRFVPR2tmZ1oyUGpRRGFpaDBvQnRUUjhqY2UtNjZTMEpKUXA5N1ZReEw0T2ZOMUMtVndFTnhFNHZCQXFCY1E?oc=5) <sub>维科号</sub>

</details>

<details><summary><b>Huawei</b> (338)</summary>

- 📰 2026-12-07 [Tesla's Giga Shanghai rolls off 5 millionth vehicle, adding 1 million units in a year](https://news.google.com/rss/articles/CBMiigFBVV95cUxPMTRIYUc1bTZfNy1TTHdHcllucl9ZeXRsN3htSjlRUFBIQ1hGZmRrMTZxb0Zta2RlV2p3cERFZEttekxmdW4yXzBzc0JLN2JKTEgyV3J6Q1RBeHI0UHZvdGJJX3hoOGtNMzlkQkdaRjJYY3dHN2NQWmJFY0pNemRLOE1UTmZZLVp4SUE?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-07 [3款方盒子SUV智驾横评：捷途旅行者7、方程豹钛7、传祺越7谁更懂日常+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBrTWF5cmtvU19QVk9LTWhOUl9KelNjb1ZITzhZSnFuOFpwLU93a0gzSGNWM1NDcmxrQVUyZ3lYTnI0U2xSblRoUlBfVWNhQ0trMmxVOEFSdEdXaXpVYlhv?oc=5) <sub>新浪网</sub>
- 📰 2026-12-07 [三款方盒子智驾横评：旅行者7插混版配华为乾崑ADS 5，城区NCA进入硬派阵营](https://news.google.com/rss/articles/CBMiX0FVX3lxTFB6c0NYR1BETkg3WldibVpST3hrOGg4dXZRTm5fNGt1OUVrMTZsR1k4TFdaeHByZ1pFZWJSSXUzTGtpYkdhcGNxNzdGb041WDBNdkxneVJCVXBiRW5xVXpR?oc=5) <sub>新浪网</sub>
- 📰 2026-12-07 [星海V6 2027款智驾下放10万级，六座纯电SUV该不该冲？3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE4zR2RlTnNhTV9yLTJXeGk4RHVtdmVtU3AyMjB6M2dOZHNpLUV2d3JtOWhGUGdSYmJjOEtFMVpKQzZRLWpPOXJ3dERYbzV2VFBjeW1UWldvcWJnNWJwdE1B?oc=5) <sub>新浪网</sub>
- 📰 2026-12-07 [【视频】黄景瑜首试L3级自动驾驶！启境GT7，把概念开进现实道路](https://news.google.com/rss/articles/CBMiW0FVX3lxTE85S2ZrM1pSb3BzdDF2ZDl6eHZpWlNYcVRDVEVwc3NieUxmZmY2aDZ6dVdXcmRvUnlTd1VmX1djZkZQXzFTYXdtWEpPcTZ0dTVrWlB6cFdkRVJFbXM?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Baidu Apollo</b> (30)</summary>

- 📰 2026-12-07 [Small club of nations chases a piece of the self-driving industry as US, Chinese giants expand](https://news.google.com/rss/articles/CBMiwgFBVV95cUxNcVZZa1NwR3F5ckZNMm5fZGdWTngtMW11d3RqUDlBa2tZN1p3N3J4SkZIX29Dd0hqeW5tMGdhY2NKZ2pWVkJicVdPZW4wSVM0ekVqWU4yVGJheHBKaVJCOG43TTNETTVLd1JNbGx2M1JjNGlqcEUtQ0RncjRwUTMta2dxWEhTSXdoaDAyYmdOQ2RRRWpBUmxwa3hZalRhY1pyd2VlRFI2UUtQczVVQ3F0OXp6Slg2dnJHNGoxN2VERGRXUQ?oc=5) <sub>WTVB</sub>
- 📰 2026-12-05 [全球L4自动驾驶行业深度：技术路线、产业链、商业化进展及相关公司解析](https://news.google.com/rss/articles/CBMia0FVX3lxTE1PakJHbFNLNnZ4YmxsQTFjajFOR0U0d2RhTTJFQzFCdTlONHkyZzRQSnBVNVF2aWpqa1FfTXZKUEFNSVhiVlNXQWtjeGJYMHFaS1U0bGtwVEh4QW10M1ZlbmJEX0lSWmxjYWpN?oc=5) <sub>财富号</sub>
- 📰 2026-12-04 [AI该不该抢人饭碗？李斌替司机喊停，雷军让机器人进厂连干8小时](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1hU3hrNkVCb2tISjFtZnNtRWpxZFBFdTlBWWxySXR1cTlJVEIzcEtueFhiV2k3cGxSRm1qYTI0cnlyUVktR01ob3N1czRkejR3LXBBMTZiVi1tRmM?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-04 [奔驰、标致、雷诺等，密集赶来武汉！有品牌16个月至少来了13趟寻求合作，“放在30年前没人敢想”](https://news.google.com/rss/articles/CBMicEFVX3lxTFBac19uX2phazhkd1hrZXM5YVVKclU2WnNPMzhidFJxdGNsa3VfeUJJZ29fZ29OZXd4bXltNlJzOTk2UV9vdDNnU3JYRS1fRXBjamhlZUt1dDlsTC1vUTJiOHZxdG00Y2hkdEhqUkVwM3Y?oc=5) <sub>新浪网</sub>
- 📰 2026-12-03 [Uber & Motional Launch Las Vegas Autonomous Rides: A New Milestone](https://news.google.com/rss/articles/CBMi4gFBVV95cUxQSmRrZV84eEt5UmdXcXd5ZE0wODhDZW1ld3hMS3MtWnFKZUpZMi1sTkQ5djV2ajJIQ2ZQWUZTZXJaRnJjWHBBcGRvNV9wSGk0Yzl2Rk5CZUc5WFYyclVRX0lxdktRWVJLZURFNFY2MXNoaDdGamtQU2swdE9uSGdjZkpVU0p5aS1FS01TX0pXNmJjRTBVSGhIVUZuMFVHT2t6Ny1ST3NoNy0tNU9vektVS1BiYVVGNHlNZGFLRXA5U1AyanZFV2VsVVJJNXlsNk5RZXlxOWFtLVBYZlV1dE5ZeWxn?oc=5) <sub>The Globe and Mail</sub>

</details>

<details><summary><b>Pony.ai</b> (144)</summary>

- 📰 2026-12-07 [鹿明机器人完成数亿元A+轮融资](https://news.google.com/rss/articles/CBMiU0FVX3lxTE1pbXJzZUg4cndRV2h5cVdPajRvSmlpU05iUEhQVlNUbUJoRGE1RXJVRVp5NmVmcXVIZFBwWWJRVlBIdTA1OWQ2S2hJRG1MUzFOeTdn?oc=5) <sub>大河财立方</sub>
- 📰 2026-12-07 [UK, UAE, Germany and Japan Fast-Track Autonomous Vehicle Testing](https://news.google.com/rss/articles/CBMingFBVV95cUxNMG5IMEZqY2NWMW5EUGgtT0VlZ0REajhJYU1kQ25ocEU0aXhpMFlFdHNmX0htbDA0YktPMEIzTWxOSkVaVkMxd2JRMlp2RHZEc1Z1ZkpGZzI1dFkwNUI4dERhYXBmZ3BMcEt0M0NSZXF3ME93S2dJcEs4V3V4bGVubTlfZFRQNjkwc2JNNlZZMnNwa2x5WFExMm1pZUx6QQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-07 [首尔市长吴世勋深圳考察：2028 年汉江开通空中出行\|小马智行\|吴世勋\|优必选\|亿航\|人形机器人\|自动驾驶_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE5sazJ3RkpuUTZTRnE4UTA5d0FfdUxvRXowRlY0OUw5WkRMeTkzQmt3UXdzTWxNMUNBWW9zZTJUeHhtUW1XNGg1RlZkY3hESW55ME1UMWVLOFFuMXdOTUQycS1oRQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-07 [福特披露新一代BlueCruise辅助驾驶系统研发计划](https://news.google.com/rss/articles/CBMia0FVX3lxTFBId2drMXZzcE93eUlYWm4tZzdVTjdPSU83YWJndktYMmhvQ1dQWnI3V19USkVLMXV2em5yMERoVi1PRDc2X3plLW90VXhYMFlhUk9mQ0JSY3RUUERRODk5MFdMX2FDQ1poS0xB?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-07 [Málaga to Launch Bolt and Pony.ai Autonomous Robotaxi Service in 2027](https://news.google.com/rss/articles/CBMirgFBVV95cUxPbm1rQTJwbmtEU3RTWWxMTTdGeHNPN2hTRUd0MDJsNlU5SEpGOGwzZW94UHF1bGtvNWJwaW8xVGZ1VHlRZC02enNvN2NnRFZHb0JMTXdCRmVoeGZaaDF4eDZwUUxOQnlCYnVDVlR5ZGhYSXp4RmFVWlV1ZF92TTN4M01qUHRpbG41S0k4MXRCTlowaG8tRFhMemw5Y1FqSFpaU1J2clF1bWpLQ3VPa0E?oc=5) <sub>Electric Cars Report</sub>

</details>

<details><summary><b>WeRide</b> (162)</summary>

- 📰 2026-12-07 [UK, UAE, Germany and Japan Fast-Track Autonomous Vehicle Testing](https://news.google.com/rss/articles/CBMingFBVV95cUxNMG5IMEZqY2NWMW5EUGgtT0VlZ0REajhJYU1kQ25ocEU0aXhpMFlFdHNmX0htbDA0YktPMEIzTWxOSkVaVkMxd2JRMlp2RHZEc1Z1ZkpGZzI1dFkwNUI4dERhYXBmZ3BMcEt0M0NSZXF3ME93S2dJcEs4V3V4bGVubTlfZFRQNjkwc2JNNlZZMnNwa2x5WFExMm1pZUx6QQ?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-07 [Guangdong and Other Regions Accelerate L3 and L4 Autonomous Driving with New Policies and Tech Breakthroughs](https://news.google.com/rss/articles/CBMikAJBVV95cUxQVmdkVDFCMGgzZWEwdTZMUHVwc2MzemZHcVUxMmJsOVRnaVZCeGlOR1hBTGEtWHM0YS1BYnJPaGxDbmxra3pHdDdXRE81SHRyc0RrY1N0aE5LTVRwZnVYR3dpVlZ6SG5nNDdWRnYxV0FlOVgteEc4V3MwQ1g4eWszV0FEZkNmMjBzQ3EzN2xYT0VXcEJXay1VVkd2eHZfQ2hNYW5BMUU1UW9pbjM4cmhMMGhpbDdMaGNzVjF1d2VKbkVzMzduU0FBOFFhU3dsaHROYmxEUG51U1N6QUVJTHhaSEQ0ZmNrcGpENHJnZVROVkRHTks3bEpaOFBGNU1GakIwWVg1WU5sYk5oWGxRdnFlbg?oc=5) <sub>Shanghai Metals Market</sub>
- 📰 2026-12-07 [首尔市长吴世勋深圳考察：2028 年汉江开通空中出行\|小马智行\|吴世勋\|优必选\|亿航\|人形机器人\|自动驾驶_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE5sazJ3RkpuUTZTRnE4UTA5d0FfdUxvRXowRlY0OUw5WkRMeTkzQmt3UXdzTWxNMUNBWW9zZTJUeHhtUW1XNGg1RlZkY3hESW55ME1UMWVLOFFuMXdOTUQycS1oRQ?oc=5) <sub>新浪网</sub>
- 📰 2026-12-07 [Tesla FSD HW3 Refund Push as Robotaxi Tops 10M Miles](https://news.google.com/rss/articles/CBMipwFBVV95cUxPZnJ1Z1J5Z3dhSmgyZE1xa3p0ZFRKcWZ6SUR5RkdZa3BSeWE3S1FlbG1iYk9KWDVPV1I4bTM1dXl0a3FJbXhidkZnOHo1MUtqQjc0bUk5S2dCaU02WUdrUXE5SEloN3pueC1WOHFET1hNcnhHc0FHeHIzMnoyQWZYOU9vX1JGNW9Ob2hqM1ZIaXdTczMzMzRhdmwtOU5Pb1BsZUh5U3dtUQ?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-07 [特斯拉FSD 入华后，国产车挑战同款“智驾纽北”路线\|埃安Ray7\|工业和信息化部\|文远知行\|特斯拉\|智能驾驶_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE0tUlpNZ01EZjNjUkVGMjhHQkhuU0RqUVlfVGZWeUNUOTBWakpzdkJsdXlESnNKaXRsQWs2aTlwb2ZPcWM4NmN0OU1JeE1ramlzNmxGSnEwTjNndnFUTTQtQnZqaw?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Horizon Robotics</b> (125)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 📰 2026-12-07 [China's Generative AI User Base Tops 700 Million, Adoption Exceeds 50%](https://news.google.com/rss/articles/CBMiWEFVX3lxTE5sTl91dkptZHNKVzJjV3N2a3hzRjlDZTdUak1VY3dpSFBsSXFHR3k5dlBNLUlBb0FaXzlQYnBGSHhXVGpzRTRTREhlb0VPcjBjVkNLcE5sdFQ?oc=5) <sub>파이낸셜뉴스</sub>
- 📰 2026-12-07 [深蓝L06 670Ultra激光版智驾值得买吗？3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1iSC1KeWJJa256WGJFS0U0RlZYcWFxZnRwQ2RwNlJmb0tMSWtkaUlYN1BlZFkyeGxJd0t1aUh3TmU2YkFZQmUzaGUwVjRHaE14MmtFUVNWMENBekk5TG9B?oc=5) <sub>新浪网</sub>
- 📰 2026-12-07 [ID. ERA 5S智驾值得买吗？8.99万起配城区NOA，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5pNmt0U0dsTTZDWEpXYWpJS3hpU2dma1JoSnZUNVl2QVJKNG1tb2VNaVBNTGJsUjY0M0tNeGU5Rzc1d2dReHdjci1OcXU1aEQwMlJXOW5NNnZYbU4zSzZj?oc=5) <sub>新浪网</sub>
- 📰 2026-12-06 [14.77万起！吉利星越L PLUS上市：激光雷达、后轮转向全安排上了](https://news.google.com/rss/articles/CBMiWEFVX3lxTE5KSlZZa1QybDNIckNEQ2NpdUdCcjdqdngyc3RTNS1UMXE4X3dfdTZQdnZQR1FkR012cFhGREFsYUhyX0lwMVdhRkFJZ1BwSzdaZVk2LTVUNHc?oc=5) <sub>驱动之家</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (14)</summary>

- 📰 2026-12-04 [DeepRoute.ai Forecasts Driverless Vehicles Within Three Years](https://news.google.com/rss/articles/CBMimAFBVV95cUxPenRQV0l6VHYxa2RfVWVkY29OTjJhX05tN2tYNnUtbkdCM2piNk9jSklILTRhVjN4MUxtWXhHX2JEY05PVGR6MXJsMEhsMWlSbDB0Umgxc3FGV21icmM3VjBhd0wyUDdaYWM1VDh1Y3FIc0lyNkd6cmV4aTlzMzZZbnhCcUZ6bWFwQ1lFYjMwdG5pTFAtZ3NjSA?oc=5) <sub>Wisevoter</sub>
- 📰 2026-12-04 [城区NOA渗透率23%，智能汽车跨过分水岭](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNSHJoRUg3bl9TdHVna1RSWGNlSFZRdV9kS2hnN3Y2eHpTWWxoc3U3LVZBclVKaThMa0JSNFloWnUxWkVLTkxSSjdaZDVjbDhwcGg3VE1zQkZDMXFYTVk0dnduempSWkpPdGF5MXYzdjA3dU1sQzZITjh4VlNCcWk0cEJSSHN4NU5J?oc=5) <sub>Sohu</sub>
- 📰 2026-12-04 [Autonomous vehicles at scale will come within three years, says VP of Chinese robotaxi firm DeepRoute.ai](https://news.google.com/rss/articles/CBMiigFBVV95cUxPRml5STBpZ0RHdkpsVWUwZm1vOUNHbnQ1bEFCb05XY2dwN3drbHZ3OHdaT3NtWV9EUnA1Rm9xQkJ1NVFDbkItYmFEa0RHRG55Q2RRcWJNdXRNZm1SSFU0RVI1dHFvblB4aWNJTU8yXzVoQ196MVRjeWhEcXVMQkhINU9YOEMxdjJycWc?oc=5) <sub>Fortune</sub>
- 📰 2026-11-30 [高阶智驾的下一场仗，在15万元以内](https://news.google.com/rss/articles/CBMifkFVX3lxTE03MGVsNFM4WWJhTGlxOTN3WWYtbXduU2FwdEJzUmFETzFyOWQ2TWdRT0w4ZWlVOGtUM1NpYXBPc0NVMzdpV19UZ1ozU2dSWXNiNUJiYzBMMUlJQURnNU5NYnVtaHdFUHAzWm5WUDdMU2tzWnpQdVJ6TUdZTUtxdw?oc=5) <sub>车行杭州</sub>
- 📰 2026-11-30 [【视频】算清三笔账，奥迪E7X和特斯拉Model YL到底买谁？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1XUU04YTBWc0tvMWRWQ0NTRUVXcWdLT2xJRzYwejBPN1Juc1ZDMk8wdWdGVXRoOW5OUmlrNUt4bzZ3RUdoWHlXUlBVQWJZRUZqSGoxNlVPVWdnLVU?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (20)</summary>

- 📰 2026-12-06 [Enabling Drones to Navigate and Land Safely Without GPS](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNS2R6WjFNLVNEYi1tNzkzUHdxV1plbC1VMWxHN1VOTFMxTU9YZmQzZ0MwNV80UlFHRlZaai1DZUZic0FIY1BIQzNNLTNmb1pyTEQ3WDV2Mko2YnBYVXE5VnZ5MnFodmpNR3hDeDdFRF9odVotRnlZSGFNcVprXzdGMWZkZ0dldHI3bnVCM0NweDZFMnRETjdCdl9jLXpoTnhXSE1lOXlzMVQxN3JYZU55S3dEUG92alB6cGk5dGswaEpBUERFRzh3bHZOM2hvZTEtMWxVYkxGMFhWVkpWOENIZVdKVkpwQWh6eFhxVWgyeDRnQQ?oc=5) <sub>Haaretz</sub>
- 📰 2026-12-06 [Musk Says EU-Wide and China FSD Approval Could Come “This Month.” That’s a New Front Against BYD](https://news.google.com/rss/articles/CBMiugFBVV95cUxPVHBhUlRKSTRYMDdneklnRlhrREZLWW55NU1pVzF6aFdhX21PUEo3ZXZpRjFDWnNDOWpFdGt2NlNGLTg4bE90Ri1CcEVDYjdvbWppZ3g4THlBMkNaSjc2dTBEckx1TVBTSVJWdU8xb3Z4aHdIYndSQk04OWItZ3hCY01ST3FiVFV6ZEZfYlBudEthUVJvRm10dnFOeGppb3B1N1hPNVB3MGpCTFk0Q1Q2eVJkcU83OFB5Smc?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-05 [Hamburg autonomous electric shuttle trials start in 2027](https://news.google.com/rss/articles/CBMivgFBVV95cUxPdFZ0cllvMFl0QVdqZmRRandxdno4ZFAybkJCNW1CQlc4akxlVkdRNTVyZk5aLWctTk9UVVZwa2p2VHpkaHd6enFENUtXN0ZuOXM4ZTJ4UFBLTWFKYkppVV9RYWJIcXBfb2tnRENOU1NpRG5Ma2dWVHRBQmx5UGtXUkFxVG5FX1lJNXhaUElxM3h5WTRjMlQ3REl1OTFpNlZrUlBJZFVVdno3dFB6b2dndEM4OU9jTjBLRnh6XzhR?oc=5) <sub>KarloBag.eu</sub>
- 📰 2026-12-03 [Ford's $28K Fathom to feature new, in-house built hands-free driving system](https://news.google.com/rss/articles/CBMi0gFBVV95cUxOT3c4Rnh5SVhlM3NIZzhKa3lvTGF0VEdyX0Z1b25hVlUzZG1EU1pnWm5CYUMtUTNHeTVKU1llSmlyUWEwb0J5aWRFaHNadExCcXBQamIyVHZyU1VtWTNDMkNOUmN5SU9TWWxwREFrUzV6Vm9qYTJGZjVYelpwY3RMWW9aM2lNVEt2WVBtTHFOa3dIRDhOQUI3akZJbC1VX1RVUXh2RE1PZlRjbjFIbjItMjhZS0ktc0ZfNXhveS0zN3lXSV9pc1JKdmk1VkJJV3Vma2c?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-02 [AMD Soars 9% on Multiyear Waymo Chip Deal in One of Physical AI’s “Most Transformative Applications”](https://news.google.com/rss/articles/CBMivwFBVV95cUxOTmFpVGswTWhJLXZaZmc2bklvOG9SRTljaE90c1BDMnNQbFk1QnIwblZWM0RDWU1uQWd4R2Iza0wxbDIzckdxdnA5XzRoXzMydjlCNURDSThCX3ozU2RzUmpWOG5Wd1NVR2RyMEx6enBBV1BqU1NfNC14akN5blZCemwxR2RCMzBnREhVR2VoUkVyeGhqalFtejBhRW1LRm5MWUNfOVpoa2s1R3owdGthSHU1SlFXWGpxQ3JrbmdkNA?oc=5) <sub>TIKR.com</sub>

</details>

<details><summary><b>Aurora</b> (29)</summary>

- 📰 2026-12-05 [Samsara adds autonomous trucks to its safety and ELD tools](https://news.google.com/rss/articles/CBMicEFVX3lxTE1tSEN0WVJiTTlhM2RCajFVTGduQmVDa1lCTmpIUjVtZjd0cEtRVkhFNjNWQ2tCdXl0TWRCWXpWaHd3REVTeURBcGtvOWRPeDVVbXU3RTVWSVNMYlhKeWhBQVdkanVPZXI1NXJMTk5rUHY?oc=5) <sub>FreightWaves</sub>
- 📰 2026-12-05 [Samsara Extends Safety and ELD Tools to Driverless Trucks](https://news.google.com/rss/articles/CBMiogFBVV95cUxNWkx4VlVOODBwRlI3R0JQdmI1YU45S283TW9Wc2xsTU9XRTZsRkcxY0F6MFhLQUphNXNCeTZQdFh3SWM1Z2k3SVFkN3RZVHVCaVVVX2Z6M3hPeWIzQzAtS0NrR3F3SWswcldYc0Q4T2tYeVpMMjBybEIyWXQwbG9YNFhxbXJTd29UUUlGVGZQVFJTYy02OS1wYk1ENzBFWnZBRWc?oc=5) <sub>Dosya Haber</sub>
- 📰 2026-12-04 [How Is Samsara (IOT) Turning Autonomous Trucks Into A Bigger Fleet Software Play?](https://news.google.com/rss/articles/CBMixgFBVV95cUxPclFXdlhBcllrR0V3Qm9vaXp3U1BnTFRwaGEwWFFqWGJMX3pEMUFONHJZX2hMM1V4Qno3RHJVN2R1ZWpvNkVqdklETlBLS18xZTlyZGRkVnpWbjd5bV9xcDFvbG5zMXBRU185ZWRmdk5lMUpFMDhEWV9sWVk2alZUOFlzcGhEOUY4Y21iV3N5V01Ua2RfbWU3VTlfaGFURHpxMWcwRXV2WG5mNnpya1BEUmtVUENyM2ZIaWZwbDM5emh4NUpZa1HSAcYBQVVfeXFMT3JRV3ZYQXJZa0dFd0Jvb2l6d1NQZ0xUcGhhMFhRalhiTF96RDFBTjRyWV9oTDNVeEJ6N0RyVTdkdWVqbzZFanZJRE5QS0tfMWU5cmRkZFZ6Vm43eW1fcXAxb2xuczFwUVNfOWVkZnZOZTFKRTA4RFlfbFlZNmpWVDhZc3BoRDlGOGNtYldzeVdNVGtkX21lN1U5X2hhVER6cTFnMEV1dlhuZjZ6cmtQRFJrVVBDcjNmSGlmcGwzOXpoeDVKWWtR?oc=5) <sub>Simply Wall St</sub>
- 📰 2026-12-04 [Aurora's truck production delays pushed commerc...](https://news.google.com/rss/articles/CBMihwFBVV95cUxOUWc1NGduR1M1T0Y1UGJUaVhJQnJaRURpc0RLTHFQX0ZES25xdGpaN3hwem9RVl9CWmtYSlBBcS1rSk45MzdTYWJ1ZktIRU42N1ZCRDQ3VXJFZHRrOV9MUUt2bkhyWDdHU2tIR2pZaHBSUDNRWkdDMi1RMDhIWlowQU1JNkt0MDA?oc=5) <sub>Pluang</sub>
- 📰 2026-12-04 [Samsara Extends Fleet Software to Autonomous Trucks](https://news.google.com/rss/articles/CBMiigFBVV95cUxNMGZGLVNKRU5nalJMZFR6SkJQVEVZcy1yVUtJd3RrTVRVNWljWVlmWjdnbUdmYlJFbWRIcEdNZGMwN0hKSUNRNlljYS1ndGNxYVlHbHUwSmJkSTRkR1dydkhmN3p4N2stdnJiWmFUcUJxUjhsdmxQaURlMDNxeG9QUWJlajRzN3ZEVEE?oc=5) <sub>Wisevoter</sub>

</details>

<details><summary><b>Zoox</b> (74)</summary>

- 📰 2026-12-05 [Motional launches its first robotaxi service in Las Vegas with Uber](https://news.google.com/rss/articles/CBMilwFBVV95cUxPX1drbFVZQW5ZeTFWcnBJa3FGSERoaEFELTdMWkExSmpqTjBlSVQxRTBVUDNSRlczNHl1c2xUeC1neFBtTzkxMjF2ZUhyRi1ubmdlYjJfeGtJZlJ5N0NIYjY2dHE3ZlNqYWEwUjJGN2MxMDF5ZnlTMnNKUzJDTnNLZzF2aWx5VDlrNUtaaTJYZmQxNUYycVdr?oc=5) <sub>Las Vegas Sun</sub>
- 📰 2026-12-05 [There’s a new way to get around Las Vegas: Zoox via Uber. Next stop? Los Angeles](https://news.google.com/rss/articles/CBMirwFBVV95cUxPMXVQcE5MYXR0alkxOC1RUkI5VG81RXgwVWxEeVlXcU9fRmFNMWFmWU5JZG12VWVCWFFhOWpoWE16UjF5Z21aamdzNWhSdzZxbHhyUkh0YWdWMHZBU2dGQXdSUVg0YWs1NGFhcGEzYUNRdTZpa09HcFZwR0pGbmU3S25zREtfQ29XcHV0eEVFMC11Y2hpWTJTUHZTX3E0XzdxTkRsZnVLR21HRjhIaWU0?oc=5) <sub>The Manual</sub>
- 📰 2026-12-05 [Tesla, Zoox, Waymo get clear path for robotaxi airport pickups in California after CPUC vote](https://news.google.com/rss/articles/CBMiuAFBVV95cUxOZ3ZacVkxQnAzcWxQc3NFZE9FMmozUUdHLVJEUFVfZ2pERS0weGF6a09DRGF0a1JIRnd6RmUxaDIxNnRXU2ZiaHhKT0NUUExCQ3QtYWJxbmhtY1REWTRBbGNlWXVGcDBqekhvUXJ3VXUyVXUydGU0N0tnZ2NxWkNNbUNSeUhMSXJJclcxVjBJYTRFdkpjeGEwRDZTMlUwOFdOckdBZ2RyVnJJR0tzeEVnbHZGakpqY1M0?oc=5) <sub>Teslarati</sub>
- 📰 2026-12-04 [Zoox learns from robotaxi rivals' growing pains](https://news.google.com/rss/articles/CBMidEFVX3lxTE9zMnRCd3pPalRma2daUE5CWUVBN20zdmUxY3Y0dkVBNUFVekhqWjVmVXJ6V2xHa2dZNVFZRUhkVjlYYVpwUHNmQ3hYQm8tZHBqaFh4d1Bwak00ZUpOSkhVRkJQbmFDa0ktQTFtTldoTXpyZmFX?oc=5) <sub>Axios</sub>
- 📰 2026-12-04 [Uber now offers two driverless robotaxi fleets in Las Vegas without charging riders extra](https://news.google.com/rss/articles/CBMitAFBVV95cUxQbHptSTNyQ2lYZm5PRVVMaGJIODhVeTMtdDN6ZkJySWxwN1FnbC1VZFNMSTdzZW95X25uYng0YVV3UzV2akpra1NOYVBPS05kU1l6MVM2RF9GWFlRb0FVMjV3SnNnNTV4VDd0Sjd6ZjRWRjAtcng3SURPZlJJd0toS29GRFhjVHFjd3A1d054Y3pEZjd6bVFTcTlJVWhLbmRkSkVrM0JrWVNKZUk4UldjakNoWHQ?oc=5) <sub>CryptoSlate</sub>

</details>

<details><summary><b>Motional</b> (91)</summary>

- 📰 2026-12-07 [Chung's Self-Driving Bet: Motional Hits the Gas on U.S. Robotaxi Rollout](https://news.google.com/rss/articles/CBMimgFBVV95cUxPRW5CNUpFOV9zQ0lUdXVuUXNQMk92VDRvOTRjTG5xYTRDUWRWQl84VGVXQUMzdlBNUWZCMDJoY3lEUFVkLXhYWDRkSDhwZEk2b2o0XzZ0RGxjWW9ia01qM2Q1OWhEeDU4SDc2dGZVaXlKRUoxdmZjdHFCaTJYOTI3U0xPT2Z5ekxmSHoxTXhYcVhpMnZ0cWlvZ1pn?oc=5) <sub>Seoul Economic Daily</sub>
- 📰 2026-12-06 [Motional CEO Laura Major Details AI Overhaul Behind Uber Robotaxis in Las Vegas: 5 outlets compared](https://news.google.com/rss/articles/CBMi6AFBVV95cUxPdlEySDRFR1hORG1OaF9YRkFVa1UwU3hHSV9aMlIxbzJYWl9oaTN3ZnlsQVptWkNaeHA0UFZZOExCeU1Id3U4LTNWMXNuTXhDU3A4MEN1RnVFVDRiT29Uc3BZNDIyWGd4RlJUeGdxTm1KTVhZWjFnTVpFdXh4WVdrVTFmdm1ZdEZ0Um5YX0pKN3FfVUtBT2pUWjRScmZ5V3ZPU1BsYUJ4ZHVQdjRfV0dkbkZQdUdWSmcyV2JpcVhTalYwTWpZV2NOTTJEblQ3Wk0xWHdQc3BmZ2RuQzAwd0NwY1lWQm55OE02?oc=5) <sub>NewsCord</sub>
- 📰 2026-12-06 [Major countries build robotaxi ecosystems as Korea faces calls to act](https://news.google.com/rss/articles/CBMiggFBVV95cUxQZjFiVnU1clNSN3N1dWtDZC1VUG9mcVUzbzRnZ2NrNzBPT1JId1pCOFRZdVRyb1dobzZqeEhvdFVQSnlEMXdHRkMyZzAzeW9IVVpZcTZFQmdhWklPeU9IRERvbkNlM0RiNnNjaW96TlViOEpwSk91LU1MS1I5NUJXanVB0gGWAUFVX3lxTFBobTA1VlNma3VPWWM1RDhONVBfN3hqWDZWUmttMy03RGI0SUVzWVAwUjJvZVdlQmpmbFpGSFdKWHF3TGJGVzQ1dDlRUTRLNFptdEtBWTg5M2JpU2kwaDZITEFiRTIzcE9SVEl6S1Y4V21NejdwNnFDSVVRNDFzMXJSNzEyNzJqbXlMRnpSd1RPR2U1aGxEdw?oc=5) <sub>Chosunbiz</sub>
- 📰 2026-12-06 [Automotive industry: "Robo-taxi adoption requires expanded participation of the domestic industrial ecosystem"](https://news.google.com/rss/articles/CBMicEFVX3lxTE83b1N0T0RfYmdHTkV1Tl9GaGJ2dFljWWotWVVucWFvTXNneFAzc3UyTnhNQi1fbS1QWFZRNlVtRVF2MnZrTlFjQ1czQ2tHMDlFUmlseUtrREJNamEybkEtTnBYNzdaM1VWdmsyN2VOb2I?oc=5) <sub>머니투데이</sub>
- 📰 2026-12-06 [Motional launches driverless robotaxi service in Las Vegas](https://news.google.com/rss/articles/CBMiqAFBVV95cUxNSmYwbDd4ZVU3d0ZGRTQ5VWZpb2RHNkpmeF9wTkx1Z1pfUFpwOXVTN3BxaDNfWUhMUEVUUjNRQUEydGNXVmdfb096ZFFYVnRWVW1MaWJNcDV4WVFad1l1eFQwclFadTRtb09UVVFONzVqVWoxSFFQbkNmSzVhQTVlYktsUG1iZEo1VFBxcTZWSUJwX2lOOVA0STB1UjVOakswWjJMd0pLa2k?oc=5) <sub>TechTimes Vietnam</sub>

</details>

<details><summary><b>comma.ai</b> (10)</summary>

- 📝 2026-12-05 [balltoss](https://blog.comma.ai/balltoss/) <sub>official blog</sub>
- 📰 2026-12-05 [George Hotz Says AI Is Now Smarter Than Him](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBIWDdodWhjT3RpejRkOGFEWHdEb1ZDa3JKSk1HLTN0WjNxOVJzeFhLRl9Wb0Y2Z09OU1lLZ0tJSEFuSF9tUXZWcEJhQ2hjbGtobjB5d2xuZnZyWlp0NUVnUGtBdkFFS3Vx?oc=5) <sub>ShiftDelete.Net</sub>
- 📰 2026-12-02 [Teen Hacker Who Cracked iPhone at 17 Changes Tune: AI Has Surpassed Me, Liang Wenfeng Is the Hero of This Era](https://news.google.com/rss/articles/CBMidkFVX3lxTFB5aDBPbnNqMjgwSGxsWnRLM0NZR2Z5RGpXcnpidlk3c0F4YmZEd1hsckpKUkN2LWtGLUtMdmNNcXQ0MFhESDhpUXBpaFZ0OURTQkV5M25MaEpYQTZNTFpLWVdJXzRwamdjX3ZzcGU1RW81eEh5WEE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-01 [George Hotz Says AI Now Beats Him at Code and His Plateau Call Was Wrong](https://news.google.com/rss/articles/CBMiogFBVV95cUxQdmZZU25fRUNCdUFFeUtmaWFaVF80TGtmc1dPYzNZOFBkV1BJRTRFY1J5NFJKQTdNbTRySmFOM2owVDJrQ0dvTTlfUmljYVk3SnczODVkVUFKNFJCcEJYYUZ4bVloeFVMTlNtbjNpdmptM1ZMYnJ0WGZ5YXJodi1EMHJUNm9BUDE3ZWZkbGttRmhteXJmc0RuQi1pZzYzX3drQkE?oc=5) <sub>Startup Fortune</sub>
- 📰 2026-12-01 [George Hotz: AI Models Now Surpass Human Programmers at Micro-Tasks](https://news.google.com/rss/articles/CBMimwFBVV95cUxNb0Q4Qm5nMlpLX3dsRGVQcTZrTk9wbnkyb2pCbWZ1MmdmR3czWGQtQlhLUER5cnRPcnp6ZFRqZDJlYlRRbV9ac01tckp1ZzFuMGZ4d29QRnhHRGJ1U3BFNTBpTTVDc1VqSTRmYjBnWmhkMEgxUnVQcUl5TTFQRWY5N0lCOVhyekdoLXZ5YmRaNUMyZDl0Z0dZV0k2cw?oc=5) <sub>news.lavx.hu</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
