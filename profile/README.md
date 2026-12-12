<p align="center">
  <a href="https://starvla.github.io/">
    <img src="https://raw.githubusercontent.com/starVLA/starVLA/starVLA_dev/assets/logo.svg" alt="StarVLA" width="112">
  </a>
</p>

<h1 align="center">StarVLA</h1>

<p align="center">
  Open, modular infrastructure for Vision-Language-Action research and embodied intelligence.
</p>

<p align="center">
  <a href="https://github.com/starVLA/starVLA"><img src="https://img.shields.io/github/stars/starVLA/starVLA?style=flat-square&logo=github&label=StarVLA" alt="GitHub stars"></a>
  <a href="https://arxiv.org/abs/2604.05014"><img src="https://img.shields.io/badge/arXiv-2604.05014-b31b1b?style=flat-square&logo=arxiv" alt="Technical report"></a>
  <a href="https://huggingface.co/StarVLA"><img src="https://img.shields.io/badge/Hugging%20Face-models%20%26%20data-ffd21e?style=flat-square&logo=huggingface&logoColor=black" alt="Models and data"></a>
  <a href="https://github.com/starVLA/starVLA/blob/starVLA_dev/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License"></a>
</p>

## Build VLAs like Lego

StarVLA is an open-source research platform for building, training, evaluating,
and deploying Vision-Language-Action models. Models, action heads, datasets,
trainers, configurations, benchmarks, and deployment interfaces are separated
behind clear boundaries, so researchers can replace one component without
rewriting the complete stack.

The ecosystem currently includes:

- **Multiple VLA designs:** FAST, OFT, flow-matching PI, GR00T-style
  dual-system policies, and world-model-based action prediction.
- **Flexible training:** VLA fine-tuning, VLM/VLA co-training,
  cross-embodiment training, distributed training, and RL post-training.
- **Broad evaluation support:** SimplerEnv, LIBERO, RoboCasa, RoboCasa365,
  RoboTwin 2.0, DOMINO, BEHAVIOR, CALVIN, RoboDojo, and real-robot examples.
- **Open artifacts:** training recipes, evaluation code, model checkpoints,
  datasets, and technical reports.

## Start here

| Resource | Description |
| --- | --- |
| [**starVLA/starVLA**](https://github.com/starVLA/starVLA) | Main modular VLA development platform |
| [Quick Start](https://github.com/starVLA/starVLA/blob/starVLA_dev/docs/starVLA_guideline.md) | Installation, training, and evaluation walkthrough |
| [Project website](https://starvla.github.io/) | Documentation, results, and contributors |
| [Hugging Face](https://huggingface.co/StarVLA) | Released models and datasets |
| [Technical report](https://arxiv.org/abs/2604.05014) | StarVLA architecture and design report |

## Featured projects

| Project | Focus |
| --- | --- |
| [**StarVLA**](https://github.com/starVLA/starVLA) | Composable infrastructure for VLA research and deployment |
| [**StarVLA-alpha**](https://github.com/starVLA/starVLA-alpha) | A simple, direct, high-performing VLA baseline |
| [**VLAct**](https://github.com/starVLA/VLAct) | Representation-centric continued pre-training for VLA models |
| [**starRoboHarness**](https://github.com/starVLA/starRoboHarness) | Evaluation infrastructure for robot policies |

## Join the community

Contributions of all sizes are welcome—from bug reports and documentation to
new models, datasets, robot embodiments, and benchmark integrations.

- Read the [contribution guide](https://github.com/starVLA/starVLA/blob/starVLA_dev/docs/CONTRIBUTING.md).
- Browse [open issues](https://github.com/starVLA/starVLA/issues) or propose a focused pull request.
- Join the [contributors group](https://github.com/starVLA/starVLA/issues/393).
- Find the community discussion channel in the [StarVLA development log](https://github.com/starVLA/starVLA/issues/64#issuecomment-3715403845).

## Citation

If StarVLA helps your research, please cite the technical report:

```bibtex
@article{community2026starvla,
  title         = {StarVLA: A Lego-like Codebase for Vision-Language-Action Model Developing},
  author        = {{StarVLA Community}},
  journal       = {arXiv preprint arXiv:2604.05014},
  year          = {2026},
  eprint        = {2604.05014},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO}
}
```

<p align="center">
  <b>Open infrastructure for faster, more reproducible embodied-AI research.</b>
</p>
