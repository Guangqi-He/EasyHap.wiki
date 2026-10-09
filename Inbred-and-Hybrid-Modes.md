# Genotype and Copy Modes (formerly Inbred and Hybrid Modes)

EasyHap now uses **`genotype`** and **`copy`** as its primary analysis mode names. The old `inbred` and `hybrid` names remain accepted as compatibility aliases:

- `inbred` = `genotype` (phase-independent, default).
- `hybrid` = `copy` (requires trustworthy phase for informative variants).

The names no longer imply that the first mode should be restricted to biologically inbred materials or the second to hybrids. The choice concerns what the input genotypes can support **mathematically**.

See the expanded [[Genotype and Copy Modes]] guide for examples, handling of partial missingness, polyploid allele dosage, PS blocks and structural absence.
