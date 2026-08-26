When group information is available, EasyHap summarizes haplotype composition within each biological group.

Use:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --plot --outdir population_results
```

## Haplotype frequency

Output:

```text
*.HaplotypeFrequency.tsv
```

For each group and haplotype, EasyHap reports:

- `Count`
- `Frequency`

Frequency is calculated within each group.

In `hybrid` mode, population frequency is based on chromosome-copy haplotypes rather than one sample-level composite class.

## Haplotype diversity

Output:

```text
*.HaplotypeDiversity.tsv
```

EasyHap reports the number of haplotype copies, number of observed haplotypes, and unbiased haplotype diversity:

$$
H_d = \frac{n}{n-1}\left(1-\sum_i p_i^2\right)
$$

where:

- $n$ is the total number of haplotype copies in the group,
- $p_i$ is the frequency of haplotype $i$.

If $n \le 1$, haplotype diversity is undefined.

## Private haplotypes

Output:

```text
*.PrivateHaplotypes.tsv
```

A haplotype is reported as private when it occurs in only one of the supplied biological groups.

Private-haplotype detection is only meaningful when at least two groups are present. If all samples are assigned to `All`, the private-haplotype table is empty.

## Group composition plots

With `--plot`, EasyHap can create:

```text
*.GroupStackedBar.pdf
*.GroupPieChart.pdf
```

The file extension follows `--plot-format`.

Both plots use a shared haplotype color map. Customize it with:

```bash
--hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F"
```

The `n=` displayed for each group corresponds to the samples represented by the haplotype classes that remain visible after `--plot-min-count` filtering.

> **Figure placeholder:** Group stacked barplot.

> **Figure placeholder:** Group haplotype pie chart.

## Geographic haplotype distribution

If `sample_group.tsv` contains latitude and longitude in columns 3 and 4, EasyHap can aggregate samples by sampling coordinate and display the local haplotype composition on a map.

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --plot --map-style both --outdir geographic_population_results
```

Possible outputs are:

```text
*.HaplotypeMapPie.pdf
*.HaplotypeMapStackedBar.pdf
```

`--map-style auto` is the default and creates the pie map when usable coordinates exist. `--map-style pie`, `bar`, `both`, and `none` are also supported. The map follows `--plot-hap-level hap|cluster` and shares the haplotype palette with the other composition plots.

## Optional variant filtering between two groups

EasyHap can filter variants using a two-sided Fisher exact test before haplotype reconstruction.

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --fisher-groups "<GroupA>,<GroupB>" --fisher-alpha 0.05 --fisher-adjust bh --outdir fisher_results
```

At each variant, a sample is classified as REF-only or ALT-present. All non-reference alleles are treated as ALT-present for this filtering step.

When `--fisher-adjust bh` is used, Benjamini-Hochberg adjusted values determine whether variants pass the specified alpha threshold.

Output when Fisher filtering is active:

```text
*.FisherFilter.tsv
```

Fisher filtering changes the set of variants used to reconstruct haplotypes, so it should be used only when that is the intended analysis design.
