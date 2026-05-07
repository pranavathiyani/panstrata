# Input Formats

PanStrata accepts standard outputs from major pan-genome analysis tools, plus optional supplementary annotation files.

---

## Required: Gene presence-absence matrix

### Roary `gene_presence_absence.csv`

Standard Roary output. The first 14 columns are metadata; remaining columns are one per genome.

```
"Gene","Non-unique Gene name","Annotation","No. isolates","No. sequences","Avg sequences per isolate","Genome Fragment","Order within Fragment","Accessory Fragment","Accessory Order with Fragment","QC","Min group size nuc","Max group size nuc","Avg group size nuc","Kp_strain1","Kp_strain2",...
"rpoB","","DNA-directed RNA polymerase subunit beta",10,10,1,1,1,,,"","4029","4029","4029","Kp_strain1_00012","Kp_strain2_00015",...
```

A non-empty cell in a genome column means the gene is present.

### Panaroo `gene_presence_absence.csv`

Panaroo uses a similar layout with slightly different metadata columns. Auto-detected by PanStrata.

### PIRATE `PIRATE.gene_families.tsv`

PIRATE output is converted on load. Tab-delimited, with `gene_family` as the first column and one column per genome.

### PPanGGOLiN `matrix.csv`

PPanGGOLiN includes a `partition` column with values `persistent`, `shell`, or `cloud`. PanStrata maps these to its core/shell/cloud categories on load.

---

## Optional: Sample metadata `metadata.tsv`

Tab-delimited, one row per genome, with up to 6 attribute columns.

```
genome	ST	source	country	phenotype	MIC_meropenem
Kp_NDM5	ST11	clinical	India	MDR	16
Kp_KPC3	ST258	clinical	USA	XDR	32
Kp_HS11286	ST11	clinical	China	MDR	8
```

- The first column **must** be named `genome` (or `strain` / `isolate`) and match the genome columns in the presence-absence file.
- Categorical columns get distinct colors. Numeric columns (like MIC) get a gradient.
- Up to 6 attributes are rendered as horizontal strips above the heatmap header.

---

## Optional: COG functional annotation `cog.tsv`

Tab-delimited, one row per gene.

```
gene	cog_letter	cog_description
rpoB	K	Transcription
gyrA	L	Replication, recombination and repair
ftsZ	D	Cell cycle control, cell division
```

- The first column **must** match gene names in the presence-absence file.
- `cog_letter` is the single-letter COG functional category.
- Used to color gene rows by functional category.

Generate this from eggNOG-mapper output by extracting the `COG_category` column.

---

## Optional: Phylogenetic tree `tree.newick`

Standard Newick format. Leaf names must match genome names in the presence-absence file.

```
(((Kp_NDM5:0.012,Kp_KPC3:0.015):0.04,Kp_HS11286:0.018):0.03,Kp_RJF999:0.022);
```

When loaded, genome columns are reordered to match tree topology and a cladogram is rendered above the heatmap.

---

## Optional: Mobile element tags `mobile.tsv`

Tab-delimited, one row per gene with a mobile element annotation.

```
gene	element_type	element_id
blaKPC-2	plasmid	IncFIB
blaNDM-1	plasmid	IncX3
phage_int_1	prophage	prophage_3
IS26	IS_element	IS26
```

`element_type` must be one of: `plasmid`, `prophage`, `IS_element`, `ICE`, `integron`.

Generate from MOB-suite (plasmids), PHASTER / PhiSpy (prophages), or ISfinder (IS elements).

---

## Validation checklist before loading

- [ ] Genome names are consistent across all files (no spaces, no special characters)
- [ ] Presence-absence file has at least 2 genomes
- [ ] Metadata column names don't conflict with reserved names (`category`, `frequency`)
- [ ] Newick tree leaf names exactly match genome columns
- [ ] No duplicate gene names in the presence-absence file (Panaroo output may need deduplication)
