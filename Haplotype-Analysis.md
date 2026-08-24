# Haplotype Analysis

EasyHap constructs regional haplotypes from the variants retained in each requested interval.

## Analysis sequence

A typical region follows this sequence:

1. Read variants in the requested region.
2. Optionally apply Fisher-based group filtering.
3. Convert REF/ALT alleles to compact EasyHap tokens.
4. Reconstruct sample haplotype sequence(s) according to `--mode`.
5. Collapse identical sequences into unique haplotype IDs (`Hap001`, `Hap002`, ...).
6. Cluster similar haplotypes using sequence distance.
7. Write haplotype tables and sequence exports.
8. Run population, trait, LD, and visualization modules as applicable.

> **Figure placeholder:** Haplotype reconstruction workflow from VCF genotypes to `Hap001`, `Hap002`, etc.

## Compact allele representation

EasyHap uses short tokens so that SNPs, indels, multiallelic sites, and symbolic SV/PAV alleles can coexist in the same haplotype table.

### SNPs and short MNPs

Short nucleotide alleles are retained as sequence strings, for example:

```text
A
G
AT
GC
```

### Insertions and deletions

For ordinary ALT alleles whose length differs from REF:

```text
+3
-2
```

indicate a 3-bp insertion or 2-bp deletion relative to REF.

For indel/SV sites with a long REF allele, the reference state can be compacted, for example:

```text
REF5
```

### Symbolic alleles

Symbolic VCF alleles such as `<INS>`, `<DEL>`, or `<PAV>` are converted to compact states. When `SVLEN` is available and non-zero, its signed length is used where possible.

### Missing alleles

Missing or invalid allele states are represented as:

```text
N
```

## Unique haplotype IDs

Identical reconstructed haplotype sequences are collapsed. Haplotypes are ordered primarily by the number of accessions carrying the sequence and assigned IDs such as:

```text
Hap001
Hap002
Hap003
```

## Haplotype clustering

EasyHap also groups similar unique haplotypes into clusters such as:

```text
HapC1
HapC2
```

The distance between two haplotype sequences is the fraction of compared, non-missing sites that differ:

```text
distance = mismatching non-missing sites / compared non-missing sites
```

Missing `N` sites are excluded from the comparison. If no sites can be compared, the distance is treated as 1.

Two haplotypes are connected when their distance is less than or equal to `--cluster-threshold` (default `0.15`). Clusters are the connected components of this haplotype network.

Because clustering uses connected components, membership is transitive: HapA can cluster with HapC through HapB even when HapA and HapC are not directly within the threshold.

## Sequence export

Unique haplotypes are exported to:

```text
*.Haplotype.fa
*.Haplotype.phy
*.Haplotype.nex
*.AlleleStateMap.tsv
```

Because PHYLIP/NEXUS sequence matrices require compact single-character states, complex allele tokens are mapped to single-character symbols. `AlleleStateMap.tsv` records the mapping from original tokens to encoded states at each variant position.

## Example: multiallelic diploid data

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode inbred --outdir haplotype_results
```

## Haplotype heatmap

With `--plot`, EasyHap creates a REF/ALT/missing heatmap with:

- square cells
- black cell borders
- allele text inside cells
- REF/ALT/missing color legend
- optional gene structure + variant connectors when GFF information is supplied

See [Visualization](Visualization).
