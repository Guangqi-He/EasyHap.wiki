# Input Files

EasyHap uses tab-delimited auxiliary files and VCF/BCF variant data. Sample names must be consistent among the VCF, group file, and trait table.

## VCF / VCF.GZ / BCF

Use:

```text
test.vcf
demo_haploid_multiallelic.vcf
demo_diploid_multiallelic.vcf
demo_triploid_multiallelic.vcf
```

The VCF must contain a standard `#CHROM` header and sample genotype (`GT`) fields.

### Phasing

EasyHap is designed for phased data. Phasing is particularly important in `hybrid` mode because genotype allele order is used to reconstruct chromosome-copy haplotypes across sites.

In `inbred` mode, EasyHap reduces the alleles observed in each sample at each site to one consensus token; therefore heterozygous sites are handled by `--hetero-policy` rather than being retained as separate chromosome copies.

### Supported ploidy

Ploidy is inferred from the number of genotype alleles and is not hard-coded to diploidy. Haploid, diploid, and higher-ploidy genotypes can therefore be analyzed.

### Supported variant types

EasyHap tokenizes:

- SNPs and short MNPs
- insertions and deletions
- multiallelic sites
- symbolic alleles such as `<INS>`, `<DEL>`, and `<PAV>`
- other symbolic SV alleles

See [Haplotype Analysis](Haplotype-Analysis) for allele-token rules.

### Indexing

For small unindexed text VCF/VCF.GZ files, the `plain` reader can scan the file sequentially. For large datasets, indexed VCF/BCF with `cyvcf2` or `pysam` is recommended.

BCF is binary and cannot use the plain-text fallback.

---

## Region file: `regions.tsv`

`regions.tsv` is a tab-delimited file without a header:

```text
chromosome<TAB>start<TAB>end
```

Example structure:

```text
Chr01	100000	120000
Chr05	250000	275000
```

Coordinates are interpreted as genomic positions with inclusive start and end boundaries.

Blank lines and lines beginning with `#` are ignored.

Use:

```bash
easyhap analyze --vcf test.vcf --region-file regions.tsv --outdir results
```

For one region, the alternative syntax is:

```text
--region chromosome:start-end
```

Do not supply spaces instead of TAB characters in `regions.tsv`.

---

## Group file: `sample_group.tsv`

The group file is tab-delimited, has **no header**, and contains at least two columns:

```text
sample<TAB>group
```

Example structure:

```text
Sample01	GroupA
Sample02	GroupA
Sample03	GroupB
```

Requirements:

- Sample IDs must match VCF sample names exactly.
- TAB delimiters are required.
- Additional columns are ignored by the current reader.
- If no group file is provided, VCF samples are assigned to group `All`.

Use:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --outdir group_results
```

---

## Trait table: `traits.tsv`

The trait table is tab-delimited and **must contain a header**. The first column identifies the sample/accession, and at least one trait column is required.

Recommended structure:

```text
Accession	Trait1	Trait2
Sample01	10.5	4.2
Sample02	12.1	5.0
Sample03	9.8	3.9
```

The first column is internally treated as `Accession` even if another header is used. Using `Accession` explicitly is recommended for clarity.

Trait values are converted to numeric values during association analysis. Non-numeric or missing entries are ignored for the corresponding trait.

Use all trait columns:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --outdir trait_results
```

Or select specific columns with:

```text
--trait-cols Trait1,Trait2
```

---

## Gene annotation: `demo.gff3`

EasyHap accepts GFF3/GTF annotations for gene structure visualization.

Recognized feature types include:

- `gene`
- `mRNA`
- `transcript`
- `exon`
- `CDS`
- `UTR`
- `five_prime_UTR`
- `three_prime_UTR`

When multiple genes overlap a region, EasyHap selects the gene with the greatest overlap with the analyzed interval for the gene-haplotype plot.

The gene model is displayed in a strand-aware 5′→3′ orientation.

When CDS records are present, CDS blocks are drawn separately from UTR blocks. If CDS records are absent, exon records are used as the coding-block fallback for visualization.

Use:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --gff demo.gff3 --plot --outdir gene_plot_results
```

> **Figure placeholder:** Example of the expected `demo.gff3` gene structure and its EasyHap rendering.

## Input validation checklist

Before running EasyHap, verify that:

- VCF sample names match `sample_group.tsv` and `traits.tsv`.
- Auxiliary files use TAB delimiters, not spaces or commas.
- `regions.tsv` uses valid chromosome names present in the VCF.
- `demo.gff3` chromosome names match the VCF/region naming convention.
- Hybrid/polyploid chromosome-copy analysis uses appropriately phased genotypes.
