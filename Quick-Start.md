# Quick Start

These examples cover the most common EasyHap 1.3 workflows.

## 1. Minimal VCF analysis — phasing not required

Only a genotype source and region source are required. `genotype` is the default mode.

```bash
easyhap analyze \
  --vcf test.vcf \
  --region-file regions.tsv \
  --outdir minimal_results
```

If no group file is supplied, all samples are assigned to `All`.

## 2. Unphased diploid / inbred / selfing population

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode genotype \
  --hetero-policy slash \
  --plot \
  --plot-format pdf,png \
  --outdir diploid_genotype_results
```

`0/1` and `1/0` are treated as the same phase-independent state.

## 3. Haploid analysis

```bash
easyhap analyze \
  --vcf demo_haploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode genotype \
  --plot \
  --outdir haploid_results
```

## 4. Phased chromosome-copy analysis

Use `copy` only when heterozygous genotypes are phased:

```bash
easyhap analyze \
  --vcf demo_triploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode copy \
  --plot \
  --outdir triploid_copy_results
```

Unphased heterozygous GTs cause copy mode to stop with an explanatory error.

## 5. PLINK BED/BIM/FAM

```bash
easyhap analyze \
  --bfile plink_toy \
  --region Chr1:1-5000 \
  --mode genotype \
  --plot \
  --outdir plink_results
```

PLINK input is unphased and therefore cannot be used with `--mode copy`.

## 6. Trait association + gene structure + LD

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --traits traits.tsv \
  --gff demo.gff3 \
  --mode genotype \
  --plot \
  --plot-format pdf,svg,png \
  --outdir complete_results
```

## 7. Restrict analysis to a gene feature

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region ChrDemo:900-2900 \
  --group sample_group.tsv \
  --gff demo.gff3 \
  --gene-feature exon \
  --plot \
  --outdir exon_results
```

Supported values are `all`, `exon`, `intron`, `cds`, and `utr`.

## 8. Geographic haplotypes and network

If the group table contains coordinates:

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --plot \
  --map-style both \
  --outdir geographic_results
```

A minimum-spanning haplotype network is also generated with `--plot` unless `--no-network` is supplied.

## 9. Structural absence colors

By default, heatmap states use:

```text
REF       #70AD47
ALT       #4472C4
Missing   #D9D9D9
ABS       #FFFFFF
```

Customize them with:

```bash
--ref-color "#70AD47" \
--alt-color "#4472C4" \
--missing-color "#D9D9D9" \
--absence-color "#FFFFFF"
```

## 10. Inspect VCF tokenization

```bash
easyhap prepare \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --outdir prepared_tables
```

## 11. Check performance after a run

Every `easyhap analyze` run writes:

```text
EasyHap.log
EasyHap.performance.tsv
```

The performance table includes `Runtime_s` and `Peak_RAM_GB` together with OS/backend/run-status metadata.

## What to read next

- [Input Files](Input-Files)
- [Genotype and Copy Modes](Inbred-and-Hybrid-Modes)
- [Analyze Command](Analyze-Command)
- [Example Workflows](Example-Workflows)
