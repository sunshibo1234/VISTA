# VISTA: Visibility-Informed State Token Augmentation for Target Invisibility

**AAAI 2027**

**Xue Li**, **Shibo Sun**, **Guowen Liu**, **Donglin Di**, **Dechen Zhan**, **Lanshun Nie**, **Lei Fan**

Harbin Institute of Technology · University of New South Wales

This repository accompanies our paper on enabling vision-language-action (VLA) policies to recover and manipulate targets that are no longer visible.

> **Documentation status:** Installation instructions, training and evaluation commands, and download links are pending.

## Overview

What should a robot do when it cannot see the object it needs to manipulate? The answer depends on the evidence: it may need to retrieve an earlier observation and reopen a drawer, or search an unexplored region for a target it has never seen.

**VISTA** augments pretrained VLA policies with explicit world evidence and a learnable **ModeQuery** token. It combines **3D unknown-region evidence** with **target-specific keyframe memory** to infer `execute`, `memory`, or `search`, and conditions continuous action generation on the resulting mode representation.

<p align="center">
  <img src="assets/overview.png" width="650" alt="Target invisibility before observation and after interaction, and VISTA's use of world evidence and ModeQuery.">
</p>

*Target invisibility can arise before a target has been observed or after an interaction hides a previously observed target. VISTA uses the available evidence to guide target recovery.*

### Highlights

- **Evidence for invisible targets:** dual-view tokens describe unknown 3D regions, while object-indexed keyframes retain earlier target observations.
- **Explicit interaction modes:** ModeQuery distinguishes direct execution, memory-guided recovery, and evidence-seeking search.
- **LIBERO-Occlusion:** a benchmark of **130 tasks** across three difficulty levels for evaluating manipulation under target invisibility.
- **Improved occlusion robustness:** VISTA improves the unweighted mean success rate across the three levels by **20.5 percentage points** over π₀.₅, while remaining competitive on standard LIBERO suites.

## Method

<p align="center">
  <img src="assets/method.png" width="1000" alt="VISTA architecture: a VLA backbone receives unknown-region evidence, target keyframe memory, and a learnable ModeQuery token to condition action generation.">
</p>

VISTA augments the conditioning context of a pretrained VLA backbone with three components:

1. **3D unknown-region evidence.** A frozen VGGT-1B geometry encoder reconstructs scene geometry from ego-view and exo-view images. Accumulated geometry identifies unknown regions, whose image footprints are used to pool visual features into evidence tokens.
2. **Target keyframe memory.** An object-indexed keyframe bank stores the latest object-centric visual evidence for observed targets. Relevant tokens are retrieved when the instruction refers to a previously observed target.
3. **ModeQuery.** A learnable token integrates current observations and world evidence to predict an interaction mode. Its representation conditions continuous action generation through backbone attention.

| Mode | Behavior |
| --- | --- |
| `execute` | Manipulate the target using current visual observations. |
| `memory` | Recover the target using evidence from earlier observations. |
| `search` | Seek evidence in unknown regions to locate the target. |

Training follows two stages: mode alignment with the action expert frozen, followed by LoRA fine-tuning of the action expert with a joint action and mode objective.

## LIBERO-Occlusion

**LIBERO-Occlusion** contains 130 tasks spanning the atomic skills and assets of LIBERO. Tasks are grouped by scene complexity, task horizon, and the number of targets whose visibility must be recovered.

| Level | Tasks | Task structure | Visibility recovery |
| --- | ---: | --- | --- |
| Level 1 | 60 | Single-step tasks | Recover one target. |
| Level 2 | 45 | Multi-step tasks | Recover one target within a task sequence. |
| Level 3 | 25 | Multi-step tasks | Recover multiple targets within a task sequence. |
| **Total** | **130** | | |

For example, a Level 3 task may require the robot to close a drawer containing cookies, recover the visibility of butter, and later reopen the drawer to recover the cookies. Target recovery is interleaved with task actions throughout the sequence.

## Results

The tables below reproduce selected comparisons from Table 1 of the paper. **Success rates (%) are reported as mean ± standard deviation over three training seeds**, with 50 rollouts per task and training seed.

### LIBERO-Occlusion

| Method | Level 1 | Level 2 | Level 3 |
| --- | ---: | ---: | ---: |
| π₀.₅ | 34.6 ± 1.0 | 22.8 ± 0.8 | 4.3 ± 1.1 |
| 4D-VLA | 45.0 ± 0.8 | 18.2 ± 1.3 | 1.6 ± 1.2 |
| ActiveVLA | 32.8 ± 0.9 | 22.3 ± 1.1 | 2.8 ± 0.4 |
| MemoryVLA | 34.4 ± 0.6 | 29.3 ± 1.4 | 6.8 ± 1.2 |
| **VISTA (Ours)** | **65.9 ± 1.2** | **43.3 ± 0.9** | **14.1 ± 1.3** |

### Standard LIBERO

| Method | Spatial | Object | Goal | Long |
| --- | ---: | ---: | ---: | ---: |
| π₀.₅ | 95.7 ± 0.5 | 97.9 ± 0.4 | **95.3 ± 0.6** | 93.1 ± 1.1 |
| **VISTA (Ours)** | **96.4 ± 0.4** | **98.2 ± 0.3** | 94.7 ± 0.7 | **94.2 ± 1.2** |

On **LIBERO-Mem**, VISTA achieves **18.3% subgoal completion**, compared with **8.3%** for π₀.₅. This benchmark uses subgoal completion rather than task success rate; standard deviations are not reported in the paper.

## Installation and Usage

The following documentation and download links are pending:

- Environment setup and dependency versions.
- LIBERO-Occlusion task and data preparation.
- Pretrained checkpoint downloads.
- Training configurations and commands for both stages.
- Evaluation commands for LIBERO-Occlusion and standard LIBERO.

## Citation

If you find VISTA or LIBERO-Occlusion useful in your research, please cite:

```bibtex
@inproceedings{li2027vista,
  title     = {{VISTA}: Visibility-Informed State Token Augmentation for Target Invisibility},
  author    = {Li, Xue and Sun, Shibo and Liu, Guowen and Di, Donglin and Zhan, Dechen and Nie, Lanshun and Fan, Lei},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```

## Acknowledgments

Our work builds on [OpenPI](https://github.com/Physical-Intelligence/openpi), [VGGT](https://github.com/facebookresearch/vggt), and [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO). We thank their authors for making these resources available.

## Contact

For questions about the paper, please contact:

- **Lanshun Nie:** [nls@hit.edu.cn](mailto:nls@hit.edu.cn)
- **Lei Fan:** [lei.fan1@unsw.edu.au](mailto:lei.fan1@unsw.edu.au)

<!-- Maintainer notes: Add the paper/project URLs and verified installation, training,
evaluation, and download instructions when available. Set the code, data, and model
licenses explicitly before distributing those artifacts; this README does not grant a license. -->
