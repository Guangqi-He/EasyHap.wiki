# `easyhap analyze`

`easyhap analyze` runs the complete regional haplotype workflow.

## Syntax

```bash
easyhap analyze --vcf <VCF> (--region <REGION> | --region-file <TSV>) [options]
```

A VCF/BCF and one region source are required.

## Example

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --gff demo.gff3 --mode inbred --plot --plot-format pdf,svg --outdir EasyHap_results
```

## Required inputs

| Option | Description |
|---|---|
| `--vcf` | Phased VCF, VCF.GZ, or BCF file |
| `--region` | One interval in `chrom:start-end` format |
| `--region-file` | TAB-delimited batch file containing `chrom`, `start`, and `end` |

Use `--region` or `--region-file` as the region source.

## Output directory

| Option | Default | Description |
|---|---|---|
| `--outdir` | `EasyHap_results` | Directory receiving analysis outputs |

## Optional biological inputs

| Option | Description |
|---|---|
| `--group` | TAB-delimited sample/group file without a header. If omitted, all VCF samples are assigned to `All`. |
| `--traits` | TAB-delimited trait table with a header; first column is sample/accession |
| `--trait-cols` | Comma-separated subset of trait columns; if omitted, all available trait columns are analyzed |
| `--gff` | GFF3/GTF annotation for strand-aware gene structure visualization |

## Analysis options

| Option | Default | Description |
|---|---|---|
| `--mode {inbred,hybrid}` | `inbred` | Haplotype reconstruction strategy |
| `--hetero-policy {slash,iupac,missing}` | `slash` | Encoding of heterozygous sites in `inbred` mode |
| `--min-variants` | `2` | Regions with fewer retained variants are skipped |
| `--cluster-threshold` | `0.15` | Maximum pairwise sequence distance used to connect haplotypes into clusters |
| `--fisher-groups` | — | Two group names for optional pre-haplotype Fisher filtering |
| `--fisher-alpha` | — | Significance threshold for Fisher filtering |
| `--fisher-adjust {none,bh}` | `none` | No correction or Benjamini-Hochberg correction |
| `--vcf-backend {auto,cyvcf2,pysam,plain}` | `auto` | VCF reader backend |
| `--no-ld` | off | Disable LD matrix calculation and LD plot |
| `--no-processed` | off | Disable processed allele/genotype token tables |

### Fisher filtering

Fisher filtering is performed **before haplotype reconstruction**.

For each variant and each sample, EasyHap classifies the sample as:

- REF-only, or
- ALT-present, if any called allele is non-reference.

A two-sided Fisher exact test compares ALT presence between the two groups specified by `--fisher-groups`.

Example syntax:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --fisher-groups "<GroupA>,<GroupB>" --fisher-alpha 0.05 --fisher-adjust bh --outdir filtered_results
```

Replace `<GroupA>` and `<GroupB>` with two labels that occur in `sample_group.tsv`.

If Fisher filtering leaves fewer than `--min-variants` variants, the region is skipped and the reason is written to `EasyHap.log`.

## Visualization options

| Option | Default | Description |
|---|---|---|
| `--plot` | off | Generate standalone figures |
| `--plot-format` | `pdf` | Comma-separated figure formats: `pdf`, `svg`, `png` |
| `--plot-hap-level {hap,cluster}` | `hap` | Display individual haplotypes or haplotype clusters |
| `--plot-min-count` | `1` | Minimum displayed haplotype/cluster count |
| `--palette` | — | Compact `REF,ALT[,MISSING]` allele-heatmap palette |
| `--ref-color` | `#70AD47` | REF cell color |
| `--alt-color` | `#4472C4` | ALT cell color |
| `--missing-color` | `#D9D9D9` | Missing-state cell color |
| `--hap-palette` | built-in | Comma-separated colors shared by pie, stacked-bar, and trait boxplots |
| `--ld-cmap` | `viridis` | Matplotlib colormap used for the LD heatmap |

### Important: `--plot-min-count`

`--plot-min-count` controls which classes are **displayed in plots**. It does not re-run or redefine the underlying haplotype reconstruction.

The `n=` values displayed under group composition plots refer to the samples represented by the displayed classes after this plotting filter.

## Batch behavior

When `--region-file regions.tsv` is used, EasyHap processes each interval independently. Regions with insufficient retained variants are skipped rather than stopping the entire batch.

Processing status is written to:

```text
EasyHap.log
```

## Full example with custom palettes

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --gff demo.gff3 --mode inbred --plot --plot-format pdf,svg,png --hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F" --ld-cmap coolwarm --outdir complete_results
```

See [Output Files](Output-Files) for the generated files.
