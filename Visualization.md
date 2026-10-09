# Visualization

EasyHap creates publication-oriented plots in `pdf`, `svg` and high-resolution `png` formats. Three workflows have different levels of visualization.

## Regional `analyze --plot`

```bash
easyhap analyze --vcf cohort.vcf.gz --region Chr4:4070000-4090000 \
  --group groups.tsv --traits traits.tsv --gff annotation.gff3 \
  --plot --plot-format pdf,svg,png \
  --plot-hap-level hap --plot-min-count 10 \
  --hap-palette '#4E79A7,#F28E2B,#E15759,#76B7B2' \
  --ld-cmap viridis --outdir plots
```

Regional figures can include a class-level REF/ALT heatmap, strand-aware gene structure + heatmap, gene + inverted-triangle LD, group pie and stacked-bar charts, trait boxplots, geographic plots (if sample coordinates are supplied), and a minimum-spanning network. `--cell-text auto|always|never` controls in-cell allele/base labels. Short, compact connectors link gene variants to haplotype heatmap columns in the updated layouts.

### Allele and class color controls

| Parameter | Purpose |
|---|---|
| `--ref-color` | Reference-state cell color; default `#70AD47` |
| `--alt-color` | Alternate-state color; default `#4472C4` |
| `--missing-color` | Unknown GT (`N`); default `#D9D9D9` |
| `--absence-color` | Structural absence (`ABS`); default `#FFFFFF` |
| `--palette` | Compact REF,ALT[,MISSING] palette |
| `--hap-palette` | Consistent class colors in group/trait charts |
| `--ld-cmap` | Matplotlib colormap for LD plot |

`--plot-hap-level cluster` shows similarity clusters instead of individual classes. `--plot-min-count N` controls eligible displayed classes and, in the updated analyze build, tested/candidate classes too.

## All samples: `easyhap heatmap`

```bash
easyhap heatmap --indir plots --region Chr4:4070000-4090000 \
  --group groups.tsv --cluster-method average \
  --plot-format pdf,png
```

The all-sample plot retains accession-level rows and colors genotype states instead of showing only distinct classes. Optional clustering occurs within groups. `--het-color` controls heterozygous state color. See [[Heatmap Command]].

## Multi-region `aggregate`

```bash
easyhap aggregate --indir plots \
  --regions 'Chr4:4070000-4090000,Chr10:100000-120000' \
  --traits traits.tsv --plot-format pdf,png --outdir combined_plots
```

Combination summaries and trait boxplots use shared class colors. The `aggregate` thresholds distinguish displayed frequency classes from test/candidate eligibility; see [[Aggregate Command]].

Use PDF/SVG for editing in vector graphics software. Charts and rank labels communicate association, not experimental proof of function.
