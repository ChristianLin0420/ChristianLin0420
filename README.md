The preview now follows GitHub's theme (light/dark), and the banner ships as two SVGs swapped by prefers-color-scheme.

Three files to commit: README.md, assets/header-light.svg, assets/header-dark.svg.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img src="./assets/header-light.svg" alt="Bor Jiun Lin — Machine Learning Engineer" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://christianlin0420.github.io/portfolio/index.html"><b>Portfolio</b></a> ·
  <a href="https://christianlin0420.github.io/portfolio/papers.html"><b>Papers</b></a> ·
  <a href="https://christianlin0420.github.io/portfolio/gallery.html"><b>Gallery</b></a> ·
  <a href="mailto:crlc112358@gmail.com"><b>Email</b></a>
</p>

---

I work on vision-language-action models and learned world models — systems that build an internal picture of a scene and use it to decide what to do next. Most of my time goes to reinforcement learning in simulation, and to the question of whether any of it survives contact with a real robot.

Outside of that I photograph landscapes: weather, light, ice, moss. Same interest, really — watching a system change state and trying to be there at the right moment.

<br />

## `01` — Career

**VLA / WAM Engineer** · Robot Era · `2026.09 – present`
<sub>Building vision-language-action and world-action models for humanoid platforms. Long-horizon manipulation and cross-embodiment transfer.</sub>

**Machine Learning Engineer** · NVIDIA · `2025.03 – 2026.09`
<sub>Fine-tuned VLMs (NVILA, Qwen2.5-VL, LLaVA) with GRPO on industrial video understanding, +54% on instance action recognition. Few-shot video fine-tuning of the temporal-grounding model LITA with PPO / GRPO / GSPO, +35% IoU. Raised Cosmos-Reason 1.1 multi-action recognition to 97% via dynamic frame sampling and question augmentation, on limited data.</sub>

**Machine Learning Engineer Intern** · Google · `2023.07 – 2023.10`
<sub>Built a convolutional-recurrent model in C++ and Python for touchpad-gesture and mouse-movement recognition, deployed to internal tools with TensorRT for real-time response. ~98% average accuracy at low memory usage, with the full pipeline — curation, design, optimisation, deployment — through TensorFlow's C++ API.</sub>

**Cloud Solution Architect Intern** · Microsoft · `2022.08 – 2023.06`
<sub>Integrated Azure Cognitive Services into customer proofs-of-concept. Fine-tuned OPT models with DeepSpeed on proprietary enterprise datasets. Brought Azure OpenAI (GPT-3.5, GPT-4) into Microsoft Teams with client-provided fine-tuning data.</sub>

<br />

## `02` — Education

| Degree | School | When |
|---|---|---|
| **MSc Computer Science** | National Tsing Hua University | 2022 – 2024 |
| **Exchange Scholar** | UCLA | 2024 |
| **BSc Computer Science** | National Tsing Hua University | 2018 – 2022 |

<br />

## `03` — Papers

**The Lie We Tell: Correcting the Euclidean Fallacy in Vision Language Action Policies via Score Matching on Tangent Space**
`ICML 2026` [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.01847)
<sub>A manipulation diffusion policy that diffuses in the Lie algebra se(3) instead of Euclidean space, so every intermediate sample stays a valid pose. CALVIN ABC→D chain length 3.27 → 3.51.</sub>

**Dynamic Context Adapters: Efficiently Infusing History into Vision-and-Language Models**
`ICPR 2026` [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.10525)
<sub>Per-layer adapters fed by a fixed-size compressed memory, giving a frozen VLM temporal history at constant attention cost. +7.1% success rate on VLN-CE R2R Val-Unseen.</sub>

**HAQO: Heterogeneous Agent Q-weighted Policy Optimization**
`ICLR 2026` [![OpenReview](https://img.shields.io/badge/OpenReview-8C1B13?style=flat-square)](https://openreview.net/forum?id=kPrvXjUZPG)
<sub>Q-weighted variational surrogate that extends trust-region updates to policies with intractable log-likelihoods, with a monotone improvement guarantee.</sub>

**EDELINE: Enhancing Memory in Diffusion-based World Models via Linear-Time Sequence Modeling**
`NeurIPS 2025 Spotlight` [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2502.00466) [![OpenReview](https://img.shields.io/badge/OpenReview-8C1B13?style=flat-square)](https://openreview.net/forum?id=ph1V6n7BSv) [![Code](https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/LJH-coding/EDELINE)
<sub>A Mamba state-space recurrent embedding conditioning a diffusion next-frame predictor. 1.87× human-normalised score on Atari 100k.</sub>

**HGAP: Boosting Permutation Invariant and Permutation Equivariant in Multi-Agent RL via Graph Attention**
`ICML 2024` [![Paper](https://img.shields.io/badge/Paper-0B5394?style=flat-square)](https://proceedings.mlr.press/v235/lin24m.html) [![Code](https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ChristianLin0420/HGAP)
<sub>Graph-attention agent network that is permutation-invariant and -equivariant by construction, and can reason about entities currently out of view.</sub>

<br />

## `04` — Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-004482?style=for-the-badge&logo=c&logoColor=A8B9CC) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**Modelling**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-2B2B2B?style=for-the-badge&logo=huggingface&logoColor=FFD21E) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

**Training & serving**

![CUDA](https://img.shields.io/badge/CUDA-2B2B2B?style=for-the-badge&logo=nvidia&logoColor=white) ![TensorRT](https://img.shields.io/badge/TensorRT-2B2B2B?style=for-the-badge&logo=nvidia&logoColor=white) ![DeepSpeed](https://img.shields.io/badge/DeepSpeed-0F6CBD?style=for-the-badge&logo=microsoft&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-202020?style=for-the-badge&logo=linux&logoColor=FCC624)

**Methods I reach for**

`MARL` `RL` `VLA` `WAM` `GRPO` `PPO` `GSPO` `Diffusion policies` `Mamba / SSM` `Graph attention` `Sim-to-real` `Isaac Sim`

<br />

---

<p align="center">
  <a href="mailto:crlc112358@gmail.com"><code>crlc112358@gmail.com</code></a>
</p>
