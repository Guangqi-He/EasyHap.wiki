# Population Analysis

Use a sample-group table with `--group` to compare haplotype or multilocus genotype class distributions among populations. Without a group file, all samples are assigned to a generic `All` group.

Example:

```bash
easyhap analyze --vcf cohort.vcf.gz --region Chr4:4070000-4090000 \
  --group groups.tsv --plot --outdir population_results
```

TAB-delimited group data use `sample group` as the first two columns. Optional latitude, longitude and location columns enable geographic summaries and map overlays.

## Interpreting counts

- In `genotype` mode, the results describe **one phase-independent class per accession**.
- In `copy` mode, per-copy haplotype frequencies must be distinguished from sample-level diplotypes/multiplotypes. Avoid treating multiple copies from the same individual as independent phenotype observations.
- Private haplotypes, diversity statistics and class proportions are sensitive to sampling, missingness, marker selection, and `--plot-hap-level`.

The plots are descriptive; a visual difference in geographic proportions is not evidence of selection without controlling for other demographic factors. When comparing several genes, `aggregate` describes the observed sample-level multi-region combinations but does not adjust the trait model for population structure.

See [[Trait Association]], [[Aggregate Command]] and [[Visualization]].
