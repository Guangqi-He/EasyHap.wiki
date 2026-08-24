# LD Analysis

EasyHap calculates pairwise linkage disequilibrium as dosage-based $r^2$ for the retained variants in each region.

LD is enabled by default in `easyhap analyze` and can be disabled with:

```text
--no-ld
```

## Example

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --gff demo.gff3 --plot --outdir ld_results
```

## ALT dosage

For each variant and sample, EasyHap calculates ALT dosage as the fraction of called chromosome copies carrying a non-reference allele:

$$
d = \frac{\text{number of called ALT copies}}{\text{number of called copies}}
$$

Examples:

- haploid REF: `0`
- haploid ALT: `1`
- diploid `0/1`: `0.5`
- diploid `1/1`: `1`
- triploid `0/1/1`: `2/3`

At multiallelic sites, all allele indices greater than zero are treated as non-reference for LD dosage.

## Pairwise r²

For variants $i$ and $j$:

$$
r^2 = \mathrm{cor}(d_i,d_j)^2
$$

The calculation uses samples with finite dosage at both variants.

EasyHap reports a finite pairwise value only when:

- at least three samples are jointly called, and
- both dosage vectors have non-zero variance.

Values are constrained to the interval 0–1.

## LD matrix output

Output:

```text
*.LD_r2_matrix.tsv
```

Rows and columns are labeled by `chromosome:position`.

EasyHap 1.1.0 does **not** output a separate `LD_r2_pairs.tsv` file.

## LD heatmap

With `--plot`, EasyHap produces an inverted-triangle LD heatmap:

```text
*.LD_r2_Heatmap.pdf
```

When `demo.gff3` is supplied, the figure contains:

- a gene structure track above the heatmap
- variant positions
- connectors from gene-track variant locations to LD positions
- an inverted-triangle $r^2$ matrix
- an $r^2$ colorbar

For negative-strand genes, the gene model and variant order are displayed in strand-aware 5′→3′ orientation.

> **Figure placeholder:** Gene structure + inverted-triangle LD heatmap.

## Change the LD color palette

Use a Matplotlib colormap name:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --gff demo.gff3 --plot --ld-cmap magma --outdir ld_magma_results
```

Common examples include:

```text
viridis
magma
plasma
inferno
coolwarm
RdYlBu_r
```

The default is:

```text
viridis
```

If an unrecognized colormap name reaches the plotting routine, EasyHap falls back to `viridis`.

## Interpretation note

LD reflects statistical association between variant dosages. High $r^2$ does not prove that either variant is causal.
