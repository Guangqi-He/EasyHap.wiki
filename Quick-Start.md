# Quick Start

EasyHap analyses are generally organized into three steps: **analyze each region**, optionally **compare combinations across regions**, then optionally **plot every sample**.

## 1. Regional genotype analysis

```bash
easyhap analyze \
  --vcf cohort.vcf.gz \
  --region Chr1:100000-120000 \
  --group groups.tsv --traits traits.tsv --gff annotation.gff3 \
  --mode genotype --plot --plot-format pdf,png \
  --plot-min-count 10 --outdir results
```

`genotype` (default) accepts unphased VCFs. Use `--mode copy` only for reliably phased chromosome-copy analysis. PGEN, BED and HapMap have their own source flags.

## 2. Select a target variant subset

```bash
easyhap analyze --vcf cohort.vcf.gz \
  --region Chr1:100000-120000 \
  --variant-list target_variants.tsv \
  --max-missing 0.1 --min-maf 0.05 \
  --threads 4 --plot --outdir selected_results
```

Example `target_variants.tsv` (no header necessary):

```text
Chr1 100015
Chr1 100200
rsExample01
```

`--variant-list` is a **variant filter**, not a region-file alias. For indexed BGZF VCF/BCF, combine it with `--region`/`--region-file` for efficient regional retrieval; matching variants are then selected. See [[Analyze Command]].

## 3. PLINK 2 or HapMap

```bash
easyhap analyze --pfile cohort --region Chr1:100000-120000 --mode genotype --outdir pgen_results
easyhap analyze --bfile cohort --region Chr1:100000-120000 --mode genotype --outdir bed_results
easyhap analyze --hmp cohort.hmp.gz --region Chr1:100000-120000 --outdir hmp_results
```

## 4. Explore combinations from previously analyzed regions

```bash
easyhap aggregate --indir results \
  --regions 'Chr1:100000-120000,Chr2:230000-245000' \
  --traits traits.tsv --test-min-count 2 --candidate-min-count 5 \
  --trait-directions 'Height=higher,Disease=lower' \
  --outdir aggregate_results
```

For compatible copy-mode outputs from the **same chromosome and phase set**, you may optionally add `--phase-link`. Use `--interaction` for a two-region exploratory categorical interaction test.

## 5. Plot all accessions

```bash
easyhap heatmap --indir results \
  --region Chr1:100000-120000 --group groups.tsv \
  --plot-format pdf,png --outdir all_sample_plots
```

See [[Output Files]] and [[Example Workflows]] for interpretation and naming conventions.
