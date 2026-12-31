---
title: Discovering Control Symmetries via Transition Manifold Tangency
abstract: Symmetries are common structural properties of robotic systems. They provide
  an inductive bias for sample-efficient learning and generalization, but discovering
  them from logged transitions requires separating the structure of the dynamics from
  the distribution induced by a behavior policy. We introduce Transition-Manifold
  Tangency (TMT), a geometric framework for jointly estimating linear symmetry transformations
  of states and actions from controlled transition data. For smooth deterministic
  dynamics, infinitesimal equivariance becomes a tangency condition on the transition
  manifold, yielding a spectral criterion that targets geometry without assuming that
  the behavior-induced transition distribution is invariant under the dynamics symmetries.
  We instantiate TMT with denoiser-based (TMT-NN) and local-PCA (TMT-KNN) estimators.
  Experiments demonstrate that TMT-NN accurately estimates continuous symmetries under
  nonlinear dynamics and a range of uneven sampling conditions, outperforming the
  compared methods on robotic data. Regularizing a robot dynamics model with the final
  discovered transformations improves prediction at orientations absent from training.
  We further extend TMT to discrete symmetry discovery using a manifold-consistency
  criterion, with diagnostic results pointing to improved search as a promising route
  to more effective recovery.
section: Poster
openreview: xL2eR7x00h
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: schonenberger26a
month: 0
tex_title: Discovering Control Symmetries via Transition Manifold Tangency
firstpage: 2914
lastpage: 2936
page: 2914-2936
order: 2914
cycles: false
bibtex_author: Sch{\"{o}}nenberger, Myriam and Kim, Kee-Eung
author:
- given: Myriam
  family: Schönenberger
- given: Kee-Eung
  family: Kim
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/schonenberger26a/schonenberger26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
