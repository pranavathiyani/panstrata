# Changelog

All notable changes to PanStrata are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] — 2026-05-06

### Added
- CARD-based AMR gene annotation layer (bundled, ESKAPE-curated)
- WHO AWaRe clinical priority tier classification (Access / Watch / Reserve)
- Sample metadata strips (ST, source, country, phenotype, MIC)
- Phylogenetic tree rendering with column reordering (Newick input)
- Clinical consequence summary bar (per-genome AWaRe stack)
- Resistance burden score per genome
- Heap's law γ fitting on pan-genome accumulation curve
- Methods paragraph generator (citation-ready)
- Gene detail panel with deep-links to CARD ARO entries
- Three preloaded example datasets (*K. pneumoniae*, *S. aureus*, *N. gonorrhoeae*)
- Comprehensive in-app help drawer
- SVG export with embedded legend

### Changed
- Renamed from PAViz prototype to PanStrata
- Single-file `index.html` for direct GitHub Pages deployment

## [0.1.0] — 2026-05-05

### Added
- Initial PAViz prototype: presence-absence heatmap, category classification, basic accumulation curve
