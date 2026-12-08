---
layout: page
title: Native entanglement misfolding and aging
description: Protein topology in age-associated yeast proteome remodeling
img: assets/img/publication_preview/yeast_aging.png
importance: 1
category: work
related_publications: true
---

{% include figure.liquid loading="eager" path="assets/img/publication_preview/yeast_aging.png" title="Proteostasis and NCLE misfolding in young and aged cells" class="img-fluid rounded z-depth-1" caption="In a healthy young cell, protein synthesis, folding and quality control, and degradation keep NCLE-misfolded proteins at low levels. In an aged cell, translation, refolding, and degradation are impaired, and NCLE misfolding increases." %}

This project asks whether protein topology helps explain age-associated structural remodeling across the yeast proteome. Aging cells accumulate molecular damage and misfolded proteins, and their capacity to maintain protein homeostasis gradually declines. We focus on native non-covalent lasso entanglements (NCLEs), structural motifs in which one part of a protein chain threads through a loop closed by non-covalent contacts. If this threading is lost or formed incorrectly, the protein can become trapped in a near-native but topologically altered state.

In our paper "[Noncovalent Lasso Entanglements Are Associated with Age-Related Structural Changes across the *Saccharomyces cerevisiae* Proteome](https://doi.org/10.1021/jacs.6c13017)," published in the *Journal of the American Chemical Society*, we combine proteome-wide limited proteolysis mass spectrometry from young and aged *Saccharomyces cerevisiae*, AlphaFold-based entanglement annotations, and molecular simulations. After filtering for high-confidence structures and excluding knots, covalent lassos, and transmembrane and secretory proteins, the analysis covers 1,887 proteins, including 1,422 proteins with at least one native NCLE and 408 proteins with age-associated structural changes.

The central result is that natively entangled proteins are enriched among proteins that structurally change with age. Proteins containing native NCLEs have 109% higher odds of exhibiting an age-associated structural change after controlling for protein length, and within entangled proteins, residues in the native entangled regions have 58% higher odds of showing a structural change than residues outside them. These associations suggest that native entanglements mark local structural vulnerabilities in the aging proteome.

We then use coarse-grained refolding simulations to ask whether native entanglements create an intrinsic biophysical risk. In length-matched sets of 48 proteins with native NCLEs and 48 without, each split evenly between proteins with and without age-associated structural changes, the natively entangled proteins are about two and a half times more likely to misfold (median misfolding probability 0.31 versus 0.13). Simulations of GDP dissociation inhibitor GDI1 provide a structural example: the protein can populate near-native states with altered entanglement topology, and several simulated states are consistent with the LiP-MS proteolytic changes observed during aging.

The broader goal is to understand aging as a structural and topological problem in the proteome. Some proteins may be vulnerable not only because they are damaged over time, but because their native folds contain features that make persistent misfolding more likely when cellular quality-control capacity declines. A separate manuscript in preparation extends this idea specifically to the proteostasis network; here, the focus is the proteome-wide yeast aging signal.
