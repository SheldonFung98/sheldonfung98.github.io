---
title: "DeSC: Learning Deep Semantic Descriptor for NeRF Registration"
collection: publications
category: manuscripts
permalink: /publication/DeSC
excerpt: "<img src='/images/DeSC-NeRF_embedding.png' style='width:60%;'><br/>We propose DeSC, a novel approach for NeRF registration that leverages rich cross-modal features in the NeRF embedding space to learn robust semantic descriptors. A Deep Semantic Aggregation module with weighted graph convolution captures high-frequency NeRF patch details, while a density-aware photometric consistency loss enhances feature robustness. Experiments on Objaverse show DeSC achieves superior alignment accuracy over state-of-the-art methods."
date: 06 August 2025
venue: 'TVCG'
# slidesurl: 'http://academicpages.github.io/files/slides1.pdf'
paperurl: 'https://github.com/SheldonFung98/sheldonfung98.github.io/releases/download/v1.0/DeSC.pdf'
bibtexurl: 'http://SheldonFung98.github.io/files/fung2025desc.bib'
citation: 'Fung, et al. "DeSC: Learning Deep Semantic Descriptor for NeRF Registration." IEEE Transactions on Visualization and Computer Graphics (2025).'
---
NeRF registration has gained increasing attention recently. While existing research demonstrates considerable potential for this task, most methods primarily focus on either global geometric or rendering photometric information during feature learning, overlooking the rich cross-modal information inherent in the NeRF embedding feature space. In this paper, we propose DeSC, a novel NeRF registration approach that leverages the rich cross-modal features from NeRF to learn robust semantic descriptors. In particular, we propose a Deep Semantic Aggregation module, which employs a weighted graph convolution network to capture high-frequency texture details in NeRF patches. This approach reveals the underlying semantics shared across different NeRFs of the same scene, thereby yielding more robust global feature descriptors that lead to better alignment accuracy and robustness. In addition, we design a density-aware photometric consistency loss that facilitates the learning of robust features. Extensive experimental results on Objaverse datasets demonstrate that our approach produces superior registration performance to state-of-the-art techniques.

