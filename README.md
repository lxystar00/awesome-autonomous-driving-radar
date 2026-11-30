# 🚗 Awesome Autonomous Driving Radar

> A **curated, auto-maintained** list of ~100 high-quality, open-source autonomous-driving
> papers from the last 6 months, plus a daily industry tracker.
> Updated 2026-11-30 · 1,339 papers tracked · 50 curated.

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
| [AutoE2E: Don't speak - Language free end-to-end autonomy for L2++ ADAS and L4 Robotaxis](https://arxiv.org/abs/2611.22374)<br><sub>Muhammad Zain Khawaja, Zaynab El Mawas, Ryota Yamada et al.</sub> | arXiv<br>2026-11 | [⭐ 242](https://github.com/autowarefoundation/auto_e2e) | AutoE2E is an open-source end-to-end driving model developed by the Autoware Foundation Robotaxi Working Group |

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

<details><summary><b>Waymo</b> (246)</summary>

- 📰 2026-11-30 [Tech companies reckon London’s the perfect testing ground for ‘driverless’ cars. Tell that to my mate Pete](https://news.google.com/rss/articles/CBMiqwFBVV95cUxNQUVGLWVlM0RaY3BjQW9LTkRDWWswcHBDQ3pwck1BbFZJbDNPQWdFVndwczRXZE00ckVpeDVJaWFheUFGdHczTHd5S2c4ZUFhdUw4OE9acHF2MmNFS3Q5cm1UMDVGOGNnX2dUaDFIRkhYNThScG4wOXNmdDlvZmYzVC1JUjQ5dklpM2hMMWhnQmlERy1EQ0pMcnZQYUdFZnA0b293TFliaWFONk0?oc=5) <sub>The Guardian</sub>
- 📰 2026-11-30 [How a Robotaxi Works: Waymo's Self-Driving Stack Explained](https://news.google.com/rss/articles/CBMibEFVX3lxTE9FekxWQmRPMzhHemdyODh0cEpjX3d0MUdWQUlyRUhaTVRiMXNXOE5hOEZ6aHBDTVloYmo3a3RxTUhaaHlKQ3VxQ1owa0taT25DR1FFbHVrZVRKWWhFM0NpSVBJd0xIOENtd3d5OA?oc=5) <sub>MLQ.ai</sub>
- 📰 2026-11-30 [Waymo steps up robotaxi fleet refresh as Jaguar gives way to Hyundai](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPbnk5ZDhnWll1X2xkMW9mT2xuTElETVNKcmFMTWZRMERLUW5OTjRYeWZfRW5rZmI5UVpvOHJiVFhwUFFDOEJnZ1ZjdWg3Y3JwRExaVmVsMHhEaTUyMUtTdEs5YW0xX3EyOTRHbkRlS2NDSXgwTzh1THNXRXdkaDYxMDJIVUs5MFd3V1NtZnVza0Rsc2xReFpnY1JuU0xjU00tV2dNeGJuUEU?oc=5) <sub>디지털투데이</sub>
- 📰 2026-11-29 [TechCrunch Mobility: Uber and Nuro enter Waymo’s turf](https://news.google.com/rss/articles/CBMijwFBVV95cUxQODBnc3FJY015ME9ERkdHTkNXRWRlenZId2RENzBqWkFURTFIeGJIY0JwMzFJVEFORFZtZkE2WWw0LVU0WFNjWXU4U3J2ZEZKeEtfbXVLZkY1WDBtMGppY3dEOUlzSEp0dlBmUDkyYnVyQ0RSMmVmNzJpSUFSaWU4WVpkVnBZQzZ5MDlzc2RCdw?oc=5) <sub>TechCrunch</sub>
- 📰 2026-11-29 [Waymo Support Blunder Nearly Turns Robotaxi Discovery Into Police Standoff](https://news.google.com/rss/articles/CBMingFBVV95cUxOS2NHSFBYNm42Mm8tRVhBWi12TGRLal81X3prNFMxOE5FRlZrTFhFRjJXczRiMDQya1o0QmI5WHViSDNmM3RXREo5UTdnaHF2OWdnek11VXV1amw0bDUyLVd4VV84ZkNTM0MwT2tIZEJuMTBOQ3VRaHRuVktMeWNHYVlGUnAtZnNxUTRPd0RqMGN2a1ptNkdCSFdxdmhaQQ?oc=5) <sub>hi-Tech.ua</sub>

</details>

<details><summary><b>Tesla</b> (379)</summary>

- 📰 2026-11-30 [Tesla Makes an Unsafe Pitch to Senior Drivers Clinging to Car Keys](https://news.google.com/rss/articles/CBMic0FVX3lxTFBRd1d5R01RRnltaGdzcXNWMktPMmdYOV9NZXZwTmJuUVRVYnJEeXUtNkJ2eFpDUDNIVlR0bnB0Q3g1V2VNU05jM3Y2WW9wc1RWS1V5S3dLOWN1Y1E4aHVtdjdENUdXTzl3QjA0OE85WHJNaUk?oc=5) <sub>Claims Journal</sub>
- 📰 2026-11-30 [Tesla (TSLA) Plans 2027 Satellite Connected FSD Rollout Outside China](https://news.google.com/rss/articles/CBMimwFBVV95cUxQMmd2aE1heEZCWG1MMkNtYi1pdy1QYnBDNUlzamk4bGFUdjFBU3prNllEbUdsTlAyeldNeTdUaUN4eTZpcm1vODJ0c1JHUWFReUt5TzVMTmc0SDVUV1A2VHlKbEs3ZW0wX3FfcVBSOGxiQmdLQjZUdUJFRFA0azZkOW9WNzZLMWtUcE1vOV9hb1M5U1lwU2laZlJSVQ?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-11-30 [Tesla Promised A Robotaxi Revolution: Here's The Reality So Far](https://news.google.com/rss/articles/CBMiggFBVV95cUxQeUdBMzhFblVNWVQzVkhuSTBzWkRWS2RfS0NHdmRIbWZLWi1NUGNFeXhvZl9JX3hDbmEzd1FYZk5UeUhrdklGaEVySkNNa0k5SFNaYWNmLXk2VDEzT0dXRF9iWTdXcDI2Y1E1Z1h4UENjT1NNbHktOUptR2JyanJtaUJB?oc=5) <sub>CarBuzz</sub>
- 📰 2026-11-30 [Is it safe to use Tesla's Full Self-Driving mode in a parking garage?](https://news.google.com/rss/articles/CBMimwFBVV95cUxNLUozOUZLMUpfYnpyZm1PeGpXczJ5S25mX2Ria2lidDN0eTEzTjBTUnRiYi0zNndpT2NxSHAzY183U2VWMmFUejc5cHd6ZTJxM0ZZZGhPUUpwM0hqbXJKUXBzQ1lEUUx0eE1LUDJvMV9XRFY4UGIyN0tGN1FMS3VUcWlkdHFPall2Mmd2OWQtdDJJaC1laDlRSEstOA?oc=5) <sub>The Mary Sue</sub>
- 📰 2026-11-30 ['Genuinely game-changing' feature: Tesla Full Self Driving (Supervised) in 2026 Tesla Model Y L is excellent \| Opinion](https://news.google.com/rss/articles/CBMixwFBVV95cUxNV2liTksxVHlObkhYYVFPaHpqS0Z1aWM4aFFtdVFzbF9sY29iV3ZFUFFQZldSWUh6bEVSTFlTdTQzTEZNaWplYzhZc3lETFdVMXVTS2Q2VWdudkRCZ1U2LXJTWHg0c2ZwNVZKUDJ6cmpFZUpDaW9tRXF2bHMtTm9xSnpSaUh6ZUlnbk1NUnpkVHpaZUd5empULTN6UDA3aWROQkJRang3eXd2MWR6OU4xM0pLREkzMkJhRzZNM3BIaUdNalhsdEtj?oc=5) <sub>CarsGuide</sub>

</details>

<details><summary><b>NVIDIA</b> (237)</summary>

- 💻 2026-11-19 [NVIDIA/nvidia-linux-utils](https://github.com/NVIDIA/nvidia-linux-utils) <sub>GitHub</sub>
- 💻 2026-11-16 [NVIDIA/scadactl](https://github.com/NVIDIA/scadactl) <sub>GitHub</sub>
- 📰 2026-11-30 [GPU Not Detected? 12 Steps to Fix It in 60 Min](https://news.google.com/rss/articles/CBMidkFVX3lxTE4zMkUzMXR3dVo0dENnalg1ZHhmWGFEN2NmbVMtZEw4aTRabVdJM2QtVTNueDN1My0zeWdMRC1Ja1JsY0c3b00xRU85TWFfdjhIU3B0MnhXZ1hRa2N0SzJSSHFSa0RQbmpscVJwZnFHeThZWWtkWEE?oc=5) <sub>shattered.io</sub>
- 📰 2026-11-30 [NVIDIA's new G-SYNC Tweaks program eliminates brightness flickering and stuttering on OLED displays.](https://news.google.com/rss/articles/CBMivwFBVV95cUxPdkxmX3BzXzV3S0V4VS1FN2drN1AzS0M2TU04YmVXYjhLbEFCazEzSEFNTXNmRXZ2MF9jWUxLRzZPZEp3eDhDYmhRVElOdEVpb005ckJ6QXlLVEJUSUlWYVdaMFpXR3pOcTZZSG96ejdIdEE3RjRrYzJQT1ktemxJdlRHQUp1QXhHNHZpYk80U0gySWpHVXBpZlJ4bExSV3F4T2RJVV9fWFU2Qk1Wc1lVNXNjTUR0TkVRYmEwR19fVQ?oc=5) <sub>GameGPU</sub>
- 📰 2026-11-30 [Asia Markets Rebound Ahead Of Nvidia Hearings And US Jobs Report](https://news.google.com/rss/articles/CBMirAFBVV95cUxOQVNjUWkxTHp3NVBuR256N1ZVZ1FHbF9pTXJ3eGhXUHMzdmJ0YllMa1FtOFdpMGlyeVRQdldvMGJiMDZvN3FQTDl0RFZPUW93N2pkVzlEcEdYV21wVHpEUDBUZFJTR1RaUXRwcTBoTGl6cndORTBzQjNrLV92SVBYNlpaaVpzTEdSSUZBV2VDYUNHS2VrbGlUU0tFOXk0NnM3SnBkRVUxdE1ROEpz0gGsAUFVX3lxTE5BU2NRaTFMenc1UG5Hbno3VlVnUUdsX2lNcnd4aFdQczN2YnRiWUxrUW04V2kwaXJ5VFB2V28wYmIwNm83cVBMOXREVk9Rb3c3amRXOURwR1hXbXBUekRQMFRkUlNHVFpRdHBxMGhMaXpyd05FMHNCM2stX3ZJUFg2WlppWnNMR1JJRkFXZUNhQ0dLZWtsaVRTS0U5eTQ2czdKcGRFVTF0TVE4SnM?oc=5) <sub>Coinpedia</sub>

</details>

<details><summary><b>Wayve</b> (25)</summary>

- 📰 2026-11-29 [Book an Uber and ride in a driverless car. Science fiction? No, reality. In which cities are robotaxis available?](https://news.google.com/rss/articles/CBMi8gFBVV95cUxPdHBKMUVrMWMtMGZKTWVoV2ZjS2ZvVUFNUUo4bjR1ejY3SmpiNnJndW5SX3NQUDEtNGU0eE1ROS1uUWtjZlROcFNhYmJOSTBIV21BRnFGbVRUazVVS1BkNHRrVG9zUW9mX0hZU0diQlFWYXVjOW80RTV4WGVFT1NmaUxXdG50U3lTZHlYQ2dMclpOX0t0VFJUT3hLU0o3M0xocGVYb2JDVG1vRk1jQVVGZk8tRVdNWjZWWnBGVi1NZThmQ2lTSEstSVR4Q3JwRXZNUnNHLWlMVVhpWnZ6NFhwZmZfNkhRMDRnVkgtT2NiemhPZw?oc=5) <sub>The Flight Club</sub>
- 📰 2026-11-29 [UK Robotaxi Debut: 15 Cars, 1 Network Problem](https://news.google.com/rss/articles/CBMijAFBVV95cUxOajhaU2M1dlo2ajdMZm00T1p3X1RzWjktQ3h4VC1Gei0wQjJJdnQ1dU5lWXdnNDJVUmV5RzZvRTdJcDhvcU9jR0dndlFxdlRmOHZWNy05RzZ1dDVnS3VwRk9oWkVQYmtjWWFEd2o3RURnX0poOS05eUFMVWg5ajVtZHN4UnVibW9RQTA5Rw?oc=5) <sub>shattered.io</sub>
- 📰 2026-11-28 [🏗️ Sunnyvale Architecture & Engineering Roles with Several $200K+ Jobs](https://news.google.com/rss/articles/CBMi1AFBVV95cUxNSko1ZWtKZTI1Q1hOOG92a0VYYlF4bUhqU2pVdHNzTWloX0g5amV0NUJPTzBEa0NaU04yR3M2MzcyTUFhT084ZlJMV0Z5LUJyeDAxVWxza0lkVDVrRzlJYVZXbG1PTmxseXZ6V3lHMjc5b3llS1RkWGQ0ZWtsbHVCU1VPNHJndm8tak5ETngyT1RZbkhoUFNpZXJKVjFkUE0tOEE5VjhwZlVUYkZZYlBjUVZ3Rkh6LUl0YllVNmpXYldiMF9uWmhhTjc2RDlqUEZHYlFxWA?oc=5) <sub>NewsBreak: Local News & Alerts</sub>
- 📰 2026-11-26 [Transportation: Europe’s 10 most-funded companies in H1 2026](https://news.google.com/rss/articles/CBMijwFBVV95cUxOaGZzS19fUHdTZm93NGdZVU5oMGFmR2lOV3dvSFR1bTNHM0RMR3lyQzVKRnl2Rmk5eFRla0puMWtQaW9TbEhRN3NzVzV6RmNnVE42SlZTT2ZLZDVqaVk2R29hRlVKV3BRX2lJNHZhMzdYbHhWRXktVWFTSFJ4VjVjV3A5YXFWMVljeEI5X0Zkbw?oc=5) <sub>Tech.eu</sub>
- 📰 2026-11-26 [Why data, not distance, may determine winners in autonomous driving](https://news.google.com/rss/articles/CBMif0FVX3lxTFBHem93SFVRQXJ5OTdlSXNqY0xwTWpGY054cmdBVThPNU9LRXVRdHItSjhuLUV0MUZlQUM5a3NVM3AtWHZJZDM5ZHpLaVlIVFdOUi1fOEdybDZCck42Sk1pTDZPaUt4OGxOazFUUFdVRlpBX2dwSExjaFRXem1SUXM?oc=5) <sub>Automotive News</sub>

</details>

<details><summary><b>Momenta</b> (140)</summary>

- 📰 2026-11-30 [搭配宁德40.9度大电池与 Momenta R7智驾，东风日产NX7限时价11.99万元起](https://news.google.com/rss/articles/CBMiekFVX3lxTE1MV0d6TTJlWDFUUEo0MloxNmpsZlNHaXZtRUVPMUR5aUlnWWUtVWpmNUkyc1lSTEtlQ21WbTRTZ2dsTWZjdXkxU3d0SldFMmxEY2Job19GNVowbW1WV1dqX3NXZnRVT3RqQ19mMEE0VldpLWFQSlhnS1hR?oc=5) <sub>雷峰网</sub>
- 📰 2026-11-30 [黑武士配色很帅，智驾丝滑，但提车被APP 硬控了30 分钟\|Momenta\|东风日产\|Momenta R7\|智驾_新浪新闻](https://news.google.com/rss/articles/CBMiY0FVX3lxTE1zTWxRWWhWMDJzNE92dFB2UFRoa3RWbHlIOXUtMDBxTGxWWGlEdUVkM2xHWmI0eFV6Ymk1eVVyQWlaYUlUUkpNVlNXaGt5MDZHbTZ4b0JoMHNPTEZNQkFsd3E1UQ?oc=5) <sub>新浪网</sub>
- 📰 2026-11-30 [今年奔驰140周年，我评论区抽10个140不过分吧？ 👉：http://t.cn/AXHhZUJi ​](https://news.google.com/rss/articles/CBMiY0FVX3lxTE1NNVhSZXpucW9pUVZ1ODNNY01UMEswWGxOVDVYTjVyaHdkdWM3UzkxUzhsbm5rd3JVY2hKWGItOWNwRkVSaFJtQkdrc21IM3FyU1piSXNMaXRLcGlOUkhYUTFSVQ?oc=5) <sub>新浪网</sub>
- 📰 2026-11-30 [【视频】论智驾，身体最诚实，奔驰VLE首搭Momenta R7世界模型](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9ucVNNR0s3WFNGTnZvOHhSR2xRTlFYOXlyXzFIUE1aVXVDNG1GNTlPMFVIRFR3R3FPMFcxbzY3Vk9PeW50M3YwY2RMNGV4YU5xNDJIWWNyMW1zQQ?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-30 [宁德时代换电、豆包座舱、Momenta智驾，现代艾尼氪M明年上市](https://news.google.com/rss/articles/CBMia0FVX3lxTE5wTFhoaTNrVFVKYU9odHN4cG9RWEVSUXhyVVBoZ0Mtb1VoMzlsZWdQQWpZRTY0VHVIMHJaZWh0NG9GMDN1d05kUTJadW45TnI1LUVGM19UUHU5dDB3THJ5emsxQUdydi1IbHhB?oc=5) <sub>汽车之家</sub>

</details>

<details><summary><b>XPeng</b> (263)</summary>

- 📰 2026-11-30 [XPeng to sell autonomous tech as a subscription](https://news.google.com/rss/articles/CBMihAFBVV95cUxNWGJDeTYxSXQ0emp2bFRNWkkyaTZ6QUpqSXpLcnJyNUMzUk1YZnR4M21wUlJGR0s3RWtRVWQ0S3FSa3hJZTFrM20zN285dlpaZUF6OER4OXhOak1vV1NsQml2eDQ0UnZWa1hMdlltTHNGbVRNTnlKZV9nUU1Wc3NTVXgxQ0o?oc=5) <sub>Drive</sub>
- 📰 2026-11-30 [Chinese robotaxis ‘coming to Australia’](https://news.google.com/rss/articles/CBMiiAJBVV95cUxPZExYenNvZkVNSGY5SVVveDAwNUZJZ0I0RFFlU0JfWDhTbDV0dkE3bU5LT1NZbF9QaUhuZW9PLWpodkplM014Zy1YRWUtdms1SU5Vdi1nZXFlRXZNd0RPYzVLZnFFYUJHbC1fVXF3RktGQTJOQlZoOThhY244VHNaZ0hBRWJtT1JvZTFFT2FlLUs3bTc5WDZlSTNTYnd5NTRaQkNGT1l5ckk3QUFGTFlCT3VfWEJxQkhTV2NfMmhtWXQ3WnpNSlU3ME1JaHFxRnBoUDBxNDYwOEtlemQzQVR3dEVwcmJlaXdVTjM2QnFMZTJEek1tVjh2SDZjQVVhdnlFUmRtTzRleGE?oc=5) <sub>The Australian</sub>
- 📰 2026-11-30 [XPENG targets bigger global sales](https://news.google.com/rss/articles/CBMidkFVX3lxTE5LaWVEcGdsSm1rMHdSTTJQZG1KVEtDRnJHNFdEZmNMWlgzLUdoVTltQ3hSd0dZbHJrd0pwR29LaC1McEN5dmpCR2RaQm9wekQ0dVo1VUxqLVVoZHhxcUxoYlJWVjJITWsxMHpMVkRxOW11QklLZlE?oc=5) <sub>Daily Tribune</sub>
- 📰 2026-11-30 [小鹏IRON在广州车展正式“上岗”，计划明年下半年全球上市](https://news.google.com/rss/articles/CBMiekFVX3lxTE1KMXBHRXBmU2lqLWdaT2NsdzBvelNCcXRHNktTZ2wtcXhKaU1IcnNJVHRKZERMZG1CdWV1VldUU1RjQk00S04yWEJCcTVWWHBRNDAwcnRCZ1hDS05tckw3bHBQNW1mMV9fTU5mOFhWNEs5XzF5bVNGQi1n?oc=5) <sub>雷峰网</sub>
- 📰 2026-11-30 [小鹏MONA L03值得买吗？12万级配1500TOPS智驾，3个维度说清+FAQ](https://news.google.com/rss/articles/CBMidEFVX3lxTE15eGJaTWgyWmNoZVU3VURKeUF5MUs4OVZYY0lxc1hxaU9Od0hvNGdNTjZQb1RTY1lTNkFPT2JiQUN4eWpISXoxMElTalc2QzlJVlVLRV8waGRYbFpmNlVxaWdOVjExUEJxU192Mmc3T093TVNs?oc=5) <sub>新浪汽车</sub>

</details>

<details><summary><b>Li Auto</b> (176)</summary>

- 📰 2026-11-30 [Toyota's Highlander 9X to Debut in Q1 2027 as Automaker's First Range-Extended EV, Built for China](https://news.google.com/rss/articles/CBMidkFVX3lxTE9ibWlmRWZ3TXdNX0FGSjk3cWZNb3NaX3pXVVBSV01KZG9fLWtuUkVMZnRhWlE5M1V1dkkzXzI2dDliTFc3dXZMSVhJOVpkS1BTaDNhUWhmdmRWUWIxSDVLdTV6YjIwak9QZmliSnVjM0lIWV9RRnc?oc=5) <sub>BigGo Finance</sub>
- 📰 2026-11-30 [【券商聚焦】东吴证券维持理想汽车买入评级 指Q3营收超指引盈利修复-证券之星](https://news.google.com/rss/articles/CBMiXkFVX3lxTE9ZM1g4VmhSTEM0VzNvRVdNRWdDTlc0ZXVramJyeG51MGVKNzR1TThxSTBnWGl4ODlhWDg1T2dIMEw0T3hkTkk5bGtFMHdscjdxRk0wRnVPb05qcVlUM0E?oc=5) <sub>证券之星</sub>
- 📰 2026-11-30 [周报:前理想高管融资1亿美元](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9abkI2dVYtUnRIQXp2QWlEMktHMzlESi1zYzhrTzI0XzFsaHZ3Y3c4MWVLMjBiSXRWT28xaU9qMHJCNUw2LWpGMWF3eGYwMy1uRGRSS2dqNjdsRVk?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-29 [【视频】理想汽车理想L9 2025款 Ultra 智能焕新版](https://news.google.com/rss/articles/CBMiW0FVX3lxTE95Rm5DUFNDVll3SC1TZzlQV3dmcTM1Tl9NRzVOVllrRnhGMlhnQ3J0VWZiT2Nyb0daSUtFQ0c3RWwxYUFvWWs4YVotNTB3ejlxTmhGUW1VT2I2cDA?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-29 [豪华纯电MPV怎么选？奔驰VLE vs 理想MEGA核心参数对比](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1aYWJSczktM2E3MGN1UVduSDBheGN0UnJNMTBGTVFHNWNrRkVtMjM1M3AyUUF3VHduajFRZHp6MmpTZFNvbllZd3ZIdU5nSEdMZmlEcGRjRHJVWGc?oc=5) <sub>网通社</sub>

</details>

<details><summary><b>NIO</b> (218)</summary>

- 📰 2026-11-30 [Nio Onvo L60 hits 120,000 deliveries, with latest 10,000 taking about 3 months](https://news.google.com/rss/articles/CBMid0FVX3lxTE5FVkdaZmJocDdaaWdTc2QxUklsVG82LVJvT003TlVKeGUzYzBqVER6bzF5eVNheHk4Y1ZJcEdXeVAwN1hSREI0bW90WFF4ZnpKTURZazM1Wm9NdEtKT2p3bXZDNUZZMUloR3prcTYtNFVDakdUbEhV?oc=5) <sub>CnEVPost</sub>
- 📰 2026-11-30 [Innovusion Surpasses 1 Million LiDAR Units Annual Production Milestone: Building the Core Perception Foundation for Physical AI](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBObUpUTEh4MzM3bXlqanFHaGdUakNWaGV4dmE5SXFmaVZrbTlTcURMVURZVGFDYlFrWm53T2ZMTnllamhZR3c0SmtCZmRodE9hamFr?oc=5) <sub>eu.36kr.com</sub>
- 📰 2026-11-30 [Epicland partners with Unitree, reportedly set to deploy robots in showrooms to help sell cars](https://news.google.com/rss/articles/CBMiigFBVV95cUxPeDFGZ1Y2cXFhOU41LVVjZUpqaDdnZy1wbGI5Y1hwbno4M0FLTHB0eDlBTFAtbWxNZ2I1X09McEdWRUZLNU1qMlJrSlpOcmhmVlVTcXlZQjhnTXk4bHV0TDNrMzdrSGtEcVo4NHV2azY4TWsxNmNxZVI0UmRweFNrcmRCNUNxMy14bGc?oc=5) <sub>CnEVPost</sub>
- 📰 2026-11-30 [Chery's Vietnam joint venture plant begins production with initial annual capacity of 120,000 vehicles](https://news.google.com/rss/articles/CBMifkFVX3lxTE1xUDlpRG5pVGNkSVlZRnZtVUFkUzhCanZLb3Qwd3JCSVFXNWZGTWlKbHhNMkUyZkFWdEtsNldvT1B4RkE2a3kzTFhYd1FKNlplNlctek5KUi00TWNrdzBrcW5KcjlPTDlnajBPcTJhLW9ZNTVNMDdCa2h0WFJzdw?oc=5) <sub>CnEVPost</sub>
- 📰 2026-11-30 [GWM Wey launches second-gen Lanshan hybrid SUV with boxy design and 800-volt platform](https://news.google.com/rss/articles/CBMifEFVX3lxTE9ZaTIyd0czUDdia0pFTy1haUpYVG1IR0xDcVJDNDZ5eXFjdFIwckQ2Z0Q5T0JrTVJOMDVrenZUdFUxYkttSDNYQ2o3cjlVcFRBalR5ZkRZODFCT0V1TTJFWDI3cVlVcUdGZ1pJa2RQblh4aGEtT1pZckVwVjU?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Huawei</b> (379)</summary>

- 📰 2026-11-30 [Epicland partners with Unitree, reportedly set to deploy robots in showrooms to help sell cars](https://news.google.com/rss/articles/CBMiigFBVV95cUxPeDFGZ1Y2cXFhOU41LVVjZUpqaDdnZy1wbGI5Y1hwbno4M0FLTHB0eDlBTFAtbWxNZ2I1X09McEdWRUZLNU1qMlJrSlpOcmhmVlVTcXlZQjhnTXk4bHV0TDNrMzdrSGtEcVo4NHV2azY4TWsxNmNxZVI0UmRweFNrcmRCNUNxMy14bGc?oc=5) <sub>CnEVPost</sub>
- 📰 2026-11-30 [Dongfeng EP7 debuts – EV sedan with Huawei ADS, CATL battery swap; 1,010 km version planned](https://news.google.com/rss/articles/CBMieEFVX3lxTE1veXFTR0o0b1dXUl9lUlNCb1lId0xoazY0eUVZZFNaR3hNRzA5RUhacE1OZThpMGs1ak0ySUNrZ2lyYzk5V09sX3BvajJqWkN0bU1mNjgwYlRyNjBFSEF6SEdHT1ZvZ0ZDOEZoTnNMeFZnVU5nOUxWXw?oc=5) <sub>Paul Tan's Automotive News</sub>
- 📰 2026-11-30 [Aito enters UAE with 2 SUVs, eyes broader Middle East market](https://news.google.com/rss/articles/CBMibEFVX3lxTE5wYlA4TEhaZXl5NVk0UklyalJjRnRaQkgwM2RCM09CV2UteVp0MnFJWEpkY3pWMl9WVl9jZnZKZFVqWXNqT1lJajU2amxOVmNueHdJWk05WTFBaE1NMEFISHRaakQtZDlMdlo2YQ?oc=5) <sub>CnEVPost</sub>
- 📰 2026-11-30 [Jetour reveals new Patrol fighter](https://news.google.com/rss/articles/CBMihwFBVV95cUxPOV9SckdDNlZ5b3hwbWdsOFdUNmQ3b2ZodnhDN3ZSdVNkVjQ1QURCeG5SeXIyMkdYMThya05YZ2tlQnhsRHVGcGRjVzN6djVDeWcyZzNxUzQ4c19ic3lGaHlpUTR6RHJBeE9SajBSYTc3akhaNUtScTBDZHNrT0V6OFlzUHpfLVU?oc=5) <sub>Daily Liberal</sub>
- 📰 2026-11-30 [Chery's Vietnam joint venture plant begins production with initial annual capacity of 120,000 vehicles](https://news.google.com/rss/articles/CBMifkFVX3lxTE1xUDlpRG5pVGNkSVlZRnZtVUFkUzhCanZLb3Qwd3JCSVFXNWZGTWlKbHhNMkUyZkFWdEtsNldvT1B4RkE2a3kzTFhYd1FKNlplNlctek5KUi00TWNrdzBrcW5KcjlPTDlnajBPcTJhLW9ZNTVNMDdCa2h0WFJzdw?oc=5) <sub>CnEVPost</sub>

</details>

<details><summary><b>Baidu Apollo</b> (51)</summary>

- 📰 2026-11-30 [【第十三届港股100强】李建武：甄别AI企业要区分概念与实质，以长周期视角布局落地场景标的](https://news.google.com/rss/articles/CBMiiAFBVV95cUxOTTVydFZFT2VZV04ySHZOX1Ztamt5eXVqb0UwblBnNVh4Z0Fic1prMWxBelZOeFQ0SVVrdnV4RURqRXdRN01LZXdLQ1VwLXNZaG1rVFBNZVQzLUdIZElUYzBxWThHeGJlQm1CQ2RDa2dic0RvX1ZQd0xqYTg2N2Zmd09xZzhLcWRJ?oc=5) <sub>Sohu</sub>
- 📰 2026-11-28 [L3级自动驾驶正式上路，测试牌照超2万张](https://news.google.com/rss/articles/CBMiXkFVX3lxTE4tYmRNQi1Ea29zZHBYV2hWS2wxemJyb0Jlc1hNVGxZNjM5emNTdlk4bmZVXzJ5NlFaQVlFeTdITDZDcU1IdnJYWGpMcjJJMnRPZUNXQmlrLXFwT095X2c?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-27 [Competitive Analysis of Autonomous Vehicles Market: Waymo,](https://news.google.com/rss/articles/CBMilwFBVV95cUxNQjdpUFNMQzN3REM5ekNZaV9JUlU1TlFZWWtKb28yNTNRaHFHVjNWM1RxVl9NbDA0Yl9TWGJlOVF0WXVPVHV6VE1kSXJOaEVYcFVFb3RYd08xb19JWFhwUENlaElmV1ZVWjJuMzg4WTJRM2piQ3dUSkhrSHQwYjIxNUc0N0IzcWZtdXlnbnFhUW91eXJXYW0w?oc=5) <sub>openPR.com</sub>
- 📰 2026-11-27 [百度萝卜快跑Q3财报：深圳全无人订单环比增约170%，武汉模式跨城复制仍待验证](https://news.google.com/rss/articles/CBMiVEFVX3lxTFB6Sk9TQTE4UklmeXAzSC12b05nckJXYW11dEZWNTJoNnRHVXVuc2NUdnluc0ZIOEVFMkhkZzNkV0VLc2JBcWFxV2lZNUhodHJmb1RRbQ?oc=5) <sub>虎嗅网</sub>
- 📰 2026-11-27 [US and Chinese robotaxi markets enter explosive growth; 2026 output value gain at 100%; estimated total at US$850 million](https://news.google.com/rss/articles/CBMia0FVX3lxTE5pSkZtLXVFOEgxMnotMWxJOTNtQ3FHRjdHNjR2LTc0TklSbXp1S0k5S3FtSEY5NmtNWlVPN2xZaTNxTmxiNWxLSVc1SVY5UzZnNl9mZ2Rsazk4SDFuQVhMR0Noa2VvT2VCR2RR?oc=5) <sub>digitimes</sub>

</details>

<details><summary><b>Pony.ai</b> (168)</summary>

- 📰 2026-11-30 [Pony AI Inc. Wins Approval for Gen-7 Robotaxi Testing in Changsha](https://news.google.com/rss/articles/CBMixAFBVV95cUxNam5UTXo3Wi12SGNWblVpYU9CVm8tXzZERTJIdXEwZDlXT2ZtSXBaaHpTNFNfaTRaSGpzSkFzR2xORS1VeG1hXzBLODFmYjZNRldfQUlYRk1fanBxUHNTa19jV1V3R00zVmZlWWdKZVVHaTFYT2cwME1mN0ZmWkV1Y2ZLSkFvMk45ZG1MX2lWSHFQRk1zWTJLT0VkUUx2M0FjWlNLZUZYOWdpU1NZZ3E2LUV4SFJDTFFuRXcwTmRUSk5UTXVk?oc=5) <sub>TradingView</sub>
- 📰 2026-11-30 [Pony.ai Secures Regulatory Approval to Begin Robotaxi On-Road Testing in China's Changsha](https://news.google.com/rss/articles/CBMi2wFBVV95cUxPTlhqTVNyUjI1aVlyX3YtZ2hheVc5VC1kb3NfSUxueTFhMmI3ZGc4bVpyU2o4SWV3bi1rQ1F4bjNUZE1HQ3FWTUpLNXNGNWZIQ1pTSGNuaHJkbmZYWDZRWjRTZGd6YWtSeFlYc3VYbjZtWTkzNVpFelFuOWJvU1p1RGtvLWx0Mk9fdlRtTFVNSVhmSWNFSjk5cFN1MmpFY0xmTVZyRUNkVlg0a0V3QXVURWthMU9xZ2FyWE1JTnBkbGdEZjVLMkJrOU91ZXlLbV96bGRKaWlZMlRZZDQ?oc=5) <sub>StreetInsider</sub>
- 📰 2026-11-30 [Pony.ai Wins Changsha Approval for Gen-7 Robotaxi Testing](https://news.google.com/rss/articles/CBMikgFBVV95cUxQd18yRUVKNEQ4WExVa1ItNnd3dmVLZzFjTXp3SDlwSVphOF9UbGJVU2RRRm01bDNUUWU4SXV2NE00WEtfcnR6dlhoMmNvX0gxVWpBXzkwR0x3S0tyd04yQzFwQUxtaWVyZWhlM2dfUTRJQlRtQU1IdWhndEZrYXhCblRUN014NS1YTnNYd0lsSWNVQQ?oc=5) <sub>grafa.com</sub>
- 📰 2026-11-30 [Pony.ai Cleared to Test Gen-7 Robotaxis on Changsha Roads](https://news.google.com/rss/articles/CBMihgFBVV95cUxNWEc2ekpraUc2RTZ0dFJBc3Y5MEc1azlnbFZhMGFKNWtfaU1IdWpoS3lvVlBUMGhzRDlIelV0ZDNvbFk4QjlfS1c3V3lSVGEyTk5LMkQwcl9lS3dhU192dDNDTlJhRXZjX2VPTzVsMENSOVptU1lXdm5EMUJTbjNpZ2xKMWtQUQ?oc=5) <sub>Unite.AI</sub>
- 📰 2026-11-30 [Pony.ai gets approval for robotaxi testing in Changsha, China](https://news.google.com/rss/articles/CBMivwFBVV95cUxQUkVYektWNHl0RGNFcXpjNnVTcU0wLWRYcTJLQmxhT0pBd2EtZXRoQTZ1M3dEX3VOODlEX2hjQW5EZVFFOWROekFWckxBRkxsV1AtQlZqSm5ld3F4aWRxQUJSRFgxWEZiMkk1eExXeWYzMVdsMDRob3MwNHpkQVEwQWttVGc5Y2didVU2QlBLeHp3QWxSWUhrUjNEWE1GVTBEQ1hHcmJSV3V2M0h3RzBVVE83eXdEVnBPUE1sdmNZQQ?oc=5) <sub>StreetInsider</sub>

</details>

<details><summary><b>WeRide</b> (152)</summary>

- 📰 2026-11-30 [Singapore restricts autonomous vehicle testing after two near misses in one day](https://news.google.com/rss/articles/CBMi4wFBVV95cUxQbnFXUDdNWE54a1ZlakpHcjJvQ0t4a3FJUlBuejNPLUxFeWI5bng4NXhNN0NzeFRldUYyTURTR1lzRG03UEJtQTlCUm1HU0hpUHRxU2o0Rnh4NHRmaEVTeFpiLUdGTWVMSm9QYmVRdXBBQUpHTExRRzRMVnJoeE9lOFR2NURqVEkzSUxYbWFJZ3IyTXFSNjNjSlRzUUFoOHVodDZpQW5pQU81dWwtU3lVeGRYZlpUVE9DZVlPU0Z1U0FUVUE3T0pYWWpTaGVFRlB6X01DTDhQb0x1OG9VTjhhbk05bw?oc=5) <sub>Global Fleet</sub>
- 📰 2026-11-30 [全球首个！文远知行获ISO 24089认证：自动驾驶OTA安全再升级_热点推荐](https://news.google.com/rss/articles/CBMiYEFVX3lxTE1zUDdkTnF1THRHVHpHbWVGTHc2S1RMUE5PSkRDTWVoYW1wOGdZaHVzYUc2N1F0WkVmRThfZVB2NmZaMHJBN1NRZ2ZVVVZXS3k5VnZqeFZLNExrbDFUcllrQQ?oc=5) <sub>证券之星</sub>
- 📰 2026-11-30 [文远知行取得ISO 24089道路车辆软件升级工程认证](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9CQVlOT3Uya2tUOFZraXFrYS1wbXE2bDVUY0pZNmRjbDFfTUJmek5Qb19FODU4RWJNTXJpMjNiRnhNUU1lNUFNU1JrblRURFpTY1A1a2VHWmUwM0k?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-30 [覆盖全球13国 文远知行获ISO 24089认证](https://news.google.com/rss/articles/CBMiW0FVX3lxTE43MmVsd3NUX1NTVTRNRTNSXzhiZDZrRkdzMm83VVEyUWI3Um01cHNvNWlqWVRpV29ScGVIU3hTUlhDNGIwM3Y4X1U5dWFzMTMzci1qREtXaDh6NEE?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-30 [上汽大通万台RoboVAN交付新石器 无人物流车破万](https://news.google.com/rss/articles/CBMiTEFVX3lxTE8zUDM0aWo5V0NZZ1NXa19SUmdiRDJJWEV4NmFjY1M3X25BbVdLRjhGVVZDWDBCcWNEdm5EaDNFYkl6Y1B1VkI4bTlOQXc?oc=5) <sub>www.itsdw.cn</sub>

</details>

<details><summary><b>Horizon Robotics</b> (151)</summary>

- 💻 2026-11-22 [HorizonRobotics/holobrain-0.5-homepage](https://github.com/HorizonRobotics/holobrain-0.5-homepage) <sub>GitHub</sub>
- 💻 2026-11-22 [HorizonRobotics/HoloBrain](https://github.com/HorizonRobotics/HoloBrain) <sub>GitHub</sub>
- 📰 2026-11-30 [EponaX Driving Model: 240 km Shanghai Test at 10 Hz](https://news.google.com/rss/articles/CBMikAFBVV95cUxPV0N4LXhITWc4U1lJQ2pqdkY3REQ5V1dkRU1DMHhxcWJCckRMYWtBbzI2RXNINUgxMTlXemF6WGhnS2lQeVpZVFVVNWFsLXZSMmVhOXhLMEV5SDdSV2dJQ1BqcjhkWmZNZFNoMW96QXJPWHAzOU1USUh5Q1AtRjBvcjNuV3FOeU1Yc2JxaU9KMFo?oc=5) <sub>explainx.ai</sub>
- 📰 2026-11-30 [【视频】广州车展: 细看iCAR V25与网红V27](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5xdEVvVk1PS2FNNzRLSEVCMHhBV0YyMFFEWEFuT0tyd0xwenNWNkxqVU9uTnRGNXdvcVg3WFZkRkxRblJCMG5TcnY5bHJockFCTjBfTUZCcW1mTzg?oc=5) <sub>汽车之家</sub>
- 📰 2026-11-29 [三款方盒子横评：当方正造型遇上高速NOA，旅行者7的油电同智为何值得细看](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBsSTlpeE9MdUhGS3ZkU3BCeVNYMXVSQVI4V1p3bEdyOE9XbnQ4UHFudmk1TE4yZk5pUnZjTVIzRG04WDExYkJTQnNlLWRTRTk0VHlEbVkzVTFWSDluZTg0?oc=5) <sub>新浪网</sub>

</details>

<details><summary><b>DeepRoute.ai</b> (17)</summary>

- 📰 2026-11-30 [高阶智驾的下一场仗，在15万元以内](https://news.google.com/rss/articles/CBMifkFVX3lxTE03MGVsNFM4WWJhTGlxOTN3WWYtbXduU2FwdEJzUmFETzFyOWQ2TWdRT0w4ZWlVOGtUM1NpYXBPc0NVMzdpV19UZ1ozU2dSWXNiNUJiYzBMMUlJQURnNU5NYnVtaHdFUHAzWm5WUDdMU2tzWnpQdVJ6TUdZTUtxdw?oc=5) <sub>车行杭州</sub>
- 📰 2026-11-28 [顶尖澳门彩098258联名空调亮相：以冠军品质定义智能温控新标杆](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBXWkNXS0UxcFBzX2pVV3dBcGVURVpmVUk1RlVKYkZtWUkwVTRvSDdaSmxTdUVFcE9TaW4waFE3SFpSeHdSWEkxWU1FeENLYXFrUVNZ?oc=5) <sub>集微网</sub>
- 📰 2026-11-27 [元戎启行的这个RV方案感觉已经很接近特斯拉FSD V15了[哆啦A梦吃惊]猜猜看哪个车型会首批搭载？ ​](https://news.google.com/rss/articles/CBMigAFBVV95cUxNU2l1S0NlMGl5NTZ0VTFfbFpmdVd4VlVndU82YkFrRnZYeFR5dmxSakc3OWJqalM3Z21mX2x0Y2xoNzBRRXJpeG55SXlNUU5NTFZBNDNzRDYtelRLY1NqT3ZZdFE0Zi02aWJ6U0lvU0xuLVBIc0k1WktCamd6dnEzTQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-26 [特斯拉Reality View引关注，元戎启行发布深圳街景渲染视频](https://news.google.com/rss/articles/CBMigAFBVV95cUxOWXVweWkyU3RMMW1URnhrSHJBWkdfLWtVbEdUUkRjd0tPZUM2WDFybUVmRjcta3MwWHRWYjA5Z052dG1DTDFrdFJMRURXdE9KeGM0NWF3UUNNTDl6STZnbkRaZjdFRTJ4cS1mZE9EemxUd01kOERvaVUtS3VYWjdraQ?oc=5) <sub>手机新浪网</sub>
- 📰 2026-11-25 [特斯拉FSD V15 Reality View惊艳 元戎启行同类技术曝光](https://news.google.com/rss/articles/CBMic0FVX3lxTE5jNldwNDBLcDU5OVNNckN3RzhlMXVZdFJ5a2haZXpSTHJsc1BqcmRSRUd5eWlyRVZVcnUycU1VT0ZHancxaFZ1eXVxTmxDVVlkc2llODB4ME9fVmVDMVJ3dTA4ckRRV0hSMGMtbjRQUlV5cDQ?oc=5) <sub>手机新浪网</sub>

</details>

<details><summary><b>Mobileye</b> (14)</summary>

- 📰 2026-11-27 [Why Automakers Are Shifting Autonomous Driving Budgets Toward Edge AI in 2027](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNeTV1TFRGQjVlTkc0TGVaOGJ1YUJxOTFER3RQaFFTU0Fab255RWJlRUFKRjN0MmhjZHFNcVlQbjRTbzNBUnZ1MkxFTF9wY0ZYY0pscXRuWDY2SHFCZG9jakJRN1lUM3lGMmVvaDFLb1ZnNmFraS1CWDc3dnAwVmdfX0Z0Wk1IZlc3ZUd5dXY5MVlLeDlxQjl6MHBzcm5WcUZzbTUtU1NFZmw4dw?oc=5) <sub>The Weekly Driver</sub>
- 📰 2026-11-26 [Has Mobileye Global (MBLY) Fallen Far Enough To Look Undervalued?](https://news.google.com/rss/articles/CBMi2AFBVV95cUxPbmdYOTJyc1VLTFNOTDR3eXB4alExa1VIazR0UlRlWW9JeVRPYmZ0LUZCNnNyRkdrc3lKd1hLWU5nX293QUZadmU3SW9KREtzWjIwemhpaUpzMTNCN0F3ZDFGcHNZaU1OZkJxM3ZKTVF4ZVRwZ0Y3aElrQlVvcVBOMi1yRjhTWTZsak1hVExvdkpia3JmZDBKRUxRQzV1bWdQM1dXTHdHaFlFQ21kTXBWemRrMklERzdOcmdaNjNJVktTaUY0Sk10bWNOVHctZm5OMjBUYXhzeXLSAdgBQVVfeXFMT25nWDkycnNVS0xTTkw0d3lweGpRMWtVSGs0dFJUZVlvSXlUT2JmdC1GQjZzckZHa3N5SndYS1lOZ19vd0FGWnZlN0lvSkRLc1oyMHpoaWlKczEzQjdBd2QxRnBzWWlNTmZCcTN2Sk1ReGVUcGdGN2hJa0JVb3FQTjItckY4U1k2bGpNYVRMb3ZKYmtyZmQwSkVMUUM1dW1nUDNXV0x3R2hZRUNtZE1wVnpkazJJREc3TnJnWjYzSVZLU2lGNEpNdG1jTlR3LWZuTjIwVGF4c3ly?oc=5) <sub>Simply Wall St</sub>
- 📰 2026-11-26 [Shimmick And 2 Other EV Stocks To Own](https://news.google.com/rss/articles/CBMilgFBVV95cUxQWjNPbHNyS0xsVmZWRTVra0gxZV81TklmR01YOUJhU2IwazJsb2d2aE9FaFlYRTVoMzJKQy1HMmJ4djJWSkMwbW0xb2NZaHdobnY0d2pZa1hXV0xYTnp4S0VlLXJhREZ5Z3Brc1NHNVRDNnFEaGtmb1dZU0kzaE12Z3NVMWVrZmtHdUMtSWF2U0hXX09iQXc?oc=5) <sub>Yahoo Finance</sub>
- 📰 2026-11-26 [Mobileye Faces Rising Competition in Driver-Assistance Chips](https://news.google.com/rss/articles/CBMinAFBVV95cUxOS3dfVkV6M3dNNlh3Qlh4LVJjTlk1Y2FZRkhEZXBKR1RBVEdUYTNLR0RieUJwSmdBU3c4THIybEhlT1lwQnBocWU1X0ZvVUI4cW5KRUUtTFBrNlBMQ1lqdEZQa0RRd0ozaVdFTkR2ZVFvYngyUGVwZkdoS1hKYmhCN2lkWVFXRzFpRlBKeFl3WVZuakpfSkp2X3JMMDc?oc=5) <sub>Wisevoter</sub>
- 📰 2026-11-25 [Mobileye faces new competition as cars get smarter](https://news.google.com/rss/articles/CBMipgFBVV95cUxQTEZyekgzdFhjTy1DUzIyVHUtOUdyM3U3YWJmd0g1TDE0b2F5U09INkh6N3NycHNkSnBPYzJ2cENQWVFmMzdHOFdEdWVudm5fNnpsWlRPQjhrN1cxVWpJVTF1LW9ETUhfSGYxZFFHX2RFa2ctZGc0MGF6a2lMU3kyeFRQR1BuS0tIWXNmVnJwOHdYS2VSYUM1VGFMMGF1MzZUd0gwQVB3?oc=5) <sub>Yahoo Finance</sub>

</details>

<details><summary><b>Aurora</b> (30)</summary>

- 📰 2026-11-27 [Driverless Trucks Are Already Here. Is Pakistan Ready?](https://news.google.com/rss/articles/CBMikAFBVV95cUxPanljb0t0eVlZaDV0dWZ4c0FHNTFvcTktTk1pZnpMT3R2T0lXQjlKMkx2N2V6TVNzOU9iRi10b3Byc2RWVTkyYmdTeEZHTjlJX096X3hGcWQwUlF0U182X0E2X0E2dXd1Qjh5SUIwRTlMcndZeUNUTnZzZUtOTGtsWllZNHRjQi1Dc3Q0ZHpsTTc?oc=5) <sub>Pakwheels</sub>
- 📰 2026-11-27 [AUR Legal News: Aurora Faces Securities Fraud Investigation](https://news.google.com/rss/articles/CBMitwJBVV95cUxQbDdxN2hoMm1FVG1vRHNlMGNNMVFfY1B1UnFEeFFhaU1yQTFWbUtKX2QtMDRKOG5XT0dkS0pMVDJHeHdqTDZtcV9WNXpESDkzUzd3eWpVVUhGS3Myd1BmZ2Q0cUZzd25EZXgtbDlYZXZURTNrMDc2Ry1KTk90M0g0NW9yWE05NmxzSzBqcG9tOEQwMWQya05nbmJEdUctWHNVOElIVHJpYktDSHlTa1dmRVB1MFI0NTZnSGY0dUF1Zk1oLU5kZlczRlF1ZWExeXRBOFY3TXdhT1V4RDJoS0V2RDhSTzBYelRWbXhwazE3eXpDODgxTXhrZFp0NWluS1R5Nm5iTlNoRWxLZ2RXTVEyWnZRSWFEcGx5cnAybXhOVGpCRVRZNlhXWE9DcE05V2hyMFFrV3Nsdw?oc=5) <sub>GlobeNewswire</sub>
- 📰 2026-11-27 [Competitive Analysis of Autonomous Vehicles Market: Waymo,](https://news.google.com/rss/articles/CBMilwFBVV95cUxNQjdpUFNMQzN3REM5ekNZaV9JUlU1TlFZWWtKb28yNTNRaHFHVjNWM1RxVl9NbDA0Yl9TWGJlOVF0WXVPVHV6VE1kSXJOaEVYcFVFb3RYd08xb19JWFhwUENlaElmV1ZVWjJuMzg4WTJRM2piQ3dUSkhrSHQwYjIxNUc0N0IzcWZtdXlnbnFhUW91eXJXYW0w?oc=5) <sub>openPR.com</sub>
- 📰 2026-11-26 [Physical AI comes in every shape. Connectivity decides which ones scale.](https://news.google.com/rss/articles/CBMioAFBVV95cUxNUFkyZ1k4ZFRpSGpVSEZmY1J6dTFPNWFzTDA2ZV9lQm5qdHJtOFlxdU9Gd2NZNXRvcDRuQjZzaFVLVzNyc25QTVptOGI2VHcyLVBjcDJRVkpfdU1WT08xNW1oZVllTFdVYmxuZUpMRUtHVnZnVHhGTVZleXVvbGIxRFMzd3QtS1lFWWoyZklSdERDb0ljam9wZDFwZ3JMcUZo?oc=5) <sub>Cubic3</sub>
- 📰 2026-11-25 [Notice of Investigation of AUR: Kessler Topaz Meltzer &](https://news.google.com/rss/articles/CBMiqAJBVV95cUxOSlh0RmpSLUI5ZGFGYTkwS1EwUHdsYmpfV0lETHR4UW1wUS1RSlVVdUY1bi1jNVRtM3hKLWlQNXBBVk02Ti1CcWViWWhJLTlybmcxRnliWG45Z0RUQWRiTFE4aDZHeVFXUDNrNDZUUGdJdENTMjJtYkk3R0pzaFQtLVd0ZDBwV0RtRU5GSHNJMTJFdUtNMFlOdnRaQzhWQXdmYjM4UW10VFIyY2JRS2tBTTdpSDhIVXhLUVJFQjJULUdyR0MzdnBkR091N2VrT3JqdEcyaE1oRkttUzlDbm00WkFjWllkZWJjbFlZZUhKUDZWcTlHRWc0YlJwcllqdW0tSHM4YzREUGpDWHREWUZiZFBiQkV0QW1hN24yR0hBYnEyWlJidjFGaQ?oc=5) <sub>GlobeNewswire</sub>

</details>

<details><summary><b>Zoox</b> (117)</summary>

- 📰 2026-11-30 [Tesla Promised A Robotaxi Revolution: Here's The Reality So Far](https://news.google.com/rss/articles/CBMiggFBVV95cUxQeUdBMzhFblVNWVQzVkhuSTBzWkRWS2RfS0NHdmRIbWZLWi1NUGNFeXhvZl9JX3hDbmEzd1FYZk5UeUhrdklGaEVySkNNa0k5SFNaYWNmLXk2VDEzT0dXRF9iWTdXcDI2Y1E1Z1h4UENjT1NNbHktOUptR2JyanJtaUJB?oc=5) <sub>CarBuzz</sub>
- 📰 2026-11-30 [Should Driverless Taxi Testing Require Action From Uber (UBER) Investors?](https://news.google.com/rss/articles/CBMi3AFBVV95cUxOOF9yNWVIZFp3UHpTUDJWSHBWUVVER1JXMGVBTHRoaUhrWXJtcWQ4Q3JyZGNmaDZMX0gxY25HbnJpOFVDWFlIXy0wNVdMZ0xxNUJaQkJGNThEOUZ4RzhBcnJpcDVHVUFYdTdha1lLOXAzbmJrVGIwQk9hemhKLVA1Z21WQjlnaWlwTEtDUVRIYlVuaTdRTnRKVkhBb1hQU1VNVWNoQWNDb1VUQ2YxWDhSSm94eXBUTDAzU0ZCU3h3UWJSa2ZvcE1wc2xadHVTdzJ6aGNBZUlhMmVhYUNl0gHcAUFVX3lxTE44X3I1ZUhkWndQelNQMlZIcFZRVURHUlcwZUFMdGhpSGtZcm1xZDhDcnJkY2ZoNkxfSDFjbkducmk4VUNYWUhfLTA1V0xnTHE1QlpCQkY1OEQ5RnhHOEFycmlwNUdVQVh1N2FrWUs5cDNuYmtUYjBCT2F6aEotUDVnbVZCOWdpaXBMS0NRVEhiVW5pN1FOdEpWSEFvWFBTVU1VY2hBY0NvVVRDZjFYOFJKb3h5cFRMMDNTRkJTeHdRYlJrZm9wTXBzbFp0dVN3MnpoY0FlSWEyZWFhQ2U?oc=5) <sub>Simply Wall St</sub>
- 📰 2026-11-29 [Book an Uber and ride in a driverless car. Science fiction? No, reality. In which cities are robotaxis available?](https://news.google.com/rss/articles/CBMi8gFBVV95cUxPdHBKMUVrMWMtMGZKTWVoV2ZjS2ZvVUFNUUo4bjR1ejY3SmpiNnJndW5SX3NQUDEtNGU0eE1ROS1uUWtjZlROcFNhYmJOSTBIV21BRnFGbVRUazVVS1BkNHRrVG9zUW9mX0hZU0diQlFWYXVjOW80RTV4WGVFT1NmaUxXdG50U3lTZHlYQ2dMclpOX0t0VFJUT3hLU0o3M0xocGVYb2JDVG1vRk1jQVVGZk8tRVdNWjZWWnBGVi1NZThmQ2lTSEstSVR4Q3JwRXZNUnNHLWlMVVhpWnZ6NFhwZmZfNkhRMDRnVkgtT2NiemhPZw?oc=5) <sub>The Flight Club</sub>
- 📰 2026-11-29 [AEye's CFO Joins an EV and Transportation Investor Day on Dec. 9](https://news.google.com/rss/articles/CBMijAFBVV95cUxPMFVIMXdESV94V1NWZHlKVkY4ZDVJcHo5TXluLXNlUHc2Mi04TXU2czVjdl9DdEdYVnIyajZpeU10TWtpZHFyTzhYN0RjTmFkQVgyamZheUdRY3JvRngyRW53bjVPTHlEMzhoOEtFMnFwM3hVdlpjT0hsWGFKelU0S1ZwX2VZRjhXMmxHNQ?oc=5) <sub>EVXL.co</sub>
- 📰 2026-11-29 [Uber, Nuro Test Driverless Lucid SUVs in SF](https://news.google.com/rss/articles/CBMipwFBVV95cUxQR2N6VGxiS3UteXhIdk1IRlB6VklwdGtfamFSR0lvWUZsUTZOUWR1d3ljdFVBMVFZRER6QS16NUZzdmNJVjFZbGp1WFJXWjJYU25GdTJZbUZGQVpQZ1hJOHV2Q0prc2M0ZWJocmt6ZjFUTEdxTUk5TzUxYXVWXzZzZ3V0U0ZwNk1lcUFtakdkc2kwSzdrTnFOZnp2QjZ4YkFvcFdNY3J0aw?oc=5) <sub>Wisevoter</sub>

</details>

<details><summary><b>Motional</b> (36)</summary>

- 📰 2026-11-29 [TechCrunch Mobility: Uber and Nuro enter Waymo’s turf](https://news.google.com/rss/articles/CBMijwFBVV95cUxQODBnc3FJY015ME9ERkdHTkNXRWRlenZId2RENzBqWkFURTFIeGJIY0JwMzFJVEFORFZtZkE2WWw0LVU0WFNjWXU4U3J2ZEZKeEtfbXVLZkY1WDBtMGppY3dEOUlzSEp0dlBmUDkyYnVyQ0RSMmVmNzJpSUFSaWU4WVpkVnBZQzZ5MDlzc2RCdw?oc=5) <sub>TechCrunch</sub>
- 📰 2026-11-29 [Uber and Nuro Test Driverless Lucid Gravity SUVs in San Francisco](https://news.google.com/rss/articles/CBMiWEFVX3lxTE9wTzc2Vy1YLS0wTXJaclRxVzZ2d0Q1TkxiWGFDZUphd0pfNjVTVXZYS04xMWhSTVROUzRqZTdwbDFSUGxBTjVMTElmYzlBYnRRZXZNV2F4YTQ?oc=5) <sub>www.tokenpost.com</sub>
- 📰 2026-11-28 [Hyundai’s Motional Completes Safety Reviews Ahead of Driverless Robotaxi Launch](https://news.google.com/rss/articles/CBMi1gFBVV95cUxPZEthbTFoazR0X0pubWZiNTVrbG1IUEIyaDc1a1k2RVJCNHlEWURWZVlZRG5yUHpXNEdWNnZCSHFUbUlvT3ZUY0JtOG1IbEllakZfSlNWZVBSNzNpWk43UUZ0eTBlbnhsMG1yNC1wa1VTeTJlS1RVX1FJWjlKdDYzVXZwR3ZsNWpaT3RjWTY5UXN1TzRlbzMtSWtmblRxeElmOF9hU0dBcHQyOGtGbVVwbkZ5dmIwTmRUY2Q1d00yVGZqV3FiSk1uaEFna1EyLW5hM3liMTRn?oc=5) <sub>NewsBreak: Local News & Alerts</sub>
- 📰 2026-11-28 [Robotaxi Market on the Verge of Taking Off... Which Korean Automakers Stand to Benefit? [Weekend Money]](https://news.google.com/rss/articles/CBMie0FVX3lxTE9WdExydXRKUXdVXzAwSXdjRTRVX3RDOGM1VFd4MmNRaUNBaFhxVWlnNUNxaTdWRDVYZnd1UzlEbUlKVVlydWlZeFgtNjlPdFF4S0I5aWI5SHBLMEZvejRid0I3OTVrRGFnRm1BLTlTTy1wcDUxRHpnN1RGRQ?oc=5) <sub>아시아경제</sub>
- 📰 2026-11-26 [Hyundai Motor to Begin Supplying Robotaxis to Waymo Starting in the Fourth Quarter : Finance : JKN](https://news.google.com/rss/articles/CBMiYkFVX3lxTE9QTVEzS1B4cFlESWNVbklSTGlEc2RfV05ESzRaVGgxZFhXemNhRWdQaU9vMkdCcTRKWFNvYnFaSnk2NGRGZzFOUmVtQVhvWC1RWmRKa3VQYV9maVdxeXBMRk1n?oc=5) <sub>재경일보</sub>

</details>

<details><summary><b>comma.ai</b> (1)</summary>

- 📰 2026-11-23 [Open Source Drive by Wire Kit Retrofits Standard Passenger Cars for Autonomous Research](https://news.google.com/rss/articles/CBMisgFBVV95cUxOYkF5ZVN3eWtSa1FRSnF4Z091VFZlQ2pwZHIybWlxRHhMRXdwWFZMQk43QUNTc3d2VkNRbmNuSGxKUXh1Z0JMN1BfeHFqbFRtM2VnWldHeE9TQ0RVYThPVEpvTnpESTVYWEJZWlJDWWRqbVFYM1dTdFRkWklFd014a2N1d0ctbjlIQy16VW1YYnh1bm1rSmdOdHJvb0JGN1FTbVMzM2F0RUR5RF9SRnNfS1Z3?oc=5) <sub>Bioengineer.org</sub>

</details>

---

<sub>Generated by [`scripts/run.py`](scripts/run.py). Scores and summaries are automated and may contain mistakes; PRs to [`config.yaml`](config.yaml) `curation.include/exclude` are welcome.</sub>
