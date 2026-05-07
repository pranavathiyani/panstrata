# Example: *Neisseria gonorrhoeae* — AMR Evolution

8 *N. gonorrhoeae* strains illustrating the evolutionary trajectory toward extensively drug-resistant gonorrhoea — a WHO-priority pathogen with limited Reserve options remaining.

## Files

| File | Description |
|------|------------|
| `gene_presence_absence.csv` | Roary-formatted presence-absence matrix |
| `metadata.tsv` | ST, source, country, resistance phenotype |

## Strains

| Strain | ST | Phenotype | Notable features |
|--------|----|-----------|----|
| Ng_FA1090 | ST1901 | Reference | Genome reference |
| Ng_WHO_F | ST15006 | Susceptible | WHO reference panel |
| Ng_WHO_K | ST1893 | MDR | mosaic penA + mtrR |
| Ng_WHO_L | ST7363 | XDR | Cef-resistant + AZM-resistant |
| Ng_WHO_M | ST7827 | XDR | Cef + AZM resistance |
| Ng_WHO_N | ST10314 | XDR | First documented Cef-R from Japan |
| Ng_WHO_O | ST7363 | XDR | Mosaic penA-60 |
| Ng_WHO_P | ST15006 | XDR | Convergent ESC + AZM |

## Why this matters

*N. gonorrhoeae* has progressively acquired resistance to every recommended antibiotic in turn — sulfonamides (1940s), penicillin (1960s), tetracycline (1980s), fluoroquinolones (1990s), and now extended-spectrum cephalosporins and azithromycin. PanStrata's AWaRe layer makes the clinical situation visually obvious: the resistance landscape is shifting from Watch → Reserve.

This is precisely the kind of pathogen where pan-genome AMR visualization with clinical priority overlay should change how a clinician or epidemiologist interprets the data.

## Provenance

> Synthetic-but-biologically-realistic; will be replaced with real Roary output from the AMRfold *N. gonorrhoeae* FA1090 work.
