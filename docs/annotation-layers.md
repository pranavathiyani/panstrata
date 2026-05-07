# Annotation Layers

PanStrata stacks five types of annotation on top of the basic presence-absence matrix. Each layer is independent and can be toggled on or off.

---

## Layer 1 — Pan-genome category (always on)

Each gene is classified by its frequency across genomes:

| Category | Threshold | Color |
|----------|-----------|-------|
| Core | ≥ 99% of genomes | Green |
| Soft-core | ≥ 95% and < 99% | Blue |
| Shell | ≥ 15% and < 95% | Amber |
| Cloud | < 15% | Red |

Thresholds follow [Roary defaults](https://sanger-pathogens.github.io/Roary/). The category strip appears as a vertical color bar on the left edge of each gene row.

---

## Layer 2 — CARD AMR annotation

When a gene name matches an entry in the bundled CARD index, the gene is tagged with:

- ARO accession (e.g. `ARO:3000873`)
- Drug class(es) it confers resistance to (e.g. `carbapenem`, `aminopenicillin`)
- Resistance mechanism (e.g. `antibiotic inactivation`, `antibiotic efflux`)

PanStrata bundles two CARD subsets:

- **ESKAPE-curated** (default) — ~200 clinically relevant genes covering ESKAPE pathogens
- **Full** — ~4000 entries from the CARD prevalence index

Toggle between them in the sidebar. The full set is loaded on demand.

CARD source: <https://card.mcmaster.ca>

---

## Layer 3 — WHO AWaRe clinical priority tier

Each AMR gene is mapped to its corresponding WHO AWaRe tier based on the antibiotic(s) it affects:

| Tier | Color | Meaning |
|------|-------|---------|
| Access | Green | First-line antibiotics, broadly available |
| Watch | Amber | Higher resistance potential, monitored |
| Reserve | Red | Last-resort antibiotics, restricted use |

For genes conferring resistance to multiple classes spanning tiers (e.g. efflux pumps), the **highest tier** is shown.

The AWaRe layer appears as a 3-color strip column between the category strip and the gene label, or as a row-tinted overlay (toggle in the sidebar).

WHO AWaRe source: WHO Model List of Essential Medicines, AWaRe classification 2023.

---

## Layer 4 — Sample metadata strips

Up to 6 horizontal strips above the heatmap header, one per attribute from the uploaded `metadata.tsv`. Categorical values get distinct colors; numeric values (like MIC) get a gradient.

Typical attributes used:
- Sequence Type (ST) — categorical
- Isolation source (clinical, animal, environment, food) — categorical
- Country / region — categorical
- Phenotype (Susceptible / MDR / XDR / PDR) — categorical
- MIC value — numeric gradient
- Year of isolation — numeric gradient

---

## Layer 5 — COG functional categories

When a `cog.tsv` is uploaded, each gene row is colored according to its COG functional category. The legend appears in the sidebar.

The 25 COG categories are grouped into 4 broad classes:
- Information storage and processing (J, A, K, L, B)
- Cellular processes and signaling (D, V, T, M, N, Z, W, U, O)
- Metabolism (C, G, E, F, H, I, P, Q)
- Poorly characterized (R, S, X)

---

## Layer 6 — Phylogenetic tree

When a Newick file is uploaded:
- A cladogram is rendered above the heatmap header
- Genome columns are reordered to match tree topology
- Branch lengths are preserved if present, ignored if absent

The tree replaces alphabetical genome ordering when loaded.

---

## Optional: Mobile element tags

When a `mobile.tsv` is uploaded, each tagged gene gets an icon next to its name indicating its mobile element context:

| Icon | Element type |
|------|-------------|
| 🟣 | Plasmid-borne |
| 🔵 | Prophage |
| ⚪ | IS element |
| 🟡 | ICE |
| 🟢 | Integron |

Hovering shows the specific element identifier.

---

## Layer interaction logic

When multiple layers are active:
- Category strip → always visible (left edge)
- AWaRe strip → only on AMR-annotated rows
- COG color → row background tint (subtle, doesn't interfere with cells)
- Mobile icon → next to gene label
- Metadata → top header strips, independent of gene layers
- Tree → reorders columns, doesn't affect rows

The visual hierarchy keeps the presence-absence matrix readable as the primary information.
