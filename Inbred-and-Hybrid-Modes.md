# Genotype and Copy Modes

EasyHap 1.3 explicitly separates **phase-independent multilocus genotype analysis** from **copy-resolved haplotype reconstruction**.

The preferred mode names are:

```text
genotype   # phase-independent; default
copy       # chromosome-copy-resolved
```

For backward compatibility, legacy aliases are still accepted:

```text
inbred  = genotype
hybrid  = copy
```

## `genotype` mode — default

Use `--mode genotype` when chromosome-copy assignment is not required. This mode accepts **phased or unphased VCF/BCF** and is also the only mode available for PLINK BED/BIM/FAM input.

At each variant, the called allele states are canonicalized into one phase-independent sample state. Therefore:

```text
0/1 == 1/0
0|1 == 1|0   # when only the phase-independent state is required
```

Conceptually, one multilocus sequence/class is reconstructed per sample.

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --mode genotype \
  --outdir genotype_results
```

### Heterozygous-site policies

`--hetero-policy` controls how heterozygous states are represented in genotype mode.

#### `slash` — default

Distinct called tokens are sorted and joined with `/`:

```text
A + G   -> A/G
G + A   -> A/G
A + +3  -> +3/A   # canonical order is used internally
```

The key property is that allele order does not create different genotype states.

#### `iupac`

If all distinct states are single-nucleotide A/C/G/T alleles, the corresponding IUPAC ambiguity code is used. Non-SNP combinations fall back to the normal multi-state representation.

#### `missing`

Heterozygous sites are represented as `N` and therefore do not contribute as a called genotype state at that site.

## `copy` mode — copy-resolved haplotypes

Use `--mode copy` only when allele order across variants represents chromosome-copy phase.

```bash
easyhap analyze \
  --vcf phased.vcf.gz \
  --region Chr10:100000-120000 \
  --mode copy \
  --outdir copy_results
```

For a triploid sample, EasyHap may reconstruct:

```text
Sample01 copy 1 -> Hap001
Sample01 copy 2 -> Hap004
Sample01 copy 3 -> Hap004
```

### Phasing requirement

EasyHap does **not** internally phase genotypes. In copy mode, any heterozygous unphased genotype such as:

```text
0/1
1/2
0/1/1/2
```

causes an informative error rather than being interpreted as chromosome-copy phase.

Homozygous calls such as `0/0` do not require meaningful phase because both copies carry the same allele.

If your data are unphased, either:

- use `--mode genotype`, or
- phase the VCF with a dedicated tool before running `--mode copy`.

See [Input Files](Input-Files) for Beagle, WhatsHap, and SHAPEIT5 examples.

## PLINK and mode selection

PLINK 1 BED stores biallelic **unphased** genotypes. Therefore PLINK input is intentionally restricted to:

```text
--mode genotype
```

The legacy alias `--mode inbred` is also accepted, but `genotype` is recommended in new commands/documentation.

## How outputs differ

### `HapGroup.tsv`

In genotype mode, each sample has one phase-independent class:

```text
Hap003
```

In copy mode, copy-specific haplotype IDs are sorted and joined into a stable sample-level diplotype/multiplotype label:

```text
Hap001_Hap004
Hap002_Hap002_Hap005
```

Trait association at haplotype level uses this sample-level class.

### Population frequency

In genotype mode, each sample contributes one reconstructed class.

In copy mode, `HaplotypeFrequency.tsv` is based on chromosome-copy haplotypes. A diploid sample can contribute two haplotype copies; a tetraploid sample can contribute four.

### Unique sequence exports

`Haplotype.fa`, `Haplotype.phy`, and `Haplotype.nex` contain unique reconstructed states/haplotypes in either mode.

## Which mode should I use?

| Data/biological question | Recommended mode |
|---|---|
| Unphased diploid VCF | `genotype` |
| Highly homozygous/selfing lines | `genotype` |
| PAV-dominant analysis without copy assignment | `genotype` |
| PLINK BED/BIM/FAM | `genotype` |
| Haploid samples | `genotype` |
| Phased diploid hybrids/outcrossing accessions | `copy` if copy-resolved haplotypes are needed |
| Phased triploid/tetraploid chromosome-copy analysis | `copy` |
| You only need one phase-independent multilocus state per sample | `genotype` |
| You need one haplotype per chromosome copy | `copy` |

Mode selection should follow the biological question and whether chromosome-copy phase is actually known.
