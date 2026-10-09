# Installation

## Linux / macOS source installation

Use **Python 3.9 or later** with a compatible environment. From the corresponding source archive:

```bash
unzip EasyHap_v1.5.0_Linux_source.zip
cd EasyHap_v1.5.0_Linux
python -m pip install -e .
easyhap --version
easyhap analyze --help
easyhap aggregate --help
easyhap heatmap --help
```

An isolated environment is recommended:

```bash
conda create -n easyhap python=3.10 -y
conda activate easyhap
python -m pip install -e .
```

The v1.5 source dependencies include NumPy, pandas, SciPy, matplotlib, networkx, `cyvcf2`, `pysam` and `pgenlib`; Python Tkinter may need installation through the OS package manager. The updated reader can also use an installed PLINK executable for selected PLINK regions instead of relying on native `pgenlib` in that configuration. Use `easyhap-gui` or `python easyhap_gui.py` for the GUI.

## Windows standalone executable

A **built Windows release** can distribute `EasyHap.exe` with the `bcftools` and `plink2` executable payloads from its `vendor/` directory. Users of such a release do not need to compile `pgenlib` or install Python. This requires an actual Windows build containing these resources; a source archive is **not** an executable.

In the updated Windows VCF reader, `auto` favors an available/bundled bcftools backend for compressed indexed VCF/BCF. If an index is missing, bcftools can create an adjacent CSI file. Small uncompressed VCF files can use the plain backend; large plain VCF files should be BGZF-compressed and indexed to avoid repeated full scans. File-system write permission is necessary when creating an index beside an input.

For PLINK PGEN files, the external PLINK 2 path exports only the requested region to a temporary VCF (rather than the entire genome). A Linux installation can use a suitable PLINK program found locally; Windows standalone packaging should provide the bundled PLINK 2 binary. Support for PGEN and BED is restricted to `--mode genotype`.

## Check availability

```bash
easyhap --version
easyhap analyze --help
easyhap aggregate --help
easyhap heatmap --help
```

If `--pfile`, `aggregate` or `heatmap` is absent, you are running an older build. Check the [repository](https://github.com/Guangqi-He/EasyHap) release/version and install a corresponding updated build.

## Troubleshooting

See [[FAQ and Troubleshooting]] and [[Input Files]].
