# Example: *Klebsiella pneumoniae* — MDR vs Hypervirulent

10 *K. pneumoniae* strains illustrating the spectrum from classical multidrug-resistant clones to hypervirulent lineages, with carbapenem-resistant and convergent (MDR + hypervirulent) examples.

## Files

| File | Description |
|------|------------|
| `gene_presence_absence.csv` | Roary-formatted presence-absence matrix |
| `metadata.tsv` | ST, source, country, MDR phenotype |
| `tree.newick` | Core-genome ML phylogeny |

## Strains

| Strain | ST | Phenotype | Notable features |
|--------|----|-----------|----|
| Kp_ATCC43816 | ST493 | Reference | Classical reference strain |
| Kp_NDM5 | ST147 | XDR | NDM-5 carbapenemase |
| Kp_KPC3 | ST258 | XDR | KPC-3 carbapenemase |
| Kp_OXA48 | ST101 | XDR | OXA-48 carbapenemase |
| Kp_ST258 | ST258 | XDR | KPC + OmpK loss |
| Kp_MGH78578 | ST38 | MDR | Reference clinical strain |
| Kp_NTUH_K2044 | ST23 | Hypervirulent | iuc, rmpA, K1 capsule |
| Kp_RJF999 | ST23 | Convergent | Hypervirulent + ESBL |
| Kp_NJST258 | ST258 | XDR | Pediatric outbreak |
| Kp_HS11286 | ST11 | XDR | Asian dominant ST |

## Provenance

> **Note for v2.0 release**: This example uses a synthetic-but-biologically-realistic dataset constructed from known *K. pneumoniae* AMR/virulence gene patterns. Real Roary output from the AMRscape pan-ESKAPE work will replace this in v2.1. See `provenance.md` once real data is loaded.

## How to regenerate

```bash
# Once real genomes are selected:
prokka --outdir prokka_out --prefix strain1 strain1.fa
roary -e --mafft -i 95 -p 8 -f roary_out *.gff
cp roary_out/gene_presence_absence.csv .
```

Then prepare `metadata.tsv` from sample sheet and infer the core-genome tree:

```bash
iqtree -s roary_out/core_gene_alignment.aln -m GTR+G -nt 8 -bb 1000
cp core_gene_alignment.aln.contree tree.newick
```
