# CSB personalisation practical

Building cell-line specific Boolean models from omics data (PROFILE) for
**Computational Systems Biology** (42589), Master's in Bioinformatics, ETSE,
Universitat de Valencia. **Session 9**.

## The three practical sessions

| Session | Topic | Repository |
|---|---|---|
| S8 | Boolean modelling of signalling networks | [CSB_signalling](https://github.com/ArnauMontagud/CSB_signalling) |
| **S9** | Cell-line specific models from omics data (PROFILE) | [CSB_personalisation](https://github.com/ArnauMontagud/CSB_personalisation) |
| S10 | Constraint-based metabolic modelling and FBA | [CSB_metabolic](https://github.com/ArnauMontagud/CSB_metabolic) |

All three are listed with their launch badges at
[CSB_course_UV](https://github.com/ArnauMontagud/CSB_course_UV).

## Run it in your browser

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/ArnauMontagud/CSB_personalisation/HEAD?urlpath=lab/tree/practical_personalisation.ipynb)

Click the badge. Nothing to install. First launch of the day takes a few minutes,
later ones about half a minute.

- **Binder keeps nothing.** `File > Download` your notebook as soon as you start,
  and again at the end. The copy you download is what you hand in.
- **Ten minutes without activity closes your session.** Download before the break.

## What is in here

| File | What it is |
|---|---|
| `practical_personalisation.ipynb` | The notebook used in class |
| `profiles/PKN_CL_GDSC_mutations_prost.csv` | Mutation profiles of 8 prostate cell lines, mapped onto model nodes |
| `profiles/PKN_CL_GDSC_RNA_norm_prost.csv` | Normalised expression profiles for 4 of those lines |
| `models/PKN.bnd`, `models/PKN.cfg` | Model of a cell line built around survival pathways, in MaBoSS format |
| `models/PKN_genes.txt` | Which GDSC genes sit behind each model node |
| `binder/Dockerfile` | The environment Binder builds, pinned to a tested CoLoMoTo image |
| `environment.yml` | The exact software versions, for installing locally |
| `INSTALL.md` | How to run it on your own machine instead |

## What the notebook does

Takes profiles derived from GDSC data (mutations and expression) and turns them
into cell-line specific MaBoSS models: a loss of function fixes a node's up rate
to zero, a gain of function fixes its down rate to zero, and normalised
expression scales both rates by `F^(2x-1)`. Then it simulates each line and
compares the resulting phenotype probabilities.

## The full PROFILE pipeline

The profiles in `profiles/` were produced with the PROFILE pipeline, which maps
GDSC omics data onto model nodes. The practical starts from its output. To
regenerate the profiles yourself you need the original pipeline and the full GDSC
matrices, which are not in this repository because of their size:

- <https://github.com/sysbio-curie/PROFILE>
- <https://github.com/ArnauMontagud/PROFILE_v2>

The 2025-26 edition of this repository, which carried the matrices and the R
scripts, is still reachable at the `2025-26` tag.

## References

- Beal J, Montagud A, Traynard P, Barillot E, Calzone L (2019), "Personalization
  of logical models with multi-omics data allows clinical stratification of
  patients", *Frontiers in Physiology* 9:1965,
  [doi:10.3389/fphys.2018.01965](https://doi.org/10.3389/fphys.2018.01965)
- Montagud A, Beal J, Tobalina L, Traynard P, Subramanian V, Szalai B, Alfoldi R,
  Puskas L, Valencia A, Barillot E, Saez-Rodriguez J, Calzone L (2022),
  "Patient-specific Boolean models of signalling networks guide personalised
  treatments", *eLife* 11:e72626,
  [doi:10.7554/eLife.72626](https://doi.org/10.7554/eLife.72626)

Developed at Institut Curie by Pauline Traynard, Jonas Beal and Arnau Montagud,
adapted for this course by Arnau Montagud (I2SysBio, CSIC-UV).
