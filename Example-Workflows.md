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
- geographic haplotype map when `sample_group.tsv` contains coordinates
- minimum-spanning haplotype network and network edge table

> **Figure placeholder:** Example collection of standalone EasyHap figures from the complete workflow.

## Workflow 6: publication palette customization

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --gff demo.gff3 --plot --plot-format pdf,svg --hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F,#EDC948" --ld-cmap magma --outdir 06_custom_palette
```

The haplotype palette is applied consistently to group composition plots, geographic haplotype maps, and trait boxplots.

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

## Workflow 10: geographic haplotype distribution

The demonstration `sample_group.tsv` includes latitude, longitude, and location information, so the geographic plotting workflow can be reproduced directly.

Generate both map styles:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode inbred --plot --map-style both --outdir 10_geographic_haplotypes
```

Main geographic outputs:

```text
*.HaplotypeMapPie.pdf
*.HaplotypeMapStackedBar.pdf
```

With the default `--map-style auto`, EasyHap generates the pie-map output when valid coordinates are available.

## Workflow 11: haplotype network

A minimum-spanning haplotype network is generated automatically with `--plot`:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode inbred --plot --outdir 11_haplotype_network
```

Inspect:

```text
*.HaplotypeNetwork.pdf
*.HaplotypeNetworkEdges.tsv
```

Use `--no-network` when the network output is not required.

## Workflow 12: analyze only variants in a selected gene feature

Analyze exon variants only:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region ChrDemo:900-2900 --group sample_group.tsv --gff demo.gff3 --gene-feature exon --mode inbred --plot --outdir 12_exon_only
```

Other supported values are:

```text
intron
cds
utr
```

Inspect the filtering summary:

```text
ChrDemo_900_2900.GeneFeatureFilter.tsv
```

Because feature filtering occurs before haplotype reconstruction, changing `--gene-feature` can change haplotypes, population statistics, LD, trait associations, and plots for the same genomic region.

