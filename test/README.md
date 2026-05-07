# Tests

Validation datasets and expected outputs for verifying PanStrata correctness.

## Structure

```
test/
├── parsers/                        # Format parsing correctness
│   ├── roary_minimal/             # Hand-written CSV with known counts
│   ├── panaroo_minimal/
│   ├── pirate_minimal/
│   └── ppanggolin_minimal/
├── annotation/                     # Annotation layer correctness
│   ├── card_mapping_known.tsv     # Known gene → drug class pairs
│   └── aware_tier_known.tsv       # Known drug class → tier pairs
├── statistics/                     # Numeric correctness
│   ├── tettelin_sagalactiae/      # Reference Heap's law γ value
│   └── accumulation_curve/
└── integration/                    # End-to-end pipeline
    ├── kpneumoniae_eskape/        # Real ESKAPE data
    └── ngonorrhoeae_amrfold/
```

## Running tests

PanStrata's correctness is verified by manual comparison rather than a unit-test framework, since the tool is a single static HTML file. Each test directory contains:

- An input file
- An `expected.json` describing the correct parsed output
- A `verify.md` documenting the manual check procedure

For each release, the verify procedures must pass before the release tag is created.

## Status

Test fixtures will be populated as part of the validation phase. See the main repository plan.
