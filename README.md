# SVoT: State-aware Visualization-of-Thought for Spatial Reasoning via Reinforcement Learning

[![arXiv](https://img.shields.io/badge/arXiv-2606.11770-b31b1b.svg)](https://arxiv.org/abs/2606.11770)

Official repository for **SVoT: State-aware Visualization-of-Thought for Spatial Reasoning via Reinforcement Learning**.

**Chao Lei, Yanbei Jiang, Markus Hiller, Zhijian Zhou, Xunye Tian, Krista A. Ehinger, and Nir Lipovetzky**  
The University of Melbourne

**[Paper](https://arxiv.org/abs/2606.11770)** · **[HTML](https://arxiv.org/html/2606.11770v1)**

> **Code coming soon.** The implementation will be uploaded to this repository. This repository currently contains the paper overview; training and evaluation code is not yet available.

## Overview

SVoT is a reinforcement learning framework for multi-hop spatial reasoning. It interleaves **explicit transition reasoning**, **verifiable intermediate state descriptions**, and **generated visualizations** to track how an environment changes under an action sequence.

Rather than treating state transitions as implicit updates, SVoT reasons about action preconditions and effects before predicting the next state and its corresponding image.

## Method

- **Structured states:** represent each intermediate step with the action and resulting state, including object positions, attributes, and counts.
- **Transition reasoning:** guide both state prediction and visualization generation with explicit reasoning about preconditions and effects.
- **Reinforcement learning:** initialize Anole-7B with supervised fine-tuning, then optimize with Group Relative Policy Optimization (GRPO).
- **Fine-grained rewards:** evaluate intermediate-state correctness, visual fidelity, and transition-reasoning faithfulness; compare outcome-only and process-aware supervision.

## Spatial Reasoning Domains

| Domain | Main challenge |
| --- | --- |
| Maze | Track movement under wall and boundary constraints |
| FrozenLake | Track player position and tile type |
| Sokoban | Track player movement and block pushing |
| Pacman | Track position and cumulative coin collection |
| Gather | Track multi-step movements and color-specific ball collection |

Evaluation covers in-distribution (ID) and out-of-distribution (OOD) settings, including longer action sequences and more interacting objects.

## Highlights

- Up to **65 percentage points** higher OOD free-response accuracy than MVoT on the 4 × 4 Sokoban task (**3.3% → 68.3%**).
- Average OOD free-response accuracy of **44.4%**, compared with **18.1%** for MVoT across the evaluated domains and grid sizes.
- Process-aware rewards improve state tracking and generated visualizations; long-horizon, multi-color collection in Gather remains challenging.

See the paper for complete experimental settings, results, ablations, and inference costs.

## Code Release

The implementation will be added here in a future update. Installation, training, and evaluation instructions will accompany the code release.

## Citation

If you find this work useful, please cite:

```bibtex
@article{lei2026svot,
  title={SVoT: State-aware Visualization-of-Thought for Spatial Reasoning via Reinforcement Learning},
  author={Lei, Chao and Jiang, Yanbei and Hiller, Markus and Zhou, Zhijian and Tian, Xunye and Ehinger, Krista A. and Lipovetzky, Nir},
  journal={arXiv preprint arXiv:2606.11770},
  year={2026}
}
```

## Contact

For questions about the paper, contact [Chao Lei](mailto:clei1@student.unimelb.edu.au).
