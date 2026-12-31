---
title: Trajectory-Level Redirection Attacks on Vision-Language-Action Models
abstract: 'Vision-language-action (VLA) policies bring natural language into closed-loop
  robot control, enabling robots to execute manipulation tasks directly from text
  instructions. The same interface gives text a recurring role in control because
  the prompt is reused at every replanning step, and each prompt-conditioned action
  changes the future observations on which the policy acts. Existing VLA attacks study
  adversarial prompts that elicit targeted low-level actions or make such actions
  persist across changing images. We identify a stronger trajectory-level failure
  mode: a prompt that still appears to specify the intended task but redirects the
  final physical outcome. We mathematically formalize this setting as $\textit{command-preserving
  trajectory redirection}$, a prompt-only threat model in which the attacker chooses
  one prompt before the episode, all policy and environment components remain fixed,
  and the prompt must stay close to the benign instruction while omitting target words
  and correction language. To find such prompts, we introduce an on-policy prompt
  search method that uses rollouts to discover perturbations whose closed-loop behavior
  tracks a target task while satisfying the command-preserving constraints. Experiments
  in simulation and on hardware show that near-benign prompt perturbations can redirect
  VLA rollouts to attacker-specified targets. These results expose a trajectory-level
  vulnerability in VLA instruction grounding: text that appears to preserve the intended
  command can still give an adversary control over the robot’s final physical outcome.
  Project website: https://vla-redirection-attack.github.io/'
section: Poster
openreview: e9ZYAwJqFR
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: puthumanaillam26a
month: 0
tex_title: Trajectory-Level Redirection Attacks on Vision-Language-Action Models
firstpage: 7033
lastpage: 7079
page: 7033-7079
order: 7033
cycles: false
bibtex_author: Puthumanaillam, Gokul and Dongre, Vardhan and Thangeda, Pranay and
  Nayyeri, Hooshang and Hakkani-T{\"{u}}r, Dilek and Ornik, Melkior
author:
- given: Gokul
  family: Puthumanaillam
- given: Vardhan
  family: Dongre
- given: Pranay
  family: Thangeda
- given: Hooshang
  family: Nayyeri
- given: Dilek
  family: Hakkani-Tür
- given: Melkior
  family: Ornik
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/puthumanaillam26a/puthumanaillam26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
