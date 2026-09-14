# EasyHap Wiki

Current documentation: **EasyHap 1.3.0**

EasyHap is a cross-platform toolkit for regional haplotype/genotype analysis and visualization using **VCF/VCF.GZ/BCF** or **PLINK 1 BED/BIM/FAM** genotype data. Version 1.3 separates phase-independent multilocus genotype analysis from copy-resolved haplotype reconstruction and adds explicit handling of structural genomic absence.

## What's new in v1.3

- **`genotype` mode is now the default** and accepts phased or unphased VCF/BCF. Genotypes such as `0/1` and `1/0` are treated as the same phase-independent state.
- **`copy` mode** reconstructs one haplotype per chromosome copy and rejects unphased heterozygous GTs. Legacy aliases remain supported: `inbred = genotype`, `hybrid = copy`.
- **PLINK 1 BED/BIM/FAM input** is supported through `--bfile` in phase-independent genotype mode, in both the CLI and GUI.
- **Structural absence (`ABS`)** is distinguished from ordinary missing genotype (`N`). Spanning-deletion `*` and deletion-supported downstream absence can therefore be represented biologically rather than treated as missing data.
- **Multiallelic indel/SV identity is preserved**, including ALT alleles with the same length but different sequences.
- **Overlapping variants are explicitly reported** in `*.VariantOverlap.tsv`.
- **Run-level performance is recorded** in `EasyHap.performance.tsv`, including wall-clock runtime and peak RAM.
- The **Windows standalone executable** can be used without a separate Python installation and the GUI can select either VCF/BCF or PLINK input.
- Reviewer-validation examples now cover unphased diploid data, phased copy-resolved data, polyploid genotypes, multiallelic/overlapping variants, structural deletions, PLINK input, and phasing preparation examples.

Features introduced in earlier releases remain available, including geographic haplotype maps, minimum-spanning haplotype networks, gene-feature filtering, population diversity/private haplotypes, trait association, LD analysis, and publication-ready figures.

## Getting started

- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Input Files](Input-Files)
- [GUI Guide](GUI-Guide)

## Command reference

- [Analyze Command](Analyze-Command)
- [Prepare Command](Prepare-Command)

## Analysis concepts

- [Genotype and Copy Modes](Inbred-and-Hybrid-Modes)
- [Haplotype Analysis](Haplotype-Analysis)
- [Population Analysis](Population-Analysis)
- [Trait Association](Trait-Association)
- [LD Analysis](LD-Analysis)

## Results and visualization

- [Visualization](Visualization)
- [Output Files](Output-Files)
- [Example Workflows](Example-Workflows)

## Help

- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
