---
title: NiSM
date: 2026-11-29
summary: "Estimating force at each fingertip from a thumb ring and a wrist sensor."
tags: [Wearable Sensing, Physical Interaction]
links:
  - name: Publication
    url: /publications/nism/
  - name: arXiv
    url: https://arxiv.org/abs/2611.39611
  - name: Code
    url: https://github.com/3525starmoon-glitch/NiSM
---

## How do the fingers share a load?

A thumb-mounted inertial sensor captures how the hand approaches an object. The Neuro-inspired Structured Model (NiSM) uses this motion to estimate the grasp configuration and how the fingers move together. A single channel of wrist electromyography then helps adjust the force estimate for each finger.

## Testing on new wearers

Twenty participants performed 20 gestures and grasping actions five times each. The study also evaluated NiSM on PiMForce, a public benchmark. Across users, the model achieved a normalised root mean square error of 3.20% on the collected data and 11.10% on PiMForce.

[Read the methods and comparisons in the preprint](https://arxiv.org/html/2611.39611v1)
