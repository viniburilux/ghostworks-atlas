# Dataset Card — GhostWorks Atlas v1

## What this is

887 multi-year satellite embedding trajectories from 6 land-transformation phenomena —
industrial mining, illegal artisanal mining, agricultural frontier expansion, oil/gas
flaring, petrochemical industry, and a shrinking inland sea — built on top of Google's
AlphaEarth annual satellite embeddings (2018-2024).

This is **not** a labeled classification dataset. There are no "correct answers." It's a
collection of trajectories meant for retrieval, dynamics, and structure-discovery tasks —
closer in spirit to a time-series or trajectory dataset than to an image-classification one.

## Why it exists

The underlying research question: does the latent embedding space of a satellite foundation
model capture territorial transformation *dynamics* — not just final states — in a way
that's comparable across completely unrelated domains (a mine and a drying lake)? Early
results suggest yes, with real caveats (see Data Dictionary's "Known limitations").

## Quick start — answer one question in 5 minutes

Open `notebooks/01_quickstart.ipynb`. It loads the data, picks one trajectory, and finds
its 10 nearest neighbors by movement pattern (not final position) — no understanding of
Markov chains, Hopkins statistics, or manifold learning required.

## Tasks this dataset naturally supports

These aren't hypothetical — each one has already produced a real, tested result reported
below (with caveats). Pick the one that matches your field.

| Task | One-line question | Tested result so far |
|---|---|---|
| **Movie Retrieval** | Is a place better identified by its final state, or by how it moved to get there? | Depends on domain — movement wins clearly in some (Camacari), final-state wins in others (Carajás); 4/6 are close to a tie |
| **Universal Dynamics** | How many true degrees of freedom underlie these trajectories? | Intrinsic dimension ≈6-9, stable across 3 independent data representations (MLE/Levina-Bickel estimator) |
| **Recoverability** | Once a place enters extreme transformation, does it tend to come back? | Yes, increasingly so the more extreme the state (0% recovery chance at the lowest state, up to 81% at the second-highest; the single most extreme state still shows 71% chance of stepping back) |
| **Spatial Concentration** | Is the "mechanism" of a phenomenon spread evenly across its area, or concentrated in a core? | Mechanism intensity shows strong, statistically significant spatial autocorrelation (Moran's I 0.23-0.62, p<0.0001) in all 6 ecosystems — but a geographically distant, isolated "core" (vs. a fine-grained local texture) only appears clearly in 2 of 6 |
| **Cross-domain Distinctiveness** | Which phenomena are dynamically unique vs. interchangeable? | Permian_Flaring is the most distinct (negative correlation with 4 of 5 others); Carajás is the least distinct (shares structure with MATOPIBA and Camacari) |
| **Continuous vs. Discrete Structure** | Do these phenomena fall into clean categories, or live on a continuum? | Hopkins statistic consistently high (0.77-0.91) at every tested scale, while clustering algorithms (HDBSCAN) consistently fail to find clean groups — evidence for continuous structure, tested directly against an artificial-bimodality alternative and surviving the test |

## What this dataset is NOT

- It is not validated ground truth for any real-world claim ("this coordinate is illegal
  mining") — it's a research instrument, not a detector with field-verified accuracy.
- It is not large by deep-learning standards. 887 trajectories is closer to a UCR
  time-series benchmark than to ImageNet. Treat any "universal" finding as preliminary
  until tested on more domains.
- It does not include raw satellite imagery — only pre-extracted AlphaEarth embeddings and
  derived quantities (STT, PCA projections, Markov states).

## How it was built (short version)

1. AlphaEarth annual embeddings (64D) sampled within each ecosystem's area, 2018-2024.
2. Year-to-year transitions ("scenes") computed as 128D vectors (origin + destination
   embedding concatenated).
3. Ecosystem-identity effect removed via z-score standardization + linear regression on
   ecosystem dummy variables, before any cross-domain comparison.
4. Derived quantities (STT, Markov states, precursor curve features, PCA) computed on top
   of the residualized space.

Full methodology and code for every result in the table above is in `notebooks/`.

## License and citation

CC-BY 4.0. Built by an independent research effort (LuxVerso Research Initiative) using
Google Earth Engine's AlphaEarth Satellite Embedding dataset. Not affiliated with Google or
Google Earth Engine.

If you use this dataset, a link back to the GitHub/Kaggle/HuggingFace page is appreciated.
This is v1 of an actively evolving project — feedback, replications, and "you got this
wrong" issues are genuinely welcome.

## Known limitations

See `DATA_DICTIONARY.md` for the full list — short version: small N, ecosystem labels are
geographic polygons drawn by the research team (not validated mechanism boundaries), and
one promising-but-unconfirmed result (intrinsic dimension possibly as low as 2-4 via
Isomap) is explicitly flagged as provisional, not confirmed.
