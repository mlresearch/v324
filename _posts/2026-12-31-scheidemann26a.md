---
title: Reactive Task-Oriented Robot-Human Handovers via Generative Hypothesis Selection
abstract: When humans hand each other objects, they incorporate both geometric and
  semantic information into this process. For example, passing a knife with the handle
  towards the recipient, rather than the blade, is both more ergonomic and safer.
  Recent state-of-the-art methods for task-oriented robot-human handovers have progressed
  from modeling object geometry to incorporating object affordances. However, they
  often forgo predicting the explicit, task-specific hand poses a human selects to
  utilize an object. Since many objects support multiple interaction modalities, e.g.,
  a claw hammer used to strike or pull nails, this variability must be modeled to
  achieve robust task-oriented handovers. To tackle this, we propose a novel approach,
  GENESIS-Handover (GENErative HypotheSIS), which leverages VLM image generation to
  produce a variety of task-specific hand-object interaction hypotheses. These hypotheses
  are matched in real time to the observed human hand pose, enabling inference of
  the most suitable handover configuration. By leveraging VLMs as priors of plausible
  hand-object interactions, the method produces task-conditioned handover strategies
  for previously unseen object-task pairs. We evaluate the standalone interaction
  proposal module before deploying the full system on a mobile manipulator. In a user
  study with 12 participants across five task-object pairs, 83.3% perceived our method
  to have better task understanding than the previous state of the art.
section: Poster
openreview: VnF3D7ia9Y
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: scheidemann26a
month: 0
tex_title: Reactive Task-Oriented Robot-Human Handovers via Generative Hypothesis
  Selection
firstpage: 8763
lastpage: 8782
page: 8763-8782
order: 8763
cycles: false
bibtex_author: Scheidemann, Carmen and Tulbure, Andreea and Burkhard, Pascal and Hutter,
  Marco
author:
- given: Carmen
  family: Scheidemann
- given: Andreea
  family: Tulbure
- given: Pascal
  family: Burkhard
- given: Marco
  family: Hutter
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/scheidemann26a/scheidemann26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
