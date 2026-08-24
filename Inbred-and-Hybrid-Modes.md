# Inbred and Hybrid Modes

EasyHap separates **ploidy** from **haplotype reconstruction strategy**. Haploid, diploid, and polyploid genotypes can be read in either workflow, but the biological interpretation of `inbred` and `hybrid` differs.

## `inbred` mode

Use `--mode inbred` for highly homozygous/inbred/selfing materials or when one consensus haplotype sequence per sample is desired.

At each variant, EasyHap combines the alleles observed in the sample into one token. Homozygous sites remain a single allele, while heterozygous sites are handled by `--hetero-policy`.

Example:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode inbred --outdir inbred_results
```

### Heterozygous-site policies

#### `slash` — default

Distinct called allele tokens are joined with `/`.

Conceptual examples:

```text
A + G  -> A/G
A + +3 -> A/+3
```

This preserves an explicit representation of the observed states.

#### `iupac`

When all observed heterozygous states are single-nucleotide A/C/G/T alleles, EasyHap converts them to the corresponding IUPAC ambiguity code.

For non-SNP combinations that cannot be represented by an IUPAC nucleotide symbol, EasyHap falls back to the normal multi-state representation.

#### `missing`

Heterozygous sites are encoded as missing (`N`).

Use this when heterozygous positions should not contribute to the consensus haplotype distance.

## `hybrid` mode

Use `--mode hybrid` when phased chromosome-copy haplotypes should be retained separately, such as heterozygous outcrossing material or phased polyploid data.

Example with triploid data:

```bash
easyhap analyze --vcf demo_triploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --mode hybrid --outdir triploid_hybrid_results
```

EasyHap determines a sample's ploidy from its genotype fields and reconstructs one sequence for each chromosome copy.

For a triploid sample, the conceptual result is:

```text
Sample01 copy 1 -> Hap001
Sample01 copy 2 -> Hap004
Sample01 copy 3 -> Hap004
```

### Phasing requirement

Chromosome-copy reconstruction assumes that allele order across phased genotype calls carries haplotypic meaning. Therefore, properly phased genotypes are particularly important in `hybrid` mode.

## How outputs differ

### Haplotype sequences

`Haplotype.fa`, `Haplotype.phy`, and `Haplotype.nex` contain unique representative haplotype sequences in either mode.

### `HapSummary.tsv`

The `Number` field represents the number of accessions carrying each unique haplotype, not the number of chromosome copies.

### Population frequency in hybrid mode

`HaplotypeFrequency.tsv` counts chromosome-copy haplotypes. Therefore a diploid sample contributes up to two haplotype-copy records and a triploid sample contributes up to three.

### Sample-level class in `HapGroup.tsv`

In `inbred` mode, the sample class is a single haplotype ID.

In `hybrid` mode, chromosome-copy haplotype IDs are sorted and joined into a sample-level diplotype/multiplotype label, for example:

```text
Hap001_Hap004
Hap002_Hap002_Hap005
```

Trait association uses this sample-level class when `--plot-hap-level hap` is selected.

## Which mode should I use?

| Biological/data situation | Suggested mode |
|---|---|
| Haploid samples | `inbred` |
| Highly homozygous inbred lines | `inbred` |
| Selfing population where heterozygosity is exceptional | `inbred` |
| Phased diploid hybrids/outcrossing accessions | `hybrid` |
| Phased triploid/polyploid chromosome-copy analysis | `hybrid` |
| You only want one consensus state per sample | `inbred` |
| You need separate chromosome-copy haplotypes | `hybrid` |

The correct choice should follow the biological interpretation of the samples and the phasing quality of the VCF.
