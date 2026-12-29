<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img src="./assets/header-light.svg" alt="Bor Jiun Lin — Machine Learning Engineer" width="100%" />
  </picture>
</p> 

<p align="center">
  <a href="https://christianlin0420.github.io/portfolio/index.html"><img src="https://img.shields.io/badge/Portfolio-6E56E8?style=flat-square" alt="Portfolio" height="22" /></a>
  <a href="https://christianlin0420.github.io/portfolio/papers.html"><img src="https://img.shields.io/badge/Papers-6E56E8?style=flat-square" alt="Papers" height="22" /></a>
  <a href="https://christianlin0420.github.io/portfolio/gallery.html"><img src="https://img.shields.io/badge/Gallery-6E56E8?style=flat-square" alt="Gallery" height="22" /></a>
  <a href="mailto:crlc112358@gmail.com"><img src="https://img.shields.io/badge/Email-6E56E8?style=flat-square" alt="Email" height="22" /></a>
</p>

---

I work on vision-language-action models and learned world models — systems that build an internal picture of a scene and use it to decide what to do next. Most of my time goes to reinforcement learning in simulation, and to the question of whether any of it survives contact with a real robot.

Outside of that I photograph landscapes: weather, light, ice, moss. Same interest, really — watching a system change state and trying to be there at the right moment.

<!-- <br /> -->

## ![01](https://img.shields.io/badge/01-6E56E8?style=flat-square) — Career

**VLA / WAM Engineer** · Robot Era · ![2026.09 - present](https://img.shields.io/badge/2026.09%20--%20present-2B2B2B?style=flat-square)<br />
<sub>Building vision-language-action and world-action models for humanoid platforms. Long-horizon manipulation and cross-embodiment transfer.</sub>

**Machine Learning Engineer** · NVIDIA · ![2025.03 - 2026.09](https://img.shields.io/badge/2025.03%20--%202026.09-2B2B2B?style=flat-square)<br />
<sub>Fine-tuned VLMs (NVILA, Qwen2.5-VL, LLaVA) with GRPO on industrial video understanding, +54% on instance action recognition. Few-shot video fine-tuning of the temporal-grounding model LITA with PPO / GRPO / GSPO, +35% IoU. Raised Cosmos-Reason 1.1 multi-action recognition to 97% via dynamic frame sampling and question augmentation, on limited data.</sub>

**Machine Learning Engineer Intern** · Google · ![2023.07 - 2023.10](https://img.shields.io/badge/2023.07%20--%202023.10-2B2B2B?style=flat-square)<br />
<sub>Built a convolutional-recurrent model in C++ and Python for touchpad-gesture and mouse-movement recognition, deployed to internal tools with TensorRT for real-time response. ~98% average accuracy at low memory usage, with the full pipeline — curation, design, optimisation, deployment — through TensorFlow's C++ API.</sub>

**Cloud Solution Architect Intern** · Microsoft · ![2022.08 - 2023.06](https://img.shields.io/badge/2022.08%20--%202023.06-2B2B2B?style=flat-square)<br />
<sub>Integrated Azure Cognitive Services into customer proofs-of-concept. Fine-tuned OPT models with DeepSpeed on proprietary enterprise datasets. Brought Azure OpenAI (GPT-3.5, GPT-4) into Microsoft Teams with client-provided fine-tuning data.</sub>

<!-- <br /> -->

## ![02](https://img.shields.io/badge/02-6E56E8?style=flat-square) — Education

**MSc Computer Science** · National Tsing Hua University · ![2022 - 2024](https://img.shields.io/badge/2022%20--%202024-2B2B2B?style=flat-square)

**Exchange Scholar** · UCLA · ![2024](https://img.shields.io/badge/2024-2B2B2B?style=flat-square)

**BSc Computer Science** · National Tsing Hua University · ![2018 - 2022](https://img.shields.io/badge/2018%20--%202022-2B2B2B?style=flat-square)

<!-- <br /> -->

## ![03](https://img.shields.io/badge/03-6E56E8?style=flat-square) — Papers

**MAGPIE: Memory-augmented Affordance Grounding via Point-cloud Instance Selection**<br />
![ICLR 2027](https://img.shields.io/badge/ICLR%202027%20Submission-2B2B2B?style=flat-square) [![OpenReview](https://img.shields.io/badge/OpenReview-8C1B13?style=flat-square)](https://openreview.net/forum?id=7l7yCCeSYj)<br />
<sub>A language-guided 3D affordance grounding framework that resolves instance ambiguity through relational reasoning over point-cloud candidates. SceneFun3D mIoU 14.2 → 22.3 over AffordBot-72B, with only 5.05M trainable parameters.</sub>

**MEMOIR: Region-Level Graph Memory for Long-Term Video Object Segmentation**<br />
![ICLR 2027](https://img.shields.io/badge/ICLR%202027%20Submission-2B2B2B?style=flat-square) [![OpenReview](https://img.shields.io/badge/OpenReview-8C1B13?style=flat-square)](https://openreview.net/forum?id=9kGzeI4Wgn)<br />
<sub>A training-free graph memory that replaces frame-level storage with region-level evidence and selectively retrieves historical appearances to recover objects after prolonged occlusion. LVOSv2 J&F 88.8 → 90.1; reappearance score +8.9 points after absences longer than 8s.</sub>

**The Lie We Tell: Correcting the Euclidean Fallacy in Vision Language Action Policies via Score Matching on Tangent Space**<br />
![ICML 2026](https://img.shields.io/badge/ICML%202026-2B2B2B?style=flat-square) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.01847)<br />
<sub>A manipulation diffusion policy that diffuses in the Lie algebra se(3) instead of Euclidean space, so every intermediate sample stays a valid pose. CALVIN ABC→D chain length 3.27 → 3.51.</sub>

**Dynamic Context Adapters: Efficiently Infusing History into Vision-and-Language Models**<br />
![ICPR 2026](https://img.shields.io/badge/ICPR%202026-2B2B2B?style=flat-square) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.10525)<br />
<sub>Per-layer adapters fed by a fixed-size compressed memory, giving a frozen VLM temporal history at constant attention cost. +7.1% success rate on VLN-CE R2R Val-Unseen.</sub>

**HAQO: Heterogeneous Agent Q-weighted Policy Optimization**<br />
![ICLR 2026](https://img.shields.io/badge/ICLR%202026-2B2B2B?style=flat-square) [![OpenReview](https://img.shields.io/badge/OpenReview-8C1B13?style=flat-square)](https://openreview.net/forum?id=kPrvXjUZPG)<br />
<sub>Q-weighted variational surrogate that extends trust-region updates to policies with intractable log-likelihoods, with a monotone improvement guarantee.</sub>

**EDELINE: Enhancing Memory in Diffusion-based World Models via Linear-Time Sequence Modeling**<br />
![NeurIPS 2025 Spotlight](https://img.shields.io/badge/NeurIPS%202025%20Spotlight-2B2B2B?style=flat-square) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2502.00466) [![OpenReview](https://img.shields.io/badge/OpenReview-8C1B13?style=flat-square)](https://openreview.net/forum?id=ph1V6n7BSv) [![Code](https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/LJH-coding/EDELINE)<br />
<sub>A Mamba state-space recurrent embedding conditioning a diffusion next-frame predictor. 1.87× human-normalised score on Atari 100k.</sub>

**HGAP: Boosting Permutation Invariant and Permutation Equivariant in Multi-Agent RL via Graph Attention**<br />
![ICML 2024](https://img.shields.io/badge/ICML%202024-2B2B2B?style=flat-square) [![Paper](https://img.shields.io/badge/Paper-0B5394?style=flat-square)](https://proceedings.mlr.press/v235/lin24m.html) [![Code](https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ChristianLin0420/HGAP)<br />
<sub>Graph-attention agent network that is permutation-invariant and -equivariant by construction, and can reason about entities currently out of view.</sub>

<br />

## ![04](https://img.shields.io/badge/04-6E56E8?style=flat-square) — Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-004482?style=for-the-badge&logo=c&logoColor=A8B9CC) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**Modelling**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-2B2B2B?style=for-the-badge&logo=huggingface&logoColor=FFD21E) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

**Training & serving**

![CUDA](https://img.shields.io/badge/CUDA-2B2B2B?style=for-the-badge&logo=nvidia&logoColor=white) ![TensorRT](https://img.shields.io/badge/TensorRT-2B2B2B?style=for-the-badge&logo=nvidia&logoColor=white) ![DeepSpeed](https://img.shields.io/badge/DeepSpeed-0F6CBD?style=for-the-badge&logo=microsoft&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-202020?style=for-the-badge&logo=linux&logoColor=FCC624)

**Methods I reach for**

![MARL](https://img.shields.io/badge/MARL-6E56E8?style=flat-square) ![RL](https://img.shields.io/badge/RL-6E56E8?style=flat-square) ![VLA](https://img.shields.io/badge/VLA-6E56E8?style=flat-square) ![WAM](https://img.shields.io/badge/WAM-6E56E8?style=flat-square) ![GRPO](https://img.shields.io/badge/GRPO-3D3A34?style=flat-square) ![PPO](https://img.shields.io/badge/PPO-3D3A34?style=flat-square) ![GSPO](https://img.shields.io/badge/GSPO-3D3A34?style=flat-square) ![Diffusion policies](https://img.shields.io/badge/Diffusion%20policies-3D3A34?style=flat-square) ![Mamba / SSM](https://img.shields.io/badge/Mamba%20/%20SSM-3D3A34?style=flat-square) ![Graph attention](https://img.shields.io/badge/Graph%20attention-3D3A34?style=flat-square) ![Sim-to-real](https://img.shields.io/badge/Sim--to--real-3D3A34?style=flat-square) ![Isaac Sim](https://img.shields.io/badge/Isaac%20Sim-3D3A34?style=flat-square)

<br />

---

<p align="center">
  <a href="mailto:crlc112358@gmail.com"><code>crlc112358@gmail.com</code></a>
</p>
