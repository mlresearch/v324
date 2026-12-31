---
title: 'MaD-PF: Modular and Differentiable Particle Filter for Cross-Environment SE(3)
  LiDAR Localization'
abstract: 'Robust robot localization requires estimating uncertainty over multiple
  pose hypotheses while adapting perception and motion models across environments
  and robotic platforms. Classical particle filters provide a principled Bayesian
  framework for this problem, but their manually specified models and discrete resampling
  operations limit integration into end-to-end trainable robotic systems, while learning-based
  localization approaches typically lack the modularity and generalizability. Differentiable
  particle filters promise to combine these two worlds by replacing filtering components
  with differentiable alternatives, but existing methods remain confined to either
  planar state spaces, visual or simulated observations, or single-platform evaluation.
  We present the first fully differentiable, modular particle filter capable of real-world
  cross-environment SE(3) LiDAR localization by using a unit dual quaternion formulation,
  3D-LiDAR observations, and differentiable motion, observation, and resampling modules.
  Within this framework, we thoroughly compare four motion models, three observation
  models, and three resampling strategies, and propose improvements that demonstrate
  increased robustness on held-out datasets and, in parallel, 89% latency reduction
  for the observation model. We evaluate the framework on real-world LiDAR data, demonstrating
  zero-shot RMSE of 0.398 m or better in unknown environments, on different robotic
  platforms, or both, and we outperform SotA learning-based localization systems requiring
  2.5$\times$ less training time. Project Website: https://eth-pbl.github.io/MaD-PF/'
section: Poster
openreview: L8ATlveWKT
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: hungerbuhler26a
month: 0
tex_title: "{MaD}-{PF}: Modular and Differentiable Particle Filter for Cross-Environment
  {SE}(3) {LiDAR} Localization"
firstpage: 11136
lastpage: 11164
page: 11136-11164
order: 11136
cycles: false
bibtex_author: Hungerb{\"{u}}hler, Jonathan and Jahncke, Felix and Ghignone, Edoardo
  and Brunner, Maurice and Wagner, Moritz and Blum, Andreas and Carron, Andrea and
  Betz, Johannes and Magno, Michele
author:
- given: Jonathan
  family: Hungerbühler
- given: Felix
  family: Jahncke
- given: Edoardo
  family: Ghignone
- given: Maurice
  family: Brunner
- given: Moritz
  family: Wagner
- given: Andreas
  family: Blum
- given: Andrea
  family: Carron
- given: Johannes
  family: Betz
- given: Michele
  family: Magno
date: 2026-12-31
address:
container-title: Proceedings of The 10th Conference on Robot Learning
volume: '324'
genre: inproceedings
issued:
  date-parts:
  - 2026
  - 12
  - 31
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/hungerbuhler26a/hungerbuhler26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
