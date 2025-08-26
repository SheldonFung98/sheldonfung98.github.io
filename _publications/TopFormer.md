---
title: "TopFormer: topology-aware transformer for point cloud registration"
collection: publications
category: conferences
permalink: /publication/TopFormer
excerpt: 'We propose TopFormer, a Transformer that incorporates surface-based geodesic topology to learn robust feature descriptors. By encoding geodesic distances and normal directions in a sparse-through-dense manner, TopFormer captures fine-grained structural relations lost in subsampling. Experiments on indoor and outdoor benchmarks show it outperforms state-of-the-art methods in registration recall.'
date: 10 April 2024
venue: 'CVM'
paperurl: 'https://github.com/SheldonFung98/sheldonfung98.github.io/releases/download/v1.0/TopFormer.pdf'
bibtexurl: 'http://SheldonFung98.github.io/files/fung2024topformer.bib'
citation: 'Fung, et al. "TopFormer: topology-aware transformer for point cloud registration." International Conference on Computational Visual Media. Singapore: Springer Nature Singapore, 2024..'
---

The extraction of robust feature descriptors is crucial for achieving accurate point cloud registration. While the attention mechanism plays an important role in enabling sparse point features to learn global position-aware contextual information, the high sparsity at sub-sampled points can yield ambiguity in the corresponding features due to the loss of fine-grained structural information. In this paper, we propose TopFormer, a topology-aware Transformer that leverages surface-based geodesic topology to learn robust feature descriptors for point cloud registration. In particular, we design a topological structure encoding to capture point-pair surface-based structure in a sparse-through-dense manner. It couples the geodesic distance with the normal-based directional information, which provides a strong topological relation between each point pair. The proposed sparse-through-dense strategy is achieved by querying the information (e.g., geodesic distance) calculated from the dense point cloud for a pair of sparse points that exist in the dense point cloud. By doing so, the Transformer is able to learn feature descriptors that are more aware of the surface-based structural information. We evaluate the performance of our method on both indoor and outdoor datasets with different point cloud pair overlapping ratios. Experimental results show that our approach produces higher registration recalls than state-of-the-art techniques.