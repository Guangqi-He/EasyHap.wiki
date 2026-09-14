# FAQ and Troubleshooting

## 1. What is the minimum input for `easyhap analyze`?

Exactly one genotype source and one region source:

```text
--vcf file.vcf.gz   OR   --bfile cohort
--region Chr1:1-10000   OR   --region-file regions.tsv
```

A group file is optional; without it, all samples are assigned to `All`.

## 2. Does EasyHap 1.3 require a phased VCF?

No. The default `--mode genotype` accepts phased or unphased VCF/BCF and is phase-independent. `0/1` and `1/0` are the same state.

Phasing is required when you explicitly use `--mode copy` and heterozygous genotypes are present.

## 3. Why does copy mode reject my VCF?

Copy mode reconstructs chromosome-copy haplotypes. An unphased heterozygous genotype such as `0/1`, `1/2`, or `0/1/1/2` does not identify which allele belongs to which copy across sites, so EasyHap stops instead of guessing.

Use:

```text
--mode genotype
```

or phase the VCF externally before using copy mode.

## 4. What happened to `inbred` and `hybrid` modes?

They remain accepted as compatibility aliases:

```text
inbred = genotype
hybrid = copy
```

For new analyses and documentation, use `genotype` and `copy` because these names describe the computational semantics more precisely.

## 5. Can I analyze haploid or polyploid samples?

Yes. Ploidy is inferred from GT allele count.

Phase-independent example:

```bash
easyhap analyze --vcf demo_haploid_multiallelic.vcf --region-file regions.tsv --mode genotype
```

Copy-resolved polyploid example:

```bash
easyhap analyze --vcf demo_triploid_multiallelic.vcf --region-file regions.tsv --mode copy
```

The latter requires phased heterozygous genotypes.

## 6. Can I use PLINK BED/BIM/FAM directly?

Yes, in v1.3:

```bash
easyhap analyze --bfile cohort --region 1:100000-200000 --mode genotype
```

All three files (`cohort.bed`, `.bim`, `.fam`) must exist. You may also provide `cohort.bed`, `cohort.bim`, or `cohort.fam` to `--bfile`; EasyHap derives the common prefix.

PLINK input cannot be used with copy mode because BED does not encode haplotype phase.

## 7. Why does PLINK BED fail immediately?

Check that:

- `.bed`, `.bim`, and `.fam` all exist;
- they share the same prefix;
- BED uses SNP-major binary format;
- chromosome labels in BIM match the requested region;
- `--mode genotype` is used.

## 8. What is the difference between `N` and `ABS`?

```text
N    ordinary missing/no-call GT
ABS  structural/genomic absence
```

A spanning-deletion `*` is represented as `ABS`. EasyHap can also mask downstream markers inside a supported deletion interval as `ABS` when genotype evidence supports the deletion.

## 9. Why isn't an unphased heterozygous deletion assigned to one chromosome copy?

Because that would invent phase. EasyHap only assigns a heterozygous deletion to a specific copy when phase is actually known. In genotype mode, downstream structural masking is deliberately conservative.

## 10. Why is `VariantOverlap.tsv` present?

v1.3 explicitly reports same-start, nested/overlapping, and deletion-contained variant relationships instead of silently collapsing them. This is especially useful for mixed SNP/indel/SV/PAV regions.

## 11. My VCF has no `.tbi`/`.csi`. Can it run?

For text VCF/VCF.GZ, `--vcf-backend auto` can use the sequential `plain` reader. This is useful for small examples but slower for large files.

For large data, use indexed access with `cyvcf2` or `pysam`.

## 12. Why does BCF fail with `plain`?

BCF is binary and cannot be parsed by the plain-text backend. Use `auto`, `cyvcf2`, or `pysam` with an appropriate BCF index.

## 13. Is `bcftools` a selectable `--vcf-backend` in the public v1.3 CLI?

No. The public v1.3 command-line choices are:

```text
auto
cyvcf2
pysam
plain
```

Use `easyhap analyze --help` from the exact build you are running as the authoritative list if you are testing a later development build.

## 14. Why is a region missing from batch results?

Check:

```text
EasyHap.log
```

A region can be skipped when fewer than `--min-variants` variants remain, including after gene-feature or Fisher filtering.

## 15. Why does my group/region file fail to parse?

Use literal TAB delimiters. Also confirm that chromosome labels and sample IDs exactly match the genotype input.

## 16. Why are samples missing from group analysis?

Group-file sample IDs must match VCF sample IDs or PLINK-derived sample IDs. Check case, whitespace, prefixes, and duplicate IID handling.

## 17. Why are trait values ignored?

Trait values are converted to numeric values. Non-numeric entries become missing for that trait. Also verify that accession IDs match the analyzed samples.

## 18. Why is there no trait boxplot?

Possible reasons:

- no trait table was supplied;
- the selected trait column does not exist;
- all values are missing/non-numeric;
- no displayed class remains after `--plot-min-count`.

## 19. Why is there no gene + haplotype figure?

Check that:

- `--gff` was supplied;
- chromosome names match among genotype input, regions, and annotation;
- the region overlaps a recognized gene/transcript model.

## 20. Why does UTR/CDS structure look incomplete?

EasyHap uses gene/transcript/exon/CDS/UTR records. When explicit UTR features are absent but exon/CDS records exist, UTR-like intervals may be inferred from exon sequence outside CDS. If CDS is absent, exon structure can be used as a coding-block fallback for display.

## 21. Why is an LD value `NA`/missing?

A finite dosage correlation requires enough jointly called samples and non-zero dosage variance at both variants. Monomorphic dosage vectors cannot produce meaningful Pearson correlation.

## 22. How are multiallelic sites handled in LD?

All non-reference allele indices are collapsed into ALT for LD dosage. This simplification applies to LD (and Fisher ALT-presence filtering) only; reconstruction retains allele-specific states.

## 23. How do I change `ABS` color in the heatmap?

Use:

```bash
--absence-color "#FFFFFF"
```

REF/ALT/missing colors are controlled independently with `--ref-color`, `--alt-color`, and `--missing-color`.

## 24. Why do displayed `n=` values differ from the original group size?

`--plot-min-count` can hide low-count classes. Figure `n=` values correspond to classes actually retained for display.

## 25. Why is `LD_r2_pairs.tsv` absent?

EasyHap writes the square matrix:

```text
*.LD_r2_matrix.tsv
```

A separate pairwise long-format file is not part of the v1.3 output set.

## 26. Why is `Haplotype_sample.fa` absent?

Unique sequences are exported as:

```text
*.Haplotype.fa
*.Haplotype.phy
*.Haplotype.nex
```

Sample assignments are available in `HapGroup.tsv`/`HapSummary.tsv`.

## 27. Where are runtime and peak-memory results?

Every `analyze` run writes/appends:

```text
EasyHap.performance.tsv
```

and prints `Runtime_s` and `Peak_RAM_GB` at the end of the run. The same performance information is also logged in `EasyHap.log`.

## 28. What does `Peak_RAM_GB` measure?

It is the maximum resident memory/working-set observed for the EasyHap process tree during the measured analysis window. `Runtime_s` is wall-clock time inside the analysis call, excluding time spent filling in GUI parameters before the run starts.

## 29. The GUI will not start on Linux.

The CLI can still work. The Python GUI requires Tkinter; install the appropriate Tk package for your Python/operating-system environment.

## 30. I see a Matplotlib boxplot compatibility error.

Confirm that you are running EasyHap 1.3.0 rather than an older development copy and that the installed Matplotlib version satisfies the package requirements.

## 31. Where should I report a bug?

Open an issue in the EasyHap GitHub repository and include:

- EasyHap version;
- exact command or GUI settings;
- operating system;
- `EasyHap.log` and relevant terminal error;
- the relevant row from `EasyHap.performance.tsv` when performance is involved;
- a minimal reproducible input when possible.
