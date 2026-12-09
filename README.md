# mmMind

## Teaching Foundation Models to Read mmWave

**Pose-Guided Kinematic Representation for Human Behavior Understanding**

Duo Zhang, Zhehui Yin, Zhiyun Yao, Haotong Qin, Xusheng Zhang, Hongliu Yang,
Jianyu Sun, Junzhe Wang, Zizhou Fan, Michele Magno, and Daqing Zhang

Peking University · ETH Zurich · Institut Polytechnique de Paris

[Project Page](https://duo-zhang-sensing.github.io/mmMind/) ·
[arXiv](https://arxiv.org/abs/2608.04127) ·
[Video Demo](https://youtu.be/ccmq6U8t-y0)

![mmMind overview](site/assets/overview.png)

## Overview

Large language model agents need perceptual interfaces that can understand
human behavior in physical environments. Millimeter-wave radar is contactless
and privacy-friendly, but its sparse and noisy observations are difficult to
represent as tokens that preserve both 3D body structure and temporal motion.

**mmMind** addresses this radar-tokenization bottleneck through pose-guided
kinematic representation learning. Synchronized 3D pose is used only during
training to shape compact, continuous radar tokens. The pose head is removed
after pretraining, so inference requires radar alone. The resulting tokens are
aligned with an LLM for behavior captioning, spatio-temporal question answering,
multi-turn interaction, and unseen-action generalization.

## Highlights

- **Pose-guided kinematic tokenization:** training-only pose supervision helps
  radar tokens retain body configuration, global displacement, and local motion.
- **Radar-only inference:** no camera, pose estimator, or wearable device is
  required at deployment time.
- **mmMind-Bench:** 17.9 hours of real-world recordings from 23 participants,
  covering 27 behaviors across seven indoor environments.
- **Unified behavior understanding:** one radar-language model supports
  captioning, spatio-temporal QA, multi-turn dialogue, and unseen actions.

## Release Plan

The paper, project page, and video demonstration are currently available. The
training and inference code, pretrained radar encoder, cross-modal projector,
LoRA adapters, and dataset will be released after the paper is accepted.

## Citation

If you find mmMind useful, please cite our arXiv preprint:

```bibtex
@article{zhang2026mmmind,
  author = {Duo Zhang and Zhehui Yin and Zhiyun Yao and Haotong Qin and Xusheng Zhang and Hongliu Yang and Jianyu Sun and Junzhe Wang and Zizhou Fan and Michele Magno and Daqing Zhang},
  title = {Teaching Foundation Models to Read {mmWave}: Pose-Guided Kinematic Representation for Human Behavior Understanding},
  journal = {arXiv preprint arXiv:2608.04127},
  year = {2026},
  eprint = {2608.04127},
  archivePrefix = {arXiv},
  primaryClass = {cs.CV},
  url = {https://arxiv.org/abs/2608.04127}
}
```
