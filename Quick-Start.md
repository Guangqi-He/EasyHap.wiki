# Quick Start

This page provides a small set of commands that cover the most common EasyHap use cases.

## 1. Minimal regional analysis

Only a VCF/BCF file and a region source are required.

```bash
easyhap analyze --vcf test.vcf --region-file regions.tsv --outdir minimal_results
```

If no group file is supplied, all samples are assigned to a single group named `All`.

## 2. Diploid inbred/selfing analysis

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode inbred --plot --plot-format pdf --outdir diploid_inbred_results
```

In `inbred` mode, EasyHap creates one consensus haplotype sequence per sample. Heterozygous sites are represented according to `--hetero-policy`.

## 3. Haploid analysis

```bash
easyhap analyze --vcf demo_haploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode inbred --plot --outdir haploid_results
```

For haploid genotypes, `inbred` mode naturally produces one haplotype sequence per sample.

## 4. Polyploid chromosome-copy analysis

For phased polyploid data, use `hybrid` mode to retain chromosome-copy haplotypes:

```bash
easyhap analyze --vcf demo_triploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode hybrid --plot --outdir triploid_results
```

The genotype allele order must be meaningful across sites when chromosome-copy haplotypes are reconstructed.

## 5. Trait association and gene structure visualization

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --gff demo.gff3 --plot --plot-format pdf,svg --outdir trait_results
```

This workflow can produce trait summaries, association tests, trait boxplots, gene-haplotype plots, LD results, group composition plots, and sequence exports.

## 6. Custom haplotype and LD colors

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --gff demo.gff3 --plot --hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F" --ld-cmap magma --outdir custom_color_results
```

- `--hap-palette` controls haplotype colors in pie charts, stacked barplots, and trait boxplots.
- `--ld-cmap` controls the LD heatmap colormap.
- REF/ALT/missing colors in the allele heatmap are controlled separately.

## 7. Preprocess allele tokens only

```bash
easyhap prepare --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --outdir prepared_tables
```

This writes compact allele-token and sample-genotype tables without running the full haplotype workflow.

## What to read next

- [Input Files](Input-Files)
- [Inbred and Hybrid Modes](Inbred-and-Hybrid-Modes)
- [Output Files](Output-Files)
- [Example Workflows](Example-Workflows)
