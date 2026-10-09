# GUI Guide

Launch with `easyhap-gui` or `python easyhap_gui.py`; a **built** Windows release can provide `EasyHap.exe` as a GUI entry point. The GUI exposes the same underlying EasyHap analysis methods and does not phase genotypes automatically.

## Inputs

Choose one genotype source: VCF/BCF, PLINK BED/BIM/FAM, PLINK 2 PGEN/PVAR/PSAM, or HapMap **when supported by the installed GUI build**. Choose an individual region, a region file, or a variant list. Optionally add sample groups, quantitative traits, and GFF3/GTF annotation. Keep sample IDs consistent across files.

## Analysis

Set mode (`genotype` or `copy`), filtering (`--max-missing`, `--min-maf`, `--gene-feature`, Fisher), threads, and reconstruction options. PLINK genotype inputs cannot be switched to `copy` mode. The updated CLI rejects incompatible phase input instead of silently treating allele order as phase.

## Visualization

Set `--plot-min-count`, figure formats, allele colors, a consistent haplotype color palette, and LD colormap. The revised layout uses short connectors between gene structure and haplotype heatmap columns.

## Multi-region and all-sample views

Depending on the installed build, dedicated GUI controls may invoke `aggregate` (combinations, traits, optional phase link and interaction) and `heatmap` (all-sample coloring/clustering). For full parameter control or debugging, the equivalent CLI commands are documented in [[Aggregate Command]] and [[Heatmap Command]].

## Windows backend notes

The standalone packaging may carry `vendor/bcftools` and `vendor/plink2`. Bundling these executables during the build makes it possible to process compressed VCF/BCF and PLINK PGEN without asking users to compile native Python libraries on Windows. If these features are missing in the GUI, check the actual executable build version and its packaged resources.

See [[Installation]], [[Quick Start]] and [[FAQ and Troubleshooting]].
