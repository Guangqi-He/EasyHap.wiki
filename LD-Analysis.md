# LD Analysis

EasyHap computes pairwise linkage disequilibrium among selected regional markers using dosage-based `r²`. LD and its plots can be disabled with `--no-ld`.

```bash
easyhap analyze --vcf cohort.vcf.gz \
  --region Chr4:4070000-4090000 --gff annotation.gff3 \
  --plot --ld-cmap viridis --outdir LD_results
```

## Outputs

- `*.LD_r2_matrix.tsv`, `*.LD_pairs.tsv`: pairwise any-ALT dosage r².
- `*.LD_allele_r2_matrix.tsv`, `*.LD_allele_pairs.tsv`: individual ALT dosage correlations where supported.
- `*.GeneLD.pdf` or other corresponding LD plot suffix: inverted-triangle LD heatmap aligned with a gene structure panel when relevant annotation is available.

## Interpretation

Unknown states, partially missing calls and deletion-masked markers are excluded from the respective pairwise LD calculation where necessary. Monomorphic sites or sites with insufficient observations can produce undefined LD rather than a fabricated zero. Multiallelic sites are richer than the any-ALT summary, so inspect per-ALT LD outputs if alternate alleles are biologically different.

Because LD calculations use the **retained** marker set, `--variant-list`, gene-feature filtering, `--max-missing`, `--min-maf`, or Fisher filtering can change an LD block's appearance. For selfing organisms, long-range LD may arise from history, selfing and population structure; it does not automatically imply direct functional interaction.

See [[Analyze Command]], [[Input Files]] and [[Visualization]].
