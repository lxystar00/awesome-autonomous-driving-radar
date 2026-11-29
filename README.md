# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-11-29 · 1,318 papers tracked · 50 curated.

**Selection rule.** A paper is listed only if it (1) is primarily about autonomous driving,
(2) has public code, and (3) shows at least one strong signal: accepted at a top venue
(CVPR / ICCV / ECCV / NeurIPS / ICLR / ICML / CoRL / RSS / TPAMI, or ICRA / IROS / AAAI / RA-L),
≥200 GitHub stars, ≥3 citations / month, or a well-known lab with traction. Papers are then ranked by a
composite score (venue, stars, citation velocity, LLM rubric for novelty / rigor / impact, SOTA claims)
with a per-topic cap. See [`scripts/rank.py`](scripts/rank.py).

📅 [Daily digests](daily/) · 🗓️ [Weekly digests](weekly/) · 📦 [Raw data](data/)

## Contents

- [VLA / VLM for Driving](#vla--vlm-for-driving) (14)
- [World Models & Generative Simulation](#world-models--generative-simulation) (5)
- [End-to-End Driving & Planning](#end-to-end-driving--planning) (14)
- [3DGS / NeRF Reconstruction & Sensor Sim](#3dgs--nerf-reconstruction--sensor-sim) (5)
- [Perception: BEV, Occupancy, 3D Detection, Mapping](#perception-bev-occupancy-3d-detection-mapping) (7)
- [Motion Prediction & Behavior Modeling](#motion-prediction--behavior-modeling) (2)
- [Datasets & Benchmarks](#datasets--benchmarks) (1)
- [Safety, Robustness & Evaluation](#safety-robustness--evaluation) (2)
- [Industry Tracker](#-industry-tracker)

## VLA / VLM for Driving

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Teaching Vision-Language-Action Models What to See and Where to Look](https://arxiv.org/abs/2607.01658)<br><sub>Yuguang Yang, Canyu Chen, Zhewen Tan et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 38](https://github.com/ShivaTeam/DriveTeach-VLA) | Vision-Language-Action (VLA) models have emerged as a promising paradigm for end-to-end autonomous driving |
| [AutoVLA-D: Learn a Trajectory-Geometric Condition from Reasoning for Autonomous Driving VLA](https://arxiv.org/abs/2611.12382)<br><sub>Yuguang Yang, Zhewen Tan, Canyu Chen et al.</sub> | NeurIPS 2026<br>2026-11<br>📑 1 | [⭐ 46](https://github.com/ShivaTeam/AutoVLA-D) | Autoregressive VLA planning usually predicts continuous trajectories as the final output, but driving instructions often describe actions rather than ego states, which weakens direct conditioning on the final continuous … |
| [SafeDriveVLA: Navigation-Conditioned World Model Dreaming for Conflict-Aware End-to-End Autonomous Driving](https://arxiv.org/abs/2610.20609)<br><sub>Shaoyuan Xie, Zihan Zhang, Jingxuan Wang et al.</sub> | CoRL 2026<br>2026-10<br>📑 1 | [⭐ 37](https://github.com/ASGuard-UCI/safedrive-vla) | Vision-Language-Action (VLA) models are gaining attention in autonomous driving, inheriting commonsense priors from large language models (LLMs) and widening the navigation interface from a fixed command set to free-form… |
| [Scene-Adaptive VLA: Efficient Autonomous Driving via Dynamic Layer Routing](https://arxiv.org/abs/2610.24590)<br><sub>Yujia Yang, Quan Yuan, Jiawei Fan et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 5](https://github.com/yang-luvu/Scene-Adaptive-VLA) | Vision-Language-Action (VLA) models offer a promising paradigm for autonomous driving |
| [Locating and Repairing Domain Shift in VLM Trajectory Planning](https://arxiv.org/abs/2611.10720)<br><sub>Zhihong Cui, Hengyu Liu, Michael Alexander Riegler et al.</sub> | NeurIPS 2026<br>2026-11 | [⭐ 0](https://github.com/ZhihongCui/MoLaRx) | Vision-Language Models (VLMs) are increasingly adopted as end-to-end driving planners, yet they suffer from cross-city domain shift |
| [CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving](https://arxiv.org/abs/2607.04179)<br><sub>Zhaohong Liu, Hao Ye, Xianlin Zhang et al.</sub> | ECCV 2026<br>2026-07<br>📑 3 | [⭐ 1](https://github.com/MICLAB-BUPT/CritiqueDriveVLM) | End-to-end Vision-Language Models (VLMs) show immense potential in autonomous driving |
| [PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2607.04637)<br><sub>Pin Tang, Guoqing Wang, Xiangxuan Ren et al.</sub> | ECCV 2026<br>2026-07<br>📑 1 | [⭐ 3](https://github.com/VISION-SJTU/PixelPilot) | Vision-Language-Action Models (VLAs), which leverage the advanced reasoning capabilities of Vision-Language Models (VLMs), show promising generalization in complex autonomous driving scenarios |
| [MVPruner: Dynamic Token Pruning for Accelerating Multi-view Vision-Language Models in Autonomous Driving](https://arxiv.org/abs/2606.27660)<br><sub>Nan Yang, Zhanwen Liu, Linfeng Zhang et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 11](https://github.com/Zizzzzzzz/MVPruner) | Vision-Language Models (VLMs) improve generalization and interpretability in autonomous driving but suffer from efficiency issues due to long visual token sequences, particularly in standard multi-view settings |
| [Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving](https://arxiv.org/abs/2611.24376)<br><sub>Hayeon Oh, Donghwan Lee</sub> | NeurIPS 2026<br>2026-11 | [⭐ 3](https://github.com/OPhD-hahao/Rethink-CF) | End-to-end autonomous driving systems have been shown to suffer from shortcut learning and causal confusion, limiting their ability to generalize robustly under distribution shift |
| [Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving](https://arxiv.org/abs/2607.14387)<br><sub>Yuan Gao, Wenting Miao, Mattia Piccinini et al.</sub> | IROS<br>2026-07<br>📑 2 | [⭐ 34](https://github.com/TUM-AVS/Chat2scenic) | Validating autonomous driving systems requires diverse, regulation-compliant test scenarios |
| [Qwen-Drive-1.0: An Initial Step towards a Vision-Language Foundation Model for Autonomous Driving](https://arxiv.org/abs/2609.00111)<br><sub>Xin Zhou, Zongchuang Zhao, Zhibo Yang et al.</sub> | arXiv<br>2026-09<br>📑 28 | [⭐ 572](https://github.com/QwenLM/Qwen-Drive-1.0) | We present Qwen-Drive-1.0, an initial step towards a vision-language foundation model for autonomous driving |
| [GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives](https://arxiv.org/abs/2609.39601)<br><sub>Qize Yu, Lianrui Fan, Boyu Chen et al.</sub> | arXiv<br>2026-09<br>📑 5 | [⭐ 448](https://github.com/groundingpi/GroundingPI) | Precise grounding matters |
| [CARLA-GS: Decoupling Representation, Reasoning, and Physics Simulation for Autonomous Driving Corner-Case Synthesis](https://arxiv.org/abs/2607.07601)<br><sub>Kaicong Huang, Meng Ma, Ruimin Ke</sub> | IROS 2026<br>2026-07<br>📑 2 | [⭐ 3](https://github.com/ccoopq/CARLA-GS) | Safety evaluation for autonomous driving is dominated by rare, safety-critical interactions, motivating simulators that can deliberately synthesize corner cases with photorealistic observations |
| [GRAVA: Grounded Reasoning-to-Action Representation and Learning for Autonomous Driving](https://arxiv.org/abs/2609.15169)<br><sub>Xiao Liu, Haoyu Li, Jianghao Leng et al.</sub> | arXiv<br>2026-09 | [⭐ 487](https://github.com/AhernResearch/grava) | Driving vision-language-action (VLA) models increasingly reason before acting, but their intermediate reasoning is often weakly grounded in physical scene evidence and loosely connected to executable behavior |

## World Models & Generative Simulation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Orbis 2: A Hierarchical World Model for Driving](https://arxiv.org/abs/2607.15898)<br><sub>Sudhanshu Mittal, Arian Mousakhan, Silvio Galesso et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 3 | [⭐ 32](https://github.com/lmb-freiburg/orbis2) | Current world models operate at a single level of abstraction, with most prioritizing perceptual fidelity while lacking the spatial reasoning and semantic understanding required for real-world downstream tasks |
| [FrozenDrive: Zero-Shot Text-Guided Driving Scene Generation and Data Augmentation with Parameter-Free Frozen Diffusion Model](https://arxiv.org/abs/2606.20110)<br><sub>Yuhwan Jeong, Hyeonseong Kim, Daehyun We et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 10](https://github.com/daehyunwe/FrozenDrive) | Synthetic data for autonomous driving is surging, powered by diffusion models that promise scalable scene generation |
| [MESSENGER: Memory-Enhanced Sequential Scene Flow Estimation via Autoregressive Next-Frame Forecasting](https://arxiv.org/abs/2610.10759)<br><sub>Jiuming Liu, Jianing Li, Mengmeng Liu et al.</sub> | NeurIPS 2026<br>2026-10 | [⭐ 0](https://github.com/liujiuming123/Messenger) | Scene flow can capture low-level 3D motion displacements in dynamic scenarios |
| [ASTAD: Asymmetric Style Transfer for Synthetic-to-Real Adaptation in Autonomous Driving](https://arxiv.org/abs/2606.29286)<br><sub>Dingyi Yao, Xinqi Zhang, Lihui Peng et al.</sub> | ECCV 2026<br>2026-06<br>📑 1 | [⭐ 2](https://github.com/Dingyi-Yao/ASTAD) | Synthetic data mitigates the data scarcity problem in autonomous driving perception |
| [Towards Interactive Video World Modeling: Frontiers, Challenges, Benchmarks, and Future Trends](https://arxiv.org/abs/2606.01164)<br><sub>Jiuming Liu, Chaojun Ni, Mengmeng Liu et al.</sub> | arXiv<br>2026-06<br>📑 10 | [⭐ 253](https://github.com/liujiuming123/Awesome-Interactive-World-Model) | With rapid development of large language models and diffusion-based content generation, world modeling has attracted increasing research attention, benefiting various downstream domains such as game engines, embodied AI,… |

## End-to-End Driving & Planning

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [UNIVERSE: Unified Video Action Models for Autonomous Driving with Flexible Mask-Modulated Modality Generation](https://arxiv.org/abs/2607.05133)<br><sub>Mengmeng Liu, Diankun Zhang, Jiuming Liu et al.</sub> | NeurIPS 2026<br>2026-07<br>📑 18 | [⭐ 6](https://github.com/xiaomi-mlab/UNIVERSE) | World Action Models (WAMs) can improve action generalization in autonomous driving by learning scene dynamics through dense future-video supervision |
| [MOJITO: Modal Joint Learning for Unified End-to-End Autonomous Driving](https://arxiv.org/abs/2607.23511)<br><sub>Zhijing Cheng, Xuancheng Zhang, Donglin Di et al.</sub> | ECCV 2026<br>2026-07 | [⭐ 31](https://github.com/mumucc01/MOJITO) | End-to-end autonomous driving systems commonly follow a cascaded two-stage pipeline where a perception stage compresses multi-modal sensor inputs into a compact context and a downstream planner predicts trajectories cond… |
| [DreamStream: Towards Policy-Oriented Generative Simulation for End-to-End Driving](https://arxiv.org/abs/2609.26792)<br><sub>Ziyang Leng, Sicheng Mo, Seth Z. Zhao et al.</sub> | CoRL 2026<br>2026-09<br>📑 1 | [⭐ 16](https://github.com/VAIL-UCLA/DreamStream) | Faithfully evaluating end-to-end driving policies in simulation requires observations that are not merely photo-realistic, but preserve the scene features a policy relies on to make decisions |
| [DriveMLP: When Training Strategy Outperforms Model Complexity in Autonomous Driving](https://arxiv.org/abs/2610.29676)<br><sub>Alessandro Canevaro, Julian Schmidt, Hang Yu et al.</sub> | CoRL<br>2026-10 | [⭐ 6](https://github.com/alessandro-canevaro/DriveMLP) | Learning motion planning policies that remain reliable under closed-loop execution is a central challenge in Autonomous Driving (AD) |
| [WarpI2I: Image Warping for Image-to-Image Translation](https://arxiv.org/abs/2606.31018)<br><sub>Shen Zheng, Anurag Ghosh, Gaurav Parmar et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 32](https://github.com/ShenZheng2000/WarpI2I) | Image-to-image (I2I) translation has achieved strong results in tasks like human relighting and driving scene translation using latent diffusion models (LDMs) |
| [G2DP: Diffusion Planning with Spatio-Temporal Grid Guidance](https://arxiv.org/abs/2606.26017)<br><sub>Hang Yu, Ye Jin, Alessandro Canevaro et al.</sub> | IROS 2026<br>2026-06<br>📑 7 | [⭐ 7](https://github.com/HangYuu/G2DP) | In autonomous driving, diffusion-based planners have emerged as a promising paradigm for robust motion planning in dense and interactive traffic, as they can effectively model diverse driving behaviors |
| [DriveZero: End-to-End Driving Beyond Human Demonstrations](https://arxiv.org/abs/2609.06055)<br><sub>Hao He, Chengcheng Hu, Zirun Su et al.</sub> | arXiv<br>2026-09<br>📑 12 | [⭐ 151](https://github.com/XiaomiAutoL3/DriveZero) | Most end-to-end autonomous-driving systems learn by imitating human driving logs, leaving their learned behavior constrained by the quality and behavioral coverage of the recorded trajectories |
| [SimWAM: A Simple World Action Model for End-to-End Autonomous Driving](https://arxiv.org/abs/2608.07468)<br><sub>Zongchuang Zhao, Xin Zhou, Tianyang Xu et al.</sub> | arXiv<br>2026-08<br>📑 27 | [⭐ 216](https://github.com/H-EmbodVis/SimWAM) | In autonomous driving, World-Action Models (WAMs) have improved end-to-end planning by transferring video dynamics priors to action prediction, but many still couple planning with future-video generation at inference, in… |
| [NVIDIA OmniDreams: Real-Time Generative World Model for Closed-Loop Autonomous Vehicle Simulation](https://arxiv.org/abs/2606.03159)<br><sub>Aarti Basant, Amlan Kar, Despoina Paschalidou et al.</sub> | arXiv<br>2026-06<br>📑 25 | [⭐ 372](https://github.com/nv-tlabs/omni-dreams) | As autonomous vehicle capabilities advance, the safe evaluation of driving policies in long-tail scenarios remains a critical bottleneck |
| [Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving](https://arxiv.org/abs/2608.00237)<br><sub>Meibo Hu, Jiamian Wang, Pichao Wang et al.</sub> | IROS 2026<br>2026-08<br>📑 1 | [⭐ 2](https://github.com/codingmlinprocess/LCS) | Vision-language models (VLMs) have recently emerged as a promising paradigm for end-to-end autonomous driving, enabling agents to map multimodal inputs and high-level navigation instructions directly to executable trajec… |
| [STAGE: STyle-controllable Action GEneration for personalized autonomous driving](https://arxiv.org/abs/2607.29517)<br><sub>Zihao Liu, Xing Liu, Yizhai Zhang et al.</sub> | RA-L<br>2026-07<br>📑 1 | [⭐ 5](https://github.com/CarlDegio/STAGE) | Driving style refers to the behavioral preferences that drivers maintain during driving, shaped by their diverse experiences, habits, and needs, and is typically reflected in varying levels of aggressiveness |
| [WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving](https://arxiv.org/abs/2608.20974)<br><sub>Xinlin Wang, Yujiao Xiang, Yuheng Zhou et al.</sub> | arXiv<br>2026-08<br>📑 13 | [⭐ 91](https://github.com/AFARI-Research/WA-JEPA) | Video Joint Embedding Predictive Architecture (V-JEPA) learns powerful spatiotemporal representations from video through self-supervised latent feature prediction |
| [A Survey on End-to-End Autonomous Driving Training from the Perspectives of Data, Strategy, and Platform](https://arxiv.org/abs/2610.00926)<br><sub>Chengkai Xu, Yiming Cui, Jiaqi Liu et al.</sub> | arXiv<br>2026-10<br>📑 7 | [⭐ 112](https://github.com/Jiaaqiliu/Awesome-Training-Ecosystem-for-E2E-AD) | Autonomous driving is a cornerstone technology for the future of intelligent transportation, where end-to-end learning has emerged as a transformative paradigm that directly maps multimodal sensory inputs to driving acti… |
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 238](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

## 3DGS / NeRF Reconstruction & Sensor Sim

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [MCSplat: Multi-View Photometric and Geometric Consistent Feed-Forward Gaussian Splatting for Driving Scenes](https://arxiv.org/abs/2610.25345)<br><sub>Yifei Wang, Wei Tian, Wenhua Bao et al.</sub> | NeurIPS 2026<br>2026-10<br>📑 1 | [⭐ 15](https://github.com/yfwang0824/MCSplat) | Driving-scene reconstruction via feed-forward Gaussian splatting from sparse multi-view images remains challenging due to two factors |
| [DriveWeaver: Point-Conditioned Video Inpainting for Controllable Vehicle Insertion in Autonomous Driving Simulation](https://arxiv.org/abs/2606.31918)<br><sub>Junzhe Jiang, Zipei Ma, Zijie Pan et al.</sub> | ECCV 2026<br>2026-06 | [⭐ 18](https://github.com/LogosIntelligenceLab/DriveWeaver) | A pivotal step in autonomous driving simulation involves inserting foreground vehicles with predefined trajectories into simulated scenes |
| [Pocket-SLAM: Rendering-Area-Aware Pruning for Memory-Efficient 3DGS-SLAM](https://arxiv.org/abs/2606.24796)<br><sub>Leshu Li, Jie Peng, Yang Zhao</sub> | ICRA<br>2026-06 | [⭐ 16](https://github.com/UMN-ZhaoLab/Pocket-SLAM) | 3D Gaussian Splatting (3DGS) has garnered significant attention in Simultaneous Localization and Mapping (SLAM) due to its advances in capturing fine-grained geometry features and synthesizing novel views |
| [NIDAR: NIR-Guided Intrinsic Decomposition for Scalable Scene-Agnostic LiDAR Intensity Reconstruction](https://arxiv.org/abs/2609.36878)<br><sub>Junjie Zhang, Jie Yin, Kefei Qian et al.</sub> | IROS 2026<br>2026-09 | [⭐ 25](https://github.com/Zjj587/NIDAR) | LiDAR return intensity provides complementary surface-response cues for robotic perception and state estimation, yet many simulation pipelines omit it or reproduce it using reconstruction methods that require real intens… |
| [MM-TRELLIS: Point-Cloud Guided Multi-Modal 3D Vehicle Generation in Autonomous Driving](https://arxiv.org/abs/2606.24301)<br><sub>Hongli Xiao, Youjian Zhang, Yucai Bai et al.</sub> | ICRA 2026<br>2026-06 | [⭐ 10](https://github.com/HongliXiao/MM-TRELLIS) | Recovering realistic 3D vehicle models from autonomous driving scenes is crucial for synthesizing training data and building simulation environment |

## Perception: BEV, Occupancy, 3D Detection, Mapping

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [Horizon3D: Sparse Radar-Camera Fusion for Long-Range 3D Perception in Autonomous Driving](https://arxiv.org/abs/2606.31096)<br><sub>Geonho Bang, Geunju Baek, Dongyoung Lee et al.</sub> | ECCV 2026<br>2026-06<br>📑 3 | [⭐ 26](https://github.com/geonhobang/Horizon3D) | Long-range 3D object detection is critical for safe autonomous driving at highway speeds, yet existing radar-camera fusion methods remain limited at extended ranges |
| [DRS-VPT: Directly Relocalizing in a Scan with Vision Point Transformers](https://arxiv.org/abs/2609.12557)<br><sub>Lanke Frank Tarimo Fu, Maurice Fallon</sub> | ECCV 2026<br>2026-09 | [⭐ 29](https://github.com/ori-drs/drs-vpt) | We present DRS-VPT, a feed-forward transformer architecture for foundational image-to-scan registration |
| [Explainability-Aware Frustum Attack: Exposing Structural Vulnerabilities in LiDAR-Based 3D Object Detectors](https://arxiv.org/abs/2606.29963)<br><sub>Chengzeng You, Binbin Xu, Soteris Demetriou</sub> | ECCV<br>2026-06 | [⭐ 2](https://github.com/SecMindLab/Saliency_LiDAR) | The structural vulnerabilities of point cloud-based 3D object detectors remain poorly understood |
| [PointLAM: Local Attentive Mamba for Efficient Point-based 3D Object Detection](https://arxiv.org/abs/2609.21780)<br><sub>Xuanming Shang, Weijia Zhang, Chao Ma</sub> | ECCV 2026<br>2026-09 | [⭐ 6](https://github.com/PointLAM/PointLAM) | 3D object detection from LiDAR point clouds faces a fundamental dilemma: voxel-based methods achieve efficiency at the cost of geometric quantization, while point-based methods preserve fidelity but suffer from prohibiti… |
| [PriorMaskMap: Robust Online Vectorized Map Construction with Biased Priors](https://arxiv.org/abs/2610.39283)<br><sub>Haoming Xu, Wei Li, Yu Hu</sub> | ECCV 2026<br>2026-10 | [⭐ 1](https://github.com/healenrens/PriorMaskMap) | Online vectorized map construction provides autonomous vehicles with essential, real-time semantic and geometric scene understanding |
| [Vernata: Self-Supervised Learning of LiDAR Point Representations](https://arxiv.org/abs/2608.06919)<br><sub>Oliver Lemke, Alexander Liniger, Abel Gawel et al.</sub> | IROS 2026<br>2026-08 | [⭐ 22](https://github.com/rai-opensource/vernata) | LiDAR serves as a primary sensing modality for robots operating in outdoor environments |
| [Towards Compact Autonomous Driving Perception with Balanced Learning and Multi-sensor Fusion](https://arxiv.org/abs/2606.02979)<br><sub>Oskar Natan, Jun Miura</sub> | arXiv<br>2026-06<br>📑 47 | [⭐ 9](https://github.com/oskarnatan/compact-perception) | We present a novel compact deep multi-task learning model to handle various autonomous driving perception tasks in one forward pass |

## Motion Prediction & Behavior Modeling

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [MolmoMotion: Forecasting Point Trajectories in 3D with Language Instruction](https://arxiv.org/abs/2606.18558)<br><sub>Jianing Zhang, Chenhao Zheng, Yajun Yang et al.</sub> | arXiv<br>2026-06<br>📑 23 | [⭐ 154](https://github.com/allenai/molmo-motion) | Motion forecasting is central to visual intelligence: agents must anticipate how objects will move in order to plan actions, reason about physical interactions, and synthesize realistic futures |
| [Flow-ERD: Agent-type Aware Flow Matching With Entropy-Regularized Distillation for Diverse Traffic Simulation](https://arxiv.org/abs/2607.06957)<br><sub>Seulbin Hwang, Kiyoung Om, Dae Jung Kim et al.</sub> | RA-L<br>2026-07 | [⭐ 0](https://github.com/seulbinHwang/flow-erd-project-page) | Realistic and diverse traffic simulation is essential to autonomous driving development |

## Datasets & Benchmarks

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [The Road Ahead in Autonomous Driving: The KITScenes Multimodal Dataset](https://arxiv.org/abs/2606.02956)<br><sub>Richard Schwarzkopf, Fabian Immel, Alexander Blumberg et al.</sub> | NeurIPS 2026<br>2026-06<br>📑 6 | [⭐ 30](https://github.com/KIT-MRT/kitscenes) | Existing autonomous driving datasets have enabled major progress, but fall short in sensor fidelity, map completeness, or geographic diversity |

## Safety, Robustness & Evaluation

| Paper | Venue / Date | Code | TL;DR |
|---|---|---|---|
| [CCFM: Collision-Constrained Flow Matching for Safety-Critical Scenario Generation](https://arxiv.org/abs/2607.04451)<br><sub>Ke Li, Kaidi Liang, Yuxin Ding et al.</sub> | ECCV 2026<br>2026-07<br>📑 1 | [⭐ 3](https://github.com/KELISBU/CCFM) | Evaluation of autonomous vehicle (AV) planners in safety-critical closed-loop simulation is essential for real-world deployment |
| [CADET: A Modular Platform for Evaluating Distributed Cooperative Autonomy in Connected Autonomous Vehicles](https://arxiv.org/abs/2606.04072)<br><sub>Pragya Sharma, Brian Wang, Mani Srivastava</sub> | ICRA 2026<br>2026-06<br>📑 1 | [⭐ 0](https://github.com/nesl/cadet) | Deep learning models are increasingly central to autonomous vehicle (AV) pipelines, yet their integration has traditionally followed a monolithic design where perception, planning, and control execute on a single onboard… |

## 🏢 Industry Tracker

Latest 14 days of news, official blog posts and new open-source repos from tracked companies. Full daily feed in [`daily/`](daily/).

<details><summary><b>Waymo</b> (248)</summary>

- 📰 2026-11-28 [Waymo on the streets of Baltimore](https://news.google.com/rss/articles/CBMidkFVX3lxTE9HRW1tWnlDbEUzM2RhT2Vta2RiQTU3Zm9Jak00NFFDVGlUd1kxRzdpRG1fX1A5TkpCTy1IYTJlWFhWZ0I5ZXhSQi1pSmh0Z3JYNnEtT0gzZTg2VmNCZWJHb3c1UV9vdWNYRnBtRmtjMTlZaWFLMnc?oc=5) <sub>The Maryland Wire</sub>
- 📰 2026-11-28 [Robotaxi Market on the Verge of Taking Off... Which Korean Automakers Stand to Benefit? [Weekend Money]](https://news.google.com/rss/articles/CBMie0FVX3lxTE9WdExydXRKUXdVXzAwSXdjRTRVX3RDOGM1VFd4MmNRaUNBaFhxVWlnNUNxaTdWRDVYZnd1UzlEbUlKVVlydWlZeFgtNjlPdFF4S0I5aWI5SHBLMEZvejRid0I3OTVrRGFnRm1BLTlTTy1wcDUxRHpnN1RGRQ?oc=5) <sub>아시아경제</sub>
- 📰 2026-11-28 [A Denver man is trapping and egging Waymo’s self-driving cars, police say](https://news.google.com/rss/articles/CBMiuwFBVV95cUxPbGtyN2RyS2d6S3JSMDgzSFdxMFhaWEFpajNDMVRGZHV3Qkk3YTY2dldYS3pRakEtUGdCU3VWZlJVMi1ra2pqVlFCaUJuR202SHNRZmlETWhzYk50b0g2U1h1VGgxajR3WHNQYjF4eHVFaEEzUjU3d0U1dlBoajVoOHJaNlhlRGpSYU1jZnNnQ3ROWVNYQ1ZhZUxvcWxGUTd5QVQ1VzF6ZkdQZXZTYlpHcjQ3N2lkcVlFaWU4?oc=5) <sub>The Washington Post</sub>
- 📰 2026-11-28 [Waymo Is Having Difficulty Controlling Its Vehicles](https://news.google.com/rss/articles/CBMikwFBVV95cUxPSWV5bEFNUU9Rdnp0SHZ1c1BHbngzTkNCRFROY3BnNElUdFg5SmlTR053RDZESjhlU1lTWVQxaEdJcEMzMHlaN0N4eHFnaXpJdnRCTEVqbmhwdGVraWVyQ28yckxkUkU0UXRRUVA5SW4xREE3OHpmVEZjZUlxSVBwQTlwUGd3Vk1YdXhZb0FoSFR4bHM?oc=5) <sub>Futurism</sub>
- 📰 2026-11-28 [Denver residents keep fucking with Waymo cars](https://news.google.com/rss/articles/CBMilwFBVV95cUxPUlBWSGF5NDFSWWFiRk16TGVjbmRjSmpndFFaS3ZrcW91WEU1VFoyNE9LZHdhVWZpYTdFNHVXVmo5d25IVEFJTUJ0Z3VTSWtkSW1ESlNRWUJaaHlDcWk1OTk4Um5OaDBRY0hiM1pGbU8xYjEwM1lXbDFJTlpTcXFBRTVKTjN0cVEtbGZQWWJxNnNkb2h2Tmdn?oc=5) <sub>Westword</sub>

</details>

<details><summary><b>Tesla</b> (382)</summary>

- 📰 2026-11-29 [Tesla Robotaxi Bollards: Austin Clip, 0 Tesla Replies](https://news.google.com/rss/articles/CBMiogFBVV95cUxOVG9WSmUxRE5aVjJZQUxFdXVTR00tTUxqazY3N0cwS1FZWjhndUhENGhuWUIwaVRXbkJiVU1RdkZLdkNuYkF3ZEJGWnkyY3BELW1pc0lyN3FkZ1B0Z3E0Y3JDd2dzR3UtaS1pTlU5elFURUh1RWJBSWdfSmlpYVN0TTFrUUw1dFFDOE11TzlfQ3pra0VkSWM1YW1QVGlxQk5oamc?oc=5) <sub>shattered.io</sub>
- 📰 2026-11-29 [Tesla FSD v15's SUPERHUMAN VISION gives a pretty wild look at how AI sees the road. Heavy rain, terrible visibility, and even a camera visibility warning. Yet the cars and driving path are still clearly mapped out on the screen. Reality View builds that live pict](https://news.google.com/rss/articles/CBMibEFVX3lxTE1nTThaLUg4eTZzNHpBMmFwX1l4Y3dudDVsbDQ1VVFGS29yXzFOM0pQTVRtVXgtSmhTSjMycDZOd09xLUVvejNSdzIwS1NmZnJZSXRkeDlnOGx0VUZCVjgzaFlPcU9hVDBUazlWTA?oc=5) <sub>X</sub>
- 📰 2026-11-29 [Tesla firmware reportedly lists robotaxi geofences in nine European cities — Where’s the driver?](https://news.google.com/rss/articles/CBMiO0FVX3lxTE5ScFlGcmpNYWNQbkVONHlLcHJYMC1nUDRYRnpGNmF5OWtsNS1oQVBZalgwVDZoTUNwQWRN?oc=5) <sub>Howl.Link</sub>
- 📰 2026-11-29 [谷歌改版，取消标志性搜索按钮；马斯克：特斯拉FSD 将推出「点到即走」；《GTA 6》首周收入47亿美元](https://news.google.com/rss/articles/CBMiTEFVX3lxTE9fNkh2RDN6TThHWDYxeFdpeW5haHdKeU03WVRuY2Rld29hOFNYT2kxby1PLXVrSVVRamx4QlczUGVpUEZ0NnZQQkRybzM?oc=5) <sub>极客公园</sub>
- 📰 2026-11-29 [像在跑 GTA6！特斯拉FSD V15 实景视图上线~FSDv15 马斯克 智能驾驶 #特斯拉](https://news.google.com/rss/articles/CBMic0FVX3lxTE9MMHcwbDFmdDlNcFBvRHF5QmZnLW1FWGNJMkh4eEhRZk5iR0tyR1RRd3hhVXNoU3BmbC1FYWl3ODJ0cWQ3SlZoZm91b05KcHZ1VVdoMmQyU2o5SmRibWhwamdINFBjTEs0LU1teWRQbGdablk?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>NVIDIA</b> (226)</summary>

- 💻 2026-11-19 [NVIDIA/nvidia-linux-utils](https://github.com/NVIDIA/nvidia-linux-utils) <sub>GitHub</sub>
- 💻 2026-11-16 [NVIDIA/scadactl](https://github.com/NVIDIA/scadactl) <sub>GitHub</sub>
- 📰 2026-11-28 [AI Data Center Investment Sparks PC Parts Shortage; 'Chip-Tech' Trend Drives Used-Market Search Volume Up 90%](https://news.google.com/rss/articles/CBMidkFVX3lxTE5ESk91WDgzWVBONGZjQTVNZkczbHZ5TE9DQU5taGJpZ3Mwc2lOWnpHYjVfTVMtdW15V254bzNodWZneS1HN0NpLWNnOF8xbFdLSzZma0xfbEtTUTJZTk5rLXF3S1FvOHVNT3hCejk0dGtfQUI4THc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-11-28 [Embo comes out of stealth with a $110 million seed for robot world models](https://news.google.com/rss/articles/CBMimAFBVV95cUxOWVVVdjJPNmlMMWdkZzBKNDhVU2RVTzROTF9sTXBZdm94SFN5VVQ1QU8xZTlEbFZTeFA0NE4xZVd4ZGUzWC1QaEw0YzRidXBid0xMRE54MGJXbHNESmdJUlZNX2c4ZFR0cUREZ2Z3ZE8wNTExZ0ZWNnpZN29mQzd3bDVWNllmb1YxSFBzVWFDZWJXd0ZkWVdKaw?oc=5) <sub>MLQ.ai</sub>
- 📰 2026-11-28 [Nvidia says its GeForce driver fixes a bug that could keep writing to your SSD in the background](https://news.google.com/rss/articles/CBMihwFBVV95cUxOR1czMGp3UXNob0JXUDZYNmFYSGVJYlpCWXVXaHBvdjExdV9TOEZSc0JnR0dUcGlpUHcwUVpFT2JqUUVjSmdHSWpoM1QwcjBoT1R3VEJlWXhzOURUYW43bWVGaktPdmJZaWpYNUVuMGFoX3VGTThXeW5vZGwxYWVIWDFBUVB4OHc?oc=5) <sub>MIXED News</sub>

</details>

<details><summary><b>Wayve</b> (26)</summary>

- 📰 2026-11-29 [Book an Uber and ride in a driverless car. Science fiction? No, reality. In which cities are robotaxis available?](https://news.google.com/rss/articles/CBMi8gFBVV95cUxPdHBKMUVrMWMtMGZKTWVoV2ZjS2ZvVUFNUUo4bjR1ejY3SmpiNnJndW5SX3NQUDEtNGU0eE1ROS1uUWtjZlROcFNhYmJOSTBIV21BRnFGbVRUazVVS1BkNHRrVG9zUW9mX0hZU0diQlFWYXVjOW80RTV4WGVFT1NmaUxXdG50U3lTZHlYQ2dMclpOX0t0VFJUT3hLU0o3M0xocGVYb2JDVG1vRk1jQVVGZk8tRVdNWjZWWnBGVi1NZThmQ2lTSEstSVR4Q3JwRXZNUnNHLWlMVVhpWnZ6NFhwZmZfNkhRMDRnVkgtT2NiemhPZw?oc=5) <sub>The Flight Club</sub>
- 📰 2026-11-26 [Transportation: Europe’s 10 most-funded companies in H1 2026](https://news.google.com/rss/articles/CBMijwFBVV95cUxOaGZzS19fUHdTZm93NGdZVU5oMGFmR2lOV3dvSFR1bTNHM0RMR3lyQzVKRnl2Rmk5eFRla0puMWtQaW9TbEhRN3NzVzV6RmNnVE42SlZTT2ZLZDVqaVk2R29hRlVKV3BRX2lJNHZhMzdYbHhWRXktVWFTSFJ4VjVjV3A5YXFWMVljeEI5X0Zkbw?oc=5) <sub>Tech.eu</sub>
- 📰 2026-11-26 [Why data, not distance, may determine winners in autonomous driving](https://news.google.com/rss/articles/CBMif0FVX3lxTFBHem93SFVRQXJ5OTdlSXNqY0xwTWpGY054cmdBVThPNU9LRXVRdHItSjhuLUV0MUZlQUM5a3NVM3AtWHZJZDM5ZHpLaVlIVFdOUi1fOEdybDZCck42Sk1pTDZPaUt4OGxOazFUUFdVRlpBX2dwSExjaFRXem1SUXM?oc=5) <sub>Automotive News</sub>
- 📰 2026-11-23 [Autonomous Driving Software Market to Reach USD 6.78 Billion](https://news.google.com/rss/articles/CBMinAFBVV95cUxNZFVjLThIaVVwbm1rWlBYT2IzMDFFZEF6LWVzaWY1YTR6b0JLeDBla0VacjF0dEtpQjhGblZpVjUyZV9ZM3lSS3UwdFdtYmp0dm15SzdBZnpEemNqMlcxMXZ4TnVDV3FqZjNCOGdWNFhBRGFUWVNlV2poZHFkdDA1OEY1QlZaZzZ6Z09QQWtTRDQ5WGxyV2xmbEtxOHo?oc=5) <sub>openPR.com</sub>
- 📰 2026-11-23 [Mercedes gets edge over Tesla in race for self-driving success in Europe](https://news.google.com/rss/articles/CBMihAFBVV95cUxNREhrZGszRlNBUzFxbjBURFBhQldOMDFiOGV0TVNMWWVuYjA5dFdCTGpGV0RCMlJJczEtWkd0eG9YRnkwZnFVTFRseC1iT1lBM2w0LUlUVFhqdk1ydU1vWDRPVGZfTlE4SnRSRnZZTkMzVzdnVFJTM0dobnRKRG1jOV9Yb0w?oc=5) <sub>Financial Times</sub>

</details>

<details><summary><b>Momenta</b> (131)</summary>

- 📰 2026-11-29 [【视频】好开爱开离不开！不止是宋茜，80% NX7车主都在选择Momenta智驾](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9WdUlMWUJoYUc0VFFXQjZkM0N1UWpwcEU0LXZXQ0M2VW96SjlNWkM5a0h3NG5lal9OX25LN2g3MFJORlUzUzB1OXE2cHJhRTRPUHpqWEFXVDByZw?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-28 [奔驰纯电GLC标配Momenta智驾？别被表面合作骗了，真正的看点在800V和25.49万](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5NWEVuMXFGb1NubDFUNjh2TWFGZ3c3X0xtTFkwSWlTeFcyREh3MXk2bjBISUJFcVNWNE8zSTdQNExwNWlxREVpakdnUXpOZzh1eGhmT1BpaFJkSGc?oc=5) <sub>网通社</sub>
- 📰 2026-11-28 [Guangzhou Auto Show \| All-new IM LS9 Confirmed to Debut on Dec. 10](https://news.google.com/rss/articles/CBMi0gFBVV95cUxPd1ZFODZTbWsySE5XeEtWcm5OdEg5WXQ0OFF5ZkUzYlVfN1p0MlNOeExMNWt2ZTNUS0lDVDBPM0xqTnhWU21mUmM5bHhuc1dfeDMxUmpTN2FNYkNidm13dXI5T1JyODNSY1B6M1hpaGJ3aF9oeGd5bW5saXVQWkpKVi1Gc0FDeFhwb0RMbS1LcWs4Xy1DQ0RZV2hSYWpfMkh5MHhBOVBCWnFacTc2cXhWS2RWRDhZMC12SHFHR3IxeGJQUTFTT3RWSHlUczFRYlZxRmc?oc=5) <sub>Gasgoo</sub>
- 📰 2026-11-28 [荣威家越07搭载Momenta R7智驾，硬件比宝马iX3多一颗激光雷达](https://news.google.com/rss/articles/CBMif0FVX3lxTFBxTG9pMWJrNjBCRy1SVEdWcWxGQnJqbUlfVmxMMnYyUXg4SXlIR0hjS3FqSXlmQzhXZDZQd3N6TWhuc2RvemtqNzJJeUJmTmg5X0tacS1hcTBWeXNETHpkQTBiT19paHNaZWc2dHI3UERNSGduakR5eWxUOFpYa2c?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-28 [【视频】800V+5.9秒破百+Momenta智驾，家越07纯电版有多卷](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9zcnE1SGZqdjE0eGxKQWt0SWlVMkpRT283ck42RUVlVDFHMEliVG9SeFQ0V2o4dHpRbUwzX051LURmaFQ2SlFwVzdfVklyZWFBbVZ4ZXhJRi1FY2M?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>XPeng</b> (254)</summary>

- 📰 2026-11-29 [登顶Waymo智驾榜单，12个SOTA：小鹏拿出了横跨水陆空的跨本体世界动作模型](https://news.google.com/rss/articles/CBMiTEFVX3lxTFAyUVBRMWxsRnlYM09zc1RBZDJidGtIV3h3S3ZjWC1uWlFGbGVFOG9aSXF4LW9QTUIxcEhKbFpXUjNBU1ZXSEdleWR5WU0?oc=5) <sub>凤凰网科技</sub>
- 📰 2026-11-29 [小鹏P7二手25款值得买吗？准新价跌至13万，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMickFVX3lxTE9DZDktY2NUOXF3bEV5eE9LWU1TN28tdE95bUZaaWFvNEtRRHRmYVBrdzBoU0IzZGVJSGxkRzM4S2JrM25xOFJyX0tCT19BUkFGM013MVNLSTVUZFYxVmVDZnIxSk1XUEg1bk16QlZuSUlGdw?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-29 [13万、15万、18万、25万、30万，值得买的五款SUV](https://news.google.com/rss/articles/CBMia0FVX3lxTE0xWmZmN3lfMlFRYmVMYzNLUVFCQWJmRjBDeU1QQi16M19qdElIcWk5aDV2bzB0bG43eEdzUW5wS0RQcERycWNXdDlPUEFXQndPbDg2c3RTRGxMNkFzZ3dUbThXejVKNU9uQUNN?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-28 [广州车展小鹏展台：机器人真来上班了，车只是背景板\|IRON\|小鹏\|MONA\|广州车展_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE8zdVJEVTE3UFR0WXdqakp4R2ZETE9lR19zWW1PV3EwRGQzYzA5SG8tOFlTcm9fUXB4ekxYckZhNjRRRTZ3bXBwZGZ6SEd0bm1VZmtpbzQzRHNvYWhQYkdfRWxFRQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-28 [小鹏MONA L05和L03怎么选？13.98万起，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBWS2phdWlKdkRGMl9fSkNPVlJMdGpuTUpnSUxLTUZSVVRNenNTSTNXUjRodUhwRlhDWHdqR2drU3NOYk5KVnR4Q1B5ei1SUDF2Zkt4TEZnQzVwUzlnbkhJ?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Li Auto</b> (172)</summary>

- 📰 2026-11-29 [豪华纯电MPV怎么选？奔驰VLE vs 理想MEGA核心参数对比](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1aYWJSczktM2E3MGN1UVduSDBheGN0UnJNMTBGTVFHNWNrRkVtMjM1M3AyUUF3VHduajFRZHp6MmpTZFNvbllZd3ZIdU5nSEdMZmlEcGRjRHJVWGc?oc=5) <sub>网通社</sub>
- 📰 2026-11-29 [【视频】理想汽车理想L9 2025款 Ultra 智能焕新版](https://news.google.com/rss/articles/CBMiW0FVX3lxTE95Rm5DUFNDVll3SC1TZzlQV3dmcTM1Tl9NRzVOVllrRnhGMlhnQ3J0VWZiT2Nyb0daSUtFQ0c3RWwxYUFvWWs4YVotNTB3ejlxTmhGUW1VT2I2cDA?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-28 [Are Automakers' "Competitors" About to Change?](https://news.google.com/rss/articles/CBMipwFBVV95cUxPMG5rb3I2RHA0Qlh5WjNtTHZGQnVVcGlHWjRKXzNoNlF5eE9RTm1UXzlYemUtNkdxMWRoQ0RQalQ1eGN0QmZrYkR3Z20yTW5vOU55Z2tEd1pKMV9GSGhWLVVkNUg3SXc2TVpOdy1EZG9Ud3VnWEloc1hMd0hheW1jX1NrVWs0akNwWnFtTmwyc1MyRncybW53SVBKdnJ4Ymk0U0wwdXNwWQ?oc=5) <sub>Gasgoo</sub>
- 📰 2026-11-28 [Li Auto is coming to Singapore, but do we need another Chinese EV brand?, Lifestyle News](https://news.google.com/rss/articles/CBMimgFBVV95cUxOd3U4OFJOanBkTXBJOTFuWjBlOEJBbHh6d1N6cktJZEFmdmRIMFpqVHVVNU1QOVQwVE9RTjNJUENVeWphUU45ZkhueGpHaTRSdnBaQ1RFUXE3bEV3UmdzRWNJc3lWa2kydXkzQkdfUEJreDlYWldueWFISmNkdVpvZEJnTXJtU0FUZTRESm4wUW91c2pYOUdEMWlR?oc=5) <sub>AsiaOne.com</sub>
- 📰 2026-11-28 [Huawei Qiankun Tops Guangzhou Auto Show Buzz as CATL Expands Battery-Swap Ecosystem](https://news.google.com/rss/articles/CBMidkFVX3lxTE1GWU5zTFo3Mm1ibWZZdkEwaVBWU1Y0LUVReGlFUVo2U2hGRnBHeE44RmJ6QmswLVVjZkdub0plVzgzQzZfZ0JraVM2dm1LVFozd1B3YjVud0hRajJLeTJESUVPOXFzaVB2WGRvdHBfQ3FQOG5MNnc?oc=5) <sub>BigGo Finance</sub>

</details>

<details><summary><b>NIO</b> (211)</summary>

- 📰 2026-11-29 [Nio delivers 170,000th third-gen ES8 in Macau, latest 10,000 units take 37 days](https://news.google.com/rss/articles/CBMid0FVX3lxTE5NU0N4LVNtSm9XUlppbWJWMkktdVBzUFI5azJqQWJoNWYtQ1p6cl9MT0txQ2t3ZWFxWjZLRFpERGFKQno2UnR0b2xtM2hUZUM1c3Z4cVBZQTltMHpxbUgzQ0xwZll3Z2p1OGRnTUpFVXBmOHdOSG9v?oc=5) <sub>CnEVPost</sub>
- 📰 2026-11-29 [China's 2026 Guangzhou Auto Show: EV Startups Shift Focus — NIO Brings Three Brands Under One Roof, XPeng Deploys Humanoid Robot IRON](https://news.google.com/rss/articles/CBMidkFVX3lxTFBPSXVlOElCdzZZTVZ6S19DZnh5Z1lCdEM2X3dSdjJ4X2REMGMyY29vczBxZk1XdV80S3RDOTE5a3dTMV9NQU5xS1RNejNzYmR3ekprdnBLbWtzMi15WjMzYlhNb1h6UlZEbW1falJJM1N5TGRMX1E?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-11-29 [【视频】2024款蔚来ET5 75kWh](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9vOFgzWGFJZGhTNmZWT1psMUJ6VC1za3MwVE84akhBb0xyUkZLcGcwemxyQTJoRTRIdUdWSzdQTjVwcEpxTGJHRlRoelBzOHYwZUkzbkpLbWl2SEE?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-29 [【视频】蔚来ES8最顶的特别版，比签名版贵1.2万值吗？](https://news.google.com/rss/articles/CBMia0FVX3lxTFBsXzliM2FEVEhtVWw0dy03YS1HVTNfczBkSW9WTHJGWVZQYWtXYXNkRk1Vc3VBWjdXZ3l2aE9xTEw3TjdxYmdoUmdvb3B5UTRTdmZaTXF6aC15X2FKMFFyTVVUMllldnMwZGZF?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-28 [What Chinese Designers Say Will Sell With Americans](https://news.google.com/rss/articles/CBMijgFBVV95cUxOMXNCcDNkU0Rub1dld1FKalBXY1BRZ0w1blZUaGJhQUVIaXVJczB3S3JaakJjdEUwRjRWQlUtbUpNYUh6UzFkVF9hVVJFUUprNzRWMl93cjBnQ3BNcUFkQVZxeWhUWWh0YldaeTUyS3BaM2dqbV8wa1pFNUNQNW9IdFV3d3paUEs0TG5KLV9R?oc=5) <sub>Jalopnik</sub>

</details>

<details><summary><b>Huawei</b> (373)</summary>

- 📰 2026-11-29 [Nio delivers 170,000th third-gen ES8 in Macau, latest 10,000 units take 37 days](https://news.google.com/rss/articles/CBMid0FVX3lxTE5NU0N4LVNtSm9XUlppbWJWMkktdVBzUFI5azJqQWJoNWYtQ1p6cl9MT0txQ2t3ZWFxWjZLRFpERGFKQno2UnR0b2xtM2hUZUM1c3Z4cVBZQTltMHpxbUgzQ0xwZll3Z2p1OGRnTUpFVXBmOHdOSG9v?oc=5) <sub>CnEVPost</sub>
- 📰 2026-11-29 [聚产业之智，筑底盘之基｜引望发布OpenChassis智能底盘开放生态平台，携手产业共赴自动驾驶新时代](https://news.google.com/rss/articles/CBMidkFVX3lxTE5BS200eEVvSWF1UnM3ME9ScEw5NTh0aXF1ZlA1Q083M0FhWlRtR0wtZTFZMjdOdlJrZjRKTkFYV0JiNDgxNTEzZEZhVHg1NUV3OGh2QXpFdE9CZW9mclRfbXVKbjdnU3Iza0E0WldNS24yd0pIVmc?oc=5) <sub>新浪新闻_手机新浪网</sub>
- 📰 2026-11-29 [华为乾崑智驾生活圈预计2026年年底支持全国40万个停车场便捷缴费](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9oYlh3cnhSeTBVdkhBYjlRdTY0S0JFcVZROUM4Q191T2EzbElHR19fX0JhUDdjVkstS0FpZFVTYktoMWhMSTU4N25YLTJhb2tQcGJGR080cmVDeTA?oc=5) <sub>网通社</sub>
- 📰 2026-11-29 [四款方盒子SUV智驾横评：旅行者7油电同智，猎鹰500与华为乾崑ADS 5如何选？](https://news.google.com/rss/articles/CBMickFVX3lxTE5oM1ZIcm9KUmt0VnVjeExYUjR3ZEJwMVhuSEx2SzJWMm5HZ0dweFB5S3pBZUVpUDI5Qk1XaVNyY0d1OHB6WHd0TEJ1ZWEzdGtyc0VTc3N3U2FvckNuVC0tNDI3alVSTDVla0V2S3o0RzdNdw?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-29 [【视频】广州车展挖到宝！14万级上华为乾崑智驾ADS 5 Pro的家用方盒子](https://news.google.com/rss/articles/CBMiW0FVX3lxTE53d1FtN193bUNVWVN1Nmt4b0NiSDFibG82bEczemROR3cwUy1fbW1ZWDlGLWg3dE8ybEttbV94QzdPb0lNekZVRWNSZUdtdE1wZmNZd3QyeTd5SHc?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>Baidu Apollo</b> (54)</summary>

- 📰 2026-11-28 [L3级自动驾驶正式上路，测试牌照超2万张](https://news.google.com/rss/articles/CBMiXkFVX3lxTE4tYmRNQi1Ea29zZHBYV2hWS2wxemJyb0Jlc1hNVGxZNjM5emNTdlk4bmZVXzJ5NlFaQVlFeTdITDZDcU1IdnJYWGpMcjJJMnRPZUNXQmlrLXFwT095X2c?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-27 [Competitive Analysis of Autonomous Vehicles Market: Waymo,](https://news.google.com/rss/articles/CBMilwFBVV95cUxNQjdpUFNMQzN3REM5ekNZaV9JUlU1TlFZWWtKb28yNTNRaHFHVjNWM1RxVl9NbDA0Yl9TWGJlOVF0WXVPVHV6VE1kSXJOaEVYcFVFb3RYd08xb19JWFhwUENlaElmV1ZVWjJuMzg4WTJRM2piQ3dUSkhrSHQwYjIxNUc0N0IzcWZtdXlnbnFhUW91eXJXYW0w?oc=5) <sub>openPR.com</sub>
- 📰 2026-11-27 [百度萝卜快跑Q3财报：深圳全无人订单环比增约170%，武汉模式跨城复制仍待验证](https://news.google.com/rss/articles/CBMiVEFVX3lxTFB6Sk9TQTE4UklmeXAzSC12b05nckJXYW11dEZWNTJoNnRHVXVuc2NUdnluc0ZIOEVFMkhkZzNkV0VLc2JBcWFxV2lZNUhodHJmb1RRbQ?oc=5) <sub>虎嗅网</sub>
- 📰 2026-11-27 [US and Chinese robotaxi markets enter explosive growth; 2026 output value gain at 100%; estimated total at US$850 million](https://news.google.com/rss/articles/CBMia0FVX3lxTE5pSkZtLXVFOEgxMnotMWxJOTNtQ3FHRjdHNjR2LTc0TklSbXp1S0k5S3FtSEY5NmtNWlVPN2xZaTNxTmxiNWxLSVc1SVY5UzZnNl9mZ2Rsazk4SDFuQVhMR0Noa2VvT2VCR2RR?oc=5) <sub>digitimes</sub>
- 📰 2026-11-27 [53618 6万人的体育场，场均不足3万 ​](https://news.google.com/rss/articles/CBMiY0FVX3lxTFBjZjNrTWZXejYzWXBCV1c0dFlaWlFrYV9VeG1JbzNNTWh2bklMdW9KenhkMTY0UHktMnQwcmRnMnBhdmYxcjVDc0FodEpDcHNBU3lBYjBtTEl1VGxrU1lSblgtZw?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>Pony.ai</b> (160)</summary>

- 📰 2026-11-29 [[Star Test Drive] Riding in a Robo-Taxi: Experiencing Commercial L4 Autonomous Driving on the '7th Generation Pony'—Navigating an Urban Area 1.65 Times Larger Than Seoul](https://news.google.com/rss/articles/CBMigwFBVV95cUxNeTgwMmxxVGdqSlZ5TnQ4cUhoOGlFMHFyWUY5UWZ3OHJSZ0xTTEJpNWMyVFJHUmJOSVhrY2k3MmNQaVAwbnRQek9NTFV5cV94UlFQZGF6ZHdjbDhJbmx1ME5UYzBCMTV6Zlk2LXdlQ3NKeEEyU2djQ3h0Qk5QZ1FTWjFYaw?oc=5) <sub>스타뉴스</sub>
- 📰 2026-11-29 [Book an Uber and ride in a driverless car. Science fiction? No, reality. In which cities are robotaxis available?](https://news.google.com/rss/articles/CBMi8gFBVV95cUxPdHBKMUVrMWMtMGZKTWVoV2ZjS2ZvVUFNUUo4bjR1ejY3SmpiNnJndW5SX3NQUDEtNGU0eE1ROS1uUWtjZlROcFNhYmJOSTBIV21BRnFGbVRUazVVS1BkNHRrVG9zUW9mX0hZU0diQlFWYXVjOW80RTV4WGVFT1NmaUxXdG50U3lTZHlYQ2dMclpOX0t0VFJUT3hLU0o3M0xocGVYb2JDVG1vRk1jQVVGZk8tRVdNWjZWWnBGVi1NZThmQ2lTSEstSVR4Q3JwRXZNUnNHLWlMVVhpWnZ6NFhwZmZfNkhRMDRnVkgtT2NiemhPZw?oc=5) <sub>The Flight Club</sub>
- 📰 2026-11-29 [【明星试乘体验】乘坐“第七代Pony”Robotaxi体验商用L4级自动驾驶……在首尔1.65倍宽阔的城市道路上行驶](https://news.google.com/rss/articles/CBMigwFBVV95cUxNNVFBaVFITnNYSVVPQ28yUEotSlVIUFVoRElEdU5Hem5LTVJ0dmU2VVdSWWIzR2VSTEc3YVNuR21vZllGQnFNUnNyZWhzZ213NHplYnVmQWdydVZVdVhQRldDQVhvT0hTcjY1bFlKdkhwMGRKbmZaQmlHZUZHbE1GSjFaQQ?oc=5) <sub>스타뉴스</sub>
- 📰 2026-11-28 [Bolt launches autonomous ride-hailing service in Luxembourg](https://news.google.com/rss/articles/CBMingFBVV95cUxNcW1oN0d6V3NQbEtEY3Y4c2t5Y2R5TVZMRG90dXNXNHZQQW9QaC1NQ0NkRjNZN0tacml1YjBHQTNHUkotM2Q1UGxjOWZEN0RCM3paZFhGQUNnbGt1N0t3YWdscEhmRHhGWFQ2b2JUYkxmMi1EV1BJMzVTWXpuQlpXd0N6RUxJWUlUVmd2RzVuX1ZlSGpHbmNBaU5ES3hYUQ?oc=5) <sub>electrive.com</sub>
- 📰 2026-11-28 [From AI-Assisted Driving to Robotaxis: How AI Is Reshaping Mobility](https://news.google.com/rss/articles/CBMisAFBVV95cUxOUE13RHVNWnN2RmlPLVFob1dvWFQ0Q0wwRVVGUEZWaTkyUUZDbjU5Y2ZZaGNHZ25XQm5ObmRWZUR5Tll2YmJjTW02N1BBNWxhNXdPVlhpRllaX3RmYklyVmpMcHB4M2tVeDhFYzVYODBLN1l0eGZOaVhaOFQ1b2J5dkZfcmRrb3RtS1dUbWpqUElqTGlyaEtydUJ3THR2c3BEdWlLdzFsTkYzakgxSFNzUA?oc=5) <sub>تین نیوز</sub>

</details>

<details><summary><b>WeRide</b> (142)</summary>

- 📰 2026-11-29 [Book an Uber and ride in a driverless car. Science fiction? No, reality. In which cities are robotaxis available?](https://news.google.com/rss/articles/CBMi8gFBVV95cUxPdHBKMUVrMWMtMGZKTWVoV2ZjS2ZvVUFNUUo4bjR1ejY3SmpiNnJndW5SX3NQUDEtNGU0eE1ROS1uUWtjZlROcFNhYmJOSTBIV21BRnFGbVRUazVVS1BkNHRrVG9zUW9mX0hZU0diQlFWYXVjOW80RTV4WGVFT1NmaUxXdG50U3lTZHlYQ2dMclpOX0t0VFJUT3hLU0o3M0xocGVYb2JDVG1vRk1jQVVGZk8tRVdNWjZWWnBGVi1NZThmQ2lTSEstSVR4Q3JwRXZNUnNHLWlMVVhpWnZ6NFhwZmZfNkhRMDRnVkgtT2NiemhPZw?oc=5) <sub>The Flight Club</sub>
- 📰 2026-11-29 [【视频】凭啥每三分钟卖出一台？10万级埃安i60把参数玩成生活](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9wZkVKNW1FX3ZINkwtSW5wdzZXeEowdlhiWFlSMVN5ck9tdjEyZ0l5aXdQQ0FHd05TUm1vZjFWUFZpb05naWduTXJFUWlXMzhMQ04taHcyV080VU0?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-29 [中国公司全球化周报｜商米发布商业物理AI L1-L5分级体系/ 淘宝成为韩国增速最快的电商平台-36氪](https://news.google.com/rss/articles/CBMiT0FVX3lxTE5ubm9wcmJTOFRHRTd5Y0NvdE1aaEZqRkNpOWphS2dpNzlqVl82V2RtZmFyRk5ZM2FOdGVWS0xneWtGWURpd3h1NFpUdEhSVEE?oc=5) <sub>36kr</sub>
- 📰 2026-11-28 [WeRide: Q3 Proves The International Robotaxi Inflection While The Market Prices It For Distress (Strong Buy)](https://news.google.com/rss/articles/CBMi3wFBVV95cUxNZkx6bUw4aVBabnV6NTdVRVA5WlpEZHdmc0JSWWs1TTlwMWZDT19lTEpQck9WMzZteFQ1ME00UFltS1NDZm9QZFR0ZU1lZkUzZGJpdFFFbmJGU2t3UGtfaEJHaUVIOFFXZm0wTjJpMmVsdjRITkI4UDRYRmhGY2ZxbFZ6engxTjB3VjJybXlnd1ZRMDVtLWFWVFJtRzZFdjdyU2lkTEo0TGEtV0w1ZFhhVjhDdGVyZFFfNllqZlBQUE5wM1VsRzA3NWhYZFdyWWl1Q2Q2ekp3ZjZjSkVlUUNF?oc=5) <sub>Seeking Alpha</sub>
- 📰 2026-11-28 [China’s smart city deploys driverless buses after more than 12,000-mile testing](https://news.google.com/rss/articles/CBMilwFBVV95cUxPb3VPT19td2tmc01QVUtmT2NTOEl1S0ViY3Jva2YyYmpMTmdJVmZ3cU1NVUZTeXdEOE43TWhXbDFuZE55THU3MTRLZjNrUGRPR24tS3B5SkhBZjZINXBCTGNfc3B5M1h3cTJSSk5YUG5rWkFESkVSVnA3NlFkLXg3S0VuUURvUWtQWEhkemlqRVNXQWRaNHU0?oc=5) <sub>Interesting Engineering</sub>

</details>

<details><summary><b>Horizon Robotics</b> (149)</summary>

- 💻 2026-11-22 [HorizonRobotics/holobrain-0.5-homepage](https://github.com/HorizonRobotics/holobrain-0.5-homepage) <sub>GitHub</sub>
- 💻 2026-11-22 [HorizonRobotics/HoloBrain](https://github.com/HorizonRobotics/HoloBrain) <sub>GitHub</sub>
- 📰 2026-11-29 [三款方盒子横评：当方正造型遇上高速NOA，旅行者7的油电同智为何值得细看](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBsSTlpeE9MdUhGS3ZkU3BCeVNYMXVSQVI4V1p3bEdyOE9XbnQ4UHFudmk1TE4yZk5pUnZjTVIzRG04WDExYkJTQnNlLWRTRTk0VHlEbVkzVTFWSDluZTg0?oc=5) <sub>新浪网</sub>
- 📰 2026-11-28 [SAIC Volkswagen ID. ERA 8X Adds Ultra Version, Limited-Time Price 249,800 Yuan](https://news.google.com/rss/articles/CBMi0wFBVV95cUxORVZqd1RfUW1MbGZFRnhjdmU3aDRSR0dISUVqVWFIWDRDNUtoX3J1QTJtdW5yRG84Q0dkeFZjYVI3Y2g4NUxoVUdTOUdtX0EzZWFpLUxmTDBFSkRVRnVWVmZuOWQyMXhXaGJxMTg4dFdYaXhuVkNoME9JTlFqWEpBaUZON1RsZVVnZnFtQ2F3WUtBOThncEhzUWEyRWszNkJKUXBwQkJwMi1LRHYtd056Z2RXR1l2empNV2JVNmxzVzFhU1BEUGJmeFJWS0FPZU1sMGpj?oc=5) <sub>Gasgoo</sub>
- 📰 2026-11-28 [FAW-Volkswagen ID. AURA T6 Cumulative Orders Exceed 50,000 Units, 20,000th Delivery Completed](https://news.google.com/rss/articles/CBMi5gFBVV95cUxPa2MwcHhFS2c1X1lNZTVqcU5nTEVOTjhJWFgxc2hBd1ozMVVPRE5raTRzajEwLTNEeTdtdXhzOVdld0hKOFhwbER4eTdGdGY2d1dPaTNsU3dodjJLdDB2azVGdEJ1aGNjU1ZjQnRzTVJuR05sTDlGeURKRnZKa09Ba1VhZUF3XzV0QnQyRDRsQTBwS1JQVy1NNWhRMHRRTE43blpiZTJVSkFVSDQwRjh5eUw4MzhuTGl5d0V6c1FNYmw5eTdhbHl1Y2NXczlMcHVMWGQyeDJkbG55RVpVYl9PaXJzMWM0UQ?oc=5) <sub>Gasgoo</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (16)</summary>

- 📰 2026-11-28 [顶尖澳门彩098258联名空调亮相：以冠军品质定义智能温控新标杆](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBXWkNXS0UxcFBzX2pVV3dBcGVURVpmVUk1RlVKYkZtWUkwVTRvSDdaSmxTdUVFcE9TaW4waFE3SFpSeHdSWEkxWU1FeENLYXFrUVNZ?oc=5) <sub>集微网</sub>
- 📰 2026-11-27 [元戎启行的这个RV方案感觉已经很接近特斯拉FSD V15了[哆啦A梦吃惊]猜猜看哪个车型会首批搭载？ ​](https://news.google.com/rss/articles/CBMigAFBVV95cUxNU2l1S0NlMGl5NTZ0VTFfbFpmdVd4VlVndU82YkFrRnZYeFR5dmxSakc3OWJqalM3Z21mX2x0Y2xoNzBRRXJpeG55SXlNUU5NTFZBNDNzRDYtelRLY1NqT3ZZdFE0Zi02aWJ6U0lvU0xuLVBIc0k1WktCamd6dnEzTQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-26 [特斯拉Reality View引关注，元戎启行发布深圳街景渲染视频](https://news.google.com/rss/articles/CBMigAFBVV95cUxOWXVweWkyU3RMMW1URnhrSHJBWkdfLWtVbEdUUkRjd0tPZUM2WDFybUVmRjcta3MwWHRWYjA5Z052dG1DTDFrdFJMRURXdE9KeGM0NWF3UUNNTDl6STZnbkRaZjdFRTJ4cS1mZE9EemxUd01kOERvaVUtS3VYWjdraQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-25 [特斯拉FSD V15 Reality View惊艳 元戎启行同类技术曝光](https://news.google.com/rss/articles/CBMic0FVX3lxTE5jNldwNDBLcDU5OVNNckN3RzhlMXVZdFJ5a2haZXpSTHJsc1BqcmRSRUd5eWlyRVZVcnUycU1VT0ZHancxaFZ1eXVxTmxDVVlkc2llODB4ME9fVmVDMVJ3dTA4ckRRV0hSMGMtbjRQUlV5cDQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-25 [特斯拉FSD带火Reality View，元戎启行早有技术储备](https://news.google.com/rss/articles/CBMigAFBVV95cUxQbVpMVEdmdnJxblRkVjdEODU2Y3BYZkdYMElDU1BKS0x5Sl9sR1M0bGFWQmRhNEQ5dGhYYWNWd2pBQmVyX3ROQ183c0x6NmI2X3Q5NFdQZHZjUFNXMWNoYW1WRzJ5NE9JTFAzX0VaX0VFcURsV1VqcXk0ZWo2Ny0teQ?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Mobileye</b> (14)</summary>

- 📰 2026-11-27 [Why Automakers Are Shifting Autonomous Driving Budgets Toward Edge AI in 2027](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNeTV1TFRGQjVlTkc0TGVaOGJ1YUJxOTFER3RQaFFTU0Fab255RWJlRUFKRjN0MmhjZHFNcVlQbjRTbzNBUnZ1MkxFTF9wY0ZYY0pscXRuWDY2SHFCZG9jakJRN1lUM3lGMmVvaDFLb1ZnNmFraS1CWDc3dnAwVmdfX0Z0Wk1IZlc3ZUd5dXY5MVlLeDlxQjl6MHBzcm5WcUZzbTUtU1NFZmw4dw?oc=5) <sub>The Weekly Driver</sub>
- 📰 2026-11-26 [Has Mobileye Global (MBLY) Fallen Far Enough To Look Undervalued?](https://news.google.com/rss/articles/CBMi2AFBVV95cUxPbmdYOTJyc1VLTFNOTDR3eXB4alExa1VIazR0UlRlWW9JeVRPYmZ0LUZCNnNyRkdrc3lKd1hLWU5nX293QUZadmU3SW9KREtzWjIwemhpaUpzMTNCN0F3ZDFGcHNZaU1OZkJxM3ZKTVF4ZVRwZ0Y3aElrQlVvcVBOMi1yRjhTWTZsak1hVExvdkpia3JmZDBKRUxRQzV1bWdQM1dXTHdHaFlFQ21kTXBWemRrMklERzdOcmdaNjNJVktTaUY0Sk10bWNOVHctZm5OMjBUYXhzeXLSAdgBQVVfeXFMT25nWDkycnNVS0xTTkw0d3lweGpRMWtVSGs0dFJUZVlvSXlUT2JmdC1GQjZzckZHa3N5SndYS1lOZ19vd0FGWnZlN0lvSkRLc1oyMHpoaWlKczEzQjdBd2QxRnBzWWlNTmZCcTN2Sk1ReGVUcGdGN2hJa0JVb3FQTjItckY4U1k2bGpNYVRMb3ZKYmtyZmQwSkVMUUM1dW1nUDNXV0x3R2hZRUNtZE1wVnpkazJJREc3TnJnWjYzSVZLU2lGNEpNdG1jTlR3LWZuTjIwVGF4c3ly?oc=5) <sub>Simply Wall St</sub>
- 📰 2026-11-26 [Shimmick And 2 Other EV Stocks To Own](https://news.google.com/rss/articles/CBMilgFBVV95cUxQWjNPbHNyS0xsVmZWRTVra0gxZV81TklmR01YOUJhU2IwazJsb2d2aE9FaFlYRTVoMzJKQy1HMmJ4djJWSkMwbW0xb2NZaHdobnY0d2pZa1hXV0xYTnp4S0VlLXJhREZ5Z3Brc1NHNVRDNnFEaGtmb1dZU0kzaE12Z3NVMWVrZmtHdUMtSWF2U0hXX09iQXc?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-11-26 [Mobileye Faces Rising Competition in Driver-Assistance Chips](https://news.google.com/rss/articles/CBMinAFBVV95cUxOS3dfVkV6M3dNNlh3Qlh4LVJjTlk1Y2FZRkhEZXBKR1RBVEdUYTNLR0RieUJwSmdBU3c4THIybEhlT1lwQnBocWU1X0ZvVUI4cW5KRUUtTFBrNlBMQ1lqdEZQa0RRd0ozaVdFTkR2ZVFvYngyUGVwZkdoS1hKYmhCN2lkWVFXRzFpRlBKeFl3WVZuakpfSkp2X3JMMDc?oc=5) <sub>Wisevoter</sub>
- 📰 2026-11-25 [Mobileye faces new competition as cars get smarter](https://news.google.com/rss/articles/CBMipgFBVV95cUxQTEZyekgzdFhjTy1DUzIyVHUtOUdyM3U3YWJmd0g1TDE0b2F5U09INkh6N3NycHNkSnBPYzJ2cENQWVFmMzdHOFdEdWVudm5fNnpsWlRPQjhrN1cxVWpJVTF1LW9ETUhfSGYxZFFHX2RFa2ctZGc0MGF6a2lMU3kyeFRQR1BuS0tIWXNmVnJwOHdYS2VSYUM1VGFMMGF1MzZUd0gwQVB3?oc=5) <sub>Yahoo Finance</sub>

</details>

<details><summary><b>Aurora</b> (31)</summary>

- 📰 2026-11-27 [Driverless Trucks Are Already Here. Is Pakistan Ready?](https://news.google.com/rss/articles/CBMikAFBVV95cUxPanljb0t0eVlZaDV0dWZ4c0FHNTFvcTktTk1pZnpMT3R2T0lXQjlKMkx2N2V6TVNzOU9iRi10b3Byc2RWVTkyYmdTeEZHTjlJX096X3hGcWQwUlF0U182X0E2X0E2dXd1Qjh5SUIwRTlMcndZeUNUTnZzZUtOTGtsWllZNHRjQi1Dc3Q0ZHpsTTc?oc=5) <sub>Pakwheels</sub>
- 📰 2026-11-27 [AUR Legal News: Aurora Faces Securities Fraud Investigation](https://news.google.com/rss/articles/CBMitwJBVV95cUxQbDdxN2hoMm1FVG1vRHNlMGNNMVFfY1B1UnFEeFFhaU1yQTFWbUtKX2QtMDRKOG5XT0dkS0pMVDJHeHdqTDZtcV9WNXpESDkzUzd3eWpVVUhGS3Myd1BmZ2Q0cUZzd25EZXgtbDlYZXZURTNrMDc2Ry1KTk90M0g0NW9yWE05NmxzSzBqcG9tOEQwMWQya05nbmJEdUctWHNVOElIVHJpYktDSHlTa1dmRVB1MFI0NTZnSGY0dUF1Zk1oLU5kZlczRlF1ZWExeXRBOFY3TXdhT1V4RDJoS0V2RDhSTzBYelRWbXhwazE3eXpDODgxTXhrZFp0NWluS1R5Nm5iTlNoRWxLZ2RXTVEyWnZRSWFEcGx5cnAybXhOVGpCRVRZNlhXWE9DcE05V2hyMFFrV3Nsdw?oc=5) <sub>GlobeNewswire</sub>
- 📰 2026-11-27 [Competitive Analysis of Autonomous Vehicles Market: Waymo,](https://news.google.com/rss/articles/CBMilwFBVV95cUxNQjdpUFNMQzN3REM5ekNZaV9JUlU1TlFZWWtKb28yNTNRaHFHVjNWM1RxVl9NbDA0Yl9TWGJlOVF0WXVPVHV6VE1kSXJOaEVYcFVFb3RYd08xb19JWFhwUENlaElmV1ZVWjJuMzg4WTJRM2piQ3dUSkhrSHQwYjIxNUc0N0IzcWZtdXlnbnFhUW91eXJXYW0w?oc=5) <sub>openPR.com</sub>
- 📰 2026-11-26 [Physical AI comes in every shape. Connectivity decides which ones scale.](https://news.google.com/rss/articles/CBMioAFBVV95cUxNUFkyZ1k4ZFRpSGpVSEZmY1J6dTFPNWFzTDA2ZV9lQm5qdHJtOFlxdU9Gd2NZNXRvcDRuQjZzaFVLVzNyc25QTVptOGI2VHcyLVBjcDJRVkpfdU1WT08xNW1oZVllTFdVYmxuZUpMRUtHVnZnVHhGTVZleXVvbGIxRFMzd3QtS1lFWWoyZklSdERDb0ljam9wZDFwZ3JMcUZo?oc=5) <sub>Cubic3</sub>
- 📰 2026-11-25 [Notice of Investigation of AUR: Kessler Topaz Meltzer &](https://news.google.com/rss/articles/CBMiqAJBVV95cUxOSlh0RmpSLUI5ZGFGYTkwS1EwUHdsYmpfV0lETHR4UW1wUS1RSlVVdUY1bi1jNVRtM3hKLWlQNXBBVk02Ti1CcWViWWhJLTlybmcxRnliWG45Z0RUQWRiTFE4aDZHeVFXUDNrNDZUUGdJdENTMjJtYkk3R0pzaFQtLVd0ZDBwV0RtRU5GSHNJMTJFdUtNMFlOdnRaQzhWQXdmYjM4UW10VFIyY2JRS2tBTTdpSDhIVXhLUVJFQjJULUdyR0MzdnBkR091N2VrT3JqdEcyaE1oRkttUzlDbm00WkFjWllkZWJjbFlZZUhKUDZWcTlHRWc0YlJwcllqdW0tSHM4YzREUGpDWHREWUZiZFBiQkV0QW1hN24yR0hBYnEyWlJidjFGaQ?oc=5) <sub>GlobeNewswire</sub>

</details>

<details><summary><b>Zoox</b> (113)</summary>

- 📰 2026-11-29 [Book an Uber and ride in a driverless car. Science fiction? No, reality. In which cities are robotaxis available?](https://news.google.com/rss/articles/CBMi8gFBVV95cUxPdHBKMUVrMWMtMGZKTWVoV2ZjS2ZvVUFNUUo4bjR1ejY3SmpiNnJndW5SX3NQUDEtNGU0eE1ROS1uUWtjZlROcFNhYmJOSTBIV21BRnFGbVRUazVVS1BkNHRrVG9zUW9mX0hZU0diQlFWYXVjOW80RTV4WGVFT1NmaUxXdG50U3lTZHlYQ2dMclpOX0t0VFJUT3hLU0o3M0xocGVYb2JDVG1vRk1jQVVGZk8tRVdNWjZWWnBGVi1NZThmQ2lTSEstSVR4Q3JwRXZNUnNHLWlMVVhpWnZ6NFhwZmZfNkhRMDRnVkgtT2NiemhPZw?oc=5) <sub>The Flight Club</sub>
- 📰 2026-11-28 [From AI-Assisted Driving to Robotaxis: How AI Is Reshaping Mobility](https://news.google.com/rss/articles/CBMisAFBVV95cUxOUE13RHVNWnN2RmlPLVFob1dvWFQ0Q0wwRVVGUEZWaTkyUUZDbjU5Y2ZZaGNHZ25XQm5ObmRWZUR5Tll2YmJjTW02N1BBNWxhNXdPVlhpRllaX3RmYklyVmpMcHB4M2tVeDhFYzVYODBLN1l0eGZOaVhaOFQ1b2J5dkZfcmRrb3RtS1dUbWpqUElqTGlyaEtydUJ3THR2c3BEdWlLdzFsTkYzakgxSFNzUA?oc=5) <sub>تین نیوز</sub>
- 📰 2026-11-28 [How an army of rolling robots acts as Santa’s little helpers in Los Angeles](https://news.google.com/rss/articles/CBMijAFBVV95cUxPcDdFWkVSWXNZcTJPNTYxbTJ3LTlHUjFGdG5vTWJ4cTNVMy1NQ2pOY25UTnNfQ2hPbTRzUGpvcnlIYURyQ0lkSlBOeXJIejFJX2hWRnR6bkx6ZVRBWFNoTi0yR1FNSXREdm0zaGE0dXlqY3VtS3pUMzBCMXlFOVdJOThna0pNWTNjQ0hrMA?oc=5) <sub>Los Angeles Times</sub>
- 📰 2026-11-28 [Billionaire Rob Citrone's Discovery Capital More Than Doubled Its Amazon Stake to $114 Million](https://news.google.com/rss/articles/CBMi0gFBVV95cUxOWXRSSnFwdUotbkFvSHNQWjZJc01Sd2o4VnZCaS1sbWxuT251bG9yNzV0X0k0bTBfcXh3QUxjeWI3cGVZUDdjRDJDRXBvMjMtRW82OHUwTEcwV3ZUekk0MkNiYjE4RkxsZVNSU0Z4TjhzN1BtTjBOUlllbTM5YWZaQURBbUh6U08tbUFuRmpQaXBTVHZwY0FUQy1yc1JjTHJDenl4NHdyTkVMaDN2Yl9sVXJ1dEZaNlZkcGtRd2xQTW9SNnlSVFMzYTJBVENDeEJVZ0E?oc=5) <sub>24/7 Wall St.</sub>
- 📰 2026-11-27 [Zoox Launches Robotaxi Services in Los Angeles](https://news.google.com/rss/articles/CBMihwFBVV95cUxNQnJjanUwRXVVdFRMQVN0WXd3QlltRGdfeVR3YlRYZ0NOcExZX2V2V3IzOEY2ZlgtMHhQOFJ5ZkpGMXdGM1VXZEN2TEFMclJNZkEySkFfY2xmQzdoQkJVZ0Z6bEVwX2NsVG9PWG9WbEJod2loQnNSb1RiaHRWTWlZWmpueDA0eVU?oc=5) <sub>Future Transport-News</sub>

</details>

<details><summary><b>Motional</b> (34)</summary>

- 📰 2026-11-28 [Robotaxi Market on the Verge of Taking Off... Which Korean Automakers Stand to Benefit? [Weekend Money]](https://news.google.com/rss/articles/CBMie0FVX3lxTE9WdExydXRKUXdVXzAwSXdjRTRVX3RDOGM1VFd4MmNRaUNBaFhxVWlnNUNxaTdWRDVYZnd1UzlEbUlKVVlydWlZeFgtNjlPdFF4S0I5aWI5SHBLMEZvejRid0I3OTVrRGFnRm1BLTlTTy1wcDUxRHpnN1RGRQ?oc=5) <sub>아시아경제</sub>
- 📰 2026-11-28 [Hyundai’s Motional Completes Safety Reviews Ahead of Driverless Robotaxi Launch](https://news.google.com/rss/articles/CBMi1gFBVV95cUxPZEthbTFoazR0X0pubWZiNTVrbG1IUEIyaDc1a1k2RVJCNHlEWURWZVlZRG5yUHpXNEdWNnZCSHFUbUlvT3ZUY0JtOG1IbEllakZfSlNWZVBSNzNpWk43UUZ0eTBlbnhsMG1yNC1wa1VTeTJlS1RVX1FJWjlKdDYzVXZwR3ZsNWpaT3RjWTY5UXN1TzRlbzMtSWtmblRxeElmOF9hU0dBcHQyOGtGbVVwbkZ5dmIwTmRUY2Q1d00yVGZqV3FiSk1uaEFna1EyLW5hM3liMTRn?oc=5) <sub>NewsBreak: Local News & Alerts</sub>
- 📰 2026-11-26 [Hyundai Motor to Begin Supplying Robotaxis to Waymo Starting in the Fourth Quarter : Finance : JKN](https://news.google.com/rss/articles/CBMiYkFVX3lxTE9QTVEzS1B4cFlESWNVbklSTGlEc2RfV05ESzRaVGgxZFhXemNhRWdQaU9vMkdCcTRKWFNvYnFaSnk2NGRGZzFOUmVtQVhvWC1RWmRKa3VQYV9maVdxeXBMRk1n?oc=5) <sub>재경일보</sub>
- 📰 2026-11-25 [Zoox begins driving its purpose-built robotaxi in Santa Monica](https://news.google.com/rss/articles/CBMijAFBVV95cUxNSU55dTlpUjVzSzJjU3NSSS1FdmJxcGo4clpJbklsZWQ3alB6NXZmT0lOelFzS25aYW40VmRMeDFfOURoX09aeGFGdl90V09NSTlaVWdnUjNsekZlTXNSNTlHeHJSUWItNDdFM0xKaXhES3psY1UzZnA5MHJDSVI4VHJad2JnYURDZ2xYcg?oc=5) <sub>Santa Monica Daily Press</sub>
- 📰 2026-11-25 [Motional retools for the robotaxi race](https://news.google.com/rss/articles/CBMicEFVX3lxTE9OODFESWJPQWc1cnNIVVlaSVU2NXZSMEJETzBfOVB4eGdGcTJyaEt5VkRJbWxtUHpRdFJmVDJKR3JONVduSkdfc0pfLVp5RTlFejM0R0lfR1h1RS1ZNEFwSnluUzJiblJyS1dwZjdVT3A?oc=5) <sub>Axios</sub>

</details>

<details><summary><b>comma.ai</b> (1)</summary>

- 📰 2026-11-23 [Open Source Drive by Wire Kit Retrofits Standard Passenger Cars for Autonomous Research](https://news.google.com/rss/articles/CBMisgFBVV95cUxOYkF5ZVN3eWtSa1FRSnF4Z091VFZlQ2pwZHIybWlxRHhMRXdwWFZMQk43QUNTc3d2VkNRbmNuSGxKUXh1Z0JMN1BfeHFqbFRtM2VnWldHeE9TQ0RVYThPVEpvTnpESTVYWEJZWlJDWWRqbVFYM1dTdFRkWklFd014a2N1d0ctbjlIQy16VW1YYnh1bm1rSmdOdHJvb0JGN1FTbVMzM2F0RUR5RF9SRnNfS1Z3?oc=5) <sub>Bioengineer.org</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
