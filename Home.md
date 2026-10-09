# EasyHap Wiki

**Documentation for EasyHap 1.5.0 source and October 2026 development updates.** The current public GitHub repository/Wiki previously documented v1.3. Features introduced after that release require the matching updated source or standalone executable; documentation alone does not upgrade the software.

EasyHap provides ploidy-aware regional haplotype/genotype reconstruction, population statistics, phenotype association, LD analysis, and publication-ready visualization. The latest workflows also enable exploratory comparison of **two or more regions** and an **all-sample haplotype heatmap**.

## What's new

- **Input:** VCF/VCF.GZ/BCF (`--vcf`), PLINK BED/BIM/FAM (`--bfile`), PLINK 2 PGEN/PVAR/PSAM (`--pfile`), and HapMap (`--hmp`).
- **Targeted analysis:** `--variant-list`, per-site `--max-missing` and `--min-maf`, enhanced `--fisher-test`, and `--threads` for batch regions.
- **Robust reader behavior:** indexed compressed VCF/BCF regional retrieval and a Windows distribution strategy with bundled `bcftools`/`plink2`. PLINK copy-resolution remains unsupported.
- **`easyhap aggregate`:** multi-region genotype combinations, trait comparisons, FDR adjustment, descriptive candidate ranking, optional known-phase connections and two-region exploratory interactions.
- **`easyhap heatmap`:** all-sample allele-state heatmap with sample-group annotation and optional within-group clustering.
- **Simplified `analyze` output:** `.SampleGenotypeTokens.tsv` is the retained effective genotype-token table; `--plot-min-count` also limits classes entering `.TraitAssociationTests.tsv` and `.SuperiorHaplotypeCandidates.tsv` in the updated build.
- **Visualization:** improved color consistency and compact gene-structure-to-haplotype connector spacing.

## Getting started

- [[Installation]] · [[Quick Start]] · [[Input Files]] · [[GUI Guide]]

## Commands

- [[Analyze Command]] — regional genotype/haplotype analysis.
- [[Aggregate Command]] — exploratory multi-region phenotype analysis.
- [[Heatmap Command]] — all-sample allele-state heatmaps.
- [[Prepare Command]] — legacy preparation helper.

## Analysis and interpretation

- [[Genotype and Copy Modes]] · [[Haplotype Analysis]] · [[Population Analysis]]
- [[Trait Association]] · [[LD Analysis]]

## Results and help

- [[Visualization]] · [[Output Files]] · [[Example Workflows]] · [[FAQ and Troubleshooting]]

> The association and interaction tests described here are exploratory. EasyHap `aggregate` does not account for kinship, population structure, or environmental covariates. Candidate rankings and statistical nonadditivity are not causal claims.

**Project:** [GitHub repository](https://github.com/Guangqi-He/EasyHap) · [Paper](https://doi.org/10.1016/j.cropd.2026.100167) · GPL-3.0-or-later.
