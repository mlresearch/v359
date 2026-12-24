---
title: Heterogeneous Sheaf Neural Networks
abstract: Heterogeneous graphs, whose nodes and edges can belong to different types
  and feature spaces, arise in many real-world domains, including biology, recommendation,
  social networks, and computer systems. Existing heterogeneous graph neural networks
  typically handle this heterogeneity at the architectural level through relation-specific
  modules, meta-path machinery or type-aware attention, which often leads to increasingly
  specialised, parameter-heavy designs. In this work, we propose HetSheaf, a framework
  for learning heterogeneous graphs through cellular sheaves. Instead of encoding
  heterogeneity solely in the architecture, HetSheaf represents it directly in the
  underlying data structure by assigning type-aware local feature spaces and learning
  restriction maps conditioned on node features, node types, and edge types. To support
  graph-level prediction, we further introduce SheafPool, a universal stalk-space
  readout that aggregates node representations while being invariant to local changes
  of basis, thereby making graph classification with sheaf networks well-defined and
  achieving an F1 Score up to 42 percentage points higher than mean pooling. Across
  a diverse suite of benchmarks (node classification, link prediction and graph classification),
  HetSheaf consistently achieves up to 2 percentage points higher performance (up
  to 94.93% Macro F1 Score on node classification and up to 99.64% on link prediction)
  on the Heterogeneous Graph Benchmark (HGB) framework against homogeneous (GCN, GAT,
  GIN, GraphSAGE), heterogeneous (R-GCN, HAN, HGT) and type-agnostic sheaf baselines,
  while reducing the number of parameters by up to 10$\times$.
openreview: Z7ZGj6oikd
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: braithwaite26a
month: 0
tex_title: Heterogeneous Sheaf Neural Networks
firstpage: 376
lastpage: 435
page: 376-435
order: 376
cycles: false
bibtex_author: Braithwaite, Luke and Borgi, Alessio and Onorato, Gabriele and Tarantelli,
  Kristjan and Restuccia, Francesco and Silvestri, Fabrizio and Li{\`o}, Pietro
author:
- given: Luke
  family: Braithwaite
- given: Alessio
  family: Borgi
- given: Gabriele
  family: Onorato
- given: Kristjan
  family: Tarantelli
- given: Francesco
  family: Restuccia
- given: Fabrizio
  family: Silvestri
- given: Pietro
  family: Liò
date: 2026-12-24
address:
container-title: Proceedings of the 5th NeurIPS Workshop on Symmetry and Geometry
  in Neural Representations
volume: '359'
genre: inproceedings
issued:
  date-parts:
  - 2026
  - 12
  - 24
pdf: https://raw.githubusercontent.com/mlresearch/v359/main/assets/braithwaite26a/braithwaite26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
