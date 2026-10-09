# `easyhap aggregate`

Compare **combinations of genotype/haplotype classes from two or more analyzed regions** with continuous phenotypes. `aggregate` consumes prior `analyze` results; it does not directly read a raw VCF.

## Basic usage

```bash
easyhap aggregate \
  --indir EasyHap_results \
  --regions 'Chr1:100-500,Chr2:200-600' \
  --traits traits.tsv \
  --test-min-count 2 --candidate-min-count 5 \
  --trait-directions 'Height=higher,Disease=lower' \
  --fdr-scope run \
  --outdir EasyHap_aggregate
```

`--regions` accepts two or more distinct intervals. For batches, `--region-file` specifies one **combination** per line (each line contains multiple region labels); it does not have the same three-column format as the `analyze --region-file` interval list.

## Options

| Option | Default | Explanation |
|---|---|---|
| `--indir` | `EasyHap_results` | Directory containing region-specific `*.HapGroup.tsv` and newer QC metadata |
| `--regions` / `--region-file` | — | One multi-region combination or a file of combinations |
| `--traits`, `--trait-cols` | — | Phenotype table / selected quantitative traits |
| `--min-count` | `1` | **Plotting** threshold; rare combinations can contribute to `Others` |
| `--test-min-count` | `2` | Finite phenotype observations required per category for significance testing |
| `--candidate-min-count` | `5` | Finite phenotype observations required for a candidate rank |
| `--trait-direction` | `higher` | Whether higher or lower values rank better |
| `--trait-directions` | — | Trait-specific overrides, e.g. `Height=higher,Disease=lower` |
| `--fdr-scope` | `run` | BH correction by test family across the run or separately per trait |
| `--phase-link` | off | Connect **already known** phased copies where compatible |
| `--interaction` | off | Two-region categorical OLS interaction exploration |
| `--no-plot` | off | Suppress combination trait boxplots |
| `--plot-format` | `pdf` | `pdf`, `svg`, `png` |
| `--hap-palette` | built in | Colors for combination classes |
| `--outdir` | `EasyHap_aggregate` | Output directory |

**Important:** the three class-count thresholds are intentionally different. A combination can appear in raw frequency tables yet be too rare for significance testing or descriptive candidate ranking.

## Data retention and statistics

A sample must have a usable genotype category in *every* selected region. Samples with unavailable categories or known all-missing QC are excluded and reported. Where the supplied trait file lacks a finite observation, the sample does not contribute to that trait's tests. Explicit `--traits` has priority; when omitted, the tool can use consistent numeric trait columns from `HapGroup.tsv`. Duplicate IDs, inconsistent group/trait values and ambiguous region matches are rejected.

Primary comparisons use Kruskal–Wallis and pairwise Mann–Whitney U tests. ANOVA and Welch tests are supplementary. BH-adjusted p-values are calculated within appropriate test families; `--fdr-scope run` pools the traits/batches for each family. Candidate ranking is **descriptive**, based on trait direction and effect size, not proof of genetic superiority.

## Connect known phased chromosome copies

```bash
easyhap aggregate --indir copy_results \
  --regions 'Chr1:1-150,Chr1:151-300' --phase-link --outdir linked_regions
```

`--phase-link` only connects existing copy-mode haplotypes when the relevant regions have compatible chromosome, ploidy, source identity and informative phase set. It does not phase unphased GTs or connect different chromosomes. Outputs include `Aggregate_KnownPhase.tsv` and `Aggregate_PhasedCopies.tsv` with resolved/unresolved states and reasons. Regular phenotype comparison continues to use unordered sample-level region combinations.

## Two-region interaction model

```bash
easyhap aggregate --indir results \
  --regions 'Chr1:100-500,Chr2:200-600' \
  --traits traits.tsv --interaction --test-min-count 3 \
  --outdir interactions
```

For exactly two regions, a categorical OLS model compares `y ~ A + B` against `y ~ A + B + A:B`. Valid estimation requires adequate replication, both factors with two or more levels, complete combination cells and positive residual degrees of freedom/variance; otherwise `NOT_ESTIMABLE` is reported rather than fabricating a result. The output includes F tests, adjusted p-values and difference-in-differences interaction contrasts with uncertainty.

No adjustment for kinship, population structure, environmental effects or other covariates is made. Statistical nonadditivity **does not establish biological epistasis**.

## Results

Key output tables include `Aggregate_Haplotype_Combinations.tsv`, `Aggregate_Combination_Frequency.tsv`, `Aggregate_Trait_Summary.tsv`, `Aggregate_Statistical_Tests.tsv`, `Aggregate_ExcludedSamples.tsv`, `Aggregate_SampleRetention.tsv`, `Aggregate_Manifest.json`, plus optional phase-link/interaction outputs. Batch analyses write `Aggregate_BatchIndex.tsv`.

See [[Output Files]] and [[Example Workflows]].
