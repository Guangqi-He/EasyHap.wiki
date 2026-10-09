# `easyhap analyze`

Perform genotype/haplotype reconstruction and regional population, trait, LD and visualization analyses.

## Syntax

```bash
easyhap analyze (--vcf FILE | --bfile PREFIX | --pfile PREFIX | --hmp FILE) \
  [--region CHR:START-END | --region-file regions.tsv | --variant-list variants.tsv] \
  [other options]
```

Pass exactly **one** genotype input. `--region` and `--region-file` cannot be used together. `--variant-list` can be combined with either, or be the only selection in the updated CLI. For very large VCF/BCF inputs, combining a list with indexed regional extraction is usually more efficient than scanning the whole file.

## Examples

```bash
# Indexed VCF: regional + selected SNPs
easyhap analyze --vcf cohort.vcf.gz \
  --region Chr4:4070000-4090000 \
  --variant-list selected_sites.tsv \
  --group groups.tsv --traits traits.tsv --gff annotation.gff3 \
  --max-missing 0.1 --min-maf 0.05 \
  --plot --plot-min-count 10 \
  --outdir J_gene

# PGEN genotype mode
easyhap analyze --pfile cohort --region Chr4:4070000-4090000 \
  --mode genotype --outdir PGEN_results

# Batch analysis
easyhap analyze --vcf cohort.vcf.gz --region-file regions.tsv \
  --threads 8 --plot --outdir batch_results
```

## Main options

| Option | Default | Purpose |
|---|---|---|
| `--vcf` / `--bfile` / `--pfile` / `--hmp` | required: one | Genotype input family |
| `--region` / `--region-file` | — | Single/batch genomic intervals |
| `--variant-list`, `-l`, `--var-list` | — | Restrict to IDs or positions; file or list |
| `--group`, `--traits`, `--trait-cols`, `--gff` | — | Population, phenotype, annotation data |
| `--mode` | `genotype` | `genotype`/`copy` (`inbred`/`hybrid` aliases) |
| `--hetero-policy` | `slash` | `slash`, `iupac`, `missing`; default preserves allele multiset |
| `--min-variants` | `2` | Skip regions with insufficient retained variants |
| `--max-missing` | — | Maximum per-site missing genotype fraction [0,1] |
| `--min-maf` | — | Minimum per-site minor allele frequency |
| `--threads`, `-t` | `1` | Parallel workers for multiple regions |
| `--gene-feature` | `all` | Limit to `exon`, `intron`, `cds`, `utr` of primary gene |
| `--fisher-groups` / `--fisher-alpha` | — | Optional pre-reconstruction group-difference filter |
| `--fisher-test` | `allele` | Per-ALT allele/carrier test or legacy `carrier` |
| `--fisher-adjust` | `none` | `none` or `bh` between-site adjustment |
| `--vcf-backend` | `auto` | `auto`, `bcftools`, `cyvcf2`, `pysam`, `plain` |
| `--cluster-threshold` | `0.15` | Sequence distance threshold for clustering |
| `--no-ld`, `--no-processed` | off | Disable LD or processed-token outputs |
| `--plot`, `--plot-format` | off, `pdf` | Standalone vector/raster figures |
| `--plot-hap-level` | `hap` | `hap` or `cluster` |
| `--plot-min-count` | `1` | Minimum eligible class size in plots and trait/candidate tables in the updated build |
| `--ref-color`, `--alt-color`, `--missing-color`, `--absence-color` | built in | Allele-state heatmap colors |
| `--hap-palette`, `--ld-cmap`, `--cell-text` | built in | Styling |
| `--map-style`, `--no-network` | auto, off | Map and network options |
| `--outdir` | `EasyHap_results` | Results directory |

## Variant processing and reader selection

1. Read the requested interval(s) or candidate variant records from the selected genotype source.
2. Apply the `--variant-list` ID/coordinate filter, if requested.
3. Apply optional `--gene-feature` constraints, missingness/MAF QC, and optional Fisher filtering **before** building classes.
4. Build genotype states or phased-copy haplotypes, audit structural absence/overlaps, and calculate reports.
5. Generate optional population, trait, LD, sequence, map and network outputs.

BGZF/BCF random regional access depends on a compatible index and reader. `bcftools`, `cyvcf2` and `pysam` can use indexed regions; a plain-text scan cannot. The list matching step does not itself instruct bcftools to perform one query per specified site. Windows `auto` preferentially uses an available/bundled bcftools backend for compressed VCF/BCF and can generate a missing CSI index; see [[Installation]].

## Class-size filter semantics

For the updated `analyze` pipeline, `--plot-min-count N` restricts the haplotype/cluster classes shown in figures **and** the classes evaluated in `*.TraitAssociationTests.tsv` and reported as `*.SuperiorHaplotypeCandidates.tsv`. Setting `--plot-min-count 10` thus avoids singleton or very rare candidate records in those tables. This does not delete low-frequency samples from the raw genotype source or alter site-level QC. Default remains `1`.

This is **not** equivalent to `aggregate --min-count`, `--test-min-count` or `--candidate-min-count`: those three independently control display, testing and ranking of *multi-region combinations*.

## Interpretation and failures

- `genotype` is phase independent and appropriate for unphased genotypes.
- `copy` requires compatible phased informative calls and phase-set interpretation. PLINK BED/PGEN cannot reconstruct resolved copies.
- `N` and `ABS` represent different biological/technical states. See [[Input Files]].
- The latest regional workflow writes `.RegionStatus.tsv` for success/skip/failure; completed results may remain available after a failure, while a partial/error or all-skipped run returns a nonzero status.

See [[Output Files]], [[Trait Association]] and [[Visualization]].
