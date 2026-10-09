# Genotype and Copy Modes

EasyHap distinguishes **phase-independent multilocus genotypes** from **chromosome-copy-resolved haplotypes**. This distinction is central to the interpretation of regional and multi-region results.

## `--mode genotype` (default)

Use when input is unphased, partially missing, highly inbred, polyploid, or derived from BED/PGEN. Each sample contributes one **unordered genotype state per marker**. With `--hetero-policy slash`, the full allele multiset is retained:

| Genotype | Genotype-mode interpretation |
|---|---|
| `0/1` and `1/0` | Same unordered heterozygous state |
| `0/0` | Diploid homozygous reference, e.g. `A/A` |
| `0/.` | Partially observed; not equivalent to `0/0` |
| `0/0/1/1` | Tetraploid state distinct from `0/0/0/1` |

Allele ordering is **not** treated as evidence of chromosome-copy phase. Legacy `--mode inbred` is an alias for `genotype`.

## `--mode copy`

```bash
easyhap analyze --vcf phased.vcf.gz --region Chr1:100-500 \
  --mode copy --outdir copy_results
```

One haplotype is assigned per chromosome copy only when informative heterozygous calls have compatible phasing. Unphased heterozygous GTs and incompatible informative PS blocks are rejected/unresolved rather than arbitrarily connected. Fully homozygous sites do not constrain orientation. Cross-chromosome copy linkage cannot be inferred from independent VCF phases. Legacy `--mode hybrid` is an alias for `copy`.

Copy mode is **not available** for ordinary PLINK BED/PGEN because those data do not preserve chromosome-copy phase in the supported workflow. HapMap data require explicit and consistent phase before they are suitable for copy reconstruction.

## How `aggregate --phase-link` differs

`aggregate --phase-link` uses previously generated `*.HaplotypeCopies.tsv` sidecars to connect **known** phase across separate analyzed regions of the same chromosome. It validates sample-specific ploidy, PS and input identity; unresolved samples are reported. It does not infer phase for new variants.

## What `ABS` means

`N` denotes unknown genotype, and `ABS` denotes sample-supported genomic absence. A deletion can mask downstream sites only with adequate deletion-genotype evidence and compatible phase where necessary. A single unphased deleted copy is not automatically interpreted as absence of **all** copies.

See [[Analyze Command]], [[Input Files]], [[Haplotype Analysis]] and [[Aggregate Command]].
