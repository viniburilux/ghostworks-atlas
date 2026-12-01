# GhostWorks Atlas v1

> 887 satellite embedding trajectories across 6 unrelated land-transformation phenomena.
> Built to ask one question: does movement matter more than position when comparing how
> places change?

**Start here:** [`DATASET_CARD.md`](DATASET_CARD.md) — what this is, what it's not, and a
table of tested results you can check yourself.

**Field reference:** [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md) — every file, every column,
explained.

**Try it in 5 minutes:** [`notebooks/01_quickstart.ipynb`](notebooks/01_quickstart.ipynb) —
no background needed.

---

## The one-sentence pitch

We took satellite embeddings of 6 completely unrelated places — an industrial mine, an
illegal gold-mining frontier, an expanding farm belt, an oil field, a petrochemical complex,
and a dying inland sea — turned each location's 2018-2024 history into a trajectory, and
asked whether *how a place moves* carries more signal than *where it ends up*.

## What's in the box

```
ghostworks-atlas-v1/
├── README.md                  <- you are here
├── DATASET_CARD.md             <- what this is, tested results, limitations
├── DATA_DICTIONARY.md          <- field-by-field reference
├── data/
│   ├── X_traj.npy                      (887, 768)
│   ├── X_delta.npy                     (4435, 128)
│   ├── X_pca_res_global.npy            (5322, 128)
│   ├── X_pca_curvas.npy                (120, 6)
│   ├── trajectories_metadata.csv       (887 rows)
│   ├── trajectories_scenes.npy         (887, 6, 128)
│   ├── pares_stt.npy                   (4435, 2)
│   ├── matriz_markov.npy               (8, 8)
│   ├── markov_transition_table.csv
│   ├── precursor_features.csv          (120 rows)
│   ├── estado_t.npy / estado_tp1.npy   (4435,) each
│   └── ecosystem_comparison_table.csv  (6 rows)
└── notebooks/
    └── 01_quickstart.ipynb
```

## Who might find this interesting

This sits at an odd intersection — pick whichever door matches what you do:

- **Earth Observation / remote sensing**: a small testbed for trajectory-based retrieval
  vs. snapshot-based retrieval, using a real foundation model's embedding space.
- **Manifold learning / dynamical systems**: 3 independently-derived representations of the
  same underlying phenomena, useful for testing intrinsic dimension estimators or
  attractor-detection methods against more than one view of the same system.
- **Spatial statistics**: a ready-made case for testing Moran's I / spatial autocorrelation
  methods against mechanism-intensity fields, across 6 independent domains.
- **Complex systems**: a small, real-world dataset for testing whether "type" or "category"
  thinking holds up against continuous, gradient-based descriptions of change.

## Status

This is v1. It's small, it's a research byproduct, and several results in the dataset card
are explicitly marked provisional. If something here is wrong, under-specified, or you
tried to reproduce a result and got something different — that's useful information, not
an inconvenience. Open an issue.

Note on dimensions: X_traj here is 768D (6 scenes x 128 residualized dims). The TAAI 2026 paper uses a different representation, 448D (7 annual states x 64 raw AlphaEarth dims). They are not directly comparable.
