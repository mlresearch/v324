---
title: 'Beyond Semantic Classes: Online Physical Parameter Estimation via Embedding-Conditioned
  Gaussian Mixtures'
abstract: 'Enabling robots to infer interaction-relevant physical properties from
  vision before contact would improve planning and control in unstructured environments.
  Vision provides useful pre-contact information, but appearance alone is often ambiguous:
  visually similar regions can induce different friction, stiffness, or sinkage responses
  upon contact. Existing approaches often collapse this ambiguity to a point estimate
  or aggregate experience through fixed semantic classes, limiting their ability to
  preserve distinct physical regimes. Instead, we propose a real-time estimator that
  replaces semantic class indexing with an interaction-grounded Gaussian-mixture posterior
  over latent physical parameters, conditioned directly on continuous visual embeddings.
  Our approach maintains interaction-derived Gaussian parameter estimates, typically
  from inverse modeling, as mixture components while using embedding similarity to
  retrieve and weight relevant past interactions for each new query region. A support-aware
  fusion mechanism incorporates a conditional generative prior model when interaction
  history is sparse, while a learned embedding refinement improves retrieval relevance
  without discretizing the representation. Our experiments show that the estimator
  recovers multimodal physical beliefs, rejects unrelated interaction history, avoids
  spatial map discretization, and evaluates at controller rates. In a high-fidelity
  autonomous racing simulation with unknown low- and high-friction surface regions,
  the posterior enables the controller to adapt over repeated laps as interaction
  evidence accumulates, improving performance while maintaining friction-aware behavior.'
section: Poster
openreview: Y6pog6YGIX
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: borca-tasciuc26a
month: 0
tex_title: 'Beyond Semantic Classes: Online Physical Parameter Estimation via Embedding-Conditioned
  {Gaussian} Mixtures'
firstpage: 8312
lastpage: 8332
page: 8312-8332
order: 8312
cycles: false
bibtex_author: Borca-Tasciuc, Alexander and Sharma, Prayag and Djeumou, Franck
author:
- given: Alexander
  family: Borca-Tasciuc
- given: Prayag
  family: Sharma
- given: Franck
  family: Djeumou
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
pdf: https://raw.githubusercontent.com/mlresearch/v324/main/assets/borca-tasciuc26a/borca-tasciuc26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
