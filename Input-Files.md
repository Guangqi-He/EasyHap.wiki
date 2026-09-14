# Input Files

EasyHap 1.3 accepts either **VCF/VCF.GZ/BCF** or **PLINK 1 BED/BIM/FAM** as the genotype source for `easyhap analyze`. Auxiliary region, group, trait, and annotation files are tab-delimited where applicable.

Exactly one genotype source and one region source are required:

```text
--vcf <file>   OR   --bfile <prefix>
--region <chr:start-end>   OR   --region-file <regions.tsv>
```

Sample names should be consistent among the genotype input, group file, and trait table.

## VCF / VCF.GZ / BCF

Example files:

```text
test.vcf
demo_haploid_multiallelic.vcf
demo_diploid_multiallelic.vcf
demo_triploid_multiallelic.vcf
```

The file must contain a standard `#CHROM` header and genotype (`GT`) fields.

### Phased versus unphased VCF

EasyHap 1.3 does **not** require phasing for the default mode.

- `--mode genotype` accepts phased or unphased VCF/BCF and treats allele order as phase-independent. `0/1` and `1/0` are canonicalized to the same state.
- `--mode copy` reconstructs chromosome-copy haplotypes and therefore requires every heterozygous genotype used in the analysis to be phased. Unphased heterozygous GTs trigger an error.

EasyHap does not perform phasing internally.

### External phasing examples

For diploid statistical phasing with Beagle:

```bash
java -Xmx32g -jar beagle.27Feb25.75f.jar \
  gt=input.vcf.gz \
  out=input_beagle_phased \
  nthreads=16
```

A genetic map can be supplied to Beagle when appropriate.

For read-backed diploid phasing with WhatsHap:

```bash
whatshap phase \
  --reference reference.fa \
  -o phased.vcf.gz \
  input.vcf.gz input.bam
```

For polyploid read-backed phasing:

```bash
whatshap polyphase \
  input.vcf.gz input.bam \
  --ploidy 4 \
  --reference reference.fa \
  -o phased_polyploid.vcf.gz
```

For large diploid datasets, SHAPEIT5 can also be used, for example at chromosome scale:

```bash
phase_common \
  --input input.bcf \
  --region 1 \
  --map chr1.gmap.gz \
  --output chr1.phased.bcf \
  --thread 16
```

Use phasing software/settings that are appropriate for the organism, ploidy, study design, and variant types in your dataset.

### Supported ploidy

Ploidy is inferred from the number of alleles in GT. EasyHap can therefore process haploid, diploid, triploid, tetraploid, and other higher-ploidy genotype vectors, subject to the selected mode and phasing requirements.

### Supported variant types

EasyHap supports mixed regional variant sets containing:

- SNPs and short MNPs
- insertions and deletions
- multiallelic sites
- sequence-resolved structural alleles
- symbolic alleles such as `<INS>`, `<DEL>`, and `<PAV>`
- spanning-deletion `*`

Version 1.3 preserves the VCF allele identity of multiallelic indels/SVs instead of collapsing distinct ALT alleles solely because they have the same length.

### Missing genotype versus structural absence

EasyHap distinguishes two concepts:

```text
N    ordinary missing/no-call genotype
ABS  genomic/structural absence supported by a deletion/PAV context
```

Examples:

- `./.` without structural evidence -> `N`
- VCF spanning-deletion allele `*` -> `ABS`
- markers downstream of a supported deletion can be masked as `ABS` when the sample/copy genotype supports the deletion and the deletion interval is known

An unphased heterozygous deletion is not arbitrarily assigned to one chromosome copy.

### VCF indexing and backends

The CLI exposes:

```text
--vcf-backend auto
--vcf-backend cyvcf2
--vcf-backend pysam
--vcf-backend plain
```

For small unindexed text VCF/VCF.GZ files, `auto` can fall back to the sequential plain reader. For large datasets, indexed VCF/BCF access through `cyvcf2` or `pysam` is recommended.

BCF is binary and cannot use the plain-text reader.

---

## PLINK 1 BED/BIM/FAM

EasyHap 1.3 supports a PLINK 1 binary trio:

```text
cohort.bed
cohort.bim
cohort.fam
```

Use the common prefix:

```bash
easyhap analyze --bfile cohort --region 1:100000-200000 --mode genotype
```

You may also supply any member path:

```bash
easyhap analyze --bfile cohort.bed --region 1:100000-200000 --mode genotype
```

EasyHap removes `.bed`, `.bim`, or `.fam` and derives the common prefix.

Requirements and behavior:

- all three files must exist;
- BED must use the current SNP-major PLINK binary layout;
- PLINK input is biallelic and unphased, so only `genotype`/legacy `inbred` mode is supported;
- EasyHap builds a chromosome/position index from BIM and seeks directly to the relevant BED records for regional analysis;
- in batch analyses, the PLINK reader/index is built once and reused across regions;
- FAM IID values are used as sample IDs; if duplicate IIDs require disambiguation, the reader can use `FID:IID`-style identifiers internally;
- internally, BIM allele 2 is represented as REF-index 0 and allele 1 as ALT-index 1 to match PLINK's VCF-export convention. This should not be interpreted as proof that BIM allele 2 is the ancestral/reference-genome allele.

`easyhap prepare` remains a VCF/BCF preprocessing command; PLINK is supported by `easyhap analyze`.

---

## Region file: `regions.tsv`

`regions.tsv` is TAB-delimited, normally without a header:

```text
chromosome<TAB>start<TAB>end
```

Example:

```text
Chr01	100000	120000
Chr05	250000	275000
```

Coordinates are interpreted as inclusive genomic start/end positions. Blank lines and lines beginning with `#` are ignored.

Use:

```bash
easyhap analyze --vcf test.vcf --region-file regions.tsv --outdir results
```

For a single interval:

```bash
easyhap analyze --vcf test.vcf --region Chr01:100000-120000 --outdir results
```

Use literal TAB characters rather than spaces in `regions.tsv`.

---

## Group file: `sample_group.tsv`

The historical two-column TAB-delimited format remains supported:

```text
sample<TAB>group
```

For geographic haplotype visualization, columns 3 and 4 may contain latitude and longitude, with an optional location label in column 5:

```text
sample<TAB>group<TAB>latitude<TAB>longitude<TAB>location
```

Example:

```text
#sample	group	latitude	longitude	location
C001	Cultivar	35.6762	139.6503	Tokyo_Japan
C011	Cultivar	40.1106	-88.2073	Urbana_USA
```

Requirements:

- sample IDs must match genotype-source sample IDs;
- latitude and longitude must be supplied together;
- latitude must be between `-90` and `90`;
- longitude must be between `-180` and `180`;
- lines beginning with `#` are ignored;
- if the group file is omitted, all samples are assigned to group `All`.

---

## Trait file: `traits.tsv`

The trait table is TAB-delimited and **has a header**. The first column contains sample/accession IDs; remaining columns are quantitative traits.

Example:

```text
Accession	Plant_height	Seed_weight
C001	82.1	16.4
C002	91.7	18.2
```

Use all numeric traits:

```bash
--traits traits.tsv
```

or choose specific columns:

```bash
--traits traits.tsv --trait-cols Plant_height,Seed_weight
```

Non-numeric values are treated as missing for that trait.

---

## GFF3/GTF annotation

Use:

```bash
--gff annotation.gff3
```

Gene/transcript/exon/CDS/UTR features are used for strand-aware gene structure visualization. A GFF3/GTF is also required when `--gene-feature` is set to `exon`, `intron`, `cds`, or `utr`.

Chromosome/sequence IDs in the annotation must match the genotype input and region definition.

---

## Reviewer-validation example datasets

The v1.3 repository includes synthetic validation examples covering, among other cases:

- unphased diploid genotype analysis;
- high- and low-heterozygosity diploids;
- phased heterozygous copy-resolved analysis;
- large deletions and downstream absence;
- autotetraploid genotypes;
- subgenome-separated allotetraploid examples;
- multiallelic and overlapping records;
- PLINK BED/BIM/FAM input.

These datasets are useful for verifying installation and learning which mode is appropriate before applying EasyHap to large population datasets.
