# Data Dictionary — GhostWorks Atlas v1

This file describes every field in every data file. If something isn't explained here,
it should not be used to draw conclusions — open an issue instead of guessing.

---

## Files

### `X_traj.npy` — shape (887, 768)
One row per trajectory (one row per `point_id` in `trajectories_metadata.csv`, same order).
Each row is a flattened sequence of 6 scene-vectors (6 × 128 = 768), in the residualized
space (see "What residualized means" below). Row `i` corresponds to `trajectories_metadata.csv`
row `i`.

### `X_delta.npy` — shape (4435, 128)
Movement vectors: the difference between consecutive scenes within a trajectory.
887 trajectories × 5 transitions each = 4435. **Not row-aligned with `X_traj`** — this is
a flat pool of all movement vectors across all trajectories, used for population-level
analysis (e.g. distribution of movement magnitude), not for per-trajectory lookup.

### `X_pca_res_global.npy` — shape (5322, 128)
All individual scenes (year-to-year transitions) across all 6 ecosystems, after:
1. z-score standardization (StandardScaler)
2. removal of ecosystem-identity effect via linear regression on ecosystem dummy variables

5322 = 900×5 ecosystems + 822 (Camacari, which has 137 points instead of 150 — see below).
**Not row-aligned with anything else in this release** — order follows internal construction
order, not preserved here. Use for population-level geometry analysis only (Hopkins, PCA,
intrinsic dimension), not for per-point lookup.

### `X_pca_curvas.npy` — shape (120, 6)
PCA projection (6 components) of the STT curves of the 20 most "chaotic" points (highest
prediction error) from each of the 6 ecosystems. 120 = 20 × 6. Row order is fixed: rows
0-19 = Mining_Industrial_Carajas, 20-39 = Yanomami_Mining, 40-59 = Agro_Expansion_MATOPIBA,
60-79 = Permian_Flaring, 80-99 = Camacari_Industrial, 100-119 = Aral_Sea_Degradation.

### `trajectories_metadata.csv` — 887 rows
| column | meaning |
|---|---|
| `idx` | row index, matches `X_traj.npy` and `trajectories_scenes.npy` row order |
| `eco` | source ecosystem (one of 6, see below) |
| `point_id` | original identifier, format `"{lat:.5f}_{lon:.5f}"` |
| `lat`, `lon` | latitude/longitude parsed from `point_id` |

### `trajectories_scenes.npy` — shape (887, 6, 128)
Same trajectories as `X_traj.npy`, but kept in (n_trajectories, n_scenes, scene_dim) shape
instead of flattened. Row `i` matches `trajectories_metadata.csv` row `i`. Each of the 6
scenes per trajectory represents one year-to-year transition (residualized space, 128D =
64D origin embedding + 64D destination embedding, concatenated).

### `pares_stt.npy` — shape (4435, 2)
Each row is `[stt_t, stt_t+1]` — the Semantic Territorial Transformation (STT) score of one
scene and the STT score of the following scene in the same trajectory. STT is defined as
`1 - cosine_similarity(embedding_year_t, embedding_year_t+1)`. Used to study temporal
autocorrelation of transformation intensity.

### `matriz_markov.npy` — shape (8, 8)
Transition probability matrix between 8 discretized STT bins (see `markov_transition_table.csv`
for bin labels). Row i, column j = probability of moving from bin i to bin j in one
year-to-year step, estimated from all 4435 transitions pooled across ecosystems.

### `markov_transition_table.csv`
Same matrix as `matriz_markov.npy`, with human-readable bin labels as row/column index
(`0-0.02`, `0.02-0.04`, ..., `0.20+`).

### `estado_t.npy`, `estado_tp1.npy` — shape (4435,) each
Discretized state (0-7, matching the 8 bins above) for each transition, before (`estado_t`)
and after (`estado_tp1`) one step. Row-aligned with each other and with `pares_stt.npy`.

### `precursor_features.csv` — 120 rows
Hand-crafted features describing the shape of each chaotic point's STT curve over its
6 transitions.
| column | meaning |
|---|---|
| `eco` | source ecosystem |
| `pico_max` | maximum STT value reached |
| `pos_pico` | index (0-5) at which the maximum occurs |
| `media` | mean STT across the 6 transitions |
| `desvio` | standard deviation of STT across the 6 transitions |
| `aceleracao` | net change: STT at transition 6 minus STT at transition 1 |
| `inversoes` | number of sign changes in the year-to-year STT derivative |

Row order matches `X_pca_curvas.npy` (see fixed ecosystem block order above).

### `ecosystem_comparison_table.csv` — 6 rows
Summary statistics per ecosystem (Hopkins statistics, cluster counts, PCA dimensionality,
prediction gain, chaos-drift correlation). See column names in the file header — most are
self-explanatory; `H_filme`/`H_cena` are Hopkins statistics at the trajectory and scene
scale respectively, `pc80`/`pc90` are the number of principal components needed to explain
80%/90% of variance.

---

## The 6 ecosystems

| name | phenomenon | n_trajectories |
|---|---|---|
| `Mining_Industrial_Carajas` | large-scale industrial mining (Brazil) | 150 |
| `Yanomami_Mining` | illegal artisanal gold mining (Brazil, Yanomami territory) | 150 |
| `Agro_Expansion_MATOPIBA` | agricultural frontier expansion (Brazil) | 150 |
| `Permian_Flaring` | oil/gas flaring (USA) | 150 |
| `Camacari_Industrial` | petrochemical industrial complex (Brazil) | 137 |
| `Aral_Sea_Degradation` | water body shrinkage (Central Asia) | 150 |

Camacari has 137 instead of 150 trajectories because of valid-pixel availability during
extraction — this is not an error, but it does mean any cross-ecosystem comparison that
assumes equal n should account for it.

## What "residualized" means and why it matters

Raw satellite embeddings differ a lot just because of *where on Earth* a point is —
Permian (Texas desert) and Aral (Central Asian lake bed) embeddings look different mostly
because they're different places, not because their *dynamics* differ. Before any
cross-ecosystem comparison, every embedding in this dataset has had the ecosystem-identity
effect removed via z-score standardization + linear regression on ecosystem dummy
variables. This means: **don't expect to recover "what a Carajás pixel actually looks like"
from this data — you'll get the residual after removing what's predictable from knowing the
point is in Carajás at all.** This is a feature for studying shared dynamics, and a
limitation for anyone wanting raw, domain-specific spectral signatures.

## Known limitations — read before drawing conclusions

- **N is small.** 887 trajectories, 6 ecosystems. Any claim of "universal" dynamics should
  be read as "observed across these 6 domains," not validated at scale.
- **Spatial autocorrelation has not been fully ruled out at the embedding level.** We've
  confirmed strong spatial autocorrelation *within* each ecosystem's mechanism intensity
  (Moran's I 0.23-0.62, all p<0.0001) — but whether the underlying AlphaEarth embedding
  space itself separates by geography vs. function, independent of our residualization, has
  not been tested with a full Mantel-style control.
  - This is a pending, important to-do, not yet resolved.
- **All "ecosystem" labels are administrative/geographic polygons drawn by the research
  team, not validated ground-truth boundaries of any mechanism.** Internal analysis shows
  meaningful within-ecosystem heterogeneity (e.g. similarity to the ecosystem's own mean
  signature ranges from ~0.75 to ~-0.01 in one tested case) — treat ecosystem labels as a
  starting point for grouping, not as a clean causal category.
- **Intrinsic dimensionality estimates (~6-9, via MLE/Levina-Bickel) are stable across
  representations (X_traj, X_delta, X_pca_res_global) but have not been cross-validated
  against synthetic data of known dimension to calibrate method bias.** A follow-up result
  suggesting even lower dimensionality (~2-4) via Isomap/Spectral Embedding is provisional
  and likely affected by a known bias (applying MLE inside an already-nonlinearly-embedded
  space) — do not treat that number as confirmed.
