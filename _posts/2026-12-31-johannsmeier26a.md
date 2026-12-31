---
title: 'PAKT: Physically-Aligned Kinesthetic Teaching for Reinforcement Learning'
abstract: 'Real-world reinforcement learning (RL) systems still struggle with the
  demands of contact-rich industrial manipulation, including micrometer-level precision,
  success rates above 99%, and human-level cycle times. Although off-policy algorithms
  can improve performance by leveraging demonstrations and interventions, a key bottleneck
  is the lack of an intuitive interface for collecting such guidance while complying
  with constraints of the physical system and the policy. We propose PAKT, a framework
  for kinesthetic teaching in real-world RL. As opposed to teleoperation approaches,
  PAKT relies on kinesthetic guidance, which is widely used in industry. However,
  a critical weakness of kinesthetic guidance is the possibility for the operator
  to move the robot along trajectories (e.g., velocities, accelerations, jerk) that
  the robot and/or policy cannot physically reproduce. Using PAKT, operators guide
  the robot through admittance control, which maps human-applied forces to motion.
  The downstream reference generator applies the same kinematic limits used during
  policy execution, keeping the collected trajectories within these limits. To support
  this teaching interface with an appropriate execution layer, PAKT adds a high-performance
  control stack that maps low-frequency RL actions to high-frequency torque commands.
  It consists of a reference generator and subsequent impedance controller, where
  the reference generator preserves the tracking performance of the impedance controller
  while improving contact handling and producing smoother policy actions. Across the
  reported runs on four insertion and industrial assembly benchmarks, including a
  data center compute tray, the end-to-end system reduces cycle time by 23%– 48% and
  cumulative intervention count by 62%–86% relative to the HIL-SERL baseline. The
  hybrid ablation indicates that the controller stack accounts for most of the cycle-time
  reduction. With the controller held fixed, kinesthetic guidance reduces initial
  demonstration time by 8%–22% and cumulative intervention count by 34%–64%, while
  final success and cycle time remain similar. RAM insertion is evaluated across five
  random seeds, while the other tasks are single runs. Project website: https://pakt-website.github.io/pakt-website'
section: Poster
openreview: 2vDRocNuih
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: johannsmeier26a
month: 0
tex_title: "{PAKT}: Physically-Aligned Kinesthetic Teaching for Reinforcement Learning"
firstpage: 15416
lastpage: 15432
page: 15416-15432
order: 15416
cycles: false
bibtex_author: Johannsmeier, Lars and Narang, Yashraj
author:
- given: Lars
  family: Johannsmeier
- given: Yashraj
  family: Narang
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/johannsmeier26a/johannsmeier26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
