# Output Files

Each regional `analyze` file is prefixed by the analyzed interval (for example `Chr04_4070000_4090000.HapSummary.tsv`). Which optional files are produced depends on inputs and enabled analyses. See [[Analyze Command]].

## Analyze run-level files

| File | Description |
|---|---|
| `EasyHap.log` | Region processing messages and failures/skips |
| `EasyHap.performance.tsv` | Runtime, peak RAM and run-level metadata |
| `*.RegionStatus.tsv` | Region completion / skipped / failed status in the updated pipeline |
| `*.AnalysisManifest.json` | Version, reader/backend identity, input fingerprints, structural-deletion context |

## Core per-region files

| File suffix | Description |
|---|---|
| `.HapSummary.tsv` | Unique classes, variant states, sample membership and counts |
| `.HapGroup.tsv` | Sample-to-class assignments, group labels and optional phenotypes |
| `.SampleGenotypeTokens.tsv` | **Effective** allele/genotype states after interpretation of deletion-supported `ABS` |
| `.AnalysisVariants.tsv` | Selected analysis markers, coordinates and state definitions |
| `.ProcessedVariants.tsv` | Optional per-variant metadata/tokens; disabled by `--no-processed` |
| `.SampleQC.tsv` | Sample-level QC, including all-marker-missing status |
| `.VariantQCFilter.tsv` | Variant-level missingness/MAF decision records when applicable |
| `.GeneFeatureFilter.tsv` | Optional feature-based selection report |
| `.VariantOverlap.tsv` | Same-start, overlapping/nested and deletion-contained records |
| `.StructuralAbsenceAudit.tsv` | Audit of deletion masking and discordant downstream calls |
| `.HaplotypeCopies.tsv` | Phase-block and chromosome-copy sidecar for copy mode; required by `aggregate --phase-link` |
| `.TraitHaplotypeSummary.tsv` | Phenotype summary by class |
| `.TraitAssociationTests.tsv` | Overall/pairwise eligible-class phenotype tests |
| `.SuperiorHaplotypeCandidates.tsv` | Descriptive shortlisted candidate classes |
| `.LD_r2_matrix.tsv`, `.LD_pairs.tsv` | Pairwise any-ALT dosage LD r² |
| `.LD_allele_r2_matrix.tsv`, `.LD_allele_pairs.tsv` | Per-ALT dosage LD summaries |
| `.HaplotypeNetworkEdges.tsv` | Network connections and comparable-site distances |
| `.Haplotype.fa/.phy/.nex`, `.AlleleStateMap.tsv` | State-coded alignment exports and the decoding map |

**Important change:** The new simplified `analyze` output retains `.SampleGenotypeTokens.tsv` **instead of writing both** it and `.RawSampleGenotypeTokens.tsv`. The former contains the effective calls used by the analysis. Do not interpret `ABS` as an ordinary missing GT `N`.

The updated `--plot-min-count` affects classes in `.TraitAssociationTests.tsv` and `.SuperiorHaplotypeCandidates.tsv` as well as displayed class plots. It does not necessarily remove rare classes from the core reconstruction tables.

## Plots

Representative figure suffixes include `.HaplotypeHeatmap.pdf`, `.GeneHaplotype.pdf`, `.GroupStackedBar.pdf`, `.GroupPieChart.pdf`, `.GeneLD.pdf`, trait boxplots and map/network visualizations. `--plot-format pdf,svg,png` controls format where supported.

## Aggregate results

| Filename | Contents |
|---|---|
| `Aggregate_Haplotype_Combinations.tsv` | Sample-level combination assignments |
| `Aggregate_Combination_Frequency.tsv` | Combination frequency summaries |
| `Aggregate_Trait_Summary.tsv` | Combination trait effects, sample sizes, intervals and descriptive ranks |
| `Aggregate_Statistical_Tests.tsv` | Overall/pairwise trait comparisons and adjusted p-values |
| `Aggregate_ExcludedSamples.tsv` | Exclusion reasons |
| `Aggregate_SampleRetention.tsv` | Per-trait and per-combination retention counts |
| `Aggregate_Manifest.json` | Inputs and analysis settings |
| `Aggregate_BatchIndex.tsv` | Batch combination output index (when batching) |
| `Aggregate_KnownPhase.tsv` | Known-phase resolution status if `--phase-link` enabled |
| `Aggregate_PhasedCopies.tsv` | Linked chromosome-copy combinations if resolvable |
| `Aggregate_InteractionTests.tsv` | Two-region model results if `--interaction` enabled |
| `Aggregate_InteractionContrasts.tsv` | Reference-coded interaction contrasts if enabled |

The candidate ranking is not equivalent to a covariate-adjusted GWAS or functional validation. See [[Aggregate Command]].

## Heatmap results

`easyhap heatmap` outputs `<region>.AllSampleHaplotypeHeatmap.pdf` (SVG/PNG optional), using prior `analyze` tables. This all-sample plot is distinct from the class-level `analyze` heatmap.
