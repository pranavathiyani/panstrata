# Benchmarks

This directory holds reproducible benchmark scripts and recorded results comparing PanStrata to existing pan-genome visualization tools.

## What goes here

```
benchmarks/
├── performance/        # Load + render time across dataset scales
│   ├── run.sh         # Reproducible benchmark script
│   └── results.csv    # Recorded measurements
├── comparison/         # PanStrata vs Phandango / Panache / PanX
│   ├── methodology.md # Test datasets, browser versions, hardware
│   └── screenshots/   # Side-by-side renders
└── README.md
```

## Performance methodology

Each benchmark dataset is rendered three times in a fresh browser tab; the median load and render time is recorded. Browser cache is cleared between runs.

| Metric | Definition |
|--------|-----------|
| Load time | Time from file selection to first render complete |
| Render time | Time spent in canvas drawing routines per full repaint |
| Memory peak | Observed heap usage from DevTools after render |

## Comparison methodology

Same input dataset rendered in PanStrata and each comparator. Recorded: feature coverage, time to first useful view, ability to export publication figure. See `comparison/methodology.md` for full criteria.

## Status

Benchmarks will be run during the validation phase using real Roary output from the *K. pneumoniae* ESKAPE pangenome and the external *K. pneumoniae* validation dataset. See main repository plan.
