---
layout: post
title: "TOPO tutorial, Part B: co-translational protein synthesis"
date: 2026-07-07 12:00:00-0400
last_updated: 2026-12-30
description: Growing a protein residue by residue on the ribosome with TOPO, through an analytic cylinder tunnel or on an explicit coarse-grained ribosome, with codon-resolved kinetics.
thumbnail: assets/img/posts/topo/b2_process.gif
thumbnail_fit: contain
tags: topo coarse-grained molecular-dynamics protein-synthesis co-translational-folding ribosome openmm
categories: research-notes
giscus_comments: true
related_posts: false
toc:
  beginning: true
---

This is Part B of the TOPO tutorial. [Part A]({% post_url 2026-02-06-topo-tutorial %}) simulated a complete protein. Here the protein is synthesized: it grows one residue at a time out of a ribosome and can start to fold as it emerges. The nascent chain uses the structure-based model of Part A. The section numbers follow the [official TOPO tutorials](https://vuqv.github.io/topo/main/tutorials/index.html).

## The biology in one minute

A ribosome builds a protein one residue at a time, N-terminus first, and threads the growing (nascent) chain through an exit tunnel about 80 Å long. The chain begins to fold before its full sequence exists. The time the ribosome spends on each codon sets how long each segment can sample conformations before the next residue arrives. Slow, rare codons act as pauses and can change the folding outcome.

Each residue is added in one elongation cycle: codon-dependent tRNA **decoding** (usually the slowest step), **peptidyl transfer** at the peptidyl-transferase centre (PTC), and **translocation**. TOPO times each residue from its mRNA codon.

## Two ribosome models

Both models grow the same Cα chain and use the same codon kinetics. They differ in how they represent the exit tunnel:

|                                 | Analytic cylinder                           | Explicit coarse-grained ribosome                                                           |
| ------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Command**                     | `topo-cylinder`                             | `topo-csp`                                                                                 |
| **Tunnel**                      | a cylindrical bore through an infinite wall | a truncated large subunit (about 4,600 rigid beads)                                        |
| **Interactions**                | confinement only                            | excluded volume and electrostatics with the ribosome, a tRNA tether, and A→P translocation |
| **Needs a ribosome structure?** | no                                          | yes, `ribosome_trunc.pdb`                                                                  |
| **MD per residue**              | one segment                                 | three sub-stages                                                                           |
| **Cost**                        | fast, never jams                            | heavier                                                                                    |

Use the cylinder to explore how tunnel geometry and codon timing affect folding, or when you have no ribosome structure. Use the explicit ribosome when your question depends on the charge of the tunnel wall, the shape of the tunnel, or the forces of translocation.

> The two models agree only in the mean time per residue. The cylinder has no ribosome electrostatics, no surface excluded volume, and a uniform straight bore. Take these differences into account before you compare folding order, _Q_ against chain length, or radius of gyration between the two.
> {: .block-warning }

## B.1 Synthesis through an analytic tunnel

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/b1_process.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="600px" alt="Animation of a chain growing through a cylindrical tunnel and leaving it" caption="Synthesis, then release. The chain grows from the closed end of the tunnel (red cap) and comes out N-terminus first. Orange: residues inside the tunnel. Blue: residues past the exit wall (grey)." %}

The tunnel is a cylindrical bore along the X-axis, drilled through an infinite wall that ends at `x_exit`. There are no ribosome beads, so the system contains only the nascent chain. A bead that enters the wall is pushed back, either toward the tunnel axis or out through the exit face. The C-terminus is held on the axis at the PTC, and each new residue is added there.

```bash
cd tutorials/B1_translation_cylinder
topo-cylinder -f cylinder.ini
```

The example is P0CX28, the 106-residue protein of Part A. The main settings in `cylinder.ini` are:

```ini
mrna = P0CX28_mrna.txt       # one codon per residue
codon_times = ../../assets/csp/codon_dwell_times/ecoli/ecoli_codon_dwell_times_310K.txt
scale_factor = 216564650     # demo; production = 4331293
max_steps_per_stage = 2000   # demo limit; delete for production
min_steps_per_stage = 50     # demo limit; delete for production

tunnel_radius = 0.9          # nm
tunnel_length = 10.0         # nm

stall_steps = 0              # 0 = skip
ejection_steps = 300_000     # 0 = skip
```

`scale_factor` converts codon times in seconds into MD steps. A larger value gives fewer steps.

### After the last residue

Two optional phases follow synthesis. `stall_steps` keeps the finished chain attached at the PTC. `ejection_steps` then releases the C-terminus, and the protein can diffuse out through the exit.

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/b1_folding.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Residues past the exit and native contacts during synthesis and after release" caption="The run of this tutorial. Left: residues past the exit. Middle: native contacts formed (blue) and those whose two residues have both been made (dashed). Right: after release." %}

The first residues come out at a chain length of about 73. After release, about 50 of the 146 native contacts are formed, and the number does not grow in 4.5 ns. The protein leaves the tunnel but does not fold in this demo. Folding needs a much longer `ejection_steps`.

### Make a movie

`topo-csp-movie` joins the trajectories of all chain lengths and draws the tunnel. Start VMD inside `synth_out`, because `movie.tcl` loads its files by name:

```bash
topo-csp-movie -o synth_out --tunnel cylinder.ini
cd synth_out && vmd -e movie.tcl
```

## B.2 Synthesis on a coarse-grained ribosome

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/b2_process.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="420px" alt="Animation of 4c5c growing through a coarse-grained ribosome" caption="Synthesis of 4c5c, one frame for every 5 residues. The front half of the ribosome is left out to show the chain in the tunnel. Blue, orange, green: domains A, B, C." %}

Here the ribosome is a truncated coarse-grained structure, `ribosome_trunc.pdb`. TOPO ships ready-made ribosomes for four organisms. [The ribosome structure](https://vuqv.github.io/topo/main/usage/ribosome_preparation.html) describes how they were made. The tutorial has two systems:

| Folder    | Residues | Notes                               |
| --------- | -------- | ----------------------------------- |
| `4c5c/`   | 306      | Three domains, the main example     |
| `P0CX28/` | 106      | The single-domain protein of Part A |

Each folder contains the target structure, its STRIDE output, `domain.yaml`, the mRNA sequence, the codon times, the ribosome, and the control file `csp_val.ini`.

```bash
cd tutorials/B2_ribosome_synthesis/4c5c
topo-csp -f csp_val.ini
```

Each elongation cycle is split into three sub-stages. If the energy of a sub-stage becomes unstable, the runner repeats it with half the time step and writes a `[stability]` line to the log. A clean run has no such lines.

The output folder `synth_out` has one subfolder per chain length (`L_001` to `L_306`), each with its trajectory and structure, and `ejection` for the release phase.

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/b2_stages.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="The nascent chain on the ribosome at 100, 200 and 306 residues" caption="Three chain lengths of the 4c5c run. Domain B has two segments, before and after domain C, so it is complete only at the end." %}

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/b2_folding.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Residues outside the ribosome and native contacts of each domain against chain length" caption="The same run. Left: residues past x = 100 Å, near the end of the tunnel. Right: native contacts within each domain, as a percentage of all its contacts." %}

Native contacts appear in the order in which the domains come out, but they stay below 35%. The demo limits each sub-stage to 2,000 steps, which is too few for the domains to fold. For real kinetics, delete the two `*_steps_per_stage` lines in `csp_val.ini`.

The demo's `ejection_steps = 20000` is also short. At the end of the run shown here, about 40 residues were still inside the tunnel. Increase it to see the whole release.

To make a movie of your run:

```bash
topo-csp-movie -o synth_out --ribosome ribosome_trunc.pdb
cd synth_out && vmd -e movie.tcl
```

## Resources

- **Protein synthesis overview**: <https://vuqv.github.io/topo/main/usage/synthesis_overview.html>
- **Codon dwell-time tables**: <https://vuqv.github.io/topo/main/usage/codon_dwell_times.html>
- **Visualizing the synthesis**: <https://vuqv.github.io/topo/main/usage/synthesis_visualization.html>
- **TOPO documentation**: <https://vuqv.github.io/topo/main/index.html>
- **GitHub repository**: <https://github.com/vuqv/topo>
