# `easyhap analyze`

`easyhap analyze` runs the complete regional genotype/haplotype workflow: variant loading, optional filtering, reconstruction, population statistics, trait association, LD, sequence export, visualization, logging, and performance recording.

## Syntax

VCF/BCF input:

```bash
easyhap analyze --vcf <VCF> (--region <REGION> | --region-file <TSV>) [options]
```

PLINK input:

```bash
easyhap analyze --bfile <PREFIX> (--region <REGION> | --region-file <TSV>) [options]
```

Provide exactly one genotype source (`--vcf` or `--bfile`) and exactly one region source (`--region` or `--region-file`).

## Typical VCF example

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --traits traits.tsv \
  --gff demo.gff3 \
  --mode genotype \
  --plot \
  --plot-format pdf,png \
  --outdir EasyHap_results
```

## Typical PLINK example

```bash
easyhap analyze \
  --bfile plink_toy \
  --region Chr1:1-5000 \
  --mode genotype \
  --plot \
  --outdir plink_results
```

## Required genotype source

| Option | Description |
|---|---|
| `--vcf` | VCF, VCF.GZ, or BCF. Phasing is required only for heterozygous genotypes in `copy` mode. Mutually exclusive with `--bfile`. |
| `--bfile` | PLINK 1 BED/BIM/FAM common prefix, or path to any member of the trio. Supported only in phase-independent `genotype` mode. Mutually exclusive with `--vcf`. |

## Required region source

| Option | Description |
|---|---|
| `--region` | One interval in `chrom:start-end` format |
| `--region-file` | TAB-delimited batch file containing chromosome, start, and end |

## Output directory

| Option | Default | Description |
|---|---|---|
| `--outdir` | `EasyHap_results` | Directory receiving analysis outputs, `EasyHap.log`, and `EasyHap.performance.tsv` |

## Optional biological inputs

| Option | Description |
|---|---|
| `--group` | TAB-delimited sample/group file. Optional columns 3–5 can contain latitude, longitude, and location. If omitted, all samples are assigned to `All`. |
| `--traits` | TAB-delimited trait table with a header; first column is sample/accession |
| `--trait-cols` | Comma-separated subset of trait columns; if omitted, all usable trait columns are analyzed |
| `--gff` | GFF3/GTF annotation for strand-aware gene structure visualization and `--gene-feature` filtering |

## Analysis options

| Option | Default | Description |
|---|---|---|
| `--mode {genotype,copy,inbred,hybrid}` | `genotype` | `genotype`: phase-independent multilocus state; `copy`: chromosome-copy-resolved haplotypes. `inbred` and `hybrid` are compatibility aliases. |
| `--hetero-policy {slash,iupac,missing}` | `slash` | Heterozygous-site representation in genotype/inbred mode |
| `--min-variants` | `2` | Regions with fewer retained variants are skipped |
| `--cluster-threshold` | `0.15` | Maximum sequence distance used to connect reconstructed states into clusters |
| `--fisher-groups` | — | Two comma-separated groups for optional pre-reconstruction Fisher filtering |
| `--fisher-alpha` | — | Significance threshold for Fisher filtering |
| `--fisher-adjust {none,bh}` | `none` | No correction or Benjamini-Hochberg correction |
| `--vcf-backend {auto,cyvcf2,pysam,plain}` | `auto` | VCF reader backend; applies to `--vcf`, not PLINK input |
| `--no-ld` | off | Disable LD matrix calculation and LD plot |
| `--no-processed` | off | Disable processed allele/genotype token tables |
| `--gene-feature {all,exon,intron,cds,utr}` | `all` | Restrict retained variants to the selected feature of the primary overlapping gene; non-`all` choices require `--gff` |

## Mode behavior

### `--mode genotype` — default

Accepts phased or unphased VCF/BCF. Allele order is canonicalized, so `0/1` and `1/0` do not become different multilocus states. PLINK input uses this mode.

### `--mode copy`

Reconstructs one haplotype per chromosome copy. If a heterozygous GT is unphased, EasyHap stops with an informative error rather than treating slash-delimited allele order as phase.

```bash
easyhap analyze --vcf phased.vcf.gz --region Chr1:1-50000 --mode copy --outdir copy_results
```

See [Genotype and Copy Modes](Inbred-and-Hybrid-Modes).

## Structural absence and overlapping variants

Version 1.3 distinguishes:

```text
N    ordinary missing GT
ABS  structural/genomic absence
```

Spanning-deletion `*` is represented as `ABS`. When an explicit deletion/PAV with a known interval is supported by the genotype, markers inside the deleted interval may also be masked as `ABS` for the affected sample/copy.

Overlapping records are retained and described in:

```text
*.VariantOverlap.tsv
```

This includes same-start, nested/overlapping, and deletion-contained relationships.

## Fisher filtering

Fisher filtering is performed **before reconstruction**.

For each variant, each sample is classified as REF-only or ALT-present. A two-sided Fisher exact test compares the two groups specified with `--fisher-groups`.

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --fisher-groups "<GroupA>,<GroupB>" \
  --fisher-alpha 0.05 \
  --fisher-adjust bh \
  --outdir filtered_results
```

All non-reference allele indices count as ALT-present for this filter. If too few variants remain, the region is skipped and the reason is recorded in `EasyHap.log`.

## Gene-feature filtering

Use `--gene-feature` to restrict variants before reconstruction:

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region ChrDemo:900-2900 \
  --gff demo.gff3 \
  --gene-feature exon \
  --plot \
  --outdir exon_results
```

Supported values:

- `all` — all retained regional variants; default
- `exon`
- `intron` — inferred from gene span after subtracting exonic intervals
- `cds`
- `utr`

The primary overlapping gene/transcript is selected for this filter. Because filtering occurs before reconstruction, it can change downstream haplotypes/classes, population statistics, traits, LD, and plots.

Successful non-`all` filtering writes:

```text
*.GeneFeatureFilter.tsv
```

## Visualization options

| Option | Default | Description |
|---|---|---|
| `--plot` | off | Generate standalone figures |
| `--plot-format` | `pdf` | Comma-separated formats: `pdf`, `svg`, `png` |
| `--plot-hap-level {hap,cluster}` | `hap` | Plot individual reconstructed states/haplotypes or clusters |
| `--plot-min-count` | `1` | Minimum class count retained in displayed plots |
| `--cell-text {auto,always,never}` | `auto` | Control allele/base labels in heatmap cells |
| `--palette` | — | Compact `REF,ALT[,MISSING]` heatmap palette |
| `--ref-color` | `#70AD47` | REF heatmap cell color |
| `--alt-color` | `#4472C4` | ALT heatmap cell color |
| `--missing-color` | `#D9D9D9` | Missing-GT (`N`) heatmap color |
| `--absence-color` | `#FFFFFF` | Structural-absence (`ABS`) heatmap color |
| `--hap-palette` | built-in | Comma-separated class colors shared by composition and trait plots |
| `--ld-cmap` | `viridis` | Matplotlib colormap for LD heatmaps |
| `--map-style {auto,pie,bar,both,none}` | `auto` | Geographic haplotype overlay style when coordinates are available |
| `--no-network` | off | Disable minimum-spanning network output |

## Batch behavior

With `--region-file`, regions are processed independently. Low-information intervals are skipped without terminating the whole batch when the skip condition is variant/filter related.

Processing status is recorded in:

```text
EasyHap.log
```

## Performance recording

Every `analyze` run records run-level performance in:

```text
EasyHap.performance.tsv
```

Fields include:

```text
Timestamp
OS
Backend
Status
Samples
Completed_regions
Retained_variants
Runtime_s
Peak_RAM_GB
```

`Runtime_s` is wall-clock time measured inside the analysis call; GUI parameter-entry time is not included. `Peak_RAM_GB` records the maximum resident memory/working-set usage observed for the EasyHap process tree during the same analysis window.

The CLI also prints runtime, peak RAM, and the performance-record path at the end of a run.

## Full example

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --traits traits.tsv \
  --gff demo.gff3 \
  --mode genotype \
  --plot \
  --plot-format pdf,svg,png \
  --hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F" \
  --ld-cmap coolwarm \
  --outdir complete_results
```

See [Output Files](Output-Files) for generated files.
