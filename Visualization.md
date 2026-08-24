# Visualization

Add `--plot` to generate standalone publication figures.

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --gff demo.gff3 --plot --plot-format pdf,svg,png --outdir figure_results
```

## Figure formats

Use:

```text
--plot-format pdf
--plot-format pdf,svg
--plot-format pdf,svg,png
```

PNG output is written at high resolution (600 dpi). PDF/SVG are preferable when editable/vector figures are needed.

## Haplotype heatmap

Output:

```text
*.HaplotypeHeatmap.<format>
```

Main features:

- square cells
- black cell borders
- allele text inside each cell
- REF/ALT/missing-state encoding
- haplotype/cluster IDs and counts

> **Figure placeholder:** Standalone haplotype heatmap.

### REF/ALT/missing colors

Defaults:

```text
REF     #70AD47
ALT     #4472C4
Missing #D9D9D9
```

Set them separately:

```bash
--ref-color "#70AD47" --alt-color "#4472C4" --missing-color "#D9D9D9"
```

Or use the compact form:

```bash
--palette "#70AD47,#4472C4,#D9D9D9"
```

## Gene structure + haplotype heatmap

When a compatible GFF3/GTF is supplied:

```text
*.GeneHaplotype.<format>
```

The plot contains:

- a strand-aware gene structure
- UTR blocks in gray by default
- CDS/coding blocks in light blue by default
- black intron backbone
- variant connectors between the gene model and haplotype cells
- gene and heatmap panels aligned to the same plotting width

When CDS annotations are absent, exon records are used as the coding-block fallback.

> **Figure placeholder:** Gene structure + haplotype heatmap.

## Group stacked barplot

Output:

```text
*.GroupStackedBar.<format>
```

The y-axis represents the proportion of displayed classes within each group. The group label includes the displayed sample count (`n=`).

> **Figure placeholder:** Group stacked barplot.

## Group pie chart

Output:

```text
*.GroupPieChart.<format>
```

Each group has a separate pie chart using the same haplotype colors as the stacked barplot and trait boxplots.

> **Figure placeholder:** Group pie charts.

## Trait boxplots

Output pattern:

```text
*.<trait>.TraitBoxplot.<format>
```

Features:

- colored boxes
- no raw scatter-point overlay
- `n=` for each class
- Kruskal-Wallis p-value
- significant BH-adjusted pairwise Mann-Whitney U annotations

> **Figure placeholder:** Trait boxplot.

## Shared haplotype palette

The same palette controls colors in:

- pie charts
- stacked barplots
- trait boxplots

Example:

```bash
--hap-palette "#4E79A7,#F28E2B,#E15759,#76B7B2,#59A14F,#EDC948"
```

Colors are assigned to displayed classes in order. If more classes exist than supplied colors, the palette is reused cyclically.

## LD heatmap palette

Use:

```bash
--ld-cmap magma
```

The parameter accepts a Matplotlib colormap name. Default: `viridis`.

## Haplotype versus cluster plotting

Default:

```text
--plot-hap-level hap
```

Cluster view:

```text
--plot-hap-level cluster
```

The heatmap and applicable class-based plots use the selected level.

## Minimum displayed class count

```text
--plot-min-count 1
```

Increasing this value hides low-count classes from plots. It is a visualization filter and does not redefine the core haplotype reconstruction.

## Suggested figure workflow

For publication work, a practical approach is:

1. Generate PDF and SVG outputs.
2. Select a haplotype palette with sufficient contrast.
3. Use the same palette consistently across pie, stacked-bar, and trait plots.
4. Use an LD colormap appropriate for a continuous 0–1 scale.
5. Edit final labels or panel arrangements in vector-graphics software if needed.
