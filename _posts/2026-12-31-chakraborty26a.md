---
title: Actuator Dynamics Curricula for Narrow-Viability Tasks in Legged Robot Learning
abstract: 'Reinforcement learning has produced capable controllers across a broad
  range of legged-robot tasks, but a subset of these tasks fail to converge under
  standard training: those for which most exploration trajectories terminate before
  producing useful gradient signal. To address such tasks we introduce the Actuator
  Dynamics Curriculum, a procedure that initializes joint stiffness at a high value
  and anneals it toward the system-identified value as completed episode lengths grow.
  Using a cart-pole system as a representative example, we show that higher closed-loop
  joint natural frequency under critical damping enlarges the viability kernel of
  the underlying Markov Decision Process, increasing the fraction of initial states
  from which the task is feasible. We validate the kernel monotonicity on the cart-pole
  and apply the curriculum to a quadrupedal-to-handstand transition on the Boston
  Dynamics Spot, a narrow-viability task where training under fixed identified stiffness
  plateaus at a policy that never completes the transition. The trained policy executes
  the transition in simulation across 10 seeds and transfers to hardware. More broadly,
  our results suggest that simulated actuator dynamics is a useful axis along which
  to design curricula for tasks in which exploration is bottlenecked by termination
  conditions rather than by reward signal. More details and videos are available here
  https://saxionmechatronics.github.io/adc/.'
section: Poster
openreview: mru8iHzSqR
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: chakraborty26a
month: 0
tex_title: Actuator Dynamics Curricula for Narrow-Viability Tasks in Legged Robot
  Learning
firstpage: 5412
lastpage: 5428
page: 5412-5428
order: 5412
cycles: false
bibtex_author: Chakraborty, Kousheek and Rajendra, Chandan K. and Alharbat, Ayham
  and Mersha, Abeje Y.
author:
- given: Kousheek
  family: Chakraborty
- given: Chandan K.
  family: Rajendra
- given: Ayham
  family: Alharbat
- given: Abeje Y.
  family: Mersha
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/chakraborty26a/chakraborty26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
