# `easyhap prepare`

`easyhap prepare` converts VCF alleles and sample genotypes into EasyHap's compact allele-token representation without running haplotype reconstruction, population statistics, trait tests, LD, or plotting.

This command is useful for inspecting how SNPs, indels, multiallelic sites, and symbolic alleles will be represented downstream.

## Syntax

```bash
easyhap prepare --vcf <VCF> (--region <REGION> | --region-file <TSV>) [options]
```

Provide at least one region source.

## Example

```bash
easyhap prepare --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --outdir prepared_tables
```

## Options

| Option | Default | Description |
|---|---|---|
| `--vcf` | required | Phased VCF, VCF.GZ, or BCF |
| `--region` | — | One `chrom:start-end` interval |
| `--region-file` | — | TAB-delimited `chrom start end` batch file |
| `--outdir` | `EasyHap_prepare` | Output directory |
| `--vcf-backend` | `auto` | `auto`, `cyvcf2`, `pysam`, or `plain` |

## Outputs

For each non-empty region, the command writes:

```text
<region>.ProcessedVariants.tsv
<region>.SampleGenotypeTokens.tsv
```

### `ProcessedVariants.tsv`

Columns:

| Column | Meaning |
|---|---|
| `CHROM` | Chromosome |
| `POS` | Variant position |
| `ID` | VCF variant ID or generated chromosome:position ID |
| `REF` | Original REF allele |
| `ALT` | Original ALT allele(s) |
| `AlleleTokens` | Compact EasyHap token for each REF/ALT state |

### `SampleGenotypeTokens.tsv`

The first columns identify the variant, followed by one column per VCF sample. Each genotype is represented by EasyHap allele tokens separated by `/`.

## Allele-token examples

EasyHap generally represents:

- SNP/MNP alleles as sequence letters
- insertion alleles as `+N`
- deletion alleles as `-N`
- long reference alleles at indel/SV sites as `REFN`
- missing alleles as `N`
- symbolic alleles according to `SVLEN` or the symbolic class where possible

See [Haplotype Analysis](Haplotype-Analysis) for details.
