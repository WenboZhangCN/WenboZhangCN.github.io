---
title: "Trading Sensing for Structure: Sparse IMU-EMG Fingertip Force Estimation via Neuro-inspired Structured Modeling"
authors:
  - Yang Gao
  - Yingjing Xiao
  - Junbin Ren
  - Chenxu Zhang
  - me
  - Zhanpeng Jin
date: 2026-11-29
publication_types: ["paper-conference"]
publication: "Accepted at *Advances in Neural Information Processing Systems* (NeurIPS 2026), main track, poster"
publication_short: "NeurIPS 2026, main track, poster"
summary: "NiSM estimates fingertip contact forces from thumb motion and a single channel of wrist EMG."
abstract: "How much can the structure of a model compensate for fewer sensors? NiSM uses a thumb IMU to infer the grasp and finger coordination, then adjusts the force estimates with a single channel of wrist EMG."
tags: [Wearable Sensing, Physical Interaction, Biomechanics]
featured: true
image:
  caption: "NiSM architecture, Figure 2 in Gao et al. (2026)."
  alt_text: "Thumb motion and wrist EMG feed two model pathways to estimate force at each fingertip."
links:
  - name: arXiv
    url: https://arxiv.org/abs/2611.39611
  - name: NeurIPS
    url: https://neurips.cc/virtual/2026/poster/155761
  - name: Code
    url: https://github.com/3525starmoon-glitch/NiSM
projects: [nism]
---

## Cross-user evaluation

Twenty participants performed 20 hand gestures and grasping actions, with five repetitions per action. The study used fingertip contact pressure as a proxy for normal force. Across users, NiSM achieved a normalised root mean square error of 3.20% on the collected dataset and 11.10% on the public PiMForce benchmark.

[Study design and full results](https://arxiv.org/html/2611.39611v1#S5)
