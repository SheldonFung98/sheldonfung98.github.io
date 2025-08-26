---
title: "Deep Detection for Face Manipulation"
collection: publications
category: conferences
permalink: /publication/DDFM
excerpt: "We propose a deep learning method for detecting face manipulation, combining triplet-loss–based feature extraction with a lightweight linear classifier. This design learns discriminative features to separate real from fake faces effectively. Experiments on public benchmarks show superior performance over state-of-the-art methods."
date: 20 November 2020
venue: 'ICONIP2020'
paperurl: 'https://github.com/SheldonFung98/sheldonfung98.github.io/releases/download/v1.0/DDFM.pdf'
bibtexurl: 'http://SheldonFung98.github.io/files/feng2020deep.bib'
citation: 'Feng, Disheng, Xuequan Lu, and Xufeng Lin. "Deep detection for face manipulation." International conference on neural information processing. Cham: Springer International Publishing, 2020.'
---

It has become increasingly challenging to distinguish real faces from their visually realistic fake counterparts, due to the great advances of deep learning based face manipulation techniques in recent years. In this paper, we introduce a deep learning method to detect face manipulation. It consists of two stages: feature extraction and binary classification. To better distinguish fake faces from real faces, we resort to the triplet loss function in the first stage. We then design a simple linear classification network to bridge the learned contrastive features with the real/fake faces. Experimental results on public benchmark datasets demonstrate the effectiveness of this method, and show that it generates better performance than state-of-the-art techniques in most cases.