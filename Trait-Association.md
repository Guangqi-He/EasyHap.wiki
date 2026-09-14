# Trait Association

EasyHap compares quantitative trait distributions among reconstructed haplotype/state classes or their sequence-similarity clusters.

Typical command:

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --traits traits.tsv \
  --mode genotype \
  --plot \
  --outdir trait_results
```

## Trait table

`traits.tsv` is TAB-delimited with a header. The first column identifies accessions; subsequent columns contain trait values. See [Input Files](Input-Files).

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
- absolute effect (class mean - overall mean)
- relative effect percentage

## Overall significance test

For classes with sufficient valid observations, EasyHap performs a **Kruskal-Wallis test** across eligible classes. Results are stored in:

```text
*.TraitAssociationTests.tsv
```

## Pairwise tests

For eligible class pairs, EasyHap performs two-sided **Mann-Whitney U tests**. Pairwise p-values for each trait are adjusted by **Benjamini-Hochberg** and stored as `padj_BH`.

The plot annotates significant adjusted comparisons (`P < 0.05`) and limits the number of displayed brackets to keep figures readable.

## Trait boxplots

With `--plot`:

```text
*.<trait>.TraitBoxplot.<format>
```

Features include:

- one colored boxplot per displayed class;
- `n=` sample count;
- Kruskal-Wallis p-value;
- significant pairwise brackets/stars;
- no raw scatter-point overlay.

Colors follow the shared haplotype palette used by group composition plots:

```bash
--hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F"
```

## Superior-haplotype candidate table

Output:

```text
*.SuperiorHaplotypeCandidates.tsv
```

This is a descriptive candidate table based on class effects relative to the overall mean. A large effect does not by itself establish statistical significance or biological causality.

## Genotype versus copy interpretation

In `genotype` mode, each sample contributes one phase-independent multilocus class.

In `copy` mode, `HapGroup.tsv` contains a sample-level diplotype/multiplotype class such as:

```text
Hap001_Hap004
```

Therefore haplotype-level trait association compares **sample-level combinations**, not individual chromosome-copy haplotypes in isolation.

With `--plot-hap-level cluster`, the corresponding sample-level cluster class is used.
