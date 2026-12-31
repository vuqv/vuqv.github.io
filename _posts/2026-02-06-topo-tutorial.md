---
layout: post
title: "TOPO tutorial, Part A: coarse-grained simulation of proteins and RNA"
date: 2026-02-06 15:09:00-0500
last_updated: 2026-12-30
description: A walkthrough of TOPO, starting with a single-domain protein and continuing with multidomain scaling, nscale optimization, temperature quenches, disordered regions, and RNA.
thumbnail: assets/img/posts/topo/a2_process.gif
thumbnail_fit: contain
tags: topo coarse-grained molecular-dynamics protein-folding openmm structural-biology
categories: research-notes
giscus_comments: true
related_posts: false
toc:
  beginning: true
---

`TOPO` turns a protein structure into a one-bead-per-residue, structure-based (Gō-like) model and runs it in [OpenMM](https://openmm.org/). The native structure you supply defines the energy minimum, so TOPO is used to study folding and unfolding, domain motions, and thermal or mechanical stability. It also handles disordered regions and unstructured RNA.

This is Part A of a two-part tutorial. It covers simulations of a complete chain. [Part B]({% post_url 2026-07-07-topo-tutorial-translation %}) covers protein synthesis, where the chain grows on a ribosome. Do Part A first, because Part B uses the same model. The section numbers follow the [official TOPO tutorials](https://vuqv.github.io/topo/main/tutorials/index.html), which contain the full details of each step.

## The model in one minute

TOPO reads an all-atom PDB file and keeps one bead per residue at the alpha-carbon (Cα) position, so a 106-residue protein becomes 106 beads. The force field has these terms:

- **Bonds, angles, and torsions** describe the geometry of the Cα chain. Bonds are flexible (harmonic) by default. The time step is 15 fs (`dt = 0.015`).
- **Yukawa electrostatics** is a Debye–Hückel screened Coulomb interaction between charged residues (Asp and Glu carry −1, Arg and Lys carry +1).
- **Structure-based contacts** give residue pairs that touch in the input structure an attractive well at their native distance. All other pairs repel each other at short range.

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a1_coarse_graining.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="P0CX28 as all atoms, as one bead per residue, and with its native contacts drawn" caption="What TOPO does with the PDB file. Blue: alpha-carbons. Orange lines: residue pairs in contact in the native structure (heavy atoms within 4.5 Å, more than 3 residues apart)." %}

The functional forms and constants are in [The TOPO model: theory and force field](https://vuqv.github.io/topo/main/usage/model_theory.html).

> Until December 2026, bonds were rigid constraints by default. To reproduce or continue a run that relied on that default, set `constraints = AllBonds` in the control file.
> {: .block-warning }

## Installation

Install the dependencies from `conda-forge`, then TOPO and STRIDE from the repository:

```bash
mamba create -n topo -c conda-forge python">=3.9" openmm parmed \
    mdanalysis mdtraj numpy pandas pyyaml
mamba activate topo

git clone https://github.com/vuqv/topo.git
cd topo
pip install -e .
scripts/install_deps.sh       # puts stride in $HOME/.local/bin
```

TOPO calls STRIDE to find the backbone hydrogen bonds for the contact potential. Check the installation:

```bash
python -c "import topo, openmm; print('OpenMM', openmm.__version__)"
which stride                  # should print a path
```

If you cannot install STRIDE, compute its output once elsewhere (`stride -h protein.pdb > stride.dat`) and set `stride_output_file` to that file. Do not omit `-h`: without it STRIDE writes no hydrogen bonds, and TOPO builds the model without them and gives no warning.

Most of the tutorial control files set `device = GPU`, which needs a CUDA device. Set `device = CPU` to run them without one.

## The workflow for your own protein

A refolding study uses four of the tutorials below in sequence: define the domains (A.2), find their `nscale` values (A.5), unfold and quench many copies (A.6 and A.4), and measure the fraction of native contacts, _Q_.

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a0_workflow.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Flowchart of a refolding simulation with the files, commands and checks of each stage" caption="Files, commands, and checks at each stage of a refolding simulation. Click to enlarge. The temperature and Q panels are sketches, not simulation data." %}

The page [Start here](https://vuqv.github.io/topo/main/tutorials/A0_start_here.html) gives this workflow with templates for every control file.

## A.1 Single-domain quickstart

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a1_process.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="460px" alt="Animation of P0CX28 fluctuating around its native structure at 300 K" caption="P0CX28 at 300 K for 3,000 steps (45 ps). Orange: helix. Blue: strands. Grey: the rest." %}

The first run uses P0CX28, a single-domain protein of 106 residues. The folder `tutorials/A1_single_domain_quickstart` contains the structure, a `domain.yaml`, and the control file `md.ini`. These are its main lines:

```ini
pdb_file = P0CX28_clean.pdb
domain_def = domain.yaml # one domain with its calibrated nscale
md_steps = 3_000         # short, for a demo
dt = 0.015               # ps
ref_t = 300              # K
pbc = no                 # single protein, implicit solvent
minimize = no            # the native structure is already the energy minimum
device = GPU             # set to CPU if you have no CUDA device
```

Run it:

```bash
topo-mdrun -f md.ini
```

The command `python -m topo.mdrun -f md.ini` does the same. TOPO builds the model, runs the dynamics, and ends with `--- Finished in … seconds ---`.

### The contact scale, nscale

`domain.yaml` contains one number per domain, `nscale`, which multiplies the sidechain–sidechain contact energies. If it is too low, the protein unfolds at the simulation temperature. If it is too high, the fold is over-stabilized. The calibrated value for P0CX28 is 2.5044. With the unscaled value of 1.0 the protein would be only marginally folded. Section A.5 shows how to find this value for another protein.

### The outputs

| File                    | Contents                                                |
| ----------------------- | ------------------------------------------------------- |
| `traj/traj.log`         | Energies and temperature, one line every `nstlog` steps |
| `traj/traj.dcd`         | Trajectory, one frame every `nstxout` steps             |
| `traj/traj.psf`         | Topology of the Cα model, needed to load the DCD        |
| `traj/traj.chk`         | Checkpoint with positions and velocities                |
| `traj/traj_final.pdb`   | Last conformation                                       |
| `traj/traj_runinfo.log` | Package versions, hardware, and timing                  |

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a1_log.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Potential energy and temperature of the A.1 run against time" caption="Potential energy and temperature from traj.log. The energy rises at first because the run starts at the energy minimum. The temperature of 106 beads fluctuates widely, so compare its mean with ref_t." %}

## A.2 Multidomain proteins

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a2_process.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="460px" alt="Animation of adenylate kinase with domain B opening and closing" caption="Adenylate kinase (1AKE, chain A) at 300 K for 7.5 ns, aligned on domain A. Blue: domain A. Orange: domain B, which opens and closes and loses part of its native contacts with these nscale values." %}

The domains of a protein and the interfaces between them often need different stabilities. `domain.yaml` sets one `nscale` for the contacts within each domain and one for the contacts across each interface.

Adenylate kinase (214 residues) shows how to describe a domain made of two sequence segments. In this tutorial, residues 1–117 and 166–214 form domain A, and residues 118–165, inserted between them, form domain B:

```yaml
n_residues: 214
intra_domains:
  A:
    residues: [1-117, 166-214] # one domain, two segments
    nscale: 1.1556
  B:
    residues: [118-165]
    nscale: 1.6871
inter_domains:
  A-B: 1.8611
```

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a2_contact_map.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="The two domains of adenylate kinase beside a contact map colored by nscale" caption="Left: the two domains. Right: every native contact, with the scale it gets. The blue contacts far from the diagonal join the two segments of domain A." %}

Four rules apply to this file:

- `n_residues` must equal the number of residues in the structure.
- A residue that you assign to no domain goes into an automatic domain `X` with `nscale` 1.0.
- Every domain needs a number for `nscale`. A blank value stops the run with an error.
- An interface that you leave out keeps `nscale` 1.0. To decouple two domains, set their pair to `0.0`.

The shipped `md.ini` runs 5,000,000 steps. Lower `md_steps` for a quick test.

## A.3 Restarting a run

To continue a run, set `restart = yes` and set `md_steps` to the total number of steps you want, including those already done. The tutorial runs 5,000 steps with `md.ini`, then continues to 10,000 with `md_restart.ini`:

```ini
restart = yes
md_steps = 10000         # total, not additional
```

```bash
topo-mdrun -f md.ini
topo-mdrun -f md_restart.ini
```

Keep `output_dir`, `outname`, and `pdb_file` the same in both files. The checkpoint `traj/traj.chk` holds positions and velocities, and the second run appends to the existing log and trajectory. Running the second command again does nothing, because no steps remain. A job script can therefore call it repeatedly.

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a3_restart.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Potential energy against step across the restart at step 5,000" caption="One log file after both stages. The energy continues from where stage 1 stopped. This tutorial has no domain.yaml, so nscale is not calibrated and the protein loosens during the run." %}

## A.4 Many copies in one run

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a4_process.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="680px" alt="Animation of ten copies of P0CX28 moving independently" caption="Ten copies of P0CX28 start from the same structure and evolve independently. They are placed on a grid for display." %}

One chain of about 100 beads leaves a GPU almost idle. Set `n_copies` to put many copies in one simulation:

```ini
n_copies = 10
copy_shift = 5.0         # nm, starting offset between copies
```

The copies do not interact, and each gets its own random forces, so one run gives `n_copies` independent trajectories. Split the combined trajectory into one file per copy:

```bash
python -m topo.utils.multichain -f traj/traj.dcd -tp traj/traj.psf \
    -o traj --outname traj
```

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a4_rmsd.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="RMSD from the start against time for ten copies" caption="RMSD of each copy from the common starting structure, in the colors of the animation. The copies separate within a few picoseconds." %}

The best number of copies depends on the GPU. In a benchmark with a 360-residue chain, total throughput on an A100 rose to about 260 µs/day near 512 copies. A T4 or P100 saturated near 50–70 µs/day at about 64 copies. Beyond that point more copies only slow each trajectory.

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a4_gpu_benchmark.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Four panels of throughput and efficiency against number of copies on five GPU models" caption="Performance on one GPU for a 360-residue protein with 1 to 2,048 copies (mean of 3 replicates). Click to enlarge." %}

The dip at 2 copies in panel (b) comes from OpenMM, not from the GPU models. This benchmark used rigid bonds, and OpenMM chooses its constraint solver by the number of constraints in the system. Up to 1,024 constraints, the CUDA platform solves them all in one kernel with a single group of 128 threads. Above 1,024, it uses kernels that spread the constraints over the whole GPU. A 360-residue chain has 359 bonds, which gives these counts:

| Copies | Constraints | Solver           | Speed of each trajectory             |
| ------ | ----------- | ---------------- | ------------------------------------ |
| 1      | 359         | one thread group | reference                            |
| 2      | 718         | one thread group | about half, so total output is flat  |
| 4      | 1,436       | whole GPU        | recovers to 60–115% of the reference |

With rigid bonds, use enough copies to exceed 1,024 constraints: 3 or more copies for this protein, or 10 or more for the 106-residue P0CX28. The limit does not apply to the default flexible bonds, which have no constraints. The switch is in [`CudaIntegrationUtilities.cpp`](https://github.com/openmm/openmm/blob/08dbd565f07016cd52329d76dba63c5444b2cae0/platforms/cuda/src/CudaIntegrationUtilities.cpp#L83).

## A.5 Finding nscale automatically

`topo-optimize` searches for the smallest `nscale` that keeps each domain and interface folded. In each round it runs `ntraj` independent trajectories at `ref_t` and computes _Q_ for every domain and interface in every frame. A domain or interface is stable if _Q_ is above 0.6688 in at least 98% of the frames of every trajectory. Those that fail move up one level, and the next round starts. The levels depend on the structural class:

| Class     | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 |
| --------- | ------- | ------- | ------- | ------- | ------- |
| α         | 1.1954  | 1.4704  | 1.7453  | 2.0322  | 2.5044  |
| β         | 1.4732  | 1.8120  | 2.1508  | 2.5044  | 2.5044  |
| α/β       | 1.1556  | 1.4213  | 1.6871  | 1.9644  | 2.5044  |
| Interface | 1.2747  | 1.5679  | 1.8611  | 2.1670  | 2.5044  |

The levels were calibrated on 19 small single-domain proteins ([Leininger et al., PNAS 2019](https://www.pnas.org/doi/full/10.1073/pnas.1813003116)).

Give each domain a `class` in `domain.yaml`. The `nscale` values there are placeholders that the optimizer replaces:

```yaml
n_residues: 139
intra_domains:
  A:
    residues: [1-90]
    class: beta # alpha | beta | alpha-beta
    nscale: 1.1556
  B:
    residues: [91-139]
    class: alpha
    nscale: 1.6871
inter_domains:
  A-B: 1.8611
```

```bash
topo-optimize -f optimize.ini -o opt_out
```

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a5_rounds.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Percentage of folded frames per trajectory in six optimization rounds for two domains and their interface" caption="The search for this protein with the demo settings. Each dot is one trajectory, and the green band is the 98% that all ten must reach. Domain A passes in round 1 and domain B in round 3. The interface never passes." %}

The result is `opt_out/domain_optimized.yaml`, which you can use directly as `domain_def` in a production run. The file is written even if the search fails, so read the end of `opt_out/optimization.log` first. In the example above, the interface was still unstable at level 5. It was set to the fallback value (level 3), and the log ends with a `WARNING`.

The demo trajectories are 0.75 ns long. For a calibration that you will use, run ten trajectories of 1 µs each (`md_steps` of about 66,700,000).

## A.6 Unfolding and refolding with a temperature quench

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a6_process.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="440px" alt="Animation of P0CX28 unfolding at 600 K and partly refolding at 300 K" caption="Unfolding at 600 K, then refolding after the jump to 300 K, with 40,000 and 400,000 steps. Q is the fraction of native contacts." %}

With `anneal = yes`, a run has two phases. The quench phase holds the protein at `t_high`, where it unfolds. The production phase runs at `ref_t`, where it refolds.

```ini
anneal = yes
anneal_ramp = jump       # or linear
t_high = 600             # K
anneal_steps = 3_000     # steps at t_high
ref_t = 300              # K
md_steps = 3_000         # steps at ref_t
tau_t = 1.0              # 1/ps
```

Each phase writes its own files, `traj_quench.*` and `traj.*`, so the hot part stays out of the production trajectory. The production step counter starts again from 0.

`anneal_ramp` sets how the temperature falls. With `jump`, the thermostat drops to `ref_t` in one step. Use it for folding kinetics, because folding then happens at one temperature. With `linear`, the temperature falls gradually over `anneal_ramp_steps`. Use it to recover the native structure, not to measure rates.

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a6_quench.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Temperature and Q against time for the short demo runs and for a longer run" caption="Shading: quench phase. Left: the two demo runs. Right: the same jump with longer phases. Dotted line: Q of a run at 300 K that was never heated (0.81)." %}

Check that the protein unfolds before you interpret its refolding. In the demo the hold is too short, and _Q_ falls only to about 0.5. With 40,000 steps at 600 K it falls to about 0.1, then recovers to 0.65 in 6 ns. This copy had not fully refolded.

The hold must also be much longer than the thermostat relaxation time, about `1/tau_t`. The demo uses `tau_t = 1.0` ps⁻¹ to finish quickly. Production runs typically use 0.05 ps⁻¹, which needs a proportionally longer hold.

## A.7 Disordered regions

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a7_process.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="460px" alt="Animation of P28566 with a mobile tail and loop around a steady core" caption="P28566 at 300 K for 1.5 ns, aligned on the folded core. Grey: folded core. Orange: disordered N-terminal tail. Blue: disordered intracellular loop." %}

A `disordered:` section in `domain.yaml` marks residues that have no native fold. TOPO removes their native contacts and gives them a weak attraction that depends only on the two residue types. The example is the 5-HT1E receptor (P28566, 365 residues), built from its AlphaFold structure:

```yaml
n_residues: 365
intra_domains:
  A:
    residues: [18-164, 177-219, 279-363]
    nscale: 2.5044
disordered:
  residues: [1-18, 218-281]
  model: bt # bt (default) | hps_urry | calvados2
```

You choose the disordered residues. TOPO does not detect them. [MobiDB](https://mobidb.org/) and AlphaFold pLDDT values below 70 can help you decide. A residue listed both in a domain and under `disordered:` is treated as disordered.

The default parameter set, `bt`, was calibrated against SAXS radii of gyration of 18 disordered proteins. It was not calibrated for disordered regions attached to a folded domain, so the attraction between the two is an extrapolation.

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a7_rmsf.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Overlay of 15 frames and the RMSF of each residue" caption="Left: 15 frames aligned on the core. Right: fluctuation (RMSF) of each residue over 100 frames. Shading marks the residues listed under disordered." %}

In five runs, the mean RMSF was about 0.9 Å for the core, 18 Å for the tail, and 21 Å for the loop.

## A.8 An RNA chain

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a8_process.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="520px" alt="Animation of an rU30 chain relaxing from an extended start" caption="One rU30 chain with the tis model during its first 0.9 ns. Orange: phosphate. Grey: sugar. Green: base." %}

TOPO can simulate an unstructured RNA from its sequence. This needs no PDB file and no `domain.yaml`:

```ini
rna_sequence = UUUUUUUUUUUUUUUUUUUUUUUUUUUUUU   # 5' to 3', or a FASTA file
rna_model = tis          # tis (default) | calvados2 | hps_urry
rna_seed = 1             # shape of the generated starting chain
ref_t = 293.15
```

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a8_bead_models.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Beads of the tis, calvados2 and hps_urry models" caption="Three nucleotides in each RNA model (not to scale). Solid lines are bonds and dotted lines are stacking." %}

None of the three models has base pairing, so use them only for unstructured RNA. A system can contain one RNA chain. With `tis` the temperature must stay constant, because `ref_t` also sets the stacking energy.

```bash
topo-mdrun -f md.ini     # 100 copies, about 2 minutes on a T4 GPU
python rg.py             # radius of gyration
```

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a8_rg.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Radius of gyration of rU30 against time and for three models beside the measured value" caption="Left: radius of gyration of three copies and the mean of all 100. Right: the three models and the measured value, 26.8 ± 0.6 Å." %}

With `tis` the radius of gyration of rU30 is 26.76 ± 0.05 Å, and the measured value is 26.8 ± 0.6 Å.

## A.9 Protein with RNA

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a9_process_sequence.gif" class="img-fluid rounded mx-auto d-block" avoid_scaling=true max-width="520px" alt="Animation of an RNA chain moving over the surface of P0CX28" caption="P0CX28 with rU30 for 1.8 ns, aligned on the protein. Orange: RNA. Blue: positive residues. Red: negative residues." %}

A run can combine one protein with one RNA chain. It can start in two ways:

- **From a sequence.** Give the protein in `pdb_file` and the RNA in `rna_sequence`. TOPO generates the RNA at a distance of `rna_distance` from the protein.
- **From a complex.** Give one PDB file with both molecules and do not set `rna_sequence`. Set `minimize = yes`.

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a9_two_starts.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Starting structures of P0CX28 with rU30 and of the 5EN1 complex" caption="Starting structures of the two runs after energy minimization." %}

The energy function is the same in both cases. The protein–RNA contacts of a complex do not become native contacts. With `tis`, charge is the only attraction between the two molecules.

```bash
topo-mdrun -f md_sequence.ini
python contacts.py md_sequence.ini
```

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/a9_contacts.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="Protein–RNA contact over time and contact probability per residue" caption="Left: share of the 20 copies with protein–RNA contact. Right: contact probability of each residue of P0CX28, by charge." %}

P0CX28 has a charge of +27 and holds the RNA in 99.9% of the frames. The run starts with the RNA already close to the protein, so this number says nothing about affinity. In the 5EN1 complex (hnRNP A2/B1 with 7 nucleotides), the RNA leaves its binding site at once, because the model has no base-specific contacts. Do not use it to ask whether a specific complex is stable.

If the protein has disordered regions, the RNA model must match the disorder model: `tis` with `bt`, `calvados2` with `calvados2`, and `hps_urry` with `hps_urry`.

## Where to go next

- [Part B]({% post_url 2026-07-07-topo-tutorial-translation %}) grows a protein residue by residue on a ribosome.
- [Tutorial C.1](https://vuqv.github.io/topo/main/tutorials/C1_temperature_remd.html) calculates a heat capacity curve, melting temperature, and folding stability with temperature replica exchange. For the SH3 domain 1JO8 it gives a melting temperature of 330.2 ± 0.7 K.
- [Native-contact (_Q_) analysis](https://vuqv.github.io/topo/main/usage/native_contacts.html) describes how to measure _Q_ for a protein and each of its domains.
- The [Python API](https://vuqv.github.io/topo/main/usage/python_api.html) lets you script the model.

{% include figure.liquid loading="lazy" path="assets/img/posts/topo/c1_two_states.png" class="img-fluid rounded mx-auto d-block" zoomable=true alt="1JO8 folded at 298 K and unfolded at 400 K" caption="The SH3 domain 1JO8 below and above its melting temperature, 12 frames each. Tutorial C.1 counts these two states." %}

## Resources

- **TOPO documentation**: <https://vuqv.github.io/topo/main/index.html>
- **Input files for every tutorial**: <https://github.com/vuqv/topo/tree/main/tutorials>
- **OpenMM**: <https://openmm.org/documentation>
- **STRIDE**: <http://webclu.bio.wzw.tum.de/stride/>
