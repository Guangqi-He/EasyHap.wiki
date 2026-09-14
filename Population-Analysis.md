# Population Analysis

When group information is available, EasyHap summarizes reconstructed state/haplotype composition within each biological group.

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode genotype \
  --plot \
  --outdir population_results
```

## Haplotype/state frequency

Output:

```text
*.HaplotypeFrequency.tsv
```

For each group and haplotype/state, EasyHap reports `Count` and within-group `Frequency`.

Mode interpretation matters:

- in `genotype` mode, each sample contributes its one phase-independent reconstructed state;
- in `copy` mode, frequency is based on chromosome-copy haplotypes, so a diploid sample can contribute two copies and a tetraploid sample can contribute four.

## Haplotype diversity

Output:

```text
*.HaplotypeDiversity.tsv
```

EasyHap reports total haplotype copies/states, observed haplotype count, and unbiased haplotype diversity:

$$
H_d = \frac{n}{n-1}\left(1-\sum_i p_i^2\right)
$$

where $n$ is the total number of contributing haplotype copies/states and $p_i$ is the frequency of class $i$ within the group. If $n \le 1$, $H_d$ is undefined.

## Private haplotypes

Output:

```text
*.PrivateHaplotypes.tsv
```

A haplotype/state is reported as private when it occurs in only one of at least two supplied biological groups. If all samples belong to the automatically assigned group `All`, private-haplotype detection is not informative.

## Group composition plots

With `--plot`, EasyHap can create:

```text
*.GroupStackedBar.<format>
*.GroupPieChart.<format>
```

Both figures share the haplotype palette:

```bash
--hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F"
```

The displayed `n=` corresponds to samples represented by classes remaining after `--plot-min-count` filtering.

## Geographic haplotype distribution

If `sample_group.tsv` contains latitude/longitude in columns 3 and 4, EasyHap aggregates samples sharing a coordinate and overlays local class composition on a geographic map.

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --plot \
  --map-style both \
  --outdir geographic_population_results
```

Possible outputs:

```text
*.HaplotypeMapPie.<format>
*.HaplotypeMapStackedBar.<format>
```

`--map-style` accepts `auto`, `pie`, `bar`, `both`, and `none`. `auto` generates a pie map when usable coordinates exist.

## Optional two-group variant filtering

Fisher filtering occurs before reconstruction:

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --fisher-groups "<GroupA>,<GroupB>" \
  --fisher-alpha 0.05 \
  --fisher-adjust bh \
  --outdir fisher_results
```

At each variant, samples are classified as REF-only or ALT-present. All non-reference allele indices count as ALT-present for this specific filter. Because the filter changes the retained variants, it changes downstream reconstructed states/haplotypes.

## PLINK population analysis

PLINK input can be combined with the same group file and population statistics in genotype mode:

```bash
easyhap analyze \
  --bfile cohort \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode genotype \
  --plot \
  --outdir plink_population_results
```
