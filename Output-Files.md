Output filenames are prefixed by the analyzed region, for example:

```text
Chr01_100000_120000.HapSummary.tsv
```

Exact files depend on the supplied inputs and enabled analyses.

## Log file

### `EasyHap.log`

Batch-level processing log containing completed, skipped, and failed regions.

Regions with fewer retained variants than `--min-variants` are skipped and recorded here.

---

## Core haplotype outputs

### `*.HapSummary.tsv`

Summarizes unique haplotypes.

Main fields include:

- `Hap`
- `ClusterID`
- one column per variant position
- `Accession`
- `Number`

The first auxiliary rows describe chromosome and position information.

`Number` is the number of accessions carrying the unique haplotype.

### `*.HapGroup.tsv`

One row per sample, combining:

- sample-level haplotype class (`Hap`)
- cluster class (`ClusterID`)
- `Accession`
- `Type` / group
- trait columns when `traits.tsv` is supplied

In hybrid mode, `Hap` is a sample-level diplotype/multiplotype string built from chromosome-copy haplotypes.

---

## Processed variant tables

Written unless `--no-processed` is used.

### `*.ProcessedVariants.tsv`

Columns:

```text
CHROM
POS
ID
REF
ALT
AlleleTokens
```

### `*.SampleGenotypeTokens.tsv`

Contains variant identifiers followed by tokenized genotypes for every analyzed sample.

---

## Haplotype sequence exports

### `*.Haplotype.fa`

FASTA representation of unique haplotypes using single-character encoded states.

### `*.Haplotype.phy`

PHYLIP representation of unique haplotypes.

### `*.Haplotype.nex`

NEXUS representation of unique haplotypes.

### `*.AlleleStateMap.tsv`

Maps the original allele token at each position to the single-character state used in sequence export.

EasyHap 1.1.0 does **not** output `Haplotype_sample.fa`.

---

## Population statistics

### `*.HaplotypeFrequency.tsv`

Columns:

```text
Group
Haplotype
Count
Frequency
```

### `*.HaplotypeDiversity.tsv`

Columns:

```text
Group
N_haplotype_copies
N_haplotypes
Haplotype_diversity_Hd
```

### `*.PrivateHaplotypes.tsv`

Columns:

```text
Group
Haplotype
Count
Frequency
```

Private haplotypes are only reported when a haplotype occurs in one of at least two biological groups.

---

## Fisher filtering output

### `*.FisherFilter.tsv`

Generated only when Fisher filtering is enabled.

Contains variant coordinates, group-specific ALT/REF sample counts, raw p-values, adjusted p-values, and whether the variant was retained.

---

## Gene-feature filtering output

### `*.GeneFeatureFilter.tsv`

Generated when `--gene-feature` is set to `exon`, `intron`, `cds`, or `utr` and the region proceeds past the minimum-variant check.

Columns:

```text
Region
GeneFeature
OriginalVariants
FeatureRetainedVariants
FinalRetainedVariants
Intervals
```

`OriginalVariants` is the number of variants initially read from the requested region. `FeatureRetainedVariants` is the number remaining after gene-feature filtering. `FinalRetainedVariants` is the number remaining after subsequent pre-haplotype filtering, including optional Fisher filtering.

`Intervals` lists the genomic intervals used for the selected feature.

## Trait outputs

Generated when usable trait data are supplied.

### `*.TraitHaplotypeSummary.tsv`

Haplotype/class-level descriptive statistics for each trait.

Key fields:

```text
Trait
Class
N
Mean
SD
Overall_mean
Effect
Relative_effect_percent
```

### `*.TraitAssociationTests.tsv`

Contains overall Kruskal-Wallis tests and pairwise Mann-Whitney U tests.

Key fields include:

```text
Trait
Comparison
Class1
Class2
Test
pvalue
padj_BH
```

### `*.SuperiorHaplotypeCandidates.tsv`

Descriptive ranking of classes by effect relative to the overall trait mean.

This table is not a causal inference result.

---

## LD output

### `*.LD_r2_matrix.tsv`

Square dosage-based pairwise $r^2$ matrix.

EasyHap 1.1.0 does **not** output `LD_r2_pairs.tsv`.

---

## Haplotype network topology

### `*.HaplotypeNetworkEdges.tsv`

Generated with the haplotype network when `--plot` is enabled unless `--no-network` is used.

Columns:

```text
Haplotype1
Haplotype2
MutationalDistance
```

Each row represents one edge in the minimum-spanning haplotype network. `MutationalDistance` is the number of differing variant states between the two connected haplotypes.

## Plot outputs

Generated with `--plot`.

The extension follows `--plot-format`.

### Haplotype plot

```text
*.HaplotypeHeatmap.pdf
```

or, with cluster plotting:

```text
*.ClusterHaplotypeHeatmap.pdf
```

### Gene + haplotype plot

```text
*.GeneHaplotype.pdf
```

or:

```text
*.GeneClusterHaplotype.pdf
```

This plot requires a compatible overlapping gene model from the GFF3/GTF input.

### Group plots

```text
*.GroupStackedBar.pdf
*.GroupPieChart.pdf
```

### Geographic haplotype maps

Generated when usable latitude/longitude values are present in `sample_group.tsv` and geographic plotting is not disabled. Depending on `--map-style`:

```text
*.HaplotypeMapPie.pdf
*.HaplotypeMapStackedBar.pdf
```

### Haplotype network plot

```text
*.HaplotypeNetwork.pdf
```

The network plot is generated by default with `--plot` and can be disabled with `--no-network`.

### Trait plots

```text
*.<trait>.TraitBoxplot.pdf
```

### LD plot

```text
*.LD_r2_Heatmap.pdf
```

The LD plot can still show a regional baseline when no gene model is available; a GFF3/GTF adds the gene structure track.

## Removed outputs

The current 1.1.0 workflow intentionally does not generate:

```text
*.LD_r2_pairs.tsv
*.Haplotype_sample.fa
*.IntegratedPlots.pdf
*.EasyHapResearchReport.pdf
```

Figures are written as standalone outputs.
