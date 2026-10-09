# `easyhap prepare`

Prepare regional allele/genotype token tables from VCF/VCF.GZ/BCF. This is a helper command; run `easyhap analyze` for full class, population, LD, trait and plotting outputs.

```bash
easyhap prepare --vcf cohort.vcf.gz \
  --region Chr1:100-500 --outdir EasyHap_prepare
```

Batch regions may be supplied with `--region-file` instead of `--region`. The updated source also accepts `--vcf-backend auto|bcftools|cyvcf2|pysam|plain` where appropriate.

For targeted variant selection, QC, multi-region comparison, or all-sample heatmaps, prefer [[Analyze Command]], [[Aggregate Command]] and [[Heatmap Command]].
