# `easyhap prepare`

`easyhap prepare` converts **VCF/VCF.GZ/BCF** alleles and sample genotypes into EasyHap's compact token representation without running reconstruction, population statistics, trait tests, LD, or plotting.

This command is useful for inspecting how SNPs, indels, multiallelic alleles, structural alleles, spanning deletions, and missing genotypes are parsed before a full analysis.

> `prepare` remains a VCF/BCF command in v1.3. PLINK BED/BIM/FAM input is supported by `easyhap analyze --bfile`, not by `easyhap prepare`.

## Syntax

```bash
easyhap prepare --vcf <VCF> (--region <REGION> | --region-file <TSV>) [options]
```

## Example

```bash
easyhap prepare \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --outdir prepared_tables
```

## Options

| Option | Default | Description |
|---|---|---|
| `--vcf` | required | VCF, VCF.GZ, or BCF file |
| `--region` | — | One `chrom:start-end` interval |
| `--region-file` | — | TAB-delimited chromosome/start/end batch file |
| `--outdir` | `EasyHap_prepare` | Output directory |
| `--vcf-backend` | `auto` | `auto`, `cyvcf2`, `pysam`, or `plain` |

The command does not require copy-resolved phasing because it is only inspecting/printing parsed genotype tokens.

## Outputs

For each non-empty region:

```text
<region>.ProcessedVariants.tsv
<region>.SampleGenotypeTokens.tsv
```

### `ProcessedVariants.tsv`

v1.3 includes structural-variant metadata in addition to the original allele tokens:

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

`DeletionAlleleIndices` identifies ALT allele indices that EasyHap recognizes as deletion states for downstream structural-absence handling.

### `SampleGenotypeTokens.tsv`

The first columns identify the variant, followed by one column per sample. EasyHap preserves the phasing separator when writing tokenized GTs: phased calls use `|`, unphased calls use `/`.

## Token concepts in v1.3

- SNP/MNP states retain nucleotide sequence where possible.
- Insertions/deletions are represented compactly, while **multiallelic indel/SV ALT identity is preserved** so distinct alleles are not collapsed solely because they share a length.
- Spanning-deletion `*` is represented as `ABS`.
- Ordinary no-call/missing alleles are represented as `N`.
- Symbolic variants use available `SVTYPE`, `END`, and/or `SVLEN` information where possible.

A full `easyhap analyze` run additionally applies deletion-supported downstream `ABS` masking, overlap reporting, reconstruction, and downstream statistics.

See [Haplotype Analysis](Haplotype-Analysis) for details.
