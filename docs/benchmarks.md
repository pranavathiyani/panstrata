# Benchmarks

This document will be populated during validation (see plan in main repo).

## Performance targets

| Genomes | Genes | Target load time | Target render time |
|---------|-------|-----------------|-------------------|
| 10 | 200 | < 0.5 s | < 0.1 s |
| 50 | 2,000 | < 1 s | < 0.3 s |
| 100 | 5,000 | < 3 s | < 1 s |
| 500 | 15,000 | < 15 s | < 5 s |

Tested browsers: Chrome 120+, Firefox 120+, Safari 17+.

## Comparison with existing tools

| Feature | PanStrata | Phandango | Panache | PanX | PanGraphViewer |
|---------|:---:|:---:|:---:|:---:|:---:|
| Zero install | ✓ | ✓ | ✗ | ✗ | ✗ |
| Embeddable | ✓ | ✗ | iframe | ✗ | ✗ |
| Roary input | ✓ | ✓ | ✗ | ✗ | ✗ |
| Panaroo input | ✓ | ✗ | ✗ | ✗ | ✗ |
| AMR/CARD layer | ✓ | ✗ | ✗ | ✗ | ✗ |
| WHO AWaRe | ✓ | ✗ | ✗ | ✗ | ✗ |
| Metadata strips | ✓ | partial | ✗ | ✗ | ✗ |
| COG layer | ✓ | ✗ | ✗ | ✗ | ✗ |
| Phylogeny | ✓ | ✓ | ✗ | ✓ | ✗ |
| Mobile elements | ✓ | ✗ | ✗ | ✗ | ✗ |
| SVG export | ✓ | ✗ | partial | ✗ | ✗ |
| Methods generator | ✓ | ✗ | ✗ | ✗ | ✗ |
| Last update | active | 2017 | low | 2018 | 2023 |

## Validation datasets

To be populated:

1. *K. pneumoniae* ESKAPE pangenome (this work)
2. *N. gonorrhoeae* AMRfold dataset (this work)
3. External: Holt et al. *K. pneumoniae* PNAS 2015 dataset (or alternative)

For each: render time, parsing correctness vs source CSV, AMR gene mapping coverage, AWaRe tier distribution.
