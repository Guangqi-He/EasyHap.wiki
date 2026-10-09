# FAQ and Troubleshooting

## My CLI does not recognize `aggregate`, `heatmap`, `--pfile`, or `--variant-list`.

Check `easyhap --version` and `easyhap analyze --help`. The public Wiki previously described v1.3; these options require the corresponding updated code. Reinstall/launch the intended environment or rebuild the Windows executable rather than only updating Markdown.

## Is phasing required?

Not in default `--mode genotype`. Unphased `0/1` and `1/0` represent the same unordered genotype state. In `--mode copy`, informative heterozygous variants must have trustworthy phase and consistent phase sets. EasyHap does not itself phase genotypes. PLINK BED/PGEN is restricted to genotype mode.

## Does `--variant-list` make VCF extraction indexed automatically?

No. The list identifies allowed IDs/coordinates; it is not a random-access index. Indexed BGZF VCF/BCF and a region query allow fast `bcftools`, `cyvcf2`, or `pysam` retrieval. If only `--variant-list` is provided without a region, the reader may need to scan candidates across the input. A regular `.gz` created with generic gzip is not a tabix-indexed BGZF VCF.

## What variant-list formats are supported?

Variant ID, `Chr1:12345`, `Chr1_12345`, or two-column `Chr1<TAB>12345`. Bare positions are ambiguous across chromosomes and should be accompanied by a region restriction. File rows may have a header such as `CHROM POS` in compatible builds.

## Why can the Windows program not open a large compressed VCF/BCF?

The updated standalone distribution requires the configured/bundled `bcftools` executable for its preferred indexed path. Check that the executable is packaged; ensure the source is BGZF/BCF and the directory permits writing an index. In the updated backend, `--vcf-backend bcftools` explicitly requests that reader. Plain scanning of a very large VCF is discouraged.

## Is `pgenlib` needed on Windows?

Not for the planned/built Windows standalone workflow that uses bundled PLINK 2 to export only the target region to a temporary VCF. A source-only installation and older build may differ. PLINK data are still unphased; `copy` mode is not supported.

## Why has `.RawSampleGenotypeTokens.tsv` disappeared?

The newer `analyze` output is intentionally simpler: `.SampleGenotypeTokens.tsv` holds the effective analyzed tokens, including structural absence when supported. The raw duplicate is no longer generated. A version that still emits both files is an older build.

## Why is a haplotype missing from the candidate table or statistical tests?

The updated `analyze --plot-min-count` threshold is shared with class eligibility for those outputs. For example, `--plot-min-count 10` excludes classes with fewer than 10 members from plots, `.TraitAssociationTests.tsv`, and `.SuperiorHaplotypeCandidates.tsv`. Missing phenotype measurements can further reduce valid observation counts. In contrast, `aggregate` uses three separate thresholds.

## What do `N` and `ABS` mean?

`N` indicates an unknown/no-call genotype state; `ABS` is a genomic-absence state supported by a structural deletion event for that sample/copy. Missing calls must not be turned into absence without supporting evidence.

## My batch run returns a nonzero status but some results exist.

The updated analyzer records per-region completion, skipping and failure. A batch with partial failures can retain completed region results while returning nonzero. Review `.RegionStatus.tsv` and `EasyHap.log`.

## Can `aggregate --interaction` prove gene-by-gene interaction?

No. It fits an exploratory categorical OLS comparison for exactly two regions. It does not control for kinship, population structure, environment or other confounding. Rare/empty combination cells may make it not estimable; the result should be validated independently.

## Why are gene-structure connectors shorter?

The updated gene + haplotype heatmap layout uses compact connection geometry for readability. There is no special user-facing connector-length CLI parameter in the documented interface.
