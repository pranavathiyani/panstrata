<div align="center">

# PanStrata

**A zero-install layered visualization framework for annotated pan-genome exploration**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub_Pages-brightgreen)](https://pranavathiyani.github.io/panstrata/)
[![Bioinformatics](https://img.shields.io/badge/target-Bioinformatics_AN-orange)](#)

</div>

---

PanStrata renders pan-genome presence-absence data as an interactive heatmap with stacked annotation layers — AMR resistance (CARD), WHO AWaRe clinical priority tiers, sample metadata, COG functional categories, and phylogenetic ordering — in a single self-contained HTML file. No server, no install, no command line.

Built for bacterial comparative genomics, with first-class support for ESKAPE pathogens.

## What makes it different

- **Zero install** — single HTML file, runs locally or embeds as an `<iframe>` in any page
- **Multi-layer annotation** — CARD AMR genes, WHO AWaRe tiers, metadata strips, COG, tree
- **Clinical priority view** — first pan-genome viz tool to integrate WHO AWaRe classification
- **Tool-agnostic input** — Roary, Panaroo, PIRATE, PPanGGOLiN outputs all supported
- **Publication-ready export** — SVG with embedded legend, methods paragraph generator
- **Three preloaded examples** — *K. pneumoniae*, *S. aureus*, *N. gonorrhoeae*

## Quick start

1. Open `index.html` in any modern browser, or visit the [live demo](https://pranavathiyani.github.io/panstrata/)
2. Click an example dataset, or drop your `gene_presence_absence.csv`
3. Toggle annotation layers from the sidebar
4. Export figure and copy methods paragraph for your paper

## Input formats

| Tool | File | Notes |
|------|------|-------|
| Roary | `gene_presence_absence.csv` | standard 14-column header |
| Panaroo | `gene_presence_absence.csv` | auto-detected |
| PIRATE | `PIRATE.gene_families.tsv` | converted on load |
| PPanGGOLiN | `matrix.csv` | partition column mapped to category |

Optional supplementary files:
- `metadata.tsv` — strain attributes (ST, source, country, phenotype, MIC)
- `cog.tsv` — gene-level COG functional categories
- `tree.newick` — phylogenetic tree for genome ordering
- `mobile.tsv` — plasmid/prophage/IS element tags per gene

See [`docs/input-formats.md`](docs/input-formats.md) for full specifications.

## Repository structure

```
panstrata/
├── index.html              The tool — open this in a browser
├── data/                   Bundled CARD subset + WHO AWaRe mapping
├── examples/               Three preloaded ESKAPE/WHO datasets
├── docs/                   Format specs, methods, benchmarks
└── .github/workflows/      Auto-deploy demo to GitHub Pages
```

## Documentation

- [Input formats](docs/input-formats.md)
- [Annotation layers](docs/annotation-layers.md)
- [Methods](docs/methods.md)
- [Benchmarks](docs/benchmarks.md)

## Cite

Until the paper is out, please cite the Zenodo release:

> Pranavathiyani G. (2026). *PanStrata: a zero-install layered visualization framework for annotated pan-genome exploration*. Zenodo. doi:10.5281/zenodo.XXXXXXX

After publication, the citation will update to the Bioinformatics paper.

## License

MIT — see [LICENSE](LICENSE)

## Acknowledgements

Built at the Division of Bioinformatics, SASTRA Deemed University. CARD database © McMaster University. WHO AWaRe classification © World Health Organization.
