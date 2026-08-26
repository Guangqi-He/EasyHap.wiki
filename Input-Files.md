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

The group file is TAB-delimited. The historical two-column format remains fully supported:

```text
sample<TAB>group
```

For geographic haplotype visualization, latitude and longitude can be supplied as columns 3 and 4, with an optional location label in column 5:

```text
sample<TAB>group<TAB>latitude<TAB>longitude<TAB>location
```

The demonstration `sample_group.tsv` uses this extended format, for example:

```text
#sample	group	latitude	longitude	location
C001	Cultivar	35.6762	139.6503	Tokyo_Japan
C011	Cultivar	40.1106	-88.2073	Urbana_USA
```

Accepted layouts are:

```text
sample<TAB>group
sample<TAB>group<TAB>latitude<TAB>longitude
sample<TAB>group<TAB>latitude<TAB>longitude<TAB>location
```

Requirements:

- Sample IDs must match VCF sample names exactly.
- TAB delimiters are required.
- The original two-column format remains backward compatible.
- Latitude and longitude must be supplied together; a three-column file containing latitude without longitude is invalid.
- Latitude must be between `-90` and `90`, and longitude between `-180` and `180`.
- The location column is optional and is used as a map label.
- Lines beginning with `#` are ignored, so a commented column-description line may be included.
- A conventional header beginning with `sample/group` or `accession/type` is also recognized and skipped.
- If no group file is provided, VCF samples are assigned to group `All`.

When valid coordinates are present, EasyHap aggregates samples sharing the same latitude/longitude and can draw local haplotype composition as pie charts or stacked bars on a geographic map.

Use:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --plot --map-style both --outdir geographic_results
```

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

EasyHap accepts GFF3/GTF annotations for both gene structure visualization and optional gene-feature-based variant filtering.

Recognized feature types include:

- `gene`
- `mRNA`
- `transcript`
- `exon`
- `CDS`
- `UTR`
- `five_prime_UTR`
- `three_prime_UTR`

When multiple genes overlap a region, EasyHap selects the gene/transcript with the greatest overlap as the primary gene. The same primary gene is used for gene structure visualization and `--gene-feature` filtering.

The gene model is displayed in a strand-aware 5′→3′ orientation. When CDS records are present, CDS blocks are drawn separately from UTR blocks. If CDS records are absent, exon records are used as the coding-block fallback for visualization.

Use `--gene-feature` to determine which variants enter haplotype reconstruction and all downstream analyses:

```text
all
exon
intron
cds
utr
```

For example, analyze exon variants only:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region ChrDemo:900-2900 --gff demo.gff3 --gene-feature exon --plot --outdir exon_results
```

Or analyze intronic variants only:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region ChrDemo:900-2900 --gff demo.gff3 --gene-feature intron --plot --outdir intron_results
```

Feature filtering occurs **before** haplotype reconstruction, population statistics, trait association, LD analysis, and plotting. `intron` intervals are inferred from the selected gene span after subtracting exon intervals; when exon records are unavailable, CDS and UTR intervals are used as the exon-like fallback.

Any non-`all` value requires `--gff`. If the requested feature does not overlap the region, or fewer than `--min-variants` variants remain, that region is skipped and the reason is recorded in `EasyHap.log`.

> **Figure placeholder:** Example of the expected `demo.gff3` gene structure and its EasyHap rendering.

## Input validation checklist

Before running EasyHap, verify that:

- VCF sample names match `sample_group.tsv` and `traits.tsv`.
- Auxiliary files use TAB delimiters, not spaces or commas.
- `regions.tsv` uses valid chromosome names present in the VCF.
- `demo.gff3` chromosome names match the VCF/region naming convention.
- Hybrid/polyploid chromosome-copy analysis uses appropriately phased genotypes.
- If geographic maps are requested, columns 3 and 4 of `sample_group.tsv` must contain valid numeric latitude and longitude values.
- `--gene-feature exon|intron|cds|utr` requires a compatible GFF3/GTF file whose chromosome names match the VCF.
