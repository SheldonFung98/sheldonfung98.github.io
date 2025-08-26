---
title: "Semreg: Semantics constrained point cloud registration"
collection: publications
category: conferences
permalink: /publication/SemReg
excerpt: "<img src='/images/SemReg-SemanticPriorFlat.png' style='width:50%;'><br/>We introduce SemReg, a cross-modal framework that leverages semantic cues from 2D images to improve point cloud registration. A Gaussian Mixture Semantic Prior fuses 2D semantics across frames, guiding feature interactions between semantically related regions. Together with a Semantics Aware Focal Loss and Semantics Constrained Matching, SemReg achieves superior performance on 3DMatch and KITTI benchmarks."
date: 17 November 2024
venue: 'ECCV'
paperurl: 'https://github.com/SheldonFung98/sheldonfung98.github.io/releases/download/v1.0/SemReg.pdf'
bibtexurl: 'http://SheldonFung98.github.io/files/fungsemreg.bib'
citation: 'Fung, et al. "Semreg: Semantics constrained point cloud registration." European Conference on Computer Vision. Cham: Springer Nature Switzerland, 2024.'
---

Despite the recent success of Transformers in point cloud registration, the cross-attention mechanism, while enabling point-wise feature exchange between point clouds, suffers from redundant feature interactions among semantically unrelated regions. Additionally, recent methods rely only on 3D information to extract robust feature representations, while overlooking the rich semantic information in 2D images. In this paper, we propose SemReg, a novel 2D-3D cross-modal framework that exploits semantic information in 2D images to enhance the learning of rich and robust feature representations for point cloud registration. In particular, we design a Gaussian Mixture Semantic Prior that fuses 2D semantic features across RGB frames to reveal semantic correlations between regions across the point cloud pair. Subsequently, we propose the Semantics Guided Feature Interaction module that uses this prior to emphasize the feature interactions between the semantically similar regions while suppressing superfluous interactions during the cross-attention stage. In addition, we design a Semantics Aware Focal Loss that facilitates the learning of robust features, and a Semantics Constrained Matching module that performs matching only between the regions sharing similar semantics. We evaluate our proposed SemReg on the public indoor (3DMatch) and outdoor (KITTI) datasets, and experimental results show that it produces superior registration performance to state-of-the-art techniques.