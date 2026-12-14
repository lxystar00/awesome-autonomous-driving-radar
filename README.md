# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-12-14 · 1,365 papers tracked · 46 curated.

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

<details><summary><b>Waymo</b> (234)</summary>

- 📝 2026-12-10 [Over 220 Million Miles Later: New Swiss Re Study Shows Waymo’s Safety Advantage Sharpened at Commercial Scale](https://waymo.com/blog/2026/12/swissre220milestudy/) <sub>official blog</sub>
- 📝 2026-12-01 [2026 Ride Rewind: Look back on your year with Waymo](https://waymo.com/blog/2026/12/ride-rewind-2026/) <sub>official blog</sub>
- 📰 2026-12-14 [Waymo robotaxis had 95% fewer injury liability claims per mile, study finds](https://news.google.com/rss/articles/CBMivwFBVV95cUxNU0JyVTVuQXl3TmIzd3ZMelY3OGZlMkJYMDRtS0NMRlIyRWQzeVVQMTN2S0ZHbGtSVmhHclVnRFlqaDZkQjVtdGowM1Z2M09ONGp3MVZseU44U2plZ2hCSVpJcVFoTXBuUFZYdTBPUUVlUEFQbUllelhyaWV2TnhaWEtlMW14Q0VISGttX0JqWGpKUzBWMFJPMV9mVE00S0NISjNJUHdkc0JZYndaUTNGOE9Jejc5NkdJVzR2LUUzaw?oc=5) <sub>ConsumerAffairs</sub>
- 📰 2026-12-14 [Why are Waymos driving around empty? Nearly half their California miles in September had no passenger](https://news.google.com/rss/articles/CBMitwFBVV95cUxNa0tLdEczRk9YSkRIa2l2TEUxc0Nla2NZM1NvTnNaOWNwOWllNWZCOWUtaEhfZzBOaUZpR2QyOWMzQi1YQXFTaWNCWFB2MmZOQjRzcVM3MkEwM05ILXNpTmpKRWhHMU1sMjJSZzQxSmhkLWZnM2VYM3B5eU9iYXUzNWtvTWhlRndJckJqY3ZqZldTdU5QbzhUd1llSi1JWmtib080aWpOWVA0MzZCVjJ6M2RvdGJYNEE?oc=5) <sub>Nacionale</sub>
- 📰 2026-12-14 [Urban Reads: Waymo Robotaxis Rack Up Miles With No One on Board](https://news.google.com/rss/articles/CBMiowFBVV95cUxOWlZnZDFva3lfMXQ2NTZneFFiWkliTkoyZURBUk9MdTVXYXctYldmcWl0OTFOZkNPYUNlS0NMRF9yTDI3RUdiRndpOW1kWGVpcmhfd0hCc0V3dGtmV0drUHdnQ0Q4bVlHRjJDODFNOWgtRHVvUExUZnNTYWRDY1VqU0ZMWUtWbkpMNThLQWVRYjU1WXF4S3YxUFN4T0RtYVFqYS1N?oc=5) <sub>Urban Milwaukee</sub>

</details>

<details><summary><b>Tesla</b> (357)</summary>

- 📰 2026-12-14 [First Ride: Rivian Autonomy+ Point to Point Is Here to Take on Tesla FSD](https://news.google.com/rss/articles/CBMingFBVV95cUxQdy02WjhoLXdpbFhiT0N1RDlQZ0RMek51SnpmVE9TZmRXcnFsMHJxTHhuaXB1TnNqS3NadlV1X1AtNllnWGxpd1lXOHhzbnMwR3RzSDg3UzFhcVJnVzZIYnlwdU14d0lXUVVBVXAzNFhWMnBwT2U2eVozMDcyb19nSTZXaDdlV3ZxNmxqbk5tbjlNOHRlUkZZZWF2eVR6UQ?oc=5) <sub>MotorTrend</sub>
- 📰 2026-12-14 [Elon Musk says when Tesla Full Self-Driving v15.1 will release wide](https://news.google.com/rss/articles/CBMimgFBVV95cUxQUEdWVlhoVzltOW1HMG83OVNlZzgzQmJWRjQ2bVViTExxcmg4ZGc3QVlwUHVlZzYwa09Rc2dNYVRDSklEZjM4NUp3MlBYak80dmNWdjhuNkl4eC1HN2wwVnpmdnBRV3NYb0tneVNsZjJpbmN3cG5VaTZvbUJZb2ZwTmhvZUY2dW5BcnoxUWxUc0NiVEhfZFBBaEd3?oc=5) <sub>Teslarati</sub>
- 📰 2026-12-14 [Tesla Drivers in Denmark Get 10% Insurance Cut for Using FSD](https://news.google.com/rss/articles/CBMimwFBVV95cUxNNTlTdGJyUTQtUW00X1UzdlA1SU5RQzFJRUR3TGpON1h6amRzbldxcXp4aVVmMmRPUFdqMndScFU1SEQ4Q0daa29wTDRxZUtXZUlzMXFHeEdnSlVVVnlwdkdxeTMyWGdjVzh4SW13b1h2QzZrYngzb0lqVHRqVERsVWNKM2VwVFl5UVQ1MC1Oc2ZMcVJCencwNHltcw?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-14 [Tryg offers Tesla FSD discount](https://news.google.com/rss/articles/CBMiY0FVX3lxTE56dHBvRkNqQXFQRk5qbk9vclBWUUgxcDRRMWNtc29QWWZ1Yjc0cnY3eV92aUgzVlhDN2dETWZkcFFmYW9Xc0xTQzRZQlA0RW5SNk5tTXBnWC16OHRoZ0tGbXhIdw?oc=5) <sub>Coverager</sub>
- 📰 2026-12-14 [Tesla starts the rollout of the 2026 Holiday Update with FSD v15.1.1 to HW4/AI4 cars (first impressions, release notes)](https://news.google.com/rss/articles/CBMi7AFBVV95cUxPWWJXYUJFUHh5T3VOSUsyc1lTNTR0bDFLV2Q5VzVYS3F0V2NycmV2RS1hcEg4d2JaUzZGWWF1aklYYXRpbjBUVzhBc1R5anBOQzRlWmJWUXY5UFl3ZVpSXzQzcnJtOGNSR3psX0wyZzRMb0s4LWZfMFhhbTdDU2RIUW02akV6REx3dlFpMFNndjJRUS1LNDFuZHhYWC0xbmx4VnFGYzZYaGdpSHV3Qk5wS05raUhXQVNFZ2ktVGlrQlk1anQtcy13VVc2elM3akxKRWpETzF5a2VqbV9LNklCejlsZWMteHBET1djMg?oc=5) <sub>Tesla Oracle</sub>

</details>

<details><summary><b>NVIDIA</b> (241)</summary>

- 💻 2026-12-09 [NVIDIA/halos-safe — NVIDIA Halos SAFE is a safety evaluation framework that accelerates autonomous vehicle validation with simulation-based NCAP, DCAS, and SOTIF test suites.](https://github.com/NVIDIA/halos-safe) <sub>GitHub</sub>
- 💻 2026-12-04 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) <sub>GitHub</sub>
- 📰 2026-12-14 [With markets reeling and investors in limbo over Nvidia, uncertainty shrouds AI buildout](https://news.google.com/rss/articles/CBMixgFBVV95cUxQZmlEM04tbnZSb2tMTWhsTWNjRzhEamNBbkRMU1RuWUdYV0Mxb3Zxa2N4OW1CTEp6SWRLRUVTY0NadkJxcmphejVjdW9CbDd0dUdxNmwyZ0FueExIRnhJRGZBQXlZLXdjcFRfMlRUbDJHZUsxZVVvdmNrak55UXRKdlVLQnREaEN0b2s3dnlrNXVXYnhodHlzRzlYNU1NbVZpaFBrRkwtQmVfeG9HRVpwSjI3LXpjdlp5X21kQmpySThPNmxqaWc?oc=5) <sub>93.3 The Drive</sub>
- 📰 2026-12-14 [Central Bank Meetings and Nvidia Drive Global Markets This Week](https://news.google.com/rss/articles/CBMilgFBVV95cUxQNTY0MGdnUnBHdkhvMDN2akpXeU1pdV9fYzhzci1CbWdncHhfMHRDTEpaRmhCSnVncWd0YTdpejF0RzN0Um5uQXRyYVlqNlVzamoxYlRZS2Q2TGo2Ujl2OVRLZVlKb1BtaHhKclRvTkJWNGZ5N3B3ZE9LSnl2blZ3RTRJa1BsRy1Nb1Y5NUhoU1NYd0d6ZkE?oc=5) <sub>Global Banking & Finance Review</sub>
- 📰 2026-12-14 [Nissan unveils new Skyline with V6 twin-turbo engine, manual gearbox option](https://news.google.com/rss/articles/CBMi4wFBVV95cUxNSVNjeDFNVl85VVA4WGg0dThGSEU5WVVEQVpIZDVfU1FjVUlFRGU1dGlHdWtKekFlT3lGTTVMQzZJWUJJbjJoSmdSUWxRbjVuNEhDaEVMWXkxSzQ1TXg1anVtWE56MjgyZlAzVXQtTUFxQzFyZ3gzaHV5NmZhVldWNXkwUFd4U21XR0h4dUJXYWplcjV4bGJrdHJ1QjZSNk9PZEFvdlpXeTE3N3QwOEQydC1leXhxZ1ZjNzZrYjFmMXlUVjdUNTVIQmRRQXFOMU43a0FVZzFPcnZEdXZ3dzA3eGs1WdIB6AFBVV95cUxQQlJsU2V4UTdrZDExYXFGRGdGUUwtY0tuYURCbUk0enJPSHlvXzhubkppQlloNFJlZ25LSlRab1JlckdYb3FtYzZYSXotTTF0QTBlMjNkMHdHTEhPallRY2F1Umxvc2xSd2w5T3hfaXVfd0d6V1dTU1JPTHlDdFowVndBa2JHU2MzdmtxMWJqbTFqNVdiS1UtUzlTNDhpcGJWaXlkWms3MTBrQ3VOZ2paLTdsVkxLMG5IaDllelkyYmhSYmJvdXRaZkY2M3lMY3dLbllreURSdlJEX1ZNaWlPeTR6cFk1NE84?oc=5) <sub>ET Auto</sub>

</details>

<details><summary><b>Wayve</b> (32)</summary>

- 📰 2026-12-14 [Heathrow autonomous airside logistics programme takes off](https://news.google.com/rss/articles/CBMipgFBVV95cUxPd2dZR29qaF93cGx6RkFYNy1uUVhGanhyZDZ6VGdMVXFPYmFWZ2ZuOW5Weno1aE5wZFhXM2VRYnNnaFJOajdvOXo0ai1LT2R3dnpGVkR5eDVxZVZwTDRtaUlDWFBIeVEzWGc3eVNBc2xROHJUd2g2UjMwY2hlMGxHRVFoYzYtVlVTc3NrN2RxODFtNUZjSFkyTGg3bThfZXdUeFBsOHpB?oc=5) <sub>Computer Weekly</sub>
- 📰 2026-12-14 [Next stage of DHL autonomous vehicle rollout to take place at Heathrow](https://news.google.com/rss/articles/CBMipgFBVV95cUxOSFhCVEJhNGd2N05ONjF0aXhCdE1wSXhFSUJOOHFLTGRyOHJMaVZKQU44V1BOaHdaU3lLWUo4TU93WFJGQTViandjMGszamdUVnIzTXhBblRWbHY2ODZyYWNEZ0NVS2hwTlB1S3RUc3FPU2NaWHlQa0NXNEJlVG0yYWNrUlRucDFhZHhhYXB2LUVtQUV0MkhJVGJXMXNkbHJ1LWRNbEtR?oc=5) <sub>Fleet News</sub>
- 📰 2026-12-12 [Wayve and Valeo Build the L2++ Stack OEMs Can’t Ignore](https://news.google.com/rss/articles/CBMijwFBVV95cUxQUDRrd185OFNTeHRGa1dxVUliWjdGZXl2UnA4YzB2bzJHV09UNVlUNEpGMVBBSDhKUFpYVXU3bVZsbGc2VU5OYW9XNEpSbGJTeFc2T1NrYXZpZzJITFhYZTNFUnZtUTl0ZzlHeFNBQUMtZHVfVVRtUDRiNDFNaGtlME1KTFVpWGJKQjRQNVhrbw?oc=5) <sub>The Futurum Group</sub>
- 📰 2026-12-11 [Uber Faces Downgrade as Robotaxi Competition Grows](https://news.google.com/rss/articles/CBMirwFBVV95cUxPSmlRVk5uYlhrbFNyWXY0M3ZGWGNTRXdsTW4yWDZZeHFIWjJJa2I2dU4zVHFSN3RST09aOEJ2OHNRekJyUU9fR3RfbnQ1dlBXbWVRYUNQMzBLaVRia3BUTFVlai15cFZsdTAyQVBlSzJDc3JMSlFiSDBhN0hKdktmUFNia0tPeHlIdE9iU1hQWXo3eklYV0U4bHQyMEF3d3B2WDhLeXZGQmt3UHUxWTRN?oc=5) <sub>TradingView</sub>
- 📰 2026-12-11 [Valeo and Wayve Partner on Mass-Production AI Driver Assistance Combining Driving and Parking](https://news.google.com/rss/articles/CBMidkFVX3lxTE83Y0lveHRRLVhHV2EyVWVnVjVJN0V5QnhLMzJfci1iM2g1R0otd25VblZDUTI1bFdvckZXMEtWbEdjT3ZocVJXSGZhZVBsX2ExaWpMWlJncnhHWHQxOENPc2poNFU1OXIzbVdOWlFQNHJYZjdxNXc?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>Momenta</b> (197)</summary>

- 📰 2026-12-14 [Race for Level 3 tech permits in full swing](https://news.google.com/rss/articles/CBMiggFBVV95cUxOR3huNkxrWkxTMGhIVGxQRHpIdlQxS28wVEZqOUl6Vk42NmFGSFJiUHhBcV9PQ2xOT1p1UlR2YnZoVWdEWHdoVlotZkplaWZob3BHT1U1ajVEQW5GeElXdm12eDAzemhRVG00dHY2bFRKcEtWOHM3YmZQUUVYVWwtUXl3?oc=5) <sub>China Daily Global Edition</sub>
- 📰 2026-12-14 [Kuwait air defences counter hostile drone attacks, army confirms](https://news.google.com/rss/articles/CBMipgFBVV95cUxQMmYwYTQ0bGdxUUdQQVM0OXpZSHdXWHBCR0dDdDg2dFRvcGVWc2NOUGxxaGpUaVZjRlBTeEVWTGxDa3E0d29ZdC03NW5jN2ZueXVDdDhRTE9LZWJlb0kyMzhnS1N4dFNLMEpGcUkyRkJWX1BtYjZZcTJoTmRKZWVXcG9XZm5RNFYyWXM2VXJDOTJNdTVVd0ozYWR3ODlXcW01bnNpNy1R?oc=5) <sub>Gulf Business</sub>
- 📰 2026-12-14 [Microsoft says Azure outage broadly mitigated after disruption across multiple regions](https://news.google.com/rss/articles/CBMiwwFBVV95cUxNUG8wM21lWjFhdWlESEhDWWJ0R3UtSGN3SXREX1c3WDE5MDV5NGN2MjFZTi1oYk92NkI5UER1YWFxLS1HQWNPVzh4NkJvcDRsdWdTQUhsUVpNNjdzN0hEb1dZZUpGczh2NXF0cEk3Qzd3bVN3VGE0VWd0ZXdiSWlPLUZNZXhuWGQybjBmYVFaczh0SnV2X29tRFNCSWJYSVRYUlFmRFJtTHQ2TWVOZHhma0tqWU9YbzdZNFB5RTVVYmlJWXM?oc=5) <sub>Gulf Business</sub>
- 📰 2026-12-14 [城市NOA选谁更稳？轻舟Momenta双雄格局，10-20万车型智驾平权全说清+FAQ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPUE1CMTZGaUF3NjM5YzJUekpyRE1HaUJmWkRHcmNpNDRHdGwwVHJUczMwUDhZNkNad0QtRk5ZaTNfWVk5cXBYMVU4QS1MaUpUOHdwMmJCM19QbUQtamxIS2h4UGJVLVpZLW5CTTBlVFBsX0JNOGhIMkdDZExGLW05b0htZFBZckJYODFmazZtVzMxQQ?oc=5) <sub>新浪财经</sub>
- 📰 2026-12-14 [宝马iX3新世代26.99万起值得冲吗？3个维度说透919km续航+长轴距+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTFAwNkRpRGdFeWZrNHFIRjVUaERQSk5jYWNnSG5hZHN6MGRxc3dIVGZDeno4dW5BRjRGckJCdmpIUXJycVFRMVRoanJ5V0lXOGVFQVF5Z0FJQkdkaHVfMXlHNUVEYnFveFB5V19zOV9ZYk9EZw?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>XPeng</b> (354)</summary>

- 📰 2026-12-14 [BYD, XPeng Target 2027 Entry Into Tesla’s City Driver-Assist Race in Europe](https://news.google.com/rss/articles/CBMiqwFBVV95cUxONG9kT1hjS09zbEhGQmZUVlEzTnphbzhXMGJNTWkyNm9NRVhiNElEZ0thRk5zT0JKckdZMEZac0VHOFJIdVZqV2Q2b3FlelpwYnkzQ3FCRUJYOG9mbERMNFdLb1p2dlYxZEtVNW1NWlotRHlqSUFwYTJObi16M0NURzZXaVdrdWx3X25yb0hhcWhOaTNTMFVwRGQtdHdqcWhJNU1TZG9DeVRjeFk?oc=5) <sub>Electric Vehicles</sub>
- 📰 2026-12-14 [2026年大五座横评：深蓝S07、零跑C11、小鹏MONA L05，15万级谁把空间与智驾同时做透](https://news.google.com/rss/articles/CBMiX0FVX3lxTE44Mmt1Q0tGaVpadmRZMjZWeE5FSlZNdnYxc0xKOWgyQzZBRGh4Zmt4VGhKdy14QW96cDVGMDFMM2NmMDBXdWhZeXA4b2FSbHVKS0l0V2pzVkxTZzdldVhR?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-14 [小鹏MONA L03增程版值得买吗？3个维度说清空间与智驾实力+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBTSC1ualBFcFlMckVfa1NBdEthbFlpbjZseXdtZUNTRHVNWXRKamhpdmFkTE1FUDlvajdwREQtb3Z1Vzl5ckpoNDFrRjZlbVc4T3V4Vl91MW1teV9yeGlr?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-14 [【视频】零跑D99车主看小鹏X9！为家用而生！](https://news.google.com/rss/articles/CBMia0FVX3lxTE5yVXFNSFBWdE5Bb2tzMlJiallFX0dEU2hQYl9OQVBnU0xLZ2lDcGtmV2ZtQ0ZycHBxdUJQNE1uQ191eWRqbHd5T3lwTWdTY0ZIckpkZ0REM01HWVZJZjV3NmtvMTNBaFo3TEVj?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-14 [2026三款大五座新能源SUV横评：小鹏MONA L05、深蓝S07、零跑C11，空间与智驾谁更全面？](https://news.google.com/rss/articles/CBMiX0FVX3lxTE04UGZRNlNxM2U0NUFrcEJFdlozd1plVE5nUVVPVDdOekotZndHOThGbjIycnAtaUJvTGg3c2xmWjFhLTZaZkstWnU4clI3R0J6VFE4VzRaTEg0ck5oRHhn?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Li Auto</b> (189)</summary>

- 📰 2026-12-14 [China’s Li Auto doubles down on in-house chip R&D as US curbs exports](https://news.google.com/rss/articles/CBMitAFBVV95cUxPQVpUSjRTR25mRHd5UndJMEhoOTBNQTEzX1l4SVhEVDl1UEhBU2FrUHpVYWtEQ0k2QlBCNE1wVTAzMzhXZnFDYlNHa3hGMGJuY3JrRmNPQ0U3RUZRbFNBaFFOdGZvUzFjUUJaU3Z3cVhzaGFfZE0weHVEdnViZTFtRTdodUpsNEVOaFdnSnV5YURMRnMzZ1kxam9vLW8zcERTanVCbk9laXdqZTFwVFFaUFBhVXTSAbQBQVVfeXFMTWljVkpDZjIwazM2aWw2aWxSY1lFV29QM245UkNaVEFwVFNZZFhWTzVqWFFyZ1hQOG1BOHI3UVAzUG9PTFQwTms5Nk5xVUFJT2d2SjhtWVlPSXBvbXdGYWF0cTZGQW9ubHJrMEpCUDMtVGdib0lNaHBQOTFDQzdpQmFGR0tEWkp5WmktbG1sVnQtb09uNHJQOWZkOGNqRV9YU3JJejgzOTdYN29Fei1GS0Q5Y0RF?oc=5) <sub>South China Morning Post</sub>
- 📰 2026-12-14 [QCraft & Jiushi's L4 Autonomous Driving Asset-Light Survival Strategy \| Industry Insight](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBiSUJ1eldnRWg0VDgxdC1rUFdEN3U2eTF2MWFQR2F2QzZoTURHWG1vVVhGVXhTRmh6OU5ybENYbldScmEtdHRFejNWZXktOWRISDdB?oc=5) <sub>36Kr</sub>
- 📰 2026-12-14 [To pay or not to pay: services divide drivers](https://news.google.com/rss/articles/CBMifkFVX3lxTE1IalZJN1VDYmJpOS0wLXl1ZzZXQkNYSzFSdE1IZ21PNmdhc05JVlZhanU4RkZtV0Rnb1B1MjExcGxucnR0dURDYURENEZJZXJYd19RM0I4bVg4Q3BqY2hoUkptWnllamt3U09HbXJPNGZHaFEwWWhKWmthT09rQQ?oc=5) <sub>China Daily</sub>
- 📰 2026-12-14 [I drove a Chinese EV that you can't buy in America. I couldn't stop accidentally opening its fridge.](https://news.google.com/rss/articles/CBMif0FVX3lxTE1NSlpQRHRQWm5KTE5fVnQ2aVRfVzMzeW9CX0xZc1dyWDRMdGoyMDNMZHVoSmV6ZVFzaVItbDd4bURfM29NcHo0WE51MjZkR2NLSGNCZXVEaUN4eUV1MFBpUHhpMFBKbGd5RXZRSHJ5QU55Y1U5YTNZS3Z0VVk1eUk?oc=5) <sub>Business Insider</sub>
- 📰 2026-12-14 [China pilots insurance for intelligent driving risks](https://news.google.com/rss/articles/CBMifkFVX3lxTE02ajRMajNyb0dWcXNHSnpzLTJQZnh5WlZzZ1MtQi12OGFrdk5WX3VuZ09kS1pJdGVKY2haZ2hwU1g4MENtOEFqSU1LUlJ5TXk0LUllQnM4NEhZOGNIOXZTNmlGdEZYTWdKaHpEcmNNc3NIZ0F6OUxpYzBiYzJKdw?oc=5) <sub>China Daily</sub>

</details>

<details><summary><b>NIO</b> (249)</summary>

- 📰 2026-12-14 [Nio releases official images of all-new ET5 Touring, revealing more exterior and towing details](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPWjFMOEdWczJXOU5RbVRJRDZCcjltUTZuUWxmWTFXVFY3N2ZpQ04xUU1zLVJMZzRlOGZOeUM4WC1YZXFKUjl0VHROUG00WGtqWURseUJIbEtmRlpfMjNyRHlqU3l3bEFMMnpvdncxcy1KMXp3Z3JUYU5NcDB3VzNxSkJRMWZ2aGRu?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-14 [Nio releases preview video for all-new ET5 Touring ahead of December 19 Nio Day debut](https://news.google.com/rss/articles/CBMihgFBVV95cUxOVnNwMjhDWHV1YXN6Qi1RNThlZlVBV0wzUEl5MmtIN28tbWg4Vy1KRTU0R05fSllNQllmVXgzM1d2emRHSllaZEVidzEtNEpqMWpBMS04ODUzV2pmd2tUUVVvTGU0VV92VEt3TGlXdHNHajBmbVFGVXlTTmJfck1Sb0NmazhEUQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-14 [Tesla adds China to FSD subscription regions while local site still only offers $9,540 buyout](https://news.google.com/rss/articles/CBMihgFBVV95cUxQV3V4RmN5LWd4OXBydTVSeTZNQ3dDb3piUlVBU2lvTXhlYXQzWWExa3E0LUk1TzN2VWhndGZNQVI0WUZnQnp0MjZHMTNwakZBTnRCOGIzd0Vmc01vNUxQUUNfaF84Q3dwSTZpVkt6V2tQeFZaWVQyM0h0YjBRR2tRaUJWeVVlZw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-14 [CPCA's Cui says China's consumption tax reform helps pivot local governments toward boosting consumption](https://news.google.com/rss/articles/CBMipAFBVV95cUxOdFA1STJxdTBHTTZEbVFocVpWSWlBQUN3WUNMblVhOTFScEttRzVpalZxOGJWV0toamNGek4yZUY1R1I4R3FUdm05M1FvZnNXUW1tOWM3WkY1djlPMU9aZFRDX3R4SVBFbHh4RTk0RUlWYkZDRUpHQmx4U0VCQ3ZXSnlsUVNsc3FETFJMc0lpcVotZnJNbmJoaDBfbWJFRVJoQWVPZg?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-14 [China reforms car consumption tax collection, poised to boost consumption](https://news.google.com/rss/articles/CBMigwFBVV95cUxPc181bXRiYXU2TDh2YzBWNjVOd2Y0OFFwemF0WC0zR1haQVZ1blhNVVV5RUdCSldDWGdfWmNmZHpUUHJ6b1pxMWdGYXZGOWJ5MlJ4RUdfc0ZnRkJQOWRrVzk3YTJ6V3pEWGdiRzVCSTRkaXF0aTk3alhWYkxiQjJrUVRhRQ?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (356)</summary>

- 📰 2026-12-14 [Huawei Stellar AI Autonomous Driving Network Unleashes Productivity in the Agentic Era](https://news.google.com/rss/articles/CBMi2gFBVV95cUxQcmdCTHJsbHd2ZzNxNkpYRzNyVm83aURfRnZBUHUzd1poRV9NRml0UXpWRXJLektyQzQ0ZUdhVk96Z0NtZ3BfOXFYVjV2a2p3X05iWkdaUkRVNFloclFBdEtTeGRkSG9QUzh3Vjh3NmRRTkJFVE1iX0JZZ3FzbUxrOTRYT1Z0dTFYdGFTYjZPaFY5MGQ4UTgxTTMwVjN0dDIwVU1hMGh3azZlbjdJTlNVZ2tiQkhTNFN3akNWQVQwYmZISUgzeTh3YVNoNnJSWGxNbENxa1d4VG9QZw?oc=5) <sub>PR Newswire</sub>
- 📰 2026-12-14 [Huawei Details Stellar AI Automation for Enterprise Networks](https://news.google.com/rss/articles/CBMiigFBVV95cUxQUWQ5NnFVVkljX3dNRFpxTnNhR1ZkTXd2ZTh6aHBvYUtkd003b0xaY08tYW1IU2pySzhqUlNlYW53SDBIci1PQ1ZLN2JMWGVWNlFtMUNyek9BTjk3Uk93WjZpOTRWcno2WkNQb1RZNmt4SFMyYWJ0dXJyZ2htVHlleW1jLVlvVUgxc2c?oc=5) <sub>Unite.AI</sub>
- 📰 2026-12-14 [Huawei pushes AI campus networking to 95%](https://news.google.com/rss/articles/CBMifkFVX3lxTFBGUHRBY3Q4a1V0UUd5ZjRoc1NCejdyQTItYVY5V3NxY0RYRWpiRGRudE5LMFd5NGk2VGxLeW1PNllpQVlFZW1lNlllUFNzdVVmRGNyV3BwOHU5NkFFQWJwLVJVZENubVpiVGhnYVFlRWVMZTNBUG5Od2pmT25WZw?oc=5) <sub>NAI500</sub>
- 📰 2026-12-14 [CPCA's Cui says China's consumption tax reform helps pivot local governments toward boosting consumption](https://news.google.com/rss/articles/CBMipAFBVV95cUxOdFA1STJxdTBHTTZEbVFocVpWSWlBQUN3WUNMblVhOTFScEttRzVpalZxOGJWV0toamNGek4yZUY1R1I4R3FUdm05M1FvZnNXUW1tOWM3WkY1djlPMU9aZFRDX3R4SVBFbHh4RTk0RUlWYkZDRUpHQmx4U0VCQ3ZXSnlsUVNsc3FETFJMc0lpcVotZnJNbmJoaDBfbWJFRVJoQWVPZg?oc=5) <sub>CnEVPost</sub>
- 📰 2026-12-14 [Race for Level 3 tech permits in full swing](https://news.google.com/rss/articles/CBMiggFBVV95cUxOR3huNkxrWkxTMGhIVGxQRHpIdlQxS28wVEZqOUl6Vk42NmFGSFJiUHhBcV9PQ2xOT1p1UlR2YnZoVWdEWHdoVlotZkplaWZob3BHT1U1ajVEQW5GeElXdm12eDAzemhRVG00dHY2bFRKcEtWOHM3YmZQUUVYVWwtUXl3?oc=5) <sub>China Daily Global Edition</sub>

</details>

<details><summary><b>Baidu Apollo</b> (37)</summary>

- 💻 2026-12-10 [ApolloAuto/apollo-e2e — Apollo 12.0 camera end-to-end planning with plugin models, Cyber RT integration, CARLA closed-loop simulation, onboard record playback, and closed-loop verification.](https://github.com/ApolloAuto/apollo-e2e) <sub>GitHub</sub>
- 📰 2026-12-13 [Uber Is “a Steal” in the $60s and $70s, Says Jason Calacanis. Arete Sees $46. Who’s Right?](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNSE5UTHR3ZmxNd2liNmpkemhIT2VwT1hFUHRRRGEyb0xBaEVvVDJ1ZWYweW1pNXJVTU0wV0RHT0NuRklXYWhFYzF2cnAwR1JvS0RqbDZEZjJpSV8wMW01Ulh1TGc5SVp5QlhJRVV5QnJPZ3VCSGtMNXR2cTBYaS0tSnVfSnJWV3J2cjliNl96WVUzcUV4T0xiX1dLY19BNzhKalU3OXVub0FQQQ?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-12 [1.9 元运费跑20 分钟？这无人车是来送快递还是搬家\|萝卜快跑\|货拉拉\|无人车_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTFBTNHFkWHc1UzNQOGctYTR5MjVjeDAyUTBUaWV2bWVDcW5PNE9rbVhla2R0VXE2cExueW1HY01CWjJvU0FfNVU1WU92c0tucjhLVGxyMXJhX1NiQXhPYlo0QzlUbw?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-12 [Aseon Labs Pods Offer Fast Cleaning and Charging to City Robotaxis](https://news.google.com/rss/articles/CBMif0FVX3lxTE1ldUdOS1cxaGlCWkpWQWYzSHUtcXBNdThQR2h3MHB4TnpLelZFMWdNTVdtOWlPcjFuTGNPY1pEVWNBZ1VOdDl6NWp1STlDa2E5S3g4S3JENVlITDdhU0dGcmpvSnpBZUIzeHZnWmZFU2lWaGRPSXVvdFhSZGNQM0k?oc=5) <sub>TechEBlog -</sub>
- 📰 2026-12-12 [自动驾驶新能源汽车将规模应用（解码“十五五”专项规划）](https://news.google.com/rss/articles/CBMiaEFVX3lxTE1udUFxTTRQcXByT0NBUE1sWUJJbFJpSEtkNTlrNm9VRU5rQzBGRmJHcF92UTk5SHpPZGd5Y0g2aHE1Wk5HcXhwdmpsQ1R3c1JyU0pDS3dXSjRTUjhnS0ZiU2FORE9kclYz?oc=5) <sub>中国新闻网</sub>

</details>

<details><summary><b>Pony.ai</b> (159)</summary>

- 📰 2026-12-14 [Robotaxis Need “$200+ a Day” to Excite Investors, Says Jason Calacanis. Tesla’s $5 Miami Cybercab Rides Make That Hard](https://news.google.com/rss/articles/CBMi0wFBVV95cUxNdUdhdTdjMFZDSWdmOE91RVc0YlBjeU9JT1F3Z2tOTkFoaE1HRGNHTFd2WFZjX2QzWHRwRkxrOFZTRmpKNnUxSnZNbHhNNUZHbDRaRUptRENrTzEtUUtoT2lKNDZYTlBUNUJNOE8wa3dOSDh2ZVJtb3RPTFpUaUFGM2U3VHc4T1dRNk4tZURlZmFXS2FqZjZuS3ExZUtHVzlULXB1LUdWRUc5MTJqV3FCS0ZiVWtDVzRTRDhKVGwwZmllRG5zcWVDRHJ0M2kybW5FaHZN?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-14 [Minieye Share Placement Targets Autonomy R&D](https://news.google.com/rss/articles/CBMihAFBVV95cUxOdUVrQjVKWmVTeEJucWJVQTBWQnRDTnNPMXYwdmhhV2N2OW5DSjVTV29ROW1UR1dKWlRPdzVvQVA0NXoxMVpzTFZuRDZlUk4tRnNHbjFKTjFad0JROFhNVE43RFFqSW94NERTVU4xV24zUHQ4M3NOaVVubE1NVnZydmY4bGI?oc=5) <sub>remio</sub>
- 📰 2026-12-14 [港股通汽车ETF易方达午盘涨4.44% 长城汽车涨超10%_公司新闻_财经](https://news.google.com/rss/articles/CBMiYEFVX3lxTE5PdGRuX05SSVZfT1U1WHBSaWlyMS1lX0h4UE9nX2tieEowNEFZVEdSc21LZ0ZRMWV5NlV3TWZtRXN5TnZPUlFOWmhMVnMzUXdraVJMNWZJOWU4ODBxXzRscQ?oc=5) <sub>证券之星</sub>
- 📰 2026-12-14 [特斯拉、甲骨文、闪迪、美光科技、博通、思科，集体上涨](https://news.google.com/rss/articles/CBMidkFVX3lxTE5vdkFWSkZuZGNINllZYnp6a0RYN2JHOW9Td2JISHJCMGJudzVMQXlwNk41NHA4N2NjRUdTclA3bGFuNDBsNDdrY1FxQXM4a2NmbVkyVlhVWkYyQll3RlhVb0ZXOVpIR1lvQUJxRVlOdW9NQ0xNQVE?oc=5) <sub>新浪财经</sub>
- 📰 2026-12-14 [港股午评：恒指升0.17%，科指升1.43%；汽车股普遍走高，长城汽车劲升12% 港美股资讯](https://news.google.com/rss/articles/CBMiYkFVX3lxTE5kRjZjWjdwcUlGbnlIdW1OWnF3OVpRZjVMWnU5cGZKMV9jcGRRZkNRNkxKU1M1VmpkV2s1X25VYkZ0R0YzT25rc2RQRnB6cGFSRVZEWHlPNk5QRlVQWTFlbFRR?oc=5) <sub>华盛通</sub>

</details>

<details><summary><b>WeRide</b> (185)</summary>

- 📰 2026-12-14 [Robotaxis Need “$200+ a Day” to Excite Investors, Says Jason Calacanis. Tesla’s $5 Miami Cybercab Rides Make That Hard](https://news.google.com/rss/articles/CBMi0wFBVV95cUxNdUdhdTdjMFZDSWdmOE91RVc0YlBjeU9JT1F3Z2tOTkFoaE1HRGNHTFd2WFZjX2QzWHRwRkxrOFZTRmpKNnUxSnZNbHhNNUZHbDRaRUptRENrTzEtUUtoT2lKNDZYTlBUNUJNOE8wa3dOSDh2ZVJtb3RPTFpUaUFGM2U3VHc4T1dRNk4tZURlZmFXS2FqZjZuS3ExZUtHVzlULXB1LUdWRUc5MTJqV3FCS0ZiVWtDVzRTRDhKVGwwZmllRG5zcWVDRHJ0M2kybW5FaHZN?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-14 [CPUC Autonomous Vehicle Decision: 6 New Disclosures](https://news.google.com/rss/articles/CBMiogFBVV95cUxPdkdBdW1ScGItNVhWcTc4WHoxMGhEZmgxRkxCeEdxWmJXRmIydVl3TC1NcENxMFZfQ2Y2RXF1MzBYYTRoQlNPTmc3UzdLV2s5ZktmQmJoNGdYYVFaUm0tdDJya2dKN2hQZHdidjRlZGYtWUZoME5FNDEzN0tBa2pGYUFEcWN5bkxXVExIYzN0SFloTGE0QWgzRmNBMVNtS1g3RWc?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-14 [View / Going driverless with Apollo Go is Dubai’s newest flex](https://news.google.com/rss/articles/CBMinAFBVV95cUxPOTVEVjU3Y0VSeHVTamZOSmFiMnZWZ0RFRmdpUFhQVWdMcUlEMC04MzA0TDBibnV4RzFOUlpNd1dmVFZZeTBvNGZ1MEJsNkpRWEJFZHVoUTVESlNwTUdheUJHWndEWV9FMkpsN1BiSXBpUEowb05BMkFmOXFuNGtmVGI4RVpTYjBkeUtBR0IwTWVtUjhmVjh0d21tUG8?oc=5) <sub>Semafor</sub>
- 📰 2026-12-14 [The hardest part of building a robotaxi may have nothing to do with driving](https://news.google.com/rss/articles/CBMioAFBVV95cUxPcnBTQlh6eFBiV29QT2VvQmR5YmNMcEdrb2lpX2dQTmJlYUVJcE1Pa2Jtcjk2NTFiNGFNdGN3dEtTaFV0VnE2V29uNkZqVzlSS21GeGxMVmN5cHRya2lkZURkQjc1MW4xXzJQVHlzanl3WDkycTFoUFFYMEhWdm5IdkhhVEFHZUcyVlJrd2JHUUotUGpFLUNlVEpJTGtNWFh2?oc=5) <sub>Tech Edition</sub>
- 📰 2026-12-14 [Anthropic CEO warns that AI companies do not fully understand how their models work](https://news.google.com/rss/articles/CBMiqwFBVV95cUxOajRkbS1KREVOZlF5Z284OEhnU2xrTlVBMWhJZUh2blNyeV9kX2ZzTmNWN0RWUWp0X2ZyY2dwbEtYUDZOX2lPd2VrdWQzSWhvRXBtbEs2NW5UU3g5SEViVGs4VXdsa01Wd3BKb0dsMENqQUJqT3VhdUJLOThsdFVrdWMwb2JOTTVDaXZZTWE4VkpOTFYySk9heTFoMTF3NVJ6RWhQWUpBY1ZaTGc?oc=5) <sub>Tech Edition</sub>

</details>

<details><summary><b>Horizon Robotics</b> (117)</summary>

- 💻 2026-12-04 [HorizonRobotics/HWM](https://github.com/HorizonRobotics/HWM) <sub>GitHub</sub>
- 📰 2026-12-14 [Funding Weekly \| AI search company Exa closes $500M Series D; Chainalysis acquires AI agent payments company Gen Labs](https://news.google.com/rss/articles/CBMif0FVX3lxTE5sekZvVzBvRnFnN25FeVBLZWNIUDdJdmk3WHVZdHdDMFBWeWZ0eU81VWhUcG1DemdINHNFUFFJWmZkbkhSM3NiVlBMbGwxVmFHaG9CU0dsdjl0S2pNekFlbGtOOEhSWW9xMkRfbTNFSTBYZUc4UHhBRS11OEU5T3M?oc=5) <sub>PANews</sub>
- 📰 2026-12-14 [地平线 26 年最重要的活动来了[doge]说不定还能让我试驾“星空”这个舱驾融合的辅助驾驶方案](https://news.google.com/rss/articles/CBMiY0FVX3lxTE56dkotQjJoNUxFd3BvYmRQM084VXpnbDVqVmdPTU1SOXRHektnTXpHaTNHdVBTZW5rbl9sV1hMTmpkTEE3WVctZzU2NXRnRFdjNkZ6YzMtVmJ6WGc0bV9MSG5OMA?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-14 [售价18.98万-20.98万元，iCAR V27长续航版配置导购](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9Fem5xX1h6VkVYRUJqUmZScTA2a1VXZDI1bF9XOXlLTlk2NHBLUTdFREI1QjFUMEZTNTltRU9YVGZXaHdLam1lbjF4LTlDdllXZ01ONUhIeF9tY2c?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-14 [港股汽车概念集体走强，长城汽车获41.74亿元海外税收补贴丨港股异动-证券之星](https://news.google.com/rss/articles/CBMiXkFVX3lxTE92WW5mVzBhemU2bUtGeWxxRjNKRm81d3JocERBdThHYXlzMy1FNTlYdFFuSW81ZDRlNnljV0t2WGpYU214dFdVbVN3aWZvdU1nWndsVG9FSXlIZTRrcWc?oc=5) <sub>证券之星</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (22)</summary>

- 📰 2026-12-14 [无图城市NOA是什么？无图智驾真的靠谱吗？3个维度说清+FAQ\|汽车技术\|行车导航\|鸿蒙智行\|问界\|小鹏_新浪新闻](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9HNTRTR1hXQlRpbGc5enZnVG8teVJKbElnVVlwX1AzaFJlMzBVZDNJRE4zVmZOQlZnSDZ4WWpiY3ZMRzQ1SXVrZnFpTElmNFgtSHh1OTJfRGIyTUZYazZN?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-13 [哪些车有VLA模型？2026年这6款量产车已上车，但有一条路线你要避开+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9JTGlrV1dhVmdWdnVYMDZrSndNLUdmT2NuR0xQWUV3YTVSYkhwbjB0MjVGUnpabWFLX29VQVZKMGpqdWZFNkxycUdtTWlTU0djUkFzNGx6V0FRTGpncFo4?oc=5) <sub>手机新浪网</sub>
- 📰 2026-12-11 [哪些车有VLA模型？小鹏/魏牌蓝山等4款量产车3维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5NbU1MYXpERVM5T0U3VHFqY3NOZ1dyc1FzS3Z0eXdrbnA5Q1JkdzF2eENwbHk2TXhLdE5EMmZ4Ti1tclZuOUZTMU1XbV9FVzRuUDRGeHFnZVdoYXlPOUFF?oc=5) <sub>新浪网</sub>
- 📰 2026-12-10 [【视频】原版原漆一手车，零出险，查博士报告双S](https://news.google.com/rss/articles/CBMia0FVX3lxTE41SDR2ZkxyQ1hpSUpNWlFPWC1NMDkza1Y3V1JzYXlqS3hvNlpBRkx4OFZGZ04xYmRtakkyWHJoa3IteVctYUhBWDVUQ2hnVllKZ2dLSnZJMWNFT1dadEJfbm5SMjVyMGRldEYw?oc=5) <sub>汽车之家</sub>
- 📰 2026-12-10 [哪些车有VLA模型？从10万到50万，这5款车型值得看+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBrbVlzV3VJdDVjTVUxTTNjaEp6TTdlc2IzUG5NUHAzRzFzcWZZVllYSkVrbEh1b3N6SW5VSGpBS0FmVE1JTTU5R1V3dGFERDJNMW5oRzVCMkI2cTgwUFE0?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Mobileye</b> (19)</summary>

- 📰 2026-12-14 [Micron ships first automotive LPDDR6 samples for AI cars](https://news.google.com/rss/articles/CBMimwFBVV95cUxONTdLYnktZEpOSDlaclluWUlCZkVocTJuNkxRcElVNWgtampvUkhMVHZsZnY4LXpSdmNCMVliUnhOMmx2VzFVMGEwdVNyOEZRaUZmRDBjdF9JUDNJTmxtMWl6dVR6ZkpQLWZERkM5Q0k0UnZfelJXWGZnMTBkOHJrN2Y0bUhFcnEwdm1KYVAtT0hFN0NvQ1BfRWZzRQ?oc=5) <sub>Bisinfotech</sub>
- 📰 2026-12-13 [Micron begins sampling automotive-grade LPDDR6 memory for AI applications](https://news.google.com/rss/articles/CBMiuwFBVV95cUxNRFZ3cVZCWFVJSVVYSE1sVmNFU2RWYmN2OFhLcDVMZ2FRWFdRX3VGSVlXSGFHZ1B2M04tQkluckhKWGR2Y3JpY0xud0FKV21PRTB3X0lBSUlkUkQwaExrUENpekNFRjNEdHZ2Q2I5LTlfWm05SWVtS1pvSVJKaDJfV2dZTXN2LXJQTmMtX0R3TUt0T204dFNsMUhMenNjN0t0MUpEa1M0YkdPdkc0ajZqMzByRl9UZldqaWxv?oc=5) <sub>New Electronics</sub>
- 📰 2026-12-13 [Mobileye Global (MBLY) Draws Fresh Interest, Is A 51% Discount Enough?](https://news.google.com/rss/articles/CBMi0wFBVV95cUxOTVk0dC1UN2I0Z3IwczFPbWw4bkVRQ2k2OE9NZXRodE1xS29rX2JpR1Y3QzlpbE5za0trdW9nWDk5ZUt5dzNuTkNOakZaREVNX2ZKWTRmMDczNVdPVWRJMEVfMmZsY0hqYmJ3TDdOSzI2eVo0Z2EybWJlT0k3ZUlvV0o0RjhVU0I4eFE3UDBUckQ1eVg2Q3JDMnREdXFNc0FzdnAybEF3Q0hYSlNkSWNvTWV3Sm04RDd0VFpVZE9aaGZxMDR1NG9peVVyaE95S0hIYUdj0gHYAUFVX3lxTE9kcHRsNFc0ekllZFRoRGJQa3VMZU9XZ0dOTHBTTE5OamtwVWt6OW5YS0tTaklLZVpGaDdabUxHTXIzNlN1dWppNjA0MV81MEFTb1NMRkxBcEhIOUc1NHhMRkJqZFRBT1BFSHpvRnd0SUphNzVqUlNUc3EwR2NyTlBhUmxYR2VmeGM5TTI4c3VrYVVvOG9nZTFmVkpOM2doejExVmhVVDRjSlp4dHV0VkllLXlpbWdGZ09nVnl1Y2g5Y1ZpNWp5TmdxQlpEQ0p1VUNhSE4yX0tYVw?oc=5) <sub>Simply Wall St</sub>
- 📰 2026-12-11 [By “2031, 2032,” Carmakers Without Autonomy Fall Behind, Says Rivian’s CEO. Ford and GM Have a Deadline](https://news.google.com/rss/articles/CBMivwFBVV95cUxQSTVjUGlEUkZQMWVIM3o4SHlqWmt5anFCOERXREVXOFRCeWg1ZUVaazhUSnhwZ2FEVXRYbk5KYjltWGtnU0RIUGk1Um1kR0tVbUVMRm1zcnZha2FXRllMMHh3Y1FTeW00LURGWkxIMzlJdk4wbjVHTzFTWm9LdWVrd21xU2xlbVlQaXBvbF9hUmx1aUI4MDc0RnprNmRZQllJTjFIa3FOOGVfWWYtU0ctcTFtYklyUjZ6aFd1aFZnQQ?oc=5) <sub>TIKR.com</sub>
- 📰 2026-12-11 [Buying a Car That Can’t Drive Itself Will Feel Like Buying One “Without a Steering Wheel,” Says Rivian’s CEO](https://news.google.com/rss/articles/CBMi2gFBVV95cUxQSWhqWnRpc21rT0pZQ2NvMkh0SkxyVUs3QXljaVplcFlmZ0tXYnBTbmR6UkRPbWJmN1lFU3hnUzYwSHBNaWhuc3hITC1fOERzVTNiVGU0WnV5TFpxSXNYcDJRYTJWc1J5RUd6TW93RGh3MGVoN1V1a0w0VzFQNXN1dV9TcXlVSFdWOEkzdkZTUmk0QW5td3g2UUsyZEJHakVicU51eklyaFEzSTJjLXVnV2hoVlphZFk5UGNYY05aSGxIMDR4SmxUT2Q2TVJ0RGIxMEl2TlltQW5BQQ?oc=5) <sub>TIKR.com</sub>

</details>

<details><summary><b>Aurora</b> (34)</summary>

- 📰 2026-12-14 [AUR Loss Notice: Aurora Investors with Losses after 13%](https://news.google.com/rss/articles/CBMivAJBVV95cUxPS3kwejNCRzVrZVlEeWRqeTRKOVkwZzR3aGk3R19BZ3RvZEM5cGlDNzdyckV6eFRlcEFyY253TnJ4WkVReHREX1IwR05nOTVuUTNnNXM1Wk5IOHBPem5OcHNQWTY2MDh6SGZXdUFQUDB4T2M2Y2dMVE5ZSERGV2gxaGwzRy12Rm9fQkFWc19NQ1pFdkVqTkFPcDJzeXl6alBpNzRjaXh5REdEWXpHQWNxZFRlRWREaTVCU3pFa1NlVm1lb2tZY3pXWXBnTl9oNG5RWDlaX2ZfQy1Ba0IwMXRhY0NkeXFkckFLNHF4M19jS3A3cXdSeVM1Qk9HMFJkc2l2SERfY1RmOWhoRG16MjdBQ1hTWW1jVVdOY1dreXNKZzQxYzdiOUp4bkFqQm1RMXpCdjhDOXlXZlgtbVU0?oc=5) <sub>GlobeNewswire</sub>
- 📰 2026-12-13 ["None of Us Consented": Driverless Trucks on a Texas Highway Terrified Viewers](https://news.google.com/rss/articles/CBMiowFBVV95cUxOSTI2ZXZnVmM5UU1aZnkwQUxPdzNDUV9jdWpoNElPaU5GY1daZFhhNUpMYkxhanVEeG9ldE54V05hODJKRkhIRjlSaUlLYmJnZWN1LWNsX1lUR2JMQi1EaEtHSlU1b3M3dzVFSHYtVEQwZzBBSFdta0QwQ05VN1dLRW0yOU9hQ1R6M1hBUC1QNWNUTWUtMnRSR2FVdmdaR3V2SVQ4?oc=5) <sub>www.mcgoo.com.au</sub>
- 📰 2026-12-12 [Kessler Topaz investigates Aurora Innovation af...](https://news.google.com/rss/articles/CBMioAFBVV95cUxNaXBDN0NWV0g4Z0pyQjk5Z0R2R2xBYU1teDZRd29TVk9GSm9FOXBreU90alVZdUJhTXpvY3lxODAyVTVjNmdpVmp0Q3RFMmpwaEtDb040R0hadmRvd1lUSXRiSW1WQmcyM2hvV0FWbHNnWDl1aDRIcE85TGQyQ2FtYkQ5eHV1WFlpNkJJMDF3ZFFRdkdwR0FsRTY0MklGVHFF?oc=5) <sub>Pluang</sub>
- 📰 2026-12-11 [One Fuel, One Infrastructure Part 3](https://news.google.com/rss/articles/CBMijgFBVV95cUxOeXA5djRGTmhScnZVaGp5S0t6NXBJcWhVT012UFlTLWdIazFRcjUyWGlGUTdVMzVzaE0xODZ2cms1WWlmQ3ZLRzlNRXBOYzRldy00VXhRTGhETVltVHR5V0VHMG1Fd05fSjNjY0NmVmxBczdwamhCTjZ2bV9ENGtXUzNZYnFlVFdVSjdqM1BB?oc=5) <sub>Railway Age</sub>
- 📰 2026-12-11 [Global Level 4 Autonomous Highway Trucking Market Will Reach USD](https://news.google.com/rss/articles/CBMiogFBVV95cUxNd0M1R2tUMGdxekpzS050SThjS0lMVlp6bjdVZlJDU0dic0otUEhjNVFQZFJMR1AyVnpOTjNaRVlHdC1wX1MtVm9nNTFIVnJ2WUJiM2lXQ2dWLVRNdVdDdnRrTlhtSjFMcTNPYnJieHZZRmJCSV9WRHMyS0pILUxOMjBOUnJ0SXBmTlZDOUVRcTBDWXpHcHp4ZU1PT01qWW9GQkE?oc=5) <sub>openPR.com</sub>

</details>

<details><summary><b>Zoox</b> (105)</summary>

- 📰 2026-12-14 [Rivian's move into robotaxis is viewed favorably by analysts](https://news.google.com/rss/articles/CBMiwAFBVV95cUxQM0l6bUJIM1NyTTR0REhwb1l0cjFjRDRSU1RPVjhkaklIYjRSR2FjWUZxZ0pqM1AzSUJWdjNjV0gzUjM5UjV3cHRaM0pMbmUzMW5ic01zemRQbFlKLW9aY1l1T20tal9kSmxKSF9oUG1uT3NzQ2NQejZZVnFrU2ZXaW5uWlVteWpqUEhSMU5PUjBaQ2t4RzB6YWZJYUl2eXJrb3MxNElBQkRlczd6cWdsbmc4eDR1RURLM3JUcnZMa0E?oc=5) <sub>TradingView</sub>
- 📰 2026-12-14 [Rivian's Uber robotaxi can display your initials at pickup and close doors you leave open](https://news.google.com/rss/articles/CBMihgFBVV95cUxNZDdHZElwTjFJSWZ6WEtmeHV1TTQ2VG5mdnZEWV9LLTR2UGQ3NVl6ZWJ4WERhZzB1WXNHU1ZNRElGX0JfX2w5RUVLV1hhRW9Id0RRbDRmOGlqUDhwUTZ5ZW02V1pmRWNMSi1mNFM3eUVKNVpZTTZleEZfNUVSbmJsR3hxQ0FQUQ?oc=5) <sub>The Cool Down</sub>
- 📰 2026-12-14 [Rivian's move into robotaxis is viewed favorably by analysts (RIVN)](https://news.google.com/rss/articles/CBMingFBVV95cUxNUms2UjVEUVJ0UG5NRzdpdWZCaFA2bUJ3bFllbkFBVEdyNFpIMXROeUE1WnhJVEd6MkVLa2wwbnItVDVaRjhDdDZjVDJCTkl0ck1ONkJhRkQxMGROZHlvNDVwSzBWZzhtNFlrNGRuSGJOS3R6VVByUDBnWV9ocHNOR3Y0c1lPaFZtcGRvY3p5V0pPTGRjV2R4OXRDVTZ3UQ?oc=5) <sub>Seeking Alpha</sub>
- 📰 2026-12-14 [CPUC Autonomous Vehicle Decision: 6 New Disclosures](https://news.google.com/rss/articles/CBMiogFBVV95cUxPdkdBdW1ScGItNVhWcTc4WHoxMGhEZmgxRkxCeEdxWmJXRmIydVl3TC1NcENxMFZfQ2Y2RXF1MzBYYTRoQlNPTmc3UzdLV2s5ZktmQmJoNGdYYVFaUm0tdDJya2dKN2hQZHdidjRlZGYtWUZoME5FNDEzN0tBa2pGYUFEcWN5bkxXVExIYzN0SFloTGE0QWgzRmNBMVNtS1g3RWc?oc=5) <sub>shattered.io</sub>
- 📰 2026-12-14 [Geotab Identifies Five Technology Shifts Set to Shape Fleet Economics in 2027](https://news.google.com/rss/articles/CBMisAFBVV95cUxPTHJyMGlWRFVDbkE3Y3ZhMXpRZS1LQTBobzlLUTJabjVIcGxOTXdvYWE1UnJZOUY5RFFTN1d0REhDOTZRTkxwVUJRUk5RNWtsT3c4TTdHMko0VTBtaXZBREpUTmN1bVBIbEZKQzNxaXhCX2ZwUkpWYWxWQmRwakstS29oQmNNNHQyX05LU3kwXzJIVzY0dEluMUk0SmhoUVJJQzJpeW4teVJVM1lPNm0wMQ?oc=5) <sub>Future Transport-News</sub>

</details>

<details><summary><b>Motional</b> (112)</summary>

- 📰 2026-12-14 [Hyundai takes the driver out of Uber](https://news.google.com/rss/articles/CBMickFVX3lxTE5IajJZbDJGSnZhQ1BBd2c5bmpHYlpYa0VTV0tFOWNKWWppX0xHUkRGaXBKYTlFRVVWNl9oeGhramVjSVFvRXhpdV9tcDlEVWplRzJQZkZZVG5XVU8ycUJ6MEM2Q1FMa0dLTGhJMGMxY1BKZw?oc=5) <sub>Fleet EV News</sub>
- 📰 2026-12-13 [Why Chinese Robotaxi firms are teaming up with ride-hailing platforms in Europe](https://news.google.com/rss/articles/CBMi1wFBVV95cUxPMm5BNENCTzJ2ZlZueTM4c3ViN2hBMWtMS1I1cUtiY0pNSUJZUFlycEUwVkRnTldPTjVfT2xmU0Y5Z2s1bGdHRWU0MUZfTkJmZzdwVXRsWmZuY0ZOUUxDVVNQcVc5OHFZLTdTOGNrUWNIQVl3aWFfYjNGaHhiTTlyNHBqTFZNa3NFdUFURGRLaUstZVV4bDhzdi1CREdCQWNZdmxUZkFoU3ZnelJQbGl2cVdPSVpqSUJKMmozMTJ4WXpOZ0xBTU9sZlBGbDhxdHQ2WGZUNDl1UQ?oc=5) <sub>Gasgoo</sub>
- 📰 2026-12-13 [TechCrunch Mobility: Rivian’s big autonomy bet is starting to pay off](https://news.google.com/rss/articles/CBMipAFBVV95cUxOMGpFeU1xcjRUNTdHa2k2Y0tsM0lxR3dlVFhhbFVoVEFPYmo5Y2JvX2hlR2VIcWpkaVpRbkdya05KZXZuaWdRNEdhdjFzUTZLcC1ybnpkSERmTHB2UXBhZnNENDdxaEJqTnhqMmJ2Z2g4cFMtZ0FvNWx3Rkw3cm9yRkRYcDZpMHhBRGxpQWQ2VzNCa3JnWVBldWRzV1N6Tjc4RDRsXw?oc=5) <sub>TechCrunch</sub>
- 📰 2026-12-13 [Hyundai Motor, Kia to deploy Shucle platform for Seoul's driverless robotaxi service](https://news.google.com/rss/articles/CBMiVkFVX3lxTFBXZmllemlKaEU4NGZraGUwcUdoTG5zbnlJaWdmREVpYndTX0tDTTBraENaLVBtaUZ4ampfU3JLcXdrM1d3cG5jdGxVOTFWRElNTWczbjV3?oc=5) <sub>헤럴드경제</sub>
- 📰 2026-12-13 [The quiet DC outfit that helped crack open Megaspeed says it’s ‘just the tip of the iceberg’](https://news.google.com/rss/articles/CBMiwgFBVV95cUxOMmJWOWJxSGFYeWxjUTA2Q1A0X2cybklidU9mYlU2QUlhWGRtclNDUzQxRGRjUFhTQUpLRlFLa2g1bGJrV2VDZ0Q1bG5MakpHVDA0UmpJSnlmYkx0eWtPdlBWNWU3RERaQm1hYTFlbGpOWC1KNHhud19Sb0FrRUR2bERVNG55NE9nTEROMHlXZGhHdndCTGFuWk4xYU9ja1k0YlozbzFBMGJNenpWVHp4dzR5cU45bW1iZWZxVDZpNXY0dw?oc=5) <sub>TechCrunch</sub>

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
