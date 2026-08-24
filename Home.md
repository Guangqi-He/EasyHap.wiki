# EasyHap documentation

**EasyHap** is a ploidy-aware toolkit for regional haplotype analysis from phased VCF/BCF data. It supports haploid, diploid, and polyploid datasets and provides dedicated analysis modes for inbred/selfing and hybrid/outcrossing materials.

EasyHap integrates haplotype reconstruction, haplotype clustering, population statistics, trait association, LD analysis, sequence export, and publication-ready visualization.

Current documentation: **EasyHap 1.1.0**

> **Figure placeholder:** EasyHap workflow overview or graphical abstract. Add the figure here later.

## Documentation index

### Getting started

- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Input Files](Input-Files)
- [GUI Guide](GUI-Guide)

### Command reference

- [Analyze Command](Analyze-Command)
- [Prepare Command](Prepare-Command)

### Analysis concepts

- [Inbred and Hybrid Modes](Inbred-and-Hybrid-Modes)
- [Haplotype Analysis](Haplotype-Analysis)
- [Population Analysis](Population-Analysis)
- [Trait Association](Trait-Association)
- [LD Analysis](LD-Analysis)

### Results and visualization

- [Visualization](Visualization)
- [Output Files](Output-Files)
- [Example Workflows](Example-Workflows)

### Help

- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)

## Minimal example

```bash
easyhap analyze --vcf test.vcf --region-file regions.tsv --outdir EasyHap_results
```

To add group statistics and publication figures:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --gff demo.gff3 --plot --plot-format pdf --outdir demo_results
```

## Main capabilities

- Haploid, diploid, and polyploid genotype support
- Inbred/selfing and hybrid/outcrossing workflows
- SNP, indel, multiallelic, and symbolic PAV/SV allele handling
- Haplotype reconstruction and sequence-distance clustering
- Group-wise haplotype frequency and haplotype diversity
- Private-haplotype identification across biological groups
- Trait association with Kruskal-Wallis and pairwise Mann-Whitney U tests
- Benjamini-Hochberg correction for pairwise trait tests
- Pairwise dosage-based LD (`r²`)
- Gene structure + haplotype and gene structure + LD plots
- Pie charts, stacked barplots, colored boxplots, and allele heatmaps
- Custom haplotype palettes and LD colormaps
- FASTA, PHYLIP, and NEXUS export
- CLI and graphical interfaces

## Example files used in this Wiki

The commands in this documentation use the following example files:

```text
test.vcf
demo_haploid_multiallelic.vcf
demo_diploid_multiallelic.vcf
demo_triploid_multiallelic.vcf
sample_group.tsv
regions.tsv
traits.tsv
demo.gff3
```

Repository: [Guangqi-He/EasyHap](https://github.com/Guangqi-He/EasyHap)
