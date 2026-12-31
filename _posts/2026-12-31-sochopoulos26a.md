---
title: Optimal Transport Q-Learning for Flow Policy Steering and Acceleration
abstract: Diffusion and flow policies have recently demonstrated remarkable performance
  in robotic applications by accurately capturing multimodal robot trajectory distributions,
  especially in the context of vision language action (VLA) models. However, high
  quality policy performance also requires fast inference and high quality demonstrations,
  which are often hard to get. Lack of these leads to suboptimal policy behaviors
  and failure under distribution shifts. In this work we address the problem of fine-tuning
  and accelerating suboptimal flow-based policies using the robot’s experience through
  RL post-training. We introduce Optimal Transport Q-Learning (OTQL), a new methodology
  for finetuning flow policies using advantage weighted conditional optimal transport
  flow matching. OTQL can finetune and accelerate flows with an interaction budget
  of 50-60 episodes while avoiding computationally expensive distillation in simulation
  and real-world robot tasks. Our results show that OTQL post-trains flow policies
  using the robot’s own experience, increasing average success percentage of single-task
  policies from 36% to 86% and of a pre-trained VLA from 38% to 76% while reducing
  the number of inference steps per action generation by 70%.
section: Poster
openreview: uNi5VigrGr
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: sochopoulos26a
month: 0
tex_title: Optimal Transport Q-Learning for Flow Policy Steering and Acceleration
firstpage: 3533
lastpage: 3552
page: 3533-3552
order: 3533
cycles: false
bibtex_author: Sochopoulos, Andreas and Whitammer, Esmeralda S. and Tsagkas, Nikolaos
  and Moura, Jo{\~{a}}o and Gienger, Michael and Vijayakumar, Sethu
author:
- given: Andreas
  family: Sochopoulos
- given: Esmeralda S.
  family: Whitammer
- given: Nikolaos
  family: Tsagkas
- given: João
  family: Moura
- given: Michael
  family: Gienger
- given: Sethu
  family: Vijayakumar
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/sochopoulos26a/sochopoulos26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
