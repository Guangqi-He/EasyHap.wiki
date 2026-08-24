# Trait Association

EasyHap can compare quantitative trait distributions among haplotype or cluster classes.

Required input:

```text
traits.tsv
```

Typical command:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --plot --outdir trait_results
```

## Trait table

`traits.tsv` must be TAB-delimited with a header. The first column identifies accessions and subsequent columns contain trait values.

See [Input Files](Input-Files).

## Haplotype-wise summary

Output:

```text
*.TraitHaplotypeSummary.tsv
```

For each trait and class, EasyHap reports:

- sample size (`N`)
- class mean
- standard deviation
- overall trait mean
- absolute effect: class mean minus overall mean
- relative effect percentage

## Overall significance test

For classes with at least two valid observations, EasyHap performs a **Kruskal-Wallis test** across the eligible classes.

The result is recorded in:

```text
*.TraitAssociationTests.tsv
```

## Pairwise significance tests

For each pair of eligible classes, EasyHap performs a two-sided **Mann-Whitney U test**.

Pairwise p-values for each trait are corrected using the **Benjamini-Hochberg** procedure and stored as `padj_BH`.

The trait plot displays significant pairwise comparisons with adjusted $P < 0.05$. To avoid excessive annotations, the plotting routine displays up to eight of the most significant pairwise comparisons.

## Trait boxplot

With `--plot`, EasyHap creates one boxplot per trait:

```text
*.<trait>.TraitBoxplot.pdf
```

The plot includes:

- one colored boxplot per displayed class
- sample count (`n=`) for each class
- Kruskal-Wallis p-value in the title
- significant pairwise brackets and stars when applicable

Raw-data scatter points are **not** overlaid.

Haplotype colors are controlled by the same palette used for group pie and stacked barplots:

```bash
--hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F"
```

> **Figure placeholder:** Trait boxplot with haplotype colors and significance brackets.

## Superior-haplotype candidate table

Output:

```text
*.SuperiorHaplotypeCandidates.tsv
```

This table ranks classes by effect size and reports whether each class has a higher, lower, or neutral mean relative to the overall mean.

**Important:** this is a descriptive candidate table. A large effect does not by itself establish causality or statistical significance.

## Hybrid-mode interpretation

In `hybrid` mode, `HapGroup.tsv` uses the sample-level diplotype/multiplotype class (for example `Hap001_Hap004`) for `Hap`-level trait association. Therefore the trait test compares sample-level haplotype combinations rather than individual chromosome-copy haplotypes.

If `--plot-hap-level cluster` is used, analysis/plotting uses the corresponding sample-level cluster class.
