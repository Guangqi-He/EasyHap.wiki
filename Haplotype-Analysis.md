# Haplotype / Multilocus Genotype Analysis

EasyHap constructs regional multilocus states from retained variants. In v1.3, the biological interpretation depends explicitly on `--mode genotype` versus `--mode copy`.

## Analysis sequence

A typical region follows this sequence:

1. Read regional variants from VCF/BCF or PLINK BED/BIM/FAM.
2. Optionally restrict variants with `--gene-feature exon|intron|cds|utr`.
3. Optionally apply two-group Fisher filtering.
4. Convert alleles to EasyHap tokens while preserving multiallelic identity.
5. Identify overlapping/deletion-contained records and write `*.VariantOverlap.tsv`.
6. Infer deletion-supported structural-absence masks (`ABS`) where justified.
7. Reconstruct one phase-independent multilocus state per sample (`genotype`) or one state per chromosome copy (`copy`).
8. Collapse identical sequences into unique IDs (`Hap001`, `Hap002`, ...).
9. Cluster similar sequences using non-missing/non-absence comparable sites.
10. Write sequence exports and downstream population, trait, LD, network, geographic, and plotting outputs as applicable.

Because gene-feature and Fisher filters are applied before reconstruction, either filter can change the resulting haplotype/state definitions.

## Phase-independent genotype reconstruction

`--mode genotype` is the default. At each site, called allele tokens are canonicalized so allele order does not matter:

```text
0/1 and 1/0 -> same state
```

The final regional sequence therefore represents a **multilocus genotype state**, not a claim about chromosome-copy phase.

Heterozygous representation is controlled by `--hetero-policy slash|iupac|missing`.

## Copy-resolved reconstruction

`--mode copy` reconstructs a separate sequence for each chromosome copy. EasyHap infers ploidy from GT allele count.

Before reconstruction, EasyHap validates phase. An unphased heterozygous GT causes an error because slash-delimited allele order must not be treated as biological phase.

## Allele representation

EasyHap uses compact tokens so SNPs, indels, multiallelic sites, symbolic SV/PAV alleles, missing calls, and structural absence can coexist in one regional matrix.

### SNPs and short sequence alleles

Short sequence states are retained directly when practical:

```text
A
G
AT
GC
```

### Indels and multiallelic identity

Simple indels can be represented by length-aware tokens, but v1.3 also preserves **which VCF ALT allele** generated a state. This prevents distinct alleles from collapsing simply because their lengths are equal.

For example, with:

```text
REF=A
ALT=AT,AG
```

the two +1-bp ALT alleles remain distinct states.

### Symbolic structural alleles

Symbolic alleles such as `<INS>`, `<DEL>`, and `<PAV>` are represented using the available VCF allele class and structural metadata such as `SVTYPE`, `END`, and `SVLEN` where possible.

## `N` versus `ABS`

Version 1.3 distinguishes ordinary missing data from genuine genomic absence:

```text
N    no-call / missing genotype
ABS  structural/genomic absence
```

### Direct spanning deletion

A VCF `*` allele denotes a spanning deletion state and is represented as `ABS`.

### Downstream markers inside a deletion

When an explicit deletion/PAV allele has a known interval, EasyHap can mask downstream variants inside that interval as `ABS` **only when the sample/copy genotype supports the deletion**.

Important safeguards:

- ordinary missing GTs are never automatically converted into genomic absence;
- in genotype mode, downstream absence is inferred conservatively when all called copies support the deletion;
- in copy mode, a heterozygous deletion is assigned to copies only when the genotype is phased;
- an unphased heterozygous deletion is not arbitrarily assigned to one copy.

### Distance treatment of structural absence

A large deletion can span many downstream SNPs. Counting every downstream absent marker as an independent difference would over-weight a single biological event. EasyHap therefore treats deletion-derived downstream `ABS` positions as non-comparable for haplotype-distance calculation, while the causal deletion/PAV variant itself remains informative.

## Overlapping variant report

Every analyzed region writes:

```text
*.VariantOverlap.tsv
```

Columns include:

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

Relationships include:

- `contained_in_deletion` — downstream state may be structurally masked when genotype evidence supports the deletion;
- `shared_start` — records are retained separately;
- `overlap_or_nested` — records are retained separately and explicitly reported.

EasyHap does not claim to automatically reinterpret arbitrary caller-specific complex-SV representations into one universal complex allele.

## Unique IDs

Identical reconstructed sequences are collapsed and assigned IDs such as:

```text
Hap001
Hap002
Hap003
```

IDs are ordered primarily by the number of accessions carrying the sequence.

## Sequence clustering

Similar unique sequences are grouped into clusters such as:

```text
HapC1
HapC2
```

The basic distance is the fraction of **comparable** sites that differ. Ordinary missing `N` and deletion-derived non-comparable `ABS` states are excluded where appropriate from pairwise comparison. If no sites can be compared, the distance is treated as maximally different.

Two reconstructed states are connected when their distance is at or below `--cluster-threshold` (default `0.15`). Clusters are connected components, so membership is transitive.

## Minimum-spanning network

With `--plot`, EasyHap generates a minimum-spanning network unless `--no-network` is used.

The displayed network contains:

- one node per displayed unique state/haplotype;
- node size proportional to copy/count;
- node sectors showing group composition;
- edge labels showing pairwise state differences used for the network representation.

Outputs:

```text
*.HaplotypeNetwork.<format>
*.HaplotypeNetworkEdges.tsv
```

## Sequence exports

EasyHap writes unique reconstructed states in:

```text
*.Haplotype.fa
*.Haplotype.phy
*.Haplotype.nex
*.AlleleStateMap.tsv
```

Because arbitrary token strings cannot always be represented directly in FASTA/PHYLIP/NEXUS single-character state matrices, `AlleleStateMap.tsv` records the mapping between original EasyHap tokens and encoded export characters.

## Example

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode genotype \
  --plot \
  --outdir haplotype_results
```
