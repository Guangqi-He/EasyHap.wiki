# Trait Association

EasyHap supports two related but distinct trait workflows:

- **`analyze`:** one-region phenotype differences among reconstructed genotype/haplotype classes or clusters.
- **`aggregate`:** comparisons of multi-region class combinations; see [[Aggregate Command]].

## One-region example

```bash
easyhap analyze --vcf cohort.vcf.gz --region Chr4:4070000-4090000 \
  --traits traits.tsv --trait-cols Height,Oil \
  --plot --plot-min-count 10 --outdir trait_results
```

Trait files are TAB-separated, with a header and sample ID in column one. Missing/non-numeric trait values are not valid observations for that trait. In `copy` mode, sample-level diplotype/multiplotype classes are compared rather than treating multiple chromosome copies from one accession as independent individuals.

## Statistics

- `*.TraitHaplotypeSummary.tsv` gives class count, mean, SD and effect relative to the cohort mean.
- `*.TraitAssociationTests.tsv` records the eligible-class Kruskal–Wallis overall test and pairwise two-sided Mann–Whitney U tests, with BH adjustment (`padj_BH`) where applicable.
- `*.SuperiorHaplotypeCandidates.tsv` is a **descriptive candidate table**. Effects and ranks are not proof of significance or biological causality.
- `*.<trait>.TraitBoxplot.pdf/png/svg` shows eligible class distributions and significance annotations when `--plot` is enabled.

## Shared class eligibility in the updated analyze build

`--plot-min-count N` is not just a cosmetic plot switch: the same minimum class count is now applied to classes entering the association tests and the superior-candidate table. With `--plot-min-count 10`, singletons and classes with fewer than 10 observations do not appear as tested/superior classes. This makes figures, tests and the candidate shortlist consistent.

This threshold counts **class members**, whereas valid sample sizes for a given quantitative trait can be smaller if phenotype values are missing. Insufficient valid phenotypes can prevent a test even when the class meets the membership threshold.

The underlying `HapSummary`/`HapGroup` tables can still contain low-frequency classes, and filtering tested candidates does not alter the VCF. Report sample counts and account for multiple testing when interpreting hits.

## Difference from `aggregate`

In `aggregate`, class-size controls remain distinct: `--min-count` for plotting, `--test-min-count` for tests, `--candidate-min-count` for candidate ranking. `aggregate` can analyze several traits and combinations together using `--fdr-scope` and trait-specific `higher/lower` ranking directions.

Both workflows are exploratory and do not control for relatedness, population stratification or environment. Follow-up statistical validation is needed for causal or predictive claims.
