EasyHap provides a Tkinter-based graphical interface for users who prefer not to assemble command-line options manually.

Launch it with:

```bash
easyhap-gui
```

or:

```bash
python easyhap_gui.py
```

The GUI is organized into three tabs: **Inputs**, **Analysis**, and **Visualization**.

## Inputs tab

![EasyHap GUI](images/GUI.png)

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

The historical two-column `sample/group` format remains supported. Columns 3 and 4 may optionally contain latitude and longitude, and column 5 may contain a location label. When valid coordinates are present, the Visualization tab can generate geographic haplotype maps.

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

Used for strand-aware gene structure visualization and, when a non-`all` gene feature is selected, for filtering the variants that enter haplotype analysis.

### Output directory

Choose the folder for EasyHap results.

---

## Analysis tab

![EasyHap GUI2](images/Analysis.png)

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

### Gene feature used for variant analysis

Options:

```text
all
exon
intron
cds
utr
```

Default: `all`.

Selecting `exon`, `intron`, `cds`, or `utr` restricts the variants used for haplotype reconstruction to that feature of the primary overlapping gene. These choices require a GFF3/GTF file. Filtering occurs before haplotype reconstruction, population statistics, trait association, and LD analysis.

---

## Visualization tab

![EasyHap GUI3](images/vis.png)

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
- geographic haplotype pie/bar maps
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

### Allele text in heatmap cells

Options:

```text
auto
always
never
```

`auto` is recommended and uses dynamically calculated font sizes. Labels are hidden automatically when cells become too small for readable text. `always` forces labels and `never` hides them.

### Geographic haplotype map

Options:

```text
auto
pie
bar
both
none
```

`auto` generates a pie-chart map when the selected sample-group file contains valid latitude and longitude columns.

### Generate minimum-spanning haplotype network

Enabled by default when figures are generated.

The network shows relationships among unique haplotypes, with node size representing haplotype copy count, node sectors representing biological-group composition, and edge labels representing the number of differing variant states.

Disable this option when network output is not required.

---

## Run and log panel

Click **Run EasyHap** to start the workflow.

The text panel reports runtime messages. The full batch record is also written to `EasyHap.log` in the selected output directory.

## GUI versus CLI

The GUI calls the same EasyHap analysis functions as the command-line interface. The CLI is preferable for scripted or large batch workflows, while the GUI is convenient for interactive use and Windows desktop workflows.
