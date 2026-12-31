---
title: Demystifying When and Why VLAs Fail in Contact-Rich Tasks and How to Fix Them
abstract: We address the problem of understanding when and why Vision-Language-Action
  models struggle with contact-rich manipulation tasks that require precise physical
  interaction. Prior work has primarily focused on addressing contact failures through
  force-augmented architectures and training-time regularizers, yet the factors contributing
  to these failures remain underexplored. We identify two distinct failure modes underlying
  this gap. Precision failures occur when policies struggle to produce the small,
  accurate corrective actions required during contact and force failures occur when
  policies fail to respond to contact forces. To address these failures, we propose
  FACT. During post-training, FACT increases low noise sampling to improve fine action
  prediction and incorporates structured force conditioning to guide action generation
  using contact state and force history. FACT achieves an average success rate of
  66% across five contact-rich tasks against 41% for the best prior baseline, in an
  evaluation spanning almost 2,500 real-world rollouts.
section: Spotlight
openreview: BV0T1o1ZIL
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: pares-morlans26a
month: 0
tex_title: Demystifying When and Why {VLAs} Fail in Contact-Rich Tasks and How to
  Fix Them
firstpage: 2015
lastpage: 2031
page: 2015-2031
order: 2015
cycles: false
bibtex_author: Par{\'{e}}s-Morlans, Carlota and Kuhn, Nils and Liu, Y. Isabel and
  Longhini, Alberta and Bohg, Jeannette
author:
- given: Carlota
  family: Parés-Morlans
- given: Nils
  family: Kuhn
- given: Y. Isabel
  family: Liu
- given: Alberta
  family: Longhini
- given: Jeannette
  family: Bohg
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/pares-morlans26a/pares-morlans26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
