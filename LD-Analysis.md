# LD Analysis

EasyHap calculates pairwise linkage disequilibrium as dosage-based $r^2$ for retained variants in each region.

LD is enabled by default and can be disabled with:

```text
--no-ld
```

## Example

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --gff demo.gff3 \
  --plot \
  --outdir ld_results
```

## ALT dosage

For each variant/sample, EasyHap calculates ALT dosage as the fraction of called chromosome copies carrying any non-reference allele:

$$
d = \frac{\text{number of called ALT copies}}{\text{number of called copies}}
$$

Examples:

- haploid REF: `0`
- haploid ALT: `1`
- diploid `0/1`: `0.5`
- diploid `1/1`: `1`
- triploid `0/1/1`: `2/3`

At multiallelic sites, allele indices greater than zero are collapsed into the ALT category **for LD dosage only**. Haplotype/genotype reconstruction itself retains allele-specific identity.

## Pairwise $r^2$

For variants $i$ and $j$:

$$
r^2 = \mathrm{cor}(d_i,d_j)^2
$$

A finite pairwise value requires jointly called samples and non-zero dosage variance at both variants. Values are constrained to 0–1.

## Structural absence note

`ABS` is a structural/genomic state used in reconstruction. LD remains an ALT-dosage calculation based on the underlying variant genotypes; downstream deletion masking is not intended to create dozens of independent LD events from one structural deletion.

## LD matrix output

```text
*.LD_r2_matrix.tsv
```

Rows and columns are labeled by chromosome/position. EasyHap does not create a separate `LD_r2_pairs.tsv` output.

## LD heatmap

With `--plot`:

```text
*.LD_r2_Heatmap.<format>
```

When GFF3/GTF annotation is supplied, the figure can include:

- a strand-aware gene structure track;
- variant positions/connectors;
- an inverted-triangle $r^2$ matrix;
- an $r^2$ colorbar.

Negative-strand gene structures are displayed in strand-aware 5′→3′ orientation.

## LD colormap

Use a Matplotlib colormap:

```bash
--ld-cmap magma
```

Common examples:

```text
viridis
magma
plasma
inferno
coolwarm
RdYlBu_r
```

Default: `viridis`.

## Interpretation

LD is statistical association between variant dosages. High $r^2$ does not establish that either variant is causal.
