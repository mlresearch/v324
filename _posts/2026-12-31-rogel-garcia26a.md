---
title: Exploring the Intrinsic Geometry of Diffusion Models with Constrained Inverse
  Kinematics
abstract: 'Recent studies suggest that diffusion models can recover geometric structure
  in the data they are trained on, yet the supporting evidence has so far come mostly
  from natural-image data, where the underlying geometry itself is unknown. We study
  this question in a setting where the geometry is analytically tractable: constrained
  inverse kinematics (IK). Each task-space constraint defines a configuration-space
  manifold with known intrinsic dimension, giving direct ground truth for evaluating
  the geometry learned by the model. For each of the 6-DoF UR5 and 7-DoF Franka, we
  train a single conditional diffusion model across seven constraint families, spanning
  solution manifolds from discrete IK branches to self-motion manifolds. Our empirical
  results reveal that the intrinsic dimension recovered from the model’s score function
  matches the analytical degrees of freedom of the corresponding constraint manifold
  across both robots. Moreover, linear interpolation in the latent space leads to
  generated solutions that remain close to the appropriate constraint manifold, indicating
  that the learned representation further captures geometric structure of the constraint
  family beyond intrinsic dimension alone. Constrained IK therefore offers a controlled
  setting for studying the intrinsic geometry learned by diffusion models.'
section: Poster
openreview: PW8egEb2no
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: rogel-garcia26a
month: 0
tex_title: Exploring the Intrinsic Geometry of Diffusion Models with Constrained Inverse
  Kinematics
firstpage: 10106
lastpage: 10141
page: 10106-10141
order: 10106
cycles: false
bibtex_author: Rogel Garcia, Miguel Angel and Kyaw, Phone Thiha and Kelly, Jonathan
author:
- given: Miguel Angel
  family: Rogel Garcia
- given: Phone Thiha
  family: Kyaw
- given: Jonathan
  family: Kelly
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/rogel-garcia26a/rogel-garcia26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
