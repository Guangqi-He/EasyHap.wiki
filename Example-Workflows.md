# Example Workflows

Examples use placeholder file names and coordinates. Adapt them to your reference build, chromosome labels, and inputs.

## A. A single candidate gene with selected variants

```bash
easyhap analyze \
  --vcf soybean.vcf.gz \
  --region Chr04:4072552-4076934 \
  --variant-list curated_variants.tsv \
  --gff soybean.gff3 --group soybean_groups.tsv \
  --traits traits.tsv \
  --mode genotype --max-missing 0.1 --min-maf 0.01 \
  --plot --plot-min-count 30 --plot-format pdf,png \
  --outdir J_region
```

This performs coordinate/ID filtering inside the requested region, quality filters, class reconstruction and visualizations. With the updated analyze behavior, `TraitAssociationTests` and `SuperiorHaplotypeCandidates` only consider classes meeting `--plot-min-count 30`.

## B. Whole-cohort allele-state heatmap

```bash
easyhap heatmap --indir J_region \
  --region Chr04:4072552-4076934 --group soybean_groups.tsv \
  --cluster-method average --plot-format pdf,png
```

Rows represent samples rather than only distinct haplotype classes.

## C. Multiple genes and exploratory trait associations

```bash
easyhap analyze --vcf soybean.vcf.gz --region-file genes.tsv \
  --group soybean_groups.tsv --traits traits.tsv \
  --threads 8 --plot --outdir gene_results

easyhap aggregate --indir gene_results \
  --regions 'Chr04:4072552-4076934,Chr10:100000-120000' \
  --traits traits.tsv --test-min-count 3 --candidate-min-count 10 \
  --trait-directions 'Height=higher,Disease=lower' \
  --fdr-scope run --outdir gene_combinations
```

`aggregate` reports sample exclusion, descriptive combination effects and adjusted tests. It does not adjust for population structure or kinship.

## D. PLINK 2 PGEN and Windows executable

```bash
easyhap analyze --pfile cohort --region Chr4:4072552-4076934 \
  --mode genotype --outdir pgen_gene_results
```

For a built Windows release, invoke the same CLI through its provided executable interface where supported. The Windows package should include `vendor/plink2/plink2.exe` and `vendor/bcftools/bcftools.exe` as required by the executable build. PLINK input does not permit `copy` analysis.

## E. Known-phase combination (do not invent phase)

```bash
easyhap analyze --vcf phased.vcf.gz --region-file phased_regions.tsv \
  --mode copy --outdir phased_results

easyhap aggregate --indir phased_results \
  --regions 'Chr1:1-150,Chr1:151-300' \
  --phase-link --interaction --traits traits.tsv --outdir phased_aggregate
```

Known-phase linkage only resolves samples sharing compatible phase block/ploidy/chromosome/input identity. `--interaction` is an exploratory two-factor categorical model, not a biological-epistasis proof.

## F. Reproducible demonstration

The v1.5 source archive includes `examples/aggregate_demo/`, with 72 simulated samples distributed among 3×3 region-class combinations, and `examples/reviewer_validation.zip`. The examples can test phased and unphased behavior, variant classes, population composition, and trait-aggregation output.

See [[Quick Start]], [[Aggregate Command]], [[Heatmap Command]] and [[Output Files]].
