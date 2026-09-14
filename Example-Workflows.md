# Example Workflows

These workflows use filenames consistent with the EasyHap demonstration/reviewer-validation examples. Replace them with your own paths as needed.

## Workflow 1: inspect VCF tokenization

```bash
easyhap prepare \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --outdir 01_prepared
```

Inspect:

```text
*.ProcessedVariants.tsv
*.SampleGenotypeTokens.tsv
```

v1.3 processed tables include structural metadata such as `SVTYPE`, `END`, `SVLEN`, and `DeletionAlleleIndices`.

## Workflow 2: unphased diploid genotype analysis

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode genotype \
  --hetero-policy slash \
  --plot \
  --plot-format pdf,png \
  --outdir 02_diploid_genotype
```

Use this workflow for phase-independent analysis. `0/1` and `1/0` are the same state.

Alternative heterozygous policies:

```text
--hetero-policy iupac
--hetero-policy missing
```

## Workflow 3: haploid genotype analysis

```bash
easyhap analyze \
  --vcf demo_haploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode genotype \
  --plot \
  --outdir 03_haploid
```

## Workflow 4: phased chromosome-copy analysis

```bash
easyhap analyze \
  --vcf demo_triploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode copy \
  --plot \
  --outdir 04_copy_resolved
```

Use this only when heterozygous allele order is phased. Unphased heterozygous GTs are rejected.

## Workflow 5: PLINK BED/BIM/FAM

```bash
easyhap analyze \
  --bfile plink_toy \
  --region Chr1:1-5000 \
  --mode genotype \
  --plot \
  --outdir 05_plink
```

PLINK input uses the BIM coordinate index and direct SNP-major BED seeks for regional access. Batch analyses reuse the reader/index across regions.

## Workflow 6: complete trait + gene + LD workflow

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
  --outdir 06_complete
```

Expected components can include:

- unique reconstructed states/haplotypes and clusters;
- group frequency/diversity/private haplotypes;
- trait summaries/tests;
- dosage-based LD matrix;
- sequence exports;
- haplotype/state heatmap;
- gene structure + heatmap;
- group pie/stacked-bar figures;
- trait boxplots;
- gene/region + LD heatmap;
- geographic maps when coordinates are available;
- minimum-spanning network;
- `VariantOverlap.tsv`;
- `EasyHap.performance.tsv`.

## Workflow 7: structural deletion / `ABS`

Use a validation VCF containing a deletion/PAV and downstream markers:

```bash
easyhap analyze \
  --vcf large_deletion.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --gff demo.gff3 \
  --mode genotype \
  --plot \
  --absence-color "#FFFFFF" \
  --outdir 07_large_deletion
```

Inspect:

```text
*.ProcessedVariants.tsv
*.VariantOverlap.tsv
*.HapSummary.tsv
*.HaplotypeHeatmap.pdf
```

`N` means ordinary missing data; `ABS` means structural/genomic absence.

## Workflow 8: multiallelic/overlapping variants

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --mode genotype \
  --outdir 08_multiallelic
```

Distinct ALT indels/SVs remain distinct even when they have equal length. Overlapping relationships are reported in `*.VariantOverlap.tsv`.

## Workflow 9: autotetraploid copy-resolved analysis

For a phased autotetraploid validation set:

```bash
easyhap analyze \
  --vcf autotetraploid.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode copy \
  --plot \
  --outdir 09_autotetraploid_copy
```

If the file contains unphased heterozygous tetraploid GTs, use genotype mode instead or phase the data first.

## Workflow 10: publication palette customization

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --traits traits.tsv \
  --gff demo.gff3 \
  --plot \
  --plot-format pdf,svg \
  --hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F,#EDC948" \
  --ld-cmap magma \
  --outdir 10_custom_palette
```

## Workflow 11: cluster-level plots

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --traits traits.tsv \
  --gff demo.gff3 \
  --plot \
  --plot-hap-level cluster \
  --plot-min-count 2 \
  --outdir 11_clusters
```

## Workflow 12: batch analysis

```bash
easyhap analyze \
  --vcf test.vcf \
  --region-file regions.tsv \
  --plot \
  --outdir 12_batch
```

Check:

```text
12_batch/EasyHap.log
12_batch/EasyHap.performance.tsv
```

## Workflow 13: two-group Fisher filtering

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --fisher-groups "<GroupA>,<GroupB>" \
  --fisher-alpha 0.05 \
  --fisher-adjust bh \
  --plot \
  --outdir 13_fisher
```

Filtering occurs before reconstruction.

## Workflow 14: geographic distribution

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode genotype \
  --plot \
  --map-style both \
  --outdir 14_geographic
```

## Workflow 15: gene-feature analysis

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region ChrDemo:900-2900 \
  --group sample_group.tsv \
  --gff demo.gff3 \
  --gene-feature exon \
  --mode genotype \
  --plot \
  --outdir 15_exon_only
```

Inspect `*.GeneFeatureFilter.tsv` to see how many variants were retained.

## Workflow 16: external phasing then copy mode

Example with Beagle:

```bash
java -Xmx32g -jar beagle.27Feb25.75f.jar \
  gt=input.vcf.gz \
  out=input_beagle_phased \
  nthreads=16

easyhap analyze \
  --vcf input_beagle_phased.vcf.gz \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode copy \
  --plot \
  --outdir 16_beagle_copy
```

Always verify that the chosen phasing method is appropriate for your organism, ploidy, marker types, and study design.
