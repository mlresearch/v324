---
title: 'CS-Pi: Constraint-Satisfying Flow Policy Sampling'
abstract: 'A flow-matching policy deployed in the field must often satisfy a constraint
  that was absent from its demonstrations, such as avoiding an obstacle it has never
  seen. Retraining for every new constraint is impractical, so the constraint must
  be enforced at inference time. Enforcing it must not discard what the policy learned:
  an action the policy would rarely sample may avoid the obstacle yet fail the task.
  We therefore want actions that are both safe, satisfying the constraint, and plausible,
  remaining likely under the policy. Gradient guidance, the most common approach,
  steers noisy states, so it must evaluate its cost on the policy’s running estimate
  of the clean action; when the policy is uncertain between passing left or right
  of an obstacle, this estimate is their average and can pass straight through it.
  We instead build on rejection and projection. Rejection redraws actions until one
  is safe: every output is plausible, but the wait is intractable when safe actions
  are rare. Projection moves an action to the nearest safe one: it is efficient, but
  the result need not be plausible. Our key insight is that flow-matching sampling
  lets us combine the two, keeping projection’s efficiency and rejection’s plausibility.
  CS-Pi, our draw-project-renoise sampler, projects each draw to the nearest safe
  action, adds noise back scaled to how far the projection moved it, and re-runs the
  unmodified policy until a draw is safe. Replacing only the projection step extends
  CS-Pi to continuous costs. Across a 2D diagnostic, a 7-DoF shelf pick-and-place,
  an orientation preference, and a zero-shot Franka deployment, CS-Pi reaches 81%
  safe success on the shelf and 55% on hardware, against 55% and 40% for projection,
  while staying plausible.'
section: Poster
openreview: 2NBZAh51If
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: bhattacharya26a
month: 0
tex_title: "{CS}-Pi: Constraint-Satisfying Flow Policy Sampling"
firstpage: 15529
lastpage: 15555
page: 15529-15555
order: 15529
cycles: false
bibtex_author: Bhattacharya, Soumojit and Kroemer, Oliver and Tulsiani, Shubham
author:
- given: Soumojit
  family: Bhattacharya
- given: Oliver
  family: Kroemer
- given: Shubham
  family: Tulsiani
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/bhattacharya26a/bhattacharya26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
