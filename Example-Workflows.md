# Example Workflows

All examples on this page use only the demonstration filenames defined for the EasyHap documentation.

## Workflow 1: inspect allele tokenization

Use `prepare` before a full analysis when you want to inspect multiallelic/indel representation.

```bash
easyhap prepare --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --outdir 01_prepared
```

Inspect:

```text
*.ProcessedVariants.tsv
*.SampleGenotypeTokens.tsv
```

## Workflow 2: basic haploid analysis

```bash
easyhap analyze --vcf demo_haploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode inbred --plot --plot-format pdf --outdir 02_haploid
```

Main outputs include unique haplotypes, population frequencies, diversity statistics, group composition plots, LD results, and sequence exports.

## Workflow 3: diploid inbred/selfing analysis

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode inbred --hetero-policy slash --plot --plot-format pdf,svg --outdir 03_diploid_inbred
```

Alternative heterozygous-site policies:

```text
--hetero-policy iupac
--hetero-policy missing
```

## Workflow 4: phased triploid chromosome-copy analysis

```bash
easyhap analyze --vcf demo_triploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode hybrid --plot --plot-format pdf --outdir 04_triploid_hybrid
```

Use this workflow when phased genotype allele order can be interpreted as chromosome-copy haplotypes.

## Workflow 5: complete trait + gene + LD workflow

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --gff demo.gff3 --mode inbred --plot --plot-format pdf,svg --outdir 05_complete
```

Expected analysis components:

- regional haplotypes and clusters
- group frequency and diversity
- private haplotypes
- trait summaries and tests
- dosage-based LD matrix
- haplotype sequence exports
- haplotype heatmap
- gene structure + haplotype heatmap
- pie and stacked-bar plots
- trait boxplots
- gene/region + LD heatmap

> **Figure placeholder:** Example collection of standalone EasyHap figures from the complete workflow.

## Workflow 6: publication palette customization

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --gff demo.gff3 --plot --plot-format pdf,svg --hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F,#EDC948" --ld-cmap magma --outdir 06_custom_palette
```

The haplotype palette is applied consistently to group composition and trait boxplots.

## Workflow 7: use cluster-level plots

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --gff demo.gff3 --plot --plot-hap-level cluster --plot-min-count 2 --outdir 07_clusters
```

This is useful when many closely related haplotypes would otherwise make figures difficult to read.

## Workflow 8: batch run with a simple VCF

```bash
easyhap analyze --vcf test.vcf --region-file regions.tsv --plot --outdir 08_batch_test
```

Regions with too few variants are skipped and recorded in:

```text
08_batch_test/EasyHap.log
```

## Workflow 9: optional two-group variant filtering

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --fisher-groups "<GroupA>,<GroupB>" --fisher-alpha 0.05 --fisher-adjust bh --plot --outdir 09_fisher_filtered
```

Replace `<GroupA>` and `<GroupB>` with group labels present in `sample_group.tsv`.

Remember that this filter is applied before haplotype reconstruction and therefore changes the haplotypes being analyzed.
