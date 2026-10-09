# Input Files

`analyze` accepts **exactly one** genotype source: `--vcf`, `--bfile`, `--pfile`, or `--hmp`. One region source (`--region` or `--region-file`) is normally supplied; the updated CLI also permits `--variant-list` alone to define a variant-based selection.

## Genotype sources

| Input | CLI option | Notes |
|---|---|---|
| VCF, BGZF VCF.GZ, BCF | `--vcf FILE` | FORMAT/GT; haploid to polyploid; phase sets from PS where available |
| PLINK 1 BED/BIM/FAM | `--bfile PREFIX` | Biallelic, unphased diploid hard calls; genotype mode only |
| PLINK 2 PGEN/PVAR/PSAM | `--pfile PREFIX` | Genotype-mode hard calls; compressed metadata supported; no inferred phase |
| HapMap HMP/HMP.GZ | `--hmp FILE` | Diploid letter/IUPAC or explicit allele vectors; only use copy mode if phase is explicit and consistent |

For PLINK inputs, pass the common prefix, such as `cohort`, rather than only a `.pgen` file. Corresponding `.pvar[.gz]` and `.psam[.gz]` (or supported equivalent metadata) must exist. A recent Windows executable may use bundled PLINK 2 to convert **requested regional subsets** into temporary VCF for reading; Linux may use direct reading or an installed PLINK according to the build.

`genotype` mode canonicalizes unordered alleles while retaining copy count/dosage with the default `--hetero-policy slash`: `0/1` equals `1/0`, but `0/.` is different from `0/0`. `copy` mode rejects unphased informative heterozygous calls and incompatible phase blocks; it does not invent haplotype phase.

### Preparing a phased VCF

EasyHap itself does **not** phase the input. For diploid statistical phasing you may use Beagle, and for read-backed data WhatsHap (including `polyphase` for appropriate polyploids):

```bash
java -Xmx32g -jar beagle.27Feb25.75f.jar gt=input.vcf.gz out=phased nthreads=16
whatshap phase --reference reference.fa -o phased.vcf.gz input.vcf.gz input.bam
whatshap polyphase input.vcf.gz input.bam --ploidy 4 \
  --reference reference.fa -o phased_polyploid.vcf.gz
```

For large phased diploid studies SHAPEIT5 is another option, where a suitable map is available. Choose a phasing method appropriate to the biological dataset; do not infer structural-variant phase solely from phased neighboring SNPs.

HapMap `B/D/H/V` ambiguity codes do not determine a unique diploid allele pair and are rejected rather than guessed in the 1.5 reader.

## Region input

A single region is **1-based and inclusive**:

```text
Chr1:100000-120000
```

For batch analysis, use `--region-file regions.tsv`:

```text
Chr1	100000	120000
Chr2	230000	245000
```

## Variant-list input

`--variant-list`, `-l`, and `--var-list` are aliases. Supply a text/option value containing IDs or positional selectors:

```text
rs001
Chr1:100015
Chr1_100200
Chr2	230050
```

A coordinate-qualified entry matches its chromosome and coordinate. A bare numeric position has no chromosome disambiguation, so it should generally be combined with a regional constraint. Separate command-line selections may also be provided in the supported comma/whitespace-separated form. The region and variant filters are applied together (intersection); selectors **within** the list use union matching.

The variant-list itself does **not** build a random-access index. With indexed BGZF VCF/BCF and `--region`, `bcftools`/`cyvcf2`/`pysam` can retrieve the region without scanning the whole VCF; EasyHap then applies the ID/position filter. Without an indexed region, performance depends on the selected backend and file format.

## Group file

TAB-delimited, usually without a header:

```text
Sample01	Cultivar	34.3	113.4	Henan
Sample02	Landrace	40.2	116.3	Beijing
```

Columns 1-2 are sample and group; optional columns 3-5 are latitude, longitude, and location. Sample IDs must match those in genotype input.

## Trait file

TAB-delimited with a header; first column is sample/accession identifier:

```text
Sample	Height	Disease
Sample01	81.2	2.1
Sample02	74.0	3.8
```

Use `--traits traits.tsv --trait-cols Height,Disease` to select traits. For `aggregate`, explicitly supplying `--traits` takes priority over trait columns embedded in analyze outputs.

## GFF3/GTF

Use `--gff annotation.gff3` to draw gene structures and enable `--gene-feature exon|intron|cds|utr`. Parent/transcript relationships are used to assign gene features; unannotated flanking sequence is not automatically called an intron.

## Missing versus structural absence

`N` means unknown genotype state; `ABS` means sample-supported genomic absence. A deletion-containing interval is not by itself sufficient to mark every sample as absent. See [[Haplotype Analysis]].
