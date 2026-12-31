---
title: 'Mind the Phase: Effective Rank and Representation Health in Legged Locomotion'
abstract: Reinforcement learning has become the leading paradigm in legged locomotion,
  enabling complex behaviors from backflips to parkour via massively parallel simulation.
  Under PPO’s non-stationarity, shallow networks remain the de facto architecture,
  supported by carefully staged environments; nevertheless, the representations learned
  by these policies remain poorly understood, specifically the relation to motion
  produced on hardware. In this work, we empirically study locomotion policies through
  the effective rank of the network Jacobian and show that conditioning rank on gait
  phase exposes representation structures invisible from a global rank. In particular,
  we find that architectural choices, namely observation and layer normalization with
  residual connections, allocate more than one additional dimension of effective rank
  to swing-dominant states than to stance-dominant states, which is mostly absent
  in vanilla MLPs. Building on this, we propose practical recommendations to convert
  these into diagnostics for healthier and smoother policies. In practice, this results
  in lower joint jitter, up to $2$x, not only in simulation, but also on a physical
  Spot. More broadly, our findings show that how a policy distributes its capacity
  across the gait cycle is closely tied to its health and sim-to-real transfer.
section: Poster
openreview: FK33gnkKgF
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: tommaselli26a
month: 0
tex_title: 'Mind the Phase: Effective Rank and Representation Health in Legged Locomotion'
firstpage: 12433
lastpage: 12458
page: 12433-12458
order: 12433
cycles: false
bibtex_author: Tommaselli, Felipe and Godoy, Ricardo V. and Segreto, Thiago H. and
  Negri, Juliano D. and Becker, Marcelo
author:
- given: Felipe
  family: Tommaselli
- given: Ricardo V.
  family: Godoy
- given: Thiago H.
  family: Segreto
- given: Juliano D.
  family: Negri
- given: Marcelo
  family: Becker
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/tommaselli26a/tommaselli26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
