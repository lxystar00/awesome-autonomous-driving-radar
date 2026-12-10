# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-10 · 1,376 papers tracked · 44 curated.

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
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 4 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 5](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 4 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 45 | [⭐ 589](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 12 | [⭐ 456](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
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
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 15 | [⭐ 153](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 38 | [⭐ 217](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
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
| [Vernata: Self-Supervised Learning of LiDAR Point Representations](https://arxiv.org/abs/2608.06919)<br><sub>Oliver Lemke, Alexander Liniger, Abel Gawel et al.</sub> | IROS 2026<br>2026-08 | [⭐ 24](https://github.com/rai-opensource/vernata) | LiDAR serves as a primary sensing modality for robots operating in outdoor environments |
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

<details><summary><b>Waymo</b> (226)</summary>

- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-10 [PODCAST: Waymo and Uber are heading for same robotaxi lane](https://news.google.com/rss/articles/CBMinAFBVV95cUxQM2FHaWhJY2hqWi11REUtbXlTSThNNEVYTzVjZmItUDlNSEZoMnM1LU55ak0ySG1aU19FMVRiUXNza0wwT2kyaDltRzNlaGFhQkhDclpCZUFLQkxBYVliYkhHc2oycnBIaGxmX1FlZlpzSGZhRjJlWE5JemlEVktJLXRnQWFlMng1V1ZJdnExem9Db1RqQjZVaUJQTTI?oc=5) <sub>Reuters</sub>
- 📰 2026-12-10 [Tesla and Waymo Have “Almost Free” Capital Next to GM, Says GM’s CFO. Robotaxis Belong to Them](https://news.google.com/rss/articles/CBMirwFBVV95cUxORTViNnBjUjVMRTVmOW1jNGJoZmVhSzl4em51VERheGZFS1NQSFM1MGpEME5wZENYSTdnNGdoZHFvQXNoV3BrT3B6YW82dXNGTldPZUlXYnZfUDZ6Q0wyQ29HcVNUaC10ak53R1RTNmtWTlhhMGRpRFJwVngzWmVQaE9BU0RGS0M0bS03VTBodkxaQjlUN3hBeF9SUWtGMmpVd241ODJrYzhnM3ZKd0NZ?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-10 [Tesla's Cybercabs hit the road starting Thursday, creating competition for Waymo driverless rides](https://news.google.com/rss/articles/CBMizAFBVV95cUxQSjRiT3Mzd3BxUHQxVW5Sd3B2NGRhYVRoUEtKc0RleU1kSi1kZFU1cUpvV3ppaWFjS3ZIellfQWIwY3VwUnVZWDIyaGxibjFQU21PV0NtZVNaRjJoaUNydmVCTjg1N28xcGoyTWpyQVFJRzZjRFJQN01rUHdYYk1IODBDeTdQbDN0YzhWdjdBT3hrbmFHNEtBd0w2ejN1dXpBRmEwUVlBeVJCRUJ3QkEzYi04RDVId1pNeVc2bjFObHduR3g4LUNEY1Y2ZVU?oc=5) <sub>CBS News</sub>

</details>

<details><summary><b>Tesla</b> (348)</summary>

- 📰 2026-12-10 [EU Votes Dec. 15 on Tesla FSD as France Backs It](https://news.google.com/rss/articles/CBMiigFBVV95cUxQUHg4MHNDNGdTVEVPTndwc2VUQlljdWlPQndoQkpSdDJTSjk2MUVLZFQtclBaUk5vMmhpakVvNVh5RVBXVmRiM3dGQVdwU2FEMVdXLWF1Nzk3d0hSQlVFM1hJT3laR01nRWF3Q1UzZUlXSHFRb1hlQ3VHeWxWYTNHMExmZDFuVEJtRmc?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-10 [Tesla Opens FSD Experience to All Its Stores in China](https://news.google.com/rss/articles/CBMikwFBVV95cUxQSDc3SVZrSU9PWTFESlR4bldWUF9PWlE1THNwcGp3cmZXSWl0QjdoLXV3SjFOY0hxdzZUb1JWSWtQcHNTZzFuWDgtRVBGanM1VHJkSGNmTHp4X1FCZmpzU2lTRW1yVGdGbHVSdkdLWjU2Vkc2MHNfVFFxT0d4ZEVxQklzM1RxOFZBc0FfTFpuNzVWUkk?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-10 [Tesla’s Flawed FSD Referral Program](https://news.google.com/rss/articles/CBMifEFVX3lxTE9ZaDZiV3cwMUFrM2tQSjllT1dQNGhWcmhWblhvXzVQMl83UUFRNVMtWERGdG5qWWFyYjg1VUhOdlptSmtaZlo4UkJoLXN6dGdQTzV6SjNKbXVnSlRob1FSWW8xd3lVYmtvNl9qbGE5QXhETHJxYUZacldPMC0?oc=5) <sub>CleanTechnica</sub>
- 📰 2026-12-10 [Tesla launches Cybercab rides in Miami, its third city for the driverless two-seaters](https://news.google.com/rss/articles/CBMiswFBVV95cUxOZDF5dEtpT1FEM0w2VWN0UTkwTnA2UjRMUjdtMDZHbDFhbFg5U2dGYU5CRDlZemw1QjZjd3hMU2g0Y21lcFJsOHhjU0VYNlNNUXhUWm9CcmYwUVBTb3hPYnpRLTVjeERaVzd5blFqUlBRdU1peGlvZ1dvQnlqNzMybFRDajVuSGZUNGowdm1UWHhDWmVQbUlLTmNxX0ZoTXRuU0tVN3BtOXkxZzllODM1WTV6WQ?oc=5) <sub>CBS News</sub>
- 📰 2026-12-10 [Tesla Holiday Update 2026.44.25.5 Starts Rolling Out With FSD v15](https://news.google.com/rss/articles/CBMibEFVX3lxTE5sSWlyVHJpOWM4bUlPdFhXaWJkaEI1b1VUVmVRWV9sWlF4YlhqQW0xbEpacmRpMENkOTJfV2pOQnh3UEpXZ1RDczR2Qk83MXZuWFFXbUlNX1VxU3FrRm5OUklrRFMxLVBZUnIxMA?oc=5) <sub>BASENOR</sub>

</details>

<details><summary><b>NVIDIA</b> (225)</summary>

- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 💻 2026-12-03 [NVlabs/alpamayo2-edge-robotics](https://github.com/NVlabs/alpamayo2-edge-robotics) <sub>GitHub</sub>
- 📰 2026-12-10 [NdotLight Officially Lists 3D Assets on NVIDIA SimReady Central, Expanding Physical AI Ecosystem Collaboration](https://news.google.com/rss/articles/CBMiogFBVV95cUxNaUdCaGdiNTlpaGVyekswQ2t3N25QU1E1YWg5aDBTVWJfTk9aQUdSZGpqOENlRGJJRTVydldxZ1BMV213WjlVRS10TlFRQTBJNDRFWnFuc3lqaUd6c3VhUkViODRTSkduVE1KVzBCdTVzUm1VMjU1cm5IQlJpZG85X1doVTQ3b1pFajgtNG53UTdDV25Bc0N1LXZ2YlI0VkpJZUE?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-10 [S&P 500 Today: NVIDIA-Backed Data Center Delay Rattles Markets](https://news.google.com/rss/articles/CBMipwFBVV95cUxPUGpqM0gtUG96a2t5emZQSVNkV0xEQ0I5SjJkbHlYMURBUFBYcHNtVFhXQnIyVEJualVxTF9rZUluRmhJZnM3aHpsTlpmS3RkTVlaMmo5WmhlN1RaRlJYUjNkc2RBUHZTRUxBa0d3ZjUtX3NOMGZxeTI0c2VPdUhHZGNCUHRMbGlIck9KOWk3RmcyZ0E4T1pRcmE5S1I4SWNJMUthcU9kdw?oc=5) <sub>24/7 Wall St.</sub>
- 📰 2026-12-10 [Nvidia Warns of ‘Material’ Fines Tied to One Customer and Taiwan](https://news.google.com/rss/articles/CBMiswFBVV95cUxOYnVYaGMyazlZMWFqZHVoMFVCRWRSNlhRQTNGT2cxeXp2c2w5SWV3bk05bDA4Z2l3cmk0U2lzNnU3TGl3VzJrNTRlSFBLZmo1OEY1U1pkcjVTaG04eTBCb0dVOVRsN3gyTWFFNjFhRGhtVTNFcHc4NzJRODFBUlk4SmVCNHA1aVQ1RHNhNk5nSDNtRm0zSU1PVkF3THF3akRmdnA3aE5rSkZZLUYyZ0NFNHZDTQ?oc=5) <sub>Bloomberg.com</sub>

</details>

<details><summary><b>Wayve</b> (29)</summary>

- 📰 2026-12-10 [Valeo and Wayve Partner to Deliver Production-Ready Point-to-Point Driver Assistance & Parking Software to OEMs](https://news.google.com/rss/articles/CBMi0AFBVV95cUxQM1c2OVpTREhGZVh3OTJfa09VcE1tb1Y4TWFDbi1rRmxOWFZoVjVXd2xoNDRtRlBBWjJfT19lY3U3Umt3NklBZXhYNHRkdzZhd1pIZlhFZXNwNlp3TW1KTWIzZjB5NXJCMzF3NkhEbUxRT3FIUk5DVnVqOFYxNFFvM2ZpQlZuM0N0RTQ0NmpGbmNzNTJIbmQ4eVRQVlA1eVBBd1hXM24tbVdRR3FjM2EwRDFBbURxcVV0Rzljai12bkY4RGt5d0xqSjB6Y0M2ODlq?oc=5) <sub>Valeo</sub>
- 📰 2026-12-10 [Deep tech investment surges as UK startups attract $33.2BN in VC funding in 2026](https://news.google.com/rss/articles/CBMirwFBVV95cUxNSUFzbkFKOGx1U2hwdVlZWmxlWHZ0R3FSZ1k0MEc5Uy1SbTNRdHVmcHRBRzZQcWRKQzZrZVZwblNwdjdqZzB4T1hQeVpHM3NueFJVaHNhWGdoSVozTmtSWGtzV05RWG9WUkcwUHdqcmEwZXVVdGx6MU9KalVVRnlwa0FDNWhFcEt0TjlZSzJzWDFBczRRMUV1SnJvY1ZrQ3F4LXJpcTR2cjRONUptYWhN?oc=5) <sub>Startups Magazine</sub>
- 📰 2026-12-10 [Rivian D2 revealed as driverless electric SUV, to roll out with Uber in 2028](https://news.google.com/rss/articles/CBMipAFBVV95cUxQSmZlZFo0eHBNaDZ6ZHUxMWtlZGlqNnF6MHJhUHJlQ1pRd01VV0g3QWdBdE4wM2hsQmE5NnQ0bEt5TWFPcDc5d1VaV1VaeS03c1FXMlBuWlB1VV9fbG1tMG9RbEtaTmREdmR4SE1aamFPYTA5MlRtVUlnQmxjOVhlekM5N3dNRk5wYjBhX09JTTlubTdIRmlielRtWHFVQWNXMnF1WA?oc=5) <sub>ElectricDrives</sub>
- 📰 2026-12-10 [Tesla Supercharging veterans raise $20M to power EVs, robotaxis and AI data centers](https://news.google.com/rss/articles/CBMikAFBVV95cUxOeTdqWk9ReUxWeG90bmswaGphUDFyRzVyV1lmaGRqaHBSUC16Z0hwTjZDREVfX2dfNmZTMVlZakpmZC16VWswaXdOc3E1aTRvemlxTHdMS0pQY045Wms0aHUzTFNsSjAzakVqZVBhdUUyUXFNX3VBQ29oS0twLUw0MEpzUXlWcjlUa1J0cTF1Snc?oc=5) <sub>Yahoo Finance UK</sub>
- 📰 2026-12-10 [Ex-Tesla Team Raises $20M Seed to Build Europe’s Powered Land Platform](https://news.google.com/rss/articles/CBMifkFVX3lxTE94MUNTM3ZENHVmMXlYZVBfMjB5SUNScUZiNHVjTTVCQjJUYllDVGZwOE9YSEpxRDVNUXZQVkJicEppNFB5RWNEdVc2V1J1OTJEeVY1VjB5QWdWckMxUWZtSUFCcVZRd2p4amNNMEVsMDRMYnNyY1NfTDFQWUJWZw?oc=5) <sub>Yahoo Finance UK</sub>

</details>

<details><summary><b>Momenta</b> (174)</summary>

- 📰 2026-12-10 [Momenta and Uber launch Munich AV pilot](https://news.google.com/rss/articles/CBMifkFVX3lxTE1TaF9KN0xDbmRTOVJidU9zV2paNVl6SkV2eS1zZ0JaX0xuNzdvV0E2aWVwS2cteEFSLWEwM2pncUtmT19YaXMySEZoWWMwdDdteXhnYmlwbnEzekE3emZsTXNKS3Zid0pnaDZ2VnUxYjZ3SEE0ZkJIanJaVXJCUQ?oc=5) <sub>ITS International</sub>
- 📰 2026-12-10 [Germany proposes reforms to speed deployment of autonomous vehicles](https://news.google.com/rss/articles/CBMikgFBVV95cUxPdGs5MTlPWmdRYjA4QnBwYVJNM1dFSHY3SlNpMHdnWEJVMVZ5Y2Q4ZmVRcVJwZXpIbGFYT0xTbzM1dldOSkp4aVBmTXJRMVhVRWdJWk1uME1Pc1AtSXBYM0ZLeDZzOWlGMk5VVjUzeUJwZ0xZQnBUaHFrYjUyRGNqWjVrdkdTMnFSMWw0QVQ1emJBdw?oc=5) <sub>Automotive News</sub>
- 📰 2026-12-10 [Hyundai Ioniq V Struggles in China Despite 4 Million Won Price Cut](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBfRXFHUlBLNzR1blM0UDF1SEMtMjdqQ2JJZHJXQ3FfVVdjR2xub2ZVUERwcE44S2pQb0lyYWI1QVNpbkFCemNheWcyUVphdUJKb29N?oc=5) <sub>매일경제</sub>
- 📰 2026-12-10 [“Even a 4 Million Won Price Cut Didn’t Work” ... China’s Homegrown EVs Stymie Beijing Hyundai](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBoVHRVa1BhVFlBVm9MMklhVktiZW14TlNyN0JjY1FtSzJDaDZBcnZkZ3VxdlJ3a1dhbGRNeWdOR1hMb3psQjNPVjJzUnlpVmhHb1dV?oc=5) <sub>매일경제</sub>
- 📰 2026-12-10 [向往S7 PHEV推OTA 7.0，智驾换R7世界模型](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9EdlM2cnQtd2xOam1Id0pBUUdZUnFqNG5xc3F0ZllnRnBydmFXYjVsMmhvOElnczJDVlBjQXJqSGdHaFhkelRuTzJfZFJJampTVXJFbjl6cVlsdUE?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>XPeng</b> (342)</summary>

- 📰 2026-12-10 [Designed in China, Built Abroad: The Hidden Supply Chain Behind Its EV AI Chips](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQNVdDYktaWlFZbnhZM1ZOSnBnZDRPTE1GRDB4US1IN0dFTEU1QkxHVEsxNGE3VVZYQXVmUTN1LWZBZjRWb3VTMnFVQ0FsdjU4c3k2TTlJa2pEelR1dEJ0c2VmeURnRE1LUldEa3ozaVZqOVJiZlN6SS1seDZweFVNOW9sZV9FcHlvems5SHVXOWIydHNBSFBjeHFxYWlEV3c4TjFBejdWS2pFT0ZKTWhQODZvTTBGQ1NTZFF1X2FwR3RCSkk?oc=5) <sub>EVWORLD.COM</sub>
- 📰 2026-12-10 [XPENG Establishes Hong Kong R&D Centre for Physical AI Research, Poised to Be Its Largest International R&D Centre and to Accelerate Global Strategy](https://news.google.com/rss/articles/CBMimAFBVV95cUxPMUFoY0dhckUtbVI2MU9vNkl3TEVFTm40VkpDRVoybUcxb05MWnZuMjI1ZmNKRm91bks4bG5jZDE0SnVKam5CQ2FkWDl1aHBmbjl5encteXZIdjJ5S1N1LTh5NGZzMGU3RWlwbGxNOXdLWUYwcGFHM0ktQVRWcVRvNVlWN1FLOWJhV1hxcUdIMnZ0MDJJSzNVbA?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-12-10 [Xpeng establishes Hong Kong R&D center to expand global robotics and physical AI push](https://news.google.com/rss/articles/CBMijAFBVV95cUxOLTBkbTlIV3Z5RjVIZGJIUm1vc3hwQ3BULXA0RlVvaGlFMGZnMjhNaWZ0Z2s0SUtPUkdZdHpJem1UeUhtXzNYSmRKdnN6dEE5OFR6TW1FQy1vOC1HRE9hQ2VZWUNXZWh3M1Z1RlVmc1Y3b2dyYTJSLUNsbTd4dzZOV0VUZFg4NW1wVHNBUA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-10 [XPeng officially arrives in the Philippines with a bang](https://news.google.com/rss/articles/CBMihAFBVV95cUxNb2s2VUI0RXo5b3g0V3BodG1Ndm1fX1BZejdnWVlTVkJZaUlhdDlnc1FpZml0a0xWd25vUUNCek5mS0pIOXR6U2tqNGNZbXIyV0NUdG9LV1B6RGxRaWEzcE1OZzQ2Z3hnUGF3UENfQlBXX3V2OXNmeG9DZkdBM0pBSmdxVEs?oc=5) <sub>Visor PH</sub>
- 📰 2026-12-10 [Xpeng GX hits 40,000 deliveries as flagship SUV ramps up at home and abroad](https://news.google.com/rss/articles/CBMicEFVX3lxTE9VU1VNNzByUlQzSFM1MDJlUnJ5bVY1aUZJQkRwaGtKbWZwUjA0MEROMG5mdXkyM0d4Z0lxVGFKMFNyTWI3V09qdEliUGgzZkIyQ3YtVTRIMENWSy1SWnloZ1o3NmdBalE3UVFmV3dCYXo?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Li Auto</b> (179)</summary>

- 📰 2026-12-10 [Designed in China, Built Abroad: The Hidden Supply Chain Behind Its EV AI Chips](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQNVdDYktaWlFZbnhZM1ZOSnBnZDRPTE1GRDB4US1IN0dFTEU1QkxHVEsxNGE3VVZYQXVmUTN1LWZBZjRWb3VTMnFVQ0FsdjU4c3k2TTlJa2pEelR1dEJ0c2VmeURnRE1LUldEa3ozaVZqOVJiZlN6SS1seDZweFVNOW9sZV9FcHlvems5SHVXOWIydHNBSFBjeHFxYWlEV3c4TjFBejdWS2pFT0ZKTWhQODZvTTBGQ1NTZFF1X2FwR3RCSkk?oc=5) <sub>EVWORLD.COM</sub>
- 📰 2026-12-10 [China's EV Owners Flare Up Over New Driver Assistance Charges](https://news.google.com/rss/articles/CBMikwFBVV95cUxNUmhVNEdER2thN3ZURzVZZmhJNkdzNXZhS0oyX3hrbWlrbmZkNWhzbDZJaXFxMXhuN0ZPOHNJMS1TUTJZWUJtWDVuTnd1OFBSRzF2YUdxRG51QmxoTy1SQ3FHWTBRV1VQaVJhbVJZUTBDTV9XNllLMzNhdnlhNWxWTWJzajUzeFBvYUJkNGZvOUxwUzA?oc=5) <sub>China Academy</sub>
- 📰 2026-12-10 [理想汽车五项销量第一，理想MEGA和理想i6都上榜](https://news.google.com/rss/articles/CBMia0FVX3lxTE14QWRwdV9pN3BOMElLT1VFMlU5S1pMR2JlZ09lWG9CLUJJZGtjbTdLT3RKbEdQUUxCNDJIVTRSV0M1Q1gxZzR2SEstc19ZeWxQRE9CNjcyYmVndHdHS3ZzTnk1Y2FSaF9mQU1r?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-10 [特斯拉智驾买断6.4万，蔚来月付380元，理想不收费](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1PRmtneldoVEhJUVhBR1k2NjVhc0gtWVQ4aUp4WTlUOXU0NXhET1ZHUnhMcjZJcHFVY1ZBeUc3V3lBLTlsbkp6RmFmQkNLbkVCeUp5QUVGd3hxb1U?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-10 [多家车企开收智驾费，特斯拉买断6.4万理想不收费](https://news.google.com/rss/articles/CBMiW0FVX3lxTE00Z3FLNGo3ZHF1b2sxbWRyZEdfVHJtSV85UmVUQUZ6WUxWUzdPcmM4Y1c4SDlvWDJLWlB2bmhuZkFJVXdmaVVBSWdYcjNGLURMRnA3WnlVcEJ3QU0?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>NIO</b> (250)</summary>

- 📰 2026-12-10 [Designed in China, Built Abroad: The Hidden Supply Chain Behind Its EV AI Chips](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQNVdDYktaWlFZbnhZM1ZOSnBnZDRPTE1GRDB4US1IN0dFTEU1QkxHVEsxNGE3VVZYQXVmUTN1LWZBZjRWb3VTMnFVQ0FsdjU4c3k2TTlJa2pEelR1dEJ0c2VmeURnRE1LUldEa3ozaVZqOVJiZlN6SS1seDZweFVNOW9sZV9FcHlvems5SHVXOWIydHNBSFBjeHFxYWlEV3c4TjFBejdWS2pFT0ZKTWhQODZvTTBGQ1NTZFF1X2FwR3RCSkk?oc=5) <sub>EVWORLD.COM</sub>
- 📰 2026-12-10 [Nio Firefly president says early China pivot saved brand, targets over 80,000 sales in 2027](https://news.google.com/rss/articles/CBMijAFBVV95cUxNNVIzdjRiX2tmUXJFR3hvZHI4VjZSaHVoSEtaakttc0ZpYUJXbGlyNmhyX3lQYlMwQXJMZk5qUk93MGktRzZ0aDRuM0RHVk11SDVJN0lzbExsby1OXy1LT1dtZGh1RUZrc1piM3AydzJ1cHgtWS12b3Mxd2JIcEVyaW82Q24zSjRqaE5RSA?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-10 [China's EV Owners Flare Up Over New Driver Assistance Charges](https://news.google.com/rss/articles/CBMikwFBVV95cUxNUmhVNEdER2thN3ZURzVZZmhJNkdzNXZhS0oyX3hrbWlrbmZkNWhzbDZJaXFxMXhuN0ZPOHNJMS1TUTJZWUJtWDVuTnd1OFBSRzF2YUdxRG51QmxoTy1SQ3FHWTBRV1VQaVJhbVJZUTBDTV9XNllLMzNhdnlhNWxWTWJzajUzeFBvYUJkNGZvOUxwUzA?oc=5) <sub>China Academy</sub>
- 📰 2026-12-10 [Nio reaches 10,000 power stations in China, including 4,346 swap sites](https://news.google.com/rss/articles/CBMikAFBVV95cUxQMno5Z1dKN0ZfMUsyd2lSTDhNakpxcXNpUEMzZEItOFRfTGdaYTllR0FuZnByaC1ETWpsQUlUNW9TbnNvSlJwc1NORUR2c1lYTExNN05OekN0ejFHbW5OWnB0LTVtSWpxTThYUFBtNktSNGZ5TWlsZ2pyY293OHZSVDJDOGlrU3A1VUpOanlwcjQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-10 [Xpeng establishes Hong Kong R&D center to expand global robotics and physical AI push](https://news.google.com/rss/articles/CBMijAFBVV95cUxOLTBkbTlIV3Z5RjVIZGJIUm1vc3hwQ3BULXA0RlVvaGlFMGZnMjhNaWZ0Z2s0SUtPUkdZdHpJem1UeUhtXzNYSmRKdnN6dEE5OFR6TW1FQy1vOC1HRE9hQ2VZWUNXZWh3M1Z1RlVmc1Y3b2dyYTJSLUNsbTd4dzZOV0VUZFg4NW1wVHNBUA?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (347)</summary>

- 📰 2026-12-10 [Huawei's Xingchi Pushes Into China's 100,000-Yuan Segment as Deepal's 480,000-Unit Annual Target Slips Out of Reach](https://news.google.com/rss/articles/CBMidkFVX3lxTE5yNjQ0LVBPeDVyTXBwTzdhNmdrLXBaMFVtNUo1NDlxV3dSWjRYN19NY0tBZGx5cDJ4Z2dELXJ2RW53akRFalEwWjN0bUU5SHFsQzZuelc2OEZzUm1iU3c0T0tPY0tQMFhLdHk5UURLLUlGano3dkE?oc=5) <sub>finance.biggo.com</sub>
- 📰 2026-12-10 [Stellantis unveils new Maserati strategy, taps Huawei-backed Maextro and Chinese partners to revive brand](https://news.google.com/rss/articles/CBMilAFBVV95cUxQTmFCNnhjRFNGYzczRnRSRkJ0NDhFc1FaTGxCU3hRV0RZLXVEeTk2bUMyZS10cnJJaEhYeWJpbjgwYzUxTU02Wi1GTUoyRUtjQ1ZtMlZ4azdwZjhLanF5ZlNUeFZKbDhYc1dNeWo0alJTUUowZVk3WFJobF9ZVUpQdFduS3RaUzk0c1pxRTNHbWttTGRM?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-10 [China's EV Owners Flare Up Over New Driver Assistance Charges](https://news.google.com/rss/articles/CBMikwFBVV95cUxNUmhVNEdER2thN3ZURzVZZmhJNkdzNXZhS0oyX3hrbWlrbmZkNWhzbDZJaXFxMXhuN0ZPOHNJMS1TUTJZWUJtWDVuTnd1OFBSRzF2YUdxRG51QmxoTy1SQ3FHWTBRV1VQaVJhbVJZUTBDTV9XNllLMzNhdnlhNWxWTWJzajUzeFBvYUJkNGZvOUxwUzA?oc=5) <sub>China Academy</sub>
- 📰 2026-12-10 [Huawei Pura X Max hands-on: Bigger passport](https://news.google.com/rss/articles/CBMihgFBVV95cUxQZGs4N05yRzVfSXhBaDNORlFpTFptd3hoOWhpcFpDWUVMZDM0NEs4VTFydURlNTNkMy1NMG5fOHF3YmtlejBVSTdmcllJdnZ5dUgtWEVhWDBHc0xYYmZWNlAtWHVxSHVBcFFRaG9ibWlsQkc4cUlsMUY3N1pxdk50Yko4TkJuZw?oc=5) <sub>Can Buy or Not</sub>
- 📰 2026-12-10 [Xpeng establishes Hong Kong R&D center to expand global robotics and physical AI push](https://news.google.com/rss/articles/CBMijAFBVV95cUxOLTBkbTlIV3Z5RjVIZGJIUm1vc3hwQ3BULXA0RlVvaGlFMGZnMjhNaWZ0Z2s0SUtPUkdZdHpJem1UeUhtXzNYSmRKdnN6dEE5OFR6TW1FQy1vOC1HRE9hQ2VZWUNXZWh3M1Z1RlVmc1Y3b2dyYTJSLUNsbTd4dzZOV0VUZFg4NW1wVHNBUA?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Baidu Apollo</b> (31)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-10 [The driver's seat is about to empty in Korea, and the taxis won't be Korean](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQOTZaOXl1bUlldHQzN3JDbXd5Y0Q5WjRlYlo1dVVBQkF1ZkU0U2VmVFNSSzFZUVpPTTFMV1FSQllINWRzdUxEd1ZvT2UtMmZuSHpsUWJJd1NkWFZFbll2U2MtOUxkbHVlSnMwVlFDd2RFNGQ0ZDlwSXFBcklKWkFUMWZQNFNCdmJMOU5rck0weFljSGJsNmRsSG9GSUJPRU5FN3RhTEdjb3hwY2syLVNWTjFVTG1JZWFSZ3pJWmtvWGMyVVk?oc=5) <sub>Korea JoongAng Daily</sub>
- 📰 2026-12-10 [Citi Adds 30-Day Positive View on Baidu (BIDU.US), Says Prolonged Share Underperformance Has Priced In Existing Concerns](https://news.google.com/rss/articles/CBMihgFBVV95cUxQT2tYaW1uNVdoR1RNeE1iMFFic25Gd2dSZ3dfMUwxRDRQRllNOHpsVC1aUFFFS1hnZURGbXRCOGNjTDBGcGlYSEdFRC1MSkFPaEJ2cXgyTm9wUjJXNlBuR3UyX1N0SDgyZjYyVHQxN082RS05QkF1MENHdjBmeERzWGRGd1JFQQ?oc=5) <sub>AAstocks</sub>
- 📰 2026-12-10 [Nvidia CEO Jensen Huang Takes $1 Salary After Boardroom Crisis \| What Happened?](https://news.google.com/rss/articles/CBMi5AFBVV95cUxONFVleUhoeWVqWFVnMW1ILVJVNTBwVlZHMlk0ZWdONU15MUxPSHBxdHh1SUQ2WjNuWnZCa1lxdGo4eUNRUGN3bnZvN1Q5bk1waVlwMzJNQ2dXMEluUWVpZHdyVXB4cE56Wk5sekhlcFFYUzdWd0pHWk5nQ3h0Q1E5dEY2T2JhemZqRlNPOE5sNklraTdtNnd3N1k4YU9ZQVdBczFnV3o5U180bUFDMzF3Q09oRFFPNXZnYjYtbzNJUzZaZ3BpWkpVMERyOTFlTGQ3RGdYYlp6QzdiLTZTU3ZyTDNSUmU?oc=5) <sub>Business Today</sub>
- 📰 2026-12-10 [瞄准5000亿赛道 山东出新规给自动驾驶补上责任规则](https://news.google.com/rss/articles/CBMiTEFVX3lxTE9Pb3FkMmtQc0R6RWplYmI4aUlRWlNxb05PZWhPbnh5U0lnQ2NQeVNJc3BBZ1VDT05wMzMwWVV6ZWZoUmhNeWUtWU4wN0I?oc=5) <sub>信网</sub>

</details>

<details><summary><b>Pony.ai</b> (144)</summary>

- 📰 2026-12-10 [The driver's seat is about to empty in Korea, and the taxis won't be Korean](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQOTZaOXl1bUlldHQzN3JDbXd5Y0Q5WjRlYlo1dVVBQkF1ZkU0U2VmVFNSSzFZUVpPTTFMV1FSQllINWRzdUxEd1ZvT2UtMmZuSHpsUWJJd1NkWFZFbll2U2MtOUxkbHVlSnMwVlFDd2RFNGQ0ZDlwSXFBcklKWkFUMWZQNFNCdmJMOU5rck0weFljSGJsNmRsSG9GSUJPRU5FN3RhTEdjb3hwY2syLVNWTjFVTG1JZWFSZ3pJWmtvWGMyVVk?oc=5) <sub>Korea JoongAng Daily</sub>
- 📰 2026-12-10 [Momenta and Uber launch Munich AV pilot](https://news.google.com/rss/articles/CBMifkFVX3lxTE1TaF9KN0xDbmRTOVJidU9zV2paNVl6SkV2eS1zZ0JaX0xuNzdvV0E2aWVwS2cteEFSLWEwM2pncUtmT19YaXMySEZoWWMwdDdteXhnYmlwbnEzekE3emZsTXNKS3Zid0pnaDZ2VnUxYjZ3SEE0ZkJIanJaVXJCUQ?oc=5) <sub>ITS International</sub>
- 📰 2026-12-10 [L3和L2++差在哪？3个维度说透谁在开车+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE10MEowcGpuLUJvSldITU5FbHZNQXlXQnNhUEVGanh2STVKdlo0aGNURUw1cXdqcll2V21Yd1Z2VTFDZHgwcmFkbGFCRS1vN1k0NnRjYWdKTllESDZiV21Z?oc=5) <sub>新浪网</sub>
- 📰 2026-12-10 [前11月汽车出口1092万辆同比增49%，出海规模与均价同步抬升](https://news.google.com/rss/articles/CBMijAFBVV95cUxQVHdzc3BmN2ZmZDNCMjdIa0xwRXdBQVppWUJwQS1Obld5WEJxdVZJck1kYXg2VDJBZ1hxeW9tV1NaVjdaeUh6T1BRczlUV1R4ZGZLdzN2c0dwa180bGRpWENzMXp4YWQ4SDBFVkJLakl1bkJkWkQ0dnNNVkZsellBME96V0lldG1tWU0yUg?oc=5) <sub>Sohu</sub>
- 📰 2026-12-09 [汉阳科技Yarbo完成近2亿元融资](https://news.google.com/rss/articles/CBMiTkFVX3lxTE9ibXdFMDMtSGF2Qm1kbmxYeTNoYjdaSDF0bkRZQlVULVdGWG5ZYTNZNHdoU0l5OWwtR0ducXJxeFdLMklJUFlMdURVclJlUQ?oc=5) <sub>大河财立方</sub>

</details>

<details><summary><b>WeRide</b> (163)</summary>

- 📰 2026-12-10 [WeRide launches GENESIS 2.0 to train autonomous vehicles in controllable parallel worlds](https://news.google.com/rss/articles/CBMivgFBVV95cUxOcndYRnpGVm9QRzJUNzN2Ul9ycklWbjVtWWRCalV6aVRETU9nTm0yYnZxZVhVZDh3Y1VjQ0lFdU83QXdxb04xYTlSdG5zZHd1eDYySXlNSTR3dkszNlFIWm9xTVRJTGYxWTd2UWtXZmZZU25EekQ0YmVkNTZRbGtNcmVaMnBjYmRmSFBNS3h4UG5mU3pmVk5IbG1Gd2xIOTNjVHZrNHdyTHl1a21yVzU2MEpQVi1tOHphSTV1anR3?oc=5) <sub>TechNode</sub>
- 📰 2026-12-10 [文远知行发布升级版Robobus LQR，超2000 TOPS算力搭载L4级纯无人驾驶方案](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1iYWJhaEk5SWlHNG50M1M5OEZTdmpvdXQ0Q25aWW1aZ2pjZEp4V0gwLTRONUJiQ2IyWXFybnhMZHpUNmhUV2IxdVJNU2dGazd1clRrY1hNVVdJbUE?oc=5) <sub>网通社</sub>
- 📰 2026-12-10 [文远知行发布新一代世界模型，Robotaxi新城市上线最快仅需3 个月](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBCLXpfVWk3ZnNid0RHV09LOEFuV2lRYnQyck9OeXdRQnhsa2R6d2hlWFpyaGdGdEVMck9tRkV5WVlsa1hXSnJwRk5nTVNPVGR2eUd2MkxKYWhlbHdHS2pJbk5qekhCbWxn?oc=5) <sub>盖世汽车</sub>
- 📰 2026-12-10 [【文远知行发布 GENESIS 2.0，可为自动驾驶生成多种模拟路况](https://news.google.com/rss/articles/CBMiTEFVX3lxTE9hdnlOck1LLWhrYUJ4OGNZVkhDR0xtVHBnVFJURF94TWZKb1loQkxXYjNPajJwRDZJSlF3Tm1KQlk0VlFldm85RG5FZGE?oc=5) <sub>凤凰网科技</sub>
- 📰 2026-12-10 [文远知行4084组真实仿真行为对照，验证生成数字世界的真实性_快讯](https://news.google.com/rss/articles/CBMiXEFVX3lxTE01RUQ1dzk2YjNEWmlEZ2tISEgwYVFaUUlrQXhTa2ZKYi10VjhLUG5CWUFJUkJCaXIyeFpHbWhuMC0zeHFneUlnVGVpSlZWd0R0MzZPSGNoVEZ5a0h4?oc=5) <sub>www.anfangnews.com</sub>

</details>

<details><summary><b>Horizon Robotics</b> (114)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 📰 2026-12-10 [Horizon Robotics unveils HWM-0 world model trained largely on human video](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNckdwUzhVanNoZkl4Nk05NXRnSHM5aG9mY0RSS2FYNy1OSExwVXJfNjBoYW5XNnBKY2lRS0tiSDMtLXpJMGhGR1g5VDU2TFJLZXV0dnRsaXdDS0ZuZ1lMWEE2T0dRT2JFNF9CX3lLLVZXbEc5cDZwcnRJUTFKWF9UVTNZd2ZZQ3Y2cFhkZGhldk1LenZaNXRCZHZINUoxYmRrUjJ4YTE5SXhfQQ?oc=5) <sub>TechNode</sub>
- 📰 2026-12-10 [小鹏集团大涨超6%，官方回应图灵芯片！港股通汽车ETF汇添富(159210)指数大涨2%，地平线机器人发布首代HWM-0世界模型](https://news.google.com/rss/articles/CBMieEFVX3lxTFBpNjloYWp5ZlFtZVYwVmdTUlN2QjQtVnVSZW9jQ0E0d1RnUE5keDVDN1JfeEdRU1F2YUNVY3ViYTI2WWpKMXJNWEw3VE9CZTFJQUtaWHRUSDhaYndwUFQtSkFZNy1zdUdJRTA3Wl93azhJRllEdEp0Mg?oc=5) <sub>新浪财经</sub>
- 📰 2026-12-10 [【视频】国行FSD和地平线HSD同闯羊城，特斯拉那股猛劲还在吗？](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1lYTNpTWFfbDBKR0lldkdkdzBqSjl0a2NWdVV4Ny1pT2x4aWFyVzZBUmFnTDhQYUtuU3ZwRFdoOHlOR2VGclhWZEUtblEzTF9VUjk0ZWNfcUd0c28?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-10 [【视频】8090后你们都还好吗？说说你们的故事](https://news.google.com/rss/articles/CBMiW0FVX3lxTFB1bEtUZkIxbEhUVEpsZ2o2bGxWYU1wb1lub2o4Sjg4R00tMmxERVJMVzhEc2VlWUk4Z3RiaFQ1eUM4aUY5VEJDMWQzYXN3aWR5QUpJdnFKLW5xQ28?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (21)</summary>

- 📰 2026-12-10 [特斯拉 FSD 悄悄入华测试之后](https://news.google.com/rss/articles/CBMiYEFVX3lxTE5Nb3FWNG51QUpJX3lzRm1Ed0FkR0ZhdXVMd1N5dU55M0k2V0NIcmxlWjFXd0U0LUgwdlRYekpZTDBOY3NVaXdNSWZ5bTlzdXRUZngyV2pvNEd5Wk9NRUNoUw?oc=5) <sub>信息化观察网</sub>
- 📰 2026-12-10 [DJI大疆发布Osmo Pocket 4P增距镜，拉近远处精彩](https://news.google.com/rss/articles/CBMid0FVX3lxTFA4YTB0WjFybmZZckRUV2thLW1EVzBSbmprM3J2cGhWclZKSXJLWFNxdUhyQTBBSVVPYnFjQ2R3ZE1haUdQZnEwaFFhZEROY0JCNXFmczNJRzJSVUhrTTFmWHZKLU9KNDNNUEFyWGkwZDR4VzFqTW9B?oc=5) <sub>雷峰网</sub>
- 📰 2026-12-10 [【视频】原版原漆一手车，零出险，查博士报告双S](https://news.google.com/rss/articles/CBMia0FVX3lxTE41SDR2ZkxyQ1hpSUpNWlFPWC1NMDkza1Y3V1JzYXlqS3hvNlpBRkx4OFZGZ04xYmRtakkyWHJoa3IteVctYUhBWDVUQ2hnVllKZ2dLSnZJMWNFT1dadEJfbm5SMjVyMGRldEYw?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-08 [【视频】一文看懂ID.ERA 8X四款配置差异](https://news.google.com/rss/articles/CBMia0FVX3lxTFBQTkRqWERia2lkSERvelU4XzkwclZwdE14UTdTeERlSlFwVjVkRU1HMkZibzNBZWJ5X0tITndDV2tJRHVndHY0VnVSTnQ3WWR2Z1V6eHNYLUc3RlQwSkdkZkY3YmFrOXItZENz?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-08 [【视频】10万级纯电SUV，安全配置竟比肩豪车？](https://news.google.com/rss/articles/CBMia0FVX3lxTFBmb3BnNzlHYzB2R0lickU1MGlqMXRpNjZyRDJQMS1Ocng5MHRiOUY0eHlZcmZSbGtiUFRSYUlyZko5cHhXSVAzRHpyOTZEemhDal9aNmxPMzVoSUMtRkx1T3Q5OFprQUVNMGNR?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Mobileye</b> (17)</summary>

- 📰 2026-12-10 [Ziv Aviram Net Worth: $1.4 billion (December 2026)](https://news.google.com/rss/articles/CBMiXEFVX3lxTE5NUjIzdjFKVFJib0RrMWJSSmlmMVBBMVppVmVWcjdTcGVsLXJyVVNqNHV1aENoa1FhOExqLTBPM09PbjBKLXk5NGo0ZWhUVXY3SUVJU3JDdmFfdEll?oc=5) <sub>CEOWORLD magazine</sub>
- 📰 2026-12-09 [Mobileye’s higher-value driver-assistance syste...](https://news.google.com/rss/articles/CBMifEFVX3lxTE4wTFg0MlRMNXBPYUJ1T2U0czZTV0V1LURoYl9IMk41Ql9wcXlvdHQ0d1ZpdDFmcEFPOHZHZmVkTlNQcTIzOFpjR0ctNGoxcHhnbnhoLTFiS2VJNnJyYU1SYnh0eTJwcW9JTWh6cUYzN2lWaE1lQ3h3VW84Ujg?oc=5) <sub>Pluang</sub>
- 📰 2026-12-07 [Musk Says Tesla’s Hardest FSD Training Job Is Finding “Anything That It Does That’s Wrong”](https://news.google.com/rss/articles/CBMisgFBVV95cUxPQml0YmR4eUlzSUttVl94WkRPM0pkLVhNTjZWRDk4WlVQck42bXlNLXM0LVIwaXFaV3pJaFZpbTM5M3p0UERLWFVFbXNUY2p6WFFwWVVtREluQU1tZFBncmlPSlowcC1wY0M5UDI1ajJ3YW9jWTI0WFczT0lWME5hQ3BpWm1JaFlnRmpUV1p0VTd6UUNjT2VaN2tCVnpVNmxaZV9LQ1NKcEthdnp4ZHMteTRR?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-06 [Enabling Drones to Navigate and Land Safely Without GPS](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNS2R6WjFNLVNEYi1tNzkzUHdxV1plbC1VMWxHN1VOTFMxTU9YZmQzZ0MwNV80UlFHRlZaai1DZUZic0FIY1BIQzNNLTNmb1pyTEQ3WDV2Mko2YnBYVXE5VnZ5MnFodmpNR3hDeDdFRF9odVotRnlZSGFNcVprXzdGMWZkZ0dldHI3bnVCM0NweDZFMnRETjdCdl9jLXpoTnhXSE1lOXlzMVQxN3JYZU55S3dEUG92alB6cGk5dGswaEpBUERFRzh3bHZOM2hvZTEtMWxVYkxGMFhWVkpWOENIZVdKVkpwQWh6eFhxVWgyeDRnQQ?oc=5) <sub>Haaretz</sub>
- 📰 2026-12-06 [Musk Says EU-Wide and China FSD Approval Could Come “This Month.” That’s a New Front Against BYD](https://news.google.com/rss/articles/CBMiugFBVV95cUxPVHBhUlRKSTRYMDdneklnRlhrREZLWW55NU1pVzF6aFdhX21PUEo3ZXZpRjFDWnNDOWpFdGt2NlNGLTg4bE90Ri1CcEVDYjdvbWppZ3g4THlBMkNaSjc2dTBEckx1TVBTSVJWdU8xb3Z4aHdIYndSQk04OWItZ3hCY01ST3FiVFV6ZEZfYlBudEthUVJvRm10dnFOeGppb3B1N1hPNVB3MGpCTFk0Q1Q2eVJkcU83OFB5Smc?oc=5) <sub>TIKR.com</sub>

</details>

<details><summary><b>Aurora</b> (31)</summary>

- 📰 2026-12-09 [Pomerantz is investigating possible securities fraud at Aurora after the company cut 2026 revenue guidance by 40%.](https://news.google.com/rss/articles/CBMikAFBVV95cUxOT3NXb2JwcE5mOFNxT3JuTG5ISnB2Tng1dEQyWVhrVDRaUXNnR2hVeFMybjByZ1dfMTJFUHNoWFJZVlNfX1ZGajNLTWFaMXFkWjRUV2FlZmJyVFJXQnprbjc2ZDhfcGxPUTczNTVIYjdYX3J3YzNQamxOSWhYdkFxWVViSmNGY0xsVFNOWDNJMV8?oc=5) <sub>Pluang</sub>
- 📰 2026-12-09 [A law firm is investigating whether Aurora misled investors about delays in driverless-truck production.](https://news.google.com/rss/articles/CBMilwFBVV95cUxNZEl6TXpFSnBoSF9vX2Q3X3VtS3FuMmxrVW85ZEtkYWwzRXdZQXBhdGVmWkxDTjNYdXJCSEpWQnBaSWQ5MDFLUjdObUdHXzgzTFo4c3dwWGF4RW5IdVdOekJpVGdYX0MzanJkMnh6YVJ1T05oSlFhalNfR1pJNEY3VDBZdUhTZDZLVHpaQUd2N213X3RIdTJR?oc=5) <sub>Pluang</sub>
- 📰 2026-12-09 [AUR Investigation Reminder: Aurora Investors Notified of](https://news.google.com/rss/articles/CBMipwJBVV95cUxPUERzUEJpX00zWHg3b1MteW5pSEgxeURObEx3MDhmLWk0QWpNYTF2MUNRYnVoUVAyUXo3VDhTaFR4M0RwR2N3eU9pZjFvY0NFUUp5QzRKbnNkYUJVYjVUUGJTRklPamdEdFNZWGxIbmlWbGVTS0hPSVR5VVlhay1LeHVGSzFGRnNXU3ByZUZtSWw3eUg3SGhXVllaVTVab3I1S2wtMDZaZ3FyLU5KeklsWHRYQjlIZXJYMm8yWFpkSjFoTEZfQnJ2dV9EV3M3ZnliSGR2YU1MU3oxZlRrUDJFeDlUN2hFMWNuSTVmU0FGOC1BLWFOMXFSbkJDMkRqSTJtQzVjR0k5RGkwclJ5aU94cWNGUmhadmZkQlhFRER1MXZsOVRyb2ZF?oc=5) <sub>GlobeNewswire</sub>
- 📰 2026-12-09 [San Francisco self-driving truck startup is heading to California roads for testing](https://news.google.com/rss/articles/CBMinAFBVV95cUxQT1l2djhyYWFKWTRiblZpTTJ6VmtnTjVEc1NqZDUzbk5XRS11cEI2QndMLVVHZkpRRmtzSjZPTTF3Q21TX29IVlhjVjhrZC0xUk53ZUNvS0ZTdEV4WE9uVmlWWXU5bEdxSlAxUWtYYi1QaW8wSWNHelpKS0g0UlZfODdXdVNOYmg0Q05QQkJ2eElSX2hiT01LVEM1Mm4?oc=5) <sub>The Business Journals</sub>
- 📰 2026-12-09 [Samsara expands platform to manage autonomous trucks](https://news.google.com/rss/articles/CBMikgFBVV95cUxQRXBZSEkxdFlneFQyWFpTTGN5R2s4MXcxRW1mWHUxYnFxSXdVVEdvNjZtNHFucVNnUTg0MnlSRXFXQmZVWFpVbkxYWXRybEVPM0JFUHgxWUhzMzVRcC1qamxYYzN4Y2s3UWxKY0ZuX3NacUFMZjJ1TnpxTW1VZ0ZPSkU1aDRmaXVTWkNRVVVFUGI5Zw?oc=5) <sub>Truck News</sub>

</details>

<details><summary><b>Zoox</b> (76)</summary>

- 📰 2026-12-09 [US DOT Names Five Finalists in $1 Million Transport Robotics Challenge](https://news.google.com/rss/articles/CBMipgFBVV95cUxQcFh1VlIwUDlGTDRlX21nQ2d2dTdyTXBQa3NwdVpGbFZtNG1FcEdZSHl1V2VMS21WNkJJeVdRa1I2NXdKVzZETWFUdnEtMi13ZWxnOXA3UW5pc09ReXA3STdUWnpFUWtwWlJaR1kteHZSbTBfcDFUckpTci14M1NjenRpSUZlLUdEZW9SQUtWdXFXYWR3UVY5YXNzanFtLUFsQm4tTk1R?oc=5) <sub>Future Transport-News</sub>
- 📰 2026-12-09 [Waymo Apologizes After Over 20 Robotaxis Line Up on Miami Street, Block Driveways](https://news.google.com/rss/articles/CBMitwFBVV95cUxQcUN4T0wyMnRpb0FxWjlqQVg0c0xObmpNcVg5czBaOUhrSTlnWW92bU1zN3JYVFlsMUtqRU9aejB5TWZIZlNsNzVPZFhKSDhSNEt0T0pkWnZqeXExTmVreHZvU29yOEp0Z2FTcDBQQ0xtWVJsRXQySDZvdjRJWUpMM1VwNWFFRHRKSTVRVFdpOUp0UkFhTC1pU3BFVHV5SEVXUkhwcTZ1OGpxbGpMYjMxNFpoa3hSNmc?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-09 [CES 2027 Automotive Guide: Automakers, Keynotes, Booths](https://news.google.com/rss/articles/CBMiZEFVX3lxTFBkdElzZ1BFMGdZbndQVk0tUGc3S2szeXVZYklKQldUeWtLSUZFWTd1WDI0X1BGZHBsSkdZendFZVhmNE1TN0hyY05pNXdFZ3EzY19KQUM5ZGlkYWhiMHI1RDRYV1o?oc=5) <sub>The Weekly Driver</sub>
- 📰 2026-12-09 [Partnership with TRIWO: Opel to Continue Use of Dudenhofen Test Centre for Vehicle Development and Validation](https://news.google.com/rss/articles/CBMi2gFBVV95cUxPNzlxMjUzVTViaGUzMDBvMmswMGpmZjJMWmJneHc5ZXMtREd1VmJxS2tMV2l2MVJ5SlJiTXk0U3YxUzNjWHJTOVdQRG8zV2N1Y2czZnVYbi1UWUE4WnNXekxmWVQxZDdrakFpRnNvR3ZsMms4Y1lBdVh1Q2lGMmduRVk3Nkt2eVlUN294WGZHZEdyTWZVQXExV3lnQU95Yl9WN1YtTFg5T1dIYURtdC1mbmJ0dDNUeUR5YndNNHRKdklnd1lsQnNzaEhxNXp5WG5YWlNUZTZRZDNPQQ?oc=5) <sub>Future Transport-News</sub>
- 📰 2026-12-09 [Rivian unveils the D2 robotaxi for Uber and a hands-free driving system for owners](https://news.google.com/rss/articles/CBMiwgFBVV95cUxPMS1BeTQ4TmhLQXBjSnpKMnBjdTlpM3Nsak9ZVzJhLWRKYl9CcGpaRU5JZFdpMkx0OXpabncwTG9GM1V4dVFmRVpaWC1IVjY1SnBlbVZaRTA1aFA4UmJIMTdfVEJGQUhKWVdZNGJkVmFQR1NYbjZaZWs1RGl3cVZhTzhJZ2lKQzk5T2JoZ2JDVlRWdVNLZ0toVEJEenNIek9CTlFRb3M3TE50cVVZODZzQlVaTXN6aDlTeDd4OXBKMjRxUQ?oc=5) <sub>Business Upturn</sub>

</details>

<details><summary><b>Motional</b> (101)</summary>

- 📰 2026-12-10 [Motional launches fully driverless Uber rides in Las Vegas](https://news.google.com/rss/articles/CBMipAFBVV95cUxNVWI2eDJFTUtTWDdRZXZLVVo5VWI4R002OEtHdUh1NncyNXFJMWk5QVNTZEQ2eXVZWFF1WnZ1UkNYMjNXclYwU29Dbm1vRmdmbV8zaVBSX2FUektBUU51NElic2ZGUUdibUtFMTlnNEVKOUxCYm9ENFZnN3h6bUpyQklDTG5BQ2dQYThKZU93MDRHMWVIaXhLcnVOOUtOcGxHNVNmbA?oc=5) <sub>Driven Car Guide</sub>
- 📰 2026-12-10 [“Autonomous Driving Is Going to Be Its Downfall”: Uber Is Down 13% in a Month. Is the Selling Overdone?](https://news.google.com/rss/articles/CBMi9wFBVV95cUxPOGNmck1CS2dDNnRlWlc4NDVnTGRhNHAza0lZOFgxZjR0QzBIU3RnWU4wM05PSVl0TWRrQm91bWYzMlRldmpIbmxOcHhXLXRRbl90T2N3eGdSeUtTRmYtajMtMWhrQkZkNDFhNTZmVmpkOE1tRHl6TlJMaWp6emlxNVRtVjB1R2dFM0szRFRKUDVNTHRuS0VuTUVsZTdKUllIRVJFdTB0Q294dHV0cHBCdTJkUEVWNFdORzU3Rlg0TmFRMUNLOHl2RkVOaFVKcHkyQW95Y3BoX2Z4djE2eFFsZ2k4cUNOelQxemMzcU9PbVA5bnF5bnJz?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-10 [Uber Adds Native EV Charging and Discounts to Driver App in US and France](https://news.google.com/rss/articles/CBMipwFBVV95cUxPNGVTTXg3Q1MwUDBPeXJ3bWxQMUFlY3BLUEJlUzBZSHdEdllhOHRtZkxZYmlzSk9IbGh3Q1BxSGZweG1uNzdzNU9UY0FHUWNhUl8xdlRBTmNlaDA4VnZuVXJxUjVqMzE0THB2X3IxWlRNZTQ2R3JUbUs5M05fYW5MNmIxc2pfc2JXb1pMWnE4RG1EQUJKSzliSWNxR0ctTnpGMTIwWUx1VQ?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-10 [The driver's seat is about to empty in Korea, and the taxis won't be Korean](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQOTZaOXl1bUlldHQzN3JDbXd5Y0Q5WjRlYlo1dVVBQkF1ZkU0U2VmVFNSSzFZUVpPTTFMV1FSQllINWRzdUxEd1ZvT2UtMmZuSHpsUWJJd1NkWFZFbll2U2MtOUxkbHVlSnMwVlFDd2RFNGQ0ZDlwSXFBcklKWkFUMWZQNFNCdmJMOU5rck0weFljSGJsNmRsSG9GSUJPRU5FN3RhTEdjb3hwY2syLVNWTjFVTG1JZWFSZ3pJWmtvWGMyVVk?oc=5) <sub>Korea JoongAng Daily</sub>
- 📰 2026-12-09 [Motional’s Las Vegas launch marks key commercial test – GlobalData](https://news.google.com/rss/articles/CBMimwFBVV95cUxOLXNKdlZic2hxYjZkQzAzZnFnNnhZSjVkMW1UMkhucDNlaDlod2pvWjM1djVaNGVyc1ZFSGpxTWo4ZkN3NEp3NWdLU3NuV0ZBbFp4YUU1TjlhQ0YyR2pEZXB0NnNjSXhCellaV0xEaFhqVVE1Y19yNHU0NUFyY2VVZTl6eUI1WEhrdUNoRjVGSWNVOF9CWEVrbTFaSQ?oc=5) <sub>Just Auto</sub>

</details>

<details><summary><b>comma.ai</b> (10)</summary>

- 📝 2026-12-05 [balltoss](https://blog.comma.ai/balltoss/) <sub>official blog</sub>
- 📰 2026-12-10 [South Korean Researchers Develop CoMMa AI Model to Mimic Multidisciplinary Cancer Care](https://news.google.com/rss/articles/CBMigAFBVV95cUxQVF9GY25xMUR0T19pQ1I4SnFESDliYlNWc2NtNkxQVmdwT1JYYnU1LU54ZUxzVEVMbEpCd2NoTlBnSUFVMzJSai14aGRuMXZUbWxCYUdMdGxUbmdhX2VFalF0RHlIVlFVS05EbURuZFZqVy1QQ0VIN0Z4NDlBeDZNLQ?oc=5) <sub>스포츠조선</sub>
- 📰 2026-12-05 [George Hotz Says AI Is Now Smarter Than Him](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBIWDdodWhjT3RpejRkOGFEWHdEb1ZDa3JKSk1HLTN0WjNxOVJzeFhLRl9Wb0Y2Z09OU1lLZ0tJSEFuSF9tUXZWcEJhQ2hjbGtobjB5d2xuZnZyWlp0NUVnUGtBdkFFS3Vx?oc=5) <sub>ShiftDelete.Net</sub>
- 📰 2026-12-02 [Teen Hacker Who Cracked iPhone at 17 Changes Tune: AI Has Surpassed Me, Liang Wenfeng Is the Hero of This Era](https://news.google.com/rss/articles/CBMidkFVX3lxTFB5aDBPbnNqMjgwSGxsWnRLM0NZR2Z5RGpXcnpidlk3c0F4YmZEd1hsckpKUkN2LWtGLUtMdmNNcXQ0MFhESDhpUXBpaFZ0OURTQkV5M25MaEpYQTZNTFpLWVdJXzRwamdjX3ZzcGU1RW81eEh5WEE?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-12-01 [George Hotz Says AI Now Beats Him at Code and His Plateau Call Was Wrong](https://news.google.com/rss/articles/CBMiogFBVV95cUxQdmZZU25fRUNCdUFFeUtmaWFaVF80TGtmc1dPYzNZOFBkV1BJRTRFY1J5NFJKQTdNbTRySmFOM2owVDJrQ0dvTTlfUmljYVk3SnczODVkVUFKNFJCcEJYYUZ4bVloeFVMTlNtbjNpdmptM1ZMYnJ0WGZ5YXJodi1EMHJUNm9BUDE3ZWZkbGttRmhteXJmc0RuQi1pZzYzX3drQkE?oc=5) <sub>Startup Fortune</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
