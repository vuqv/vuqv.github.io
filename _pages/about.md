---
layout: about
title: About
permalink: /
subtitle: <a href='#'>Ph.D</a>. Penn State University

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular. true/false
  more_info: >
    <p>407 Benkovic Building</p>
    <p>Penn State University</p>
    <p>PA 16802</p>
    <p> Email: qzv5006@psu.edu </p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: true
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 5 # leave blank to include all the blog posts
---

I am a computational biophysicist at Penn State University. I am on the job market for faculty positions and for research scientist roles in academia, industry, and research institutes.

## What I have worked on

I study how proteins misfold and what the misfolded states cost the cell. Most of my work is on non-covalent lasso entanglements (NCLEs). In an NCLE, a non-covalent contact between two residues closes a loop of the backbone, and another segment of the same chain threads through that loop.

{% include figure.liquid loading="eager" path="assets/img/posts/glink-entanglement/Fig1.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Schematic and protein structure of a non-covalent lasso entanglement." caption="A non-covalent lasso entanglement. (a) A native non-covalent contact (yellow) closes a loop (red), and a segment of the same chain (blue) threads through it. (b) The same elements in a protein structure." %}

A protein can misfold by gaining an entanglement that its native structure lacks, or by losing one that its native structure has. The resulting states resemble the native structure, which makes them hard to detect in experiments, and they are long-lived, which makes them hard to sample in simulations.

I started with the ribosome. Using all-atom simulations, I showed that the hydrophobic driving force for co-translational folding is weaker in the exit-tunnel vestibule than in bulk solution, because water in the vestibule is more ordered. I also contributed to a study showing that electrostatic interactions between the nascent chain and the exit tunnel govern how quickly a finished protein leaves the ribosome.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/publication_preview/chem_sci_2021.jpeg" class="img-fluid rounded z-depth-1" zoomable=true alt="Potential of mean force between two methane molecules in the ribosome vestibule and in bulk solution." caption="Two methane molecules associate less strongly in the ribosome vestibule than in bulk solution (<em>Chemical Science</em>, 2021)." %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/publication_preview/jacs_2020.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Nascent protein ejection from the ribosome and the charges in the C-terminal 30 residues of 122 proteins." caption="Ejection times of 122 <em>E. coli</em> proteins depend on the charges in their C-terminal 30 residues (<em>JACS</em>, 2020)." %}
  </div>
</div>

That work led me to entanglement. Using all-atom and coarse-grained simulations, my colleagues and I have shown that non-native entanglements form both during and after synthesis, that they persist long after folding is otherwise complete, and that chaperones do not reliably resolve them. For the _E. coli_ protein IspE, we estimate that the misfolded states live about as long as the native state, and the simulated structures are consistent with limited proteolysis and cross-linking mass spectrometry data.

{% include figure.liquid loading="lazy" path="assets/img/publication_preview/sci_adv_2025.png" class="img-fluid rounded z-depth-1" zoomable=true alt="IspE in an entangled misfolded state and in its native state, with the loop, thread, and native contact highlighted." caption="IspE in a misfolded state with a non-native entanglement (B, C) and in its native state (D, E). Panel A shows the entanglement schematically. The misfolded state keeps 91% of the native contacts (Q = 0.91) (<em>Science Advances</em>, 2025)." %}

We have also asked where entanglements matter in the cell. In yeast, proteins with native NCLEs are more likely to change structure with age. In humans, natively entangled proteins are more likely to be associated with disease and to carry pathogenic missense mutations.

{% include figure.liquid loading="lazy" path="assets/img/publication_preview/yeast_aging.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Schematic of proteostasis and NCLE misfolding in a healthy young cell and an aged cell." caption="Proteostasis and NCLE misfolding in a healthy young cell and in an aged cell, where translation, refolding, and degradation are impaired (<em>JACS</em>, accepted)." %}

## What I want to tackle next

**How do intrinsically disordered regions shape the folding of the ordered domains they are attached to?**

A large share of the eukaryotic proteome is disordered. An unstructured chain is exposed to aggregation and to degradation, yet disordered regions are retained under selection. Most work on their function has focused on binding and condensate formation, and most work on folding has used globular proteins. I want to connect the two.

Entanglement is one link between them. We found that NCLEs are common in experimentally derived ensembles of intrinsically disordered proteins, and that how often they occur depends strongly on protein length and charge.

A disordered region attached to a folding domain carries charge and occupies volume, and its position in the sequence sets when it emerges from the ribosome relative to the domain it flanks. I want to know how such regions change folding pathways, and in particular whether flanking disorder promotes or suppresses entangled misfolded states.
