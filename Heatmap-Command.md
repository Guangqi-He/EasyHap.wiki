# `easyhap heatmap`

Create an **all-sample haplotype/genotype color heatmap** from previously generated `easyhap analyze` tables, with group annotation and within-group clustering. This is separate from the class-level heatmap produced by `analyze --plot`.

## Examples

```bash
# One region
easyhap heatmap --indir EasyHap_results \
  --region Chr1:100-500 --group groups.tsv \
  --cluster-method average --plot-format pdf,png \
  --outdir all_sample_heatmaps

# Several regions
easyhap heatmap --indir EasyHap_results \
  --region-file regions.tsv --plot-format svg
```

A `--region-file` can contain one region label (`Chr1:100-500`) per line or three columns (`Chr1 100 500`). If only one analyzed region is present and `--region` is omitted, the command can select it automatically.

## Options

| Option | Default | Purpose |
|---|---|---|
| `--indir` | `EasyHap_results` | Prior analyze results |
| `--region` / `--region-file` | auto or — | Requested region(s) |
| `--group` | HapGroup annotation | Optional sample-group file |
| `--outdir` | same as input directory | Figure output directory |
| `--plot-format` | `pdf` | Comma-separated `pdf,svg,png` |
| `--cluster-method` | `average` | `average`, `complete`, `single`, `ward` |
| `--ref-color`, `--alt-color`, `--het-color` | built in | Allele-state color controls |
| `--missing-color`, `--absence-color` | built in | Unknown `N` vs structural absence `ABS` |
| `--palette`, `--hap-palette` | built in | Compact allele palette / sample-group annotation palette |

The heatmap renders allele/genotype states by color rather than printing all letters in large matrices. Missing and structural absence are distinct. A group label is annotation, not an adjustment for ancestry.

**Output:** `<region>.AllSampleHaplotypeHeatmap.pdf` (or SVG/PNG).

See [[Visualization]], [[Input Files]] and [[Output Files]].
