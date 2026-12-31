---
title: 'When Robots Sleep: Offline Skill Consolidation for Shared-Policy Robot Learning'
abstract: 'Robots that learn over long deployments must add new skills without losing
  the shared policy structure that makes earlier skills reusable. We study sequential
  robot skill learning, where previous trajectories and task losses may be unavailable,
  and the deployed policy must remain a single shared controller without task-specific
  heads, routing, or adapters. We characterize skill-coupling collapse as a degradation
  in weak-link reliability among related skills, even when individual skill success
  remains non-trivial. We propose Sleeping Robots, a wake-sleep framework that learns
  each new skill during wake and consolidates the shared policy offline during sleep
  using frozen skill memories: frozen critics with unordered state buffers for reinforcement
  learning and frozen actor snapshots with unordered observation buffers for imitation
  learning. During sleep, these memories define differentiable surrogate objectives
  whose gradients are combined through Nash bargaining, with adaptive anchoring and
  local excitability for stable consolidation. On Meta-World MT5, Sleeping Robots
  improves average success by 64% and pairwise reliability by 2.0$\times$ over the
  strongest non-oracle baseline, and on SurgicAI it improves average success and backward
  transfer relative to continual imitation baselines while remaining competitive on
  pairwise reliability.'
section: Poster
openreview: jQAOksG9Bd
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: jayasinghe26a
month: 0
tex_title: 'When Robots Sleep: Offline Skill Consolidation for Shared-Policy Robot
  Learning'
firstpage: 6074
lastpage: 6092
page: 6074-6092
order: 6074
cycles: false
bibtex_author: Jayasinghe, Nethmi and Gontero, Diana and Trivedi, Amit Ranjan
author:
- given: Nethmi
  family: Jayasinghe
- given: Diana
  family: Gontero
- given: Amit Ranjan
  family: Trivedi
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/jayasinghe26a/jayasinghe26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
