# GUI Guide

EasyHap provides a Tkinter graphical interface for users who prefer not to assemble command-line options manually. EasyHap 1.3 adds **VCF/BCF versus PLINK input selection**, explicit `genotype`/`copy` mode semantics, structural-absence color control, and run-level performance reporting.

Launch from an installed Python package:

```bash
easyhap-gui
```

or:

```bash
python easyhap_gui.py
```

On Windows, the standalone v1.3 release can be started directly with `EasyHap.exe` without a separate Python installation.

The GUI is organized into **Inputs**, **Analysis**, and **Visualization** tabs.

## Inputs tab

<p align="center">
  <img src="images/GUI.png" width="700" alt="EasyHap GUI Inputs tab">
</p>

### Genotype source

EasyHap 1.3 provides a selector for:

```text
VCF / VCF.GZ / BCF
PLINK 1 BED / BIM / FAM
```

#### VCF/BCF

Select the variant file. Phasing is required only if you later choose `copy` mode and heterozygous genotypes are present.

#### PLINK

Browse any one of:

```text
cohort.bed
cohort.bim
cohort.fam
```

The GUI derives the shared prefix automatically. All three files must exist. Because PLINK BED is unphased, the GUI restricts PLINK analysis to genotype/inbred mode.

### Region

Enter one interval in:

```text
chrom:start-end
```

### Region file

Alternatively select a TAB-delimited `regions.tsv`. Use either a single Region or a Region file.

### Sample group

Optional two-column format:

```text
sample<TAB>group
```

Columns 3–5 can optionally store latitude, longitude, and a location label for geographic visualization.

If omitted, all samples are assigned to `All`.

### Trait table

Optional `traits.tsv` with a header. The first column identifies accessions.

### GFF/GTF annotation

Optional annotation used for gene-structure visualization and gene-feature filtering.

### Output directory

Choose the destination for regional outputs plus:

```text
EasyHap.log
EasyHap.performance.tsv
```

---

## Analysis tab

<p align="center">
  <img src="images/Analysis.png" width="700" alt="EasyHap GUI Analysis tab">
</p>

### Mode

For VCF/BCF input, v1.3 supports:

```text
genotype
copy
inbred   # legacy alias of genotype
hybrid   # legacy alias of copy
```

`genotype` is the default. It accepts phased or unphased input and canonicalizes allele order.

`copy` reconstructs one haplotype per chromosome copy and rejects unphased heterozygous GTs.

For PLINK input, only genotype/inbred is available.

### Heterozygous-site encoding

Used by genotype/inbred mode:

```text
slash
iupac
missing
```

### Minimum variants per region

Default: `2`. Regions below this threshold after filtering are skipped.

### Cluster distance threshold

Default: `0.15`.

### Fisher groups / alpha / adjustment

Optional two-group pre-reconstruction filtering. Adjustment choices:

```text
none
bh
```

### Calculate LD r²

Enabled by default. Disable to skip the LD matrix and LD figure.

### Write processed allele/genotype tables

Enabled by default. Disable when `ProcessedVariants.tsv` and `SampleGenotypeTokens.tsv` are not needed.

### Gene feature used for analysis

```text
all
exon
intron
cds
utr
```

Non-`all` values require GFF3/GTF and filter variants before reconstruction.

---

## Visualization tab

<p align="center">
  <img src="images/vis.png" width="700" alt="EasyHap GUI Visualization tab">
</p>

### Generate standalone figures

Equivalent to `--plot`.

### Figure formats

Examples:

```text
pdf
pdf,svg
pdf,svg,png
```

### Plot level

```text
hap
cluster
```

### Minimum displayed class count

Equivalent to `--plot-min-count`. This changes display only, not core reconstruction.

### Trait columns

Comma-separated trait columns; blank uses all usable trait columns.

### Heatmap colors

v1.3 exposes separate controls for:

```text
REF
ALT
missing GT (N)
genomic absence (ABS)
```

Default colors correspond to the CLI defaults:

```text
REF       #70AD47
ALT       #4472C4
Missing   #D9D9D9
ABS       #FFFFFF
```

### Haplotype/class palette

A shared palette is used by group composition plots, geographic maps, trait boxplots, and applicable network sectors.

### LD colormap

Choose a Matplotlib colormap such as `viridis`, `magma`, or `coolwarm`.

### Cell text

```text
auto
always
never
```

### Geographic map style

```text
auto
pie
bar
both
none
```

### Haplotype network

Network generation is enabled with plotting unless explicitly disabled.

---

## Run status and performance

After an analysis, the GUI reports performance values including:

```text
Runtime_s
Peak_RAM_GB
```

and points to:

```text
EasyHap.performance.tsv
```

The measured runtime covers the analysis execution window, not time spent entering parameters in the GUI.

## Common GUI errors

### PLINK + copy mode

Not supported because BED does not encode phase. Switch to genotype mode or use a phased VCF/BCF.

### Copy mode + unphased heterozygous VCF

Phase the VCF externally or use genotype mode.

### No gene plot

Check GFF/GTF chromosome names and overlap with the requested interval.

### No map

Check that latitude and longitude are present and valid in the group file.
