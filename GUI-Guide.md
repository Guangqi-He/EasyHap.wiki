# GUI Guide

EasyHap provides a Tkinter-based graphical interface for users who prefer not to assemble command-line options manually.

Launch it with:

```bash
easyhap-gui
```

or:

```bash
python easyhap_gui.py
```

> **Figure placeholder:** Full EasyHap GUI screenshot.

The GUI is organized into three tabs: **Inputs**, **Analysis**, and **Visualization**.

## Inputs tab

> **Figure placeholder:** Inputs tab screenshot.

### Phased VCF / VCF.GZ / BCF

Select the main variant file, for example:

```text
demo_diploid_multiallelic.vcf
```

### Region

Enter one interval in `chrom:start-end` format.

### Region file

Alternatively select:

```text
regions.tsv
```

Provide exactly one of **Region** or **Region file** in the GUI.

### Sample group

Optional:

```text
sample_group.tsv
```

If omitted, all VCF samples are assigned to `All`.

### Trait table

Optional:

```text
traits.tsv
```

### GFF/GTF annotation

Optional:

```text
demo.gff3
```

Used for gene structure visualization.

### Output directory

Choose the folder for EasyHap results.

---

## Analysis tab

> **Figure placeholder:** Analysis tab screenshot.

### Mode

Options:

```text
inbred
hybrid
```

See [Inbred and Hybrid Modes](Inbred-and-Hybrid-Modes).

### Heterozygous-site encoding

Used in `inbred` mode:

```text
slash
iupac
missing
```

### Minimum variants per region

Default: `2`.

Regions below this threshold are skipped.

### Cluster distance threshold

Default: `0.15`.

Controls haplotype sequence clustering.

### Fisher groups

Optional comma-separated pair of group labels, for example conceptually:

```text
<GroupA>,<GroupB>
```

The labels must exist in `sample_group.tsv`.

### Fisher alpha

Required when Fisher filtering is intended.

### Adjustment

Options:

```text
none
bh
```

### Calculate LD r²

Enabled by default.

Disable it to skip both the LD matrix and LD heatmap.

### Write processed allele/genotype tables

Enabled by default.

Disable it if `ProcessedVariants.tsv` and `SampleGenotypeTokens.tsv` are not needed.

---

## Visualization tab

> **Figure placeholder:** Visualization tab screenshot.

### Generate standalone publication figures

Controls whether plots are produced.

### Figure formats

Examples:

```text
pdf
pdf,svg
pdf,svg,png
```

### Plot level

Options:

```text
hap
cluster
```

### Minimum displayed class count

Equivalent to `--plot-min-count`.

This controls displayed classes rather than the core haplotype reconstruction.

### Trait columns

Comma-separated trait columns. Leave blank to use all available trait columns.

### Haplotype heatmap REF / ALT / Missing colors

These three color settings affect allele-state heatmaps only.

### Haplotype color palette

A comma-separated list of colors shared by:

- group pie charts
- group stacked barplots
- trait boxplots

Example:

```text
#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F
```

### LD heatmap palette

Enter a Matplotlib colormap name, for example:

```text
viridis
magma
coolwarm
RdYlBu_r
```

## Run and log panel

Click **Run EasyHap** to start the workflow.

The text panel reports runtime messages. The full batch record is also written to `EasyHap.log` in the selected output directory.

## GUI versus CLI

The GUI calls the same EasyHap analysis functions as the command-line interface. The CLI is preferable for scripted or large batch workflows, while the GUI is convenient for interactive use and Windows desktop workflows.
