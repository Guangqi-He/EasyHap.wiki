# Haplotype Analysis

EasyHap reconstructs regional marker-state combinations in one of two modes: phase-independent sample genotypes (`genotype`) and genuinely phased per-copy haplotypes (`copy`). See [[Genotype and Copy Modes]].

## Variant-to-state conversion

The program encodes REF, ALT, unknown genotype (`N`) and structural absence (`ABS`) distinctly. Multiallelic SNP, indel and SV alleles retain allele identity rather than collapsing two different ALT sequences because they have similar lengths. Large deletions can mask covered markers **only** when sample/copy evidence supports that absence; the causal deletion remains informative and is not counted once per affected downstream SNP in a sequence-distance calculation.

Variant selection follows requested regions or variant IDs/positions, optional gene-feature filtering, per-marker QC, and optional Fisher filtering before reconstruction. This means changing the variant set can change class labels and all downstream population or phenotype comparisons.

## Important files

- `*.HapSummary.tsv`: unique reconstructed classes and class counts.
- `*.HapGroup.tsv`: sample-level class assignment, group and optional trait information.
- `*.SampleGenotypeTokens.tsv`: effective allele/genotype-token state matrix in the updated simplified output.
- `*.HaplotypeCopies.tsv`: copy-level sidecar for compatible `copy` mode runs, including phase-block identity.
- `*.VariantOverlap.tsv` and `*.StructuralAbsenceAudit.tsv`: structural/overlap context and potentially contradictory calls.

For haplotype sequence export, `.fa`, `.phy`, and `.nex` are **marker-state-coded alignments** with decoding metadata; they should not be confused with contiguous experimentally phased genomic nucleotide sequences.

## Clustering and visualization

`--cluster-threshold` controls similarity component grouping. `--plot-hap-level hap|cluster` switches between individual classes and clusters in plots. The updated `--plot-min-count N` consistently limits displayed classes and eligible classes in one-region trait association/candidate tables.

For a heatmap with **all samples**, use the separate [[Heatmap Command]]. For **multi-region sample class combinations**, use [[Aggregate Command]].
