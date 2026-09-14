# Installation

EasyHap 1.3.0 supports Linux/macOS Python installations and a standalone Windows executable.

## Python requirements

EasyHap requires **Python 3.9 or later**. The Python package declares these runtime dependencies:

- pandas >= 1.5
- numpy >= 1.23
- matplotlib >= 3.6
- scipy >= 1.10
- networkx >= 3.1
- pysam >= 0.21
- cyvcf2 >= 0.30

`pysam` and `cyvcf2` provide efficient indexed VCF/BCF access. EasyHap also contains a sequential plain-text reader for small unindexed text VCF/VCF.GZ files.

## Linux/macOS: install from source

Clone or download EasyHap, then install the package:

```bash
git clone https://github.com/Guangqi-He/EasyHap.git
cd EasyHap
python -m pip install -r requirements.txt
python -m pip install -e .
```

A Conda environment is optional but convenient:

```bash
conda create -n easyhap python=3.10 -y
conda activate easyhap
python -m pip install -r requirements.txt
python -m pip install -e .
```

Check the installation:

```bash
easyhap --version
easyhap analyze --help
easyhap prepare --help
```

Expected version:

```text
EasyHap 1.3.0
```

## Windows standalone executable

The Windows release provides a standalone **`EasyHap.exe`** and does not require a separate Python installation.

1. Download the Windows v1.3 release package.
2. Start `EasyHap.exe`.
3. Select either VCF/VCF.GZ/BCF or PLINK BED/BIM/FAM input in the GUI.
4. Use the included demonstration/reviewer-validation files for a first test.

The Windows GUI and Python GUI expose the same main analysis concepts, including `genotype`/`copy` mode selection, plotting controls, PLINK input, and run-level performance reporting.

## Launch the GUI from Python

After package installation:

```bash
easyhap-gui
```

or from the source directory:

```bash
python easyhap_gui.py
```

The GUI uses Tkinter. On Linux systems where Tkinter is not bundled with Python, install the Tk package supplied by your operating system. The command-line workflow does not require Tkinter.

## First test: phase-independent VCF analysis

The default mode is `genotype`, so an unphased VCF is accepted:

```bash
easyhap analyze \
  --vcf test.vcf \
  --region-file regions.tsv \
  --outdir test_results
```

## First test: PLINK BED/BIM/FAM

If `plink_toy.bed`, `plink_toy.bim`, and `plink_toy.fam` are present:

```bash
easyhap analyze \
  --bfile plink_toy \
  --region Chr1:1-5000 \
  --mode genotype \
  --outdir plink_results
```

`--bfile` can also point to any one member of the trio, such as `plink_toy.bed`; EasyHap derives the common prefix.

## Full plotting example

```bash
easyhap analyze \
  --vcf demo_diploid_multiallelic.vcf \
  --region-file regions.tsv \
  --group sample_group.tsv \
  --traits traits.tsv \
  --gff demo.gff3 \
  --mode genotype \
  --plot \
  --plot-format pdf,png \
  --outdir diploid_results
```

## Test the source installation

From the source repository:

```bash
python -m pytest -q
```

## Updating an editable installation

If EasyHap was installed with `pip install -e .`:

```bash
git pull
python -m pip install -r requirements.txt
python -m pip install -e .
```

## VCF backend note

The v1.3 command-line interface exposes:

```text
--vcf-backend auto|cyvcf2|pysam|plain
```

For large VCF/BCF datasets, indexed access with `cyvcf2` or `pysam` is recommended. The `plain` reader is a sequential fallback for text VCF/VCF.GZ and cannot parse BCF.

## Next steps

- [Quick Start](Quick-Start)
- [Input Files](Input-Files)
- [Analyze Command](Analyze-Command)
- [GUI Guide](GUI-Guide)
