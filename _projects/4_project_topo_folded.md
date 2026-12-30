---
layout: page
title: "TOPO: coarse-grained simulation of globular and disordered proteins"
description: An OpenMM-based package for one-bead-per-residue simulations of folded, partly disordered, and disordered proteins, protein synthesis, and unstructured RNA
img: assets/img/posts/topo/a2_process.gif
importance: 4
category: fun
github: https://github.com/vuqv/topo
---

**TOPO** is a Python library and command-line toolkit for coarse-grained molecular dynamics of proteins, built on [OpenMM](https://openmm.org/). From one all-atom structure it builds a one-bead-per-residue, structure-based (Gō-like) model in which the native fold is the energy minimum. The same force field covers folded proteins, proteins with disordered regions, and fully disordered proteins. TOPO is used to study folding and unfolding, thermal and mechanical stability, multidomain motions, and folding during protein synthesis.

<div class="row justify-content-center align-items-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/posts/topo/a2_process.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="460px" alt="Animation of adenylate kinase with one domain opening and closing" caption="Adenylate kinase at 300 K for 7.5 ns. Blue: domain A. Orange: domain B." %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/posts/topo/b2_process.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="420px" alt="Animation of a protein growing through a coarse-grained ribosome" caption="Synthesis of the 306-residue protein 4c5c on a coarse-grained ribosome. Blue, orange, green: domains A, B, C." %}
    </div>
</div>

## The model

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a1_coarse_graining.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="A protein as all atoms, as one bead per residue, and with its native contacts drawn" caption="From the PDB file to the model. Blue: alpha-carbons. Orange lines: residue pairs in contact in the native structure." %}

- Each residue is one bead at the alpha-carbon, with the mass, charge, and radius of its amino acid.
- Bonds are harmonic by default and can be made rigid. Backbone angles have a helical and an extended minimum, and torsions depend on the sequence.
- Residue pairs in contact in the native structure attract each other at their native distance through a 12-10-6 potential. All other pairs in folded domains repel at short range.
- Charged residues interact through Debye–Hückel screened electrostatics.
- Residues declared disordered lose their native contacts and get a weak attraction that depends on the two residue types.
- The solvent is implicit, and the time step is 15 fs.

## What it does

- **Multidomain proteins:** contact energies can be scaled for each domain and each interface, including domains made of several sequence segments.
- **Calibration:** `topo-optimize` searches for the smallest contact scale (`nscale`) that keeps each domain and interface folded.
- **Refolding:** a temperature quench unfolds the protein at high temperature and follows its refolding at the target temperature.
- **Disordered regions:** tails, loops, or the whole chain can be marked as disordered.
- **RNA:** one unstructured RNA chain can be simulated alone or with a protein, using one of three RNA models.
- **Protein synthesis:** the chain grows residue by residue with codon-resolved kinetics, through an analytic tunnel (`topo-cylinder`) or on an explicit coarse-grained ribosome (`topo-csp`).
- **Sampling:** many independent copies can run in one GPU simulation, and long runs restart from a checkpoint.
- **Analysis:** TOPO computes the fraction of native contacts (_Q_) for the protein and each domain.

## Tutorials

- [Part A: coarse-grained simulation of proteins and RNA]({% post_url 2026-02-06-topo-tutorial %})
- [Part B: co-translational protein synthesis]({% post_url 2026-07-07-topo-tutorial-translation %})
- [All tutorials in the documentation](https://vuqv.github.io/topo/main/tutorials/index.html), including melting temperature and folding stability from temperature replica exchange

## Relationship to COSMO

TOPO was adapted from the code base of [COSMO]({% link _projects/2_project_cosmo_IDP.md %}). COSMO builds its model from the sequence and is made for disordered proteins. TOPO builds its model from a structure, so use it when part or all of the protein is folded. Both can simulate protein synthesis through an analytic tunnel or on a coarse-grained ribosome.

## Code and citation

- [GitHub repository](https://github.com/vuqv/topo) (GPL-3.0)
- [Documentation](https://vuqv.github.io/topo/main/index.html)
- To cite the software: Vu, Q. (2026). _TOPO: a unified coarse-grained model for globular and disordered proteins_. Zenodo. [doi:10.5281/zenodo.21360706](https://doi.org/10.5281/zenodo.21360706). The [citation guide](https://vuqv.github.io/topo/main/citation.html) lists the papers behind the model.
