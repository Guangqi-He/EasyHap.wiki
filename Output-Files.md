# Output Files

Output filenames are prefixed by the analyzed region, for example:

```text
Chr01_100000_120000.HapSummary.tsv
```

Exact files depend on supplied inputs and enabled analyses. EasyHap 1.3 also writes run-level log/performance files in the output directory.

## Run-level files

### `EasyHap.log`

Records completed, skipped, and failed regions. Regions with fewer retained variants than `--min-variants`, including after optional filters, are recorded as skipped when applicable.

The log also contains a performance line at the end of the run.

### `EasyHap.performance.tsv`

Appends one machine-readable row per `analyze` run with:

```text
Timestamp
OS
Backend
Status
Samples
Completed_regions
Retained_variants
Runtime_s
Peak_RAM_GB
```

`Runtime_s` is wall-clock analysis time. `Peak_RAM_GB` is the peak resident memory/working-set observed for the EasyHap process tree during that analysis window.

## Core reconstruction outputs

### `*.HapSummary.tsv`

Summarizes unique reconstructed sequences/classes.

Main fields include:

```text
Hap
ClusterID
<one column per retained variant>
Accession
Number
```

`Number` is the number of distinct accessions carrying the unique reconstructed sequence.

In `genotype` mode, each sample contributes one phase-independent sequence. In `copy` mode, unique copy sequences are reconstructed separately.

### `*.HapGroup.tsv`

One row per sample combining:

```text
Hap
ClusterID
Accession
Type
<optional trait columns>
```

In copy mode, `Hap` is a stable sample-level diplotype/multiplotype label built from chromosome-copy haplotype IDs.

## Processed variant tables

Written unless `--no-processed` is used.

### `*.ProcessedVariants.tsv`

v1.3 columns:

```text
CHROM
POS
ID
REF
ALT
AlleleTokens
SVTYPE
END
SVLEN
DeletionAlleleIndices
```

The additional structural fields support explicit deletion/PAV and genomic-absence handling.

### `*.SampleGenotypeTokens.tsv`

Contains variant identifiers followed by tokenized genotypes for all analyzed samples. The output preserves `|` versus `/` according to whether the VCF GT was phased.

## Variant-overlap report

### `*.VariantOverlap.tsv`

New in v1.3. Written for analyzed regions and explicitly records overlapping relationships among retained variants.

Columns:

```text
BlockID
Variant1
Variant2
CHROM
Start1
End1
Start2
End2
Relationship
Action
```

Typical relationships/actions include:

- `contained_in_deletion` -> structural-absence masking when genotype evidence supports the deletion;
- `shared_start` -> retained separately;
- `overlap_or_nested` -> retained separately and reported.

The table may contain only the header when no overlapping pair is found.

## Sequence exports

### `*.Haplotype.fa`

FASTA-like single-character encoding of unique reconstructed sequences.

### `*.Haplotype.phy`

PHYLIP representation.

### `*.Haplotype.nex`

NEXUS representation.

### `*.AlleleStateMap.tsv`

Maps original EasyHap tokens at each position to the single-character state used in the alignment exports.

EasyHap does not generate a separate `Haplotype_sample.fa` file; sample assignments are available from `HapGroup.tsv`/`HapSummary.tsv`.

## Population statistics

### `*.HaplotypeFrequency.tsv`

```text
Group
Haplotype
Count
Frequency
```

In copy mode this table is based on chromosome-copy haplotypes.

### `*.HaplotypeDiversity.tsv`

Includes group, contributing haplotype-copy/state count, observed haplotype count, and `Haplotype_diversity_Hd`.

### `*.PrivateHaplotypes.tsv`

Reports haplotypes/classes observed in only one of at least two biological groups.

## Fisher filtering

### `*.FisherFilter.tsv`

Generated only when Fisher filtering is enabled. Contains variant coordinates, group-specific ALT/REF sample counts, p-values, adjusted values, and the keep decision.

## Gene-feature filtering

### `*.GeneFeatureFilter.tsv`

Generated when `--gene-feature` is `exon`, `intron`, `cds`, or `utr` and the region passes the required variant checks.

Columns:

```text
Region
GeneFeature
OriginalVariants
FeatureRetainedVariants
FinalRetainedVariants
Intervals
```

## Trait outputs

### `*.TraitHaplotypeSummary.tsv`

Class-level descriptive statistics for each trait, including N, mean, SD, overall mean, effect, and relative effect percentage.

### `*.TraitAssociationTests.tsv`

Contains Kruskal-Wallis overall tests and pairwise Mann-Whitney U tests, including BH-adjusted p-values.

### `*.SuperiorHaplotypeCandidates.tsv`

Descriptive ranking of classes by effect relative to the overall trait mean. This table is not a causal inference result.

## LD output

### `*.LD_r2_matrix.tsv`

Square dosage-based $r^2$ matrix. A separate `LD_r2_pairs.tsv` file is not generated.

## Network output

When plotting/network generation is enabled:

```text
*.HaplotypeNetwork.<format>
*.HaplotypeNetworkEdges.tsv
```

The edge table records the network topology/distances underlying the minimum-spanning network.

## Figures

With `--plot`, applicable outputs can include:

```text
*.HaplotypeHeatmap.<format>
*.GeneHaplotype.<format>
*.GroupStackedBar.<format>
*.GroupPieChart.<format>
*.HaplotypeMapPie.<format>
*.HaplotypeMapStackedBar.<format>
*.HaplotypeNetwork.<format>
*.<trait>.TraitBoxplot.<format>
*.LD_r2_Heatmap.<format>
```

The extension follows `--plot-format`.

## Structural absence in tables and figures

Version 1.3 uses:

```text
N    ordinary missing/no-call genotype
ABS  structural/genomic absence
```

This distinction can appear in reconstructed token matrices and heatmaps. `ABS` has a separate visualization color controlled by `--absence-color`.
