EasyHap constructs regional haplotypes from the variants retained in each requested interval.

## Analysis sequence

A typical region follows this sequence:

1. Read variants in the requested region.
2. Optionally restrict variants with `--gene-feature exon|intron|cds|utr` using the primary overlapping gene from the supplied GFF3/GTF.
3. Optionally apply Fisher-based group filtering.
4. Convert REF/ALT alleles to compact EasyHap tokens.
5. Reconstruct sample haplotype sequence(s) according to `--mode`.
6. Collapse identical sequences into unique haplotype IDs (`Hap001`, `Hap002`, ...).
7. Cluster similar haplotypes using sequence distance.
8. Write haplotype tables and sequence exports.
9. Run population, trait, LD, network, geographic, and visualization modules as applicable.

Because gene-feature and Fisher filters are applied before haplotype reconstruction, either filter can change the resulting haplotype definitions.

> **Figure placeholder:** Haplotype reconstruction workflow from VCF genotypes to `Hap001`, `Hap002`, etc.

## Gene-feature-based variant selection

When a GFF3/GTF annotation is supplied, `--gene-feature` can restrict haplotype reconstruction to variants in a biologically defined part of the primary overlapping gene.

```text
--gene-feature all
--gene-feature exon
--gene-feature intron
--gene-feature cds
--gene-feature utr
```

The primary gene is the overlapping gene/transcript with the greatest overlap with the requested interval.

For `intron`, EasyHap infers intronic segments from the selected gene span after subtracting exon intervals. If exon records are unavailable, CDS and UTR intervals are used as an exon-like fallback.

The filter is positional: only variants whose genomic positions fall inside the retained feature intervals are passed to downstream haplotype reconstruction.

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

## Minimum-spanning haplotype network

When `--plot` is enabled, EasyHap generates a minimum-spanning network of the retained unique haplotypes unless `--no-network` is specified.

For every pair of displayed unique haplotypes, EasyHap counts the number of differing variant states. These distances define a complete weighted graph, which is reduced to a minimum spanning tree.

The network plot shows:

- one node per displayed unique haplotype;
- node size proportional to haplotype copy count;
- pie sectors within each node showing biological-group composition;
- edge labels showing the number of differing variant states;
- haplotype ID and copy count (`n=`) beside each node.

`--plot-min-count` also controls which low-count haplotypes are omitted from the displayed network.

Outputs:

```text
*.HaplotypeNetwork.<format>
*.HaplotypeNetworkEdges.tsv
```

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
- dynamically sized allele text inside cells, controlled by `--cell-text auto|always|never`
- REF/ALT/missing color legend
- optional gene structure + variant connectors when GFF information is supplied

See [Visualization](Visualization).
