---
title: "Deepfakeucl: Deepfake detection via unsupervised contrastive learning"
collection: publications
category: conferences
permalink: /publication/Deepfakeucl
excerpt: "<img src='/images/deepfakeucl.png' style='width:50%;'><br/>We introduce a contrastive learning–based approach for face deepfake detection that requires no training labels. By generating transformed image pairs and maximizing their feature consistency through an encoder–projection head framework, our method learns robust unsupervised features. A lightweight classifier trained on these features achieves detection accuracy comparable to state-of-the-art supervised methods across datasets."
date: 20 July 2021
venue: 'IJCNN'
paperurl: 'https://github.com/SheldonFung98/sheldonfung98.github.io/releases/download/v1.0/DeepfakeUCL.pdf'
bibtexurl: 'http://SheldonFung98.github.io/files/fung2021deepfakeucl.bib'
citation: 'Fung, et al. "Deepfakeucl: Deepfake detection via unsupervised contrastive learning." 2021 international joint conference on neural networks (IJCNN). IEEE, 2021.'
---

Face deepfake detection has seen impressive results recently. Nearly all existing deep learning techniques for face deepfake detection are fully supervised and require labels during training. In this paper, we design a novel deepfake detection method via unsupervised contrastive learning. We first generate two different transformed versions of an image and feed them into two sequential sub-networks, i.e., an encoder and a projection head. The unsupervised training is achieved by maximizing the correspondence degree of the outputs of the projection head. To evaluate the detection performance of our unsupervised method, we further use the unsupervised features to train an efficient linear classification network. Extensive experiments show that our unsupervised learning method enables comparable detection performance to state-of-the-art supervised techniques, in both the intra- and inter-dataset settings. We also conduct ablation studies for our method.