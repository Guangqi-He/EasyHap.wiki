# FAQ and Troubleshooting

## 1. Does EasyHap require a group file?

No. The minimum full-analysis input is:

- VCF/VCF.GZ/BCF
- one region source (`--region` or `--region-file`)

If `sample_group.tsv` is omitted, all VCF samples are assigned to group `All`.

## 2. Does the VCF need to be phased?

EasyHap is designed for phased haplotype data.

Phasing is especially important in `hybrid` mode because chromosome-copy sequences are reconstructed from genotype allele order across sites.

In `inbred` mode, heterozygous genotypes are converted to one consensus token according to `--hetero-policy`.

## 3. Can I analyze haploid or polyploid samples?

Yes. Ploidy is inferred from genotype fields.

Examples:

```bash
easyhap analyze --vcf demo_haploid_multiallelic.vcf --region-file regions.tsv --mode inbred --outdir haploid_results
```

```bash
easyhap analyze --vcf demo_triploid_multiallelic.vcf --region-file regions.tsv --mode hybrid --outdir triploid_results
```

## 4. My VCF has no `.tbi` or `.csi` index. Can it still run?

For text VCF/VCF.GZ inputs, `--vcf-backend auto` can use the sequential plain-text reader when no region index is available.

This is convenient for small examples but slower for large datasets.

For large VCF/BCF datasets, indexed access through `cyvcf2` or `pysam` is recommended.

## 5. Why does BCF fail when the plain backend works for VCF?

BCF is binary and cannot be parsed by the plain-text reader. Install/repair `cyvcf2` or `pysam` and use an appropriate BCF index for efficient regional access.

## 6. Why is a region missing from the batch result?

Check:

```text
EasyHap.log
```

A region is skipped when it contains fewer retained variants than `--min-variants`, including after optional Fisher filtering.

## 7. Why does my group or region file fail to parse?

`sample_group.tsv` and `regions.tsv` must use literal TAB characters.

Spaces are not accepted as field delimiters.

## 8. Why are some samples missing from group analysis?

Group-file sample IDs must exactly match VCF sample IDs. Check capitalization, whitespace, prefixes, and suffixes.

## 9. Why are trait values ignored?

Trait values are converted to numeric values. Non-numeric entries become missing for that trait.

Also check that accession IDs in `traits.tsv` match the samples in the analysis.

## 10. Why is there no trait boxplot?

Possible reasons include:

- no `traits.tsv` was supplied
- the selected trait column is absent
- all values are missing/non-numeric
- no class remains after `--plot-min-count`

## 11. Why is there no gene + haplotype figure?

`GeneHaplotype` requires an overlapping gene/transcript model from the supplied GFF3/GTF.

Check that:

- `demo.gff3` is supplied with `--gff`
- chromosome names match between VCF, region, and GFF
- the analyzed region overlaps a recognized gene or transcript feature

## 12. Why does the UTR/CDS structure look incomplete?

EasyHap recognizes gene, transcript, exon, CDS, and UTR features. When explicit UTR records are absent but exon and CDS records are present, UTR intervals can be inferred as exon sequence outside CDS.

When CDS records are absent, exon records are used as the coding-block fallback for the gene display.

## 13. Why is the LD value `NA`/missing for a variant pair?

A finite LD value requires:

- at least three samples called at both variants
- non-zero ALT-dosage variance at both variants

Monomorphic dosage vectors cannot produce a meaningful Pearson correlation.

## 14. How are multiallelic sites handled in LD?

For LD dosage, all non-reference allele indices are collapsed into ALT. The dosage is the fraction of called chromosome copies carrying any ALT allele.

The haplotype reconstruction itself retains allele-specific tokens, so this ALT collapsing is specific to the LD calculation and Fisher ALT-presence filter.

## 15. Why do the `n=` values in group plots differ from the original group size?

The displayed `n=` is based on classes retained by `--plot-min-count`. This keeps the sample count consistent with what is actually shown in the pie/stacked barplot.

## 16. How do I change haplotype colors?

Use:

```bash
--hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F"
```

This affects pie charts, stacked barplots, and trait boxplots.

## 17. How do I change LD colors?

Use a Matplotlib colormap:

```bash
--ld-cmap magma
```

## 18. How do I change REF/ALT heatmap colors?

Use:

```bash
--ref-color "#70AD47" --alt-color "#4472C4" --missing-color "#D9D9D9"
```

or:

```bash
--palette "#70AD47,#4472C4,#D9D9D9"
```

## 19. Why is `LD_r2_pairs.tsv` absent?

It was intentionally removed from the current 1.1.0 output set. EasyHap retains the square matrix:

```text
*.LD_r2_matrix.tsv
```

## 20. Why is `Haplotype_sample.fa` absent?

It was intentionally removed. Representative unique haplotypes are exported as:

```text
*.Haplotype.fa
*.Haplotype.phy
*.Haplotype.nex
```

## 21. Does EasyHap still generate an integrated report figure?

No. Integrated plot/report output was removed. Figures are generated as standalone files so they can be selected and edited independently.

## 22. I see a Matplotlib boxplot argument error.

The current code includes Matplotlib-version-aware handling for the boxplot label argument. Make sure you are running the current EasyHap 1.1.0 code rather than an earlier development copy.

## 23. The GUI will not start on Linux.

The command-line interface may still work. The GUI requires Tkinter; install the Tk package for your Python/operating-system environment.

## 24. Where should I report a bug?

Open an issue in the EasyHap GitHub repository and include:

- EasyHap version
- command used
- operating system
- relevant error message from the terminal or `EasyHap.log`
- a minimal reproducible input when possible
