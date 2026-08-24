# Installation

EasyHap 1.1.0 requires **Python 3.9 or later**.

## Dependencies

The Python package declares the following runtime dependencies:

- pandas >= 1.5
- numpy >= 1.23
- matplotlib >= 3.6
- scipy >= 1.10
- pysam >= 0.21
- cyvcf2 >= 0.30

`pysam` and `cyvcf2` are used for efficient VCF/BCF access. EasyHap also includes a sequential plain-text VCF reader that is useful for small unindexed VCF files.

## Install from the source repository

Clone EasyHap:

```bash
git clone https://github.com/Guangqi-He/EasyHap.git
cd EasyHap
```

Install the dependencies and EasyHap:

```bash
python -m pip install -r requirements.txt
python -m pip install -e .
```

Check the installation:

```bash
easyhap --version
easyhap --help
easyhap analyze --help
easyhap prepare --help
```

## Launch the GUI

After installation:

```bash
easyhap-gui
```

Alternatively, from the source directory:

```bash
python easyhap_gui.py
```

> **Figure placeholder:** Screenshot of the EasyHap GUI start screen.

## Linux GUI note

The GUI is based on Tkinter. On Linux systems where Tkinter is not installed with Python, install the Tk package provided by your operating system before launching `easyhap-gui`.

The command-line workflow does not require the GUI.

## Test the installation

From the EasyHap source directory:

```bash
python -m pytest -q
```

## First test run

Use the included example files:

```bash
easyhap analyze --vcf test.vcf --region-file regions.tsv --outdir test_results
```

For a full plotting example:

```bash
easyhap analyze --vcf demo_diploid_multiallelic.vcf --region-file regions.tsv --group sample_group.tsv --traits traits.tsv --gff demo.gff3 --plot --plot-format pdf --outdir diploid_results
```

## Updating an editable installation

If EasyHap was installed with `pip install -e .`, update the local repository and reinstall dependencies when necessary:

```bash
git pull
python -m pip install -r requirements.txt
python -m pip install -e .
```

## Next steps

- [Quick Start](Quick-Start)
- [Input Files](Input-Files)
- [Analyze Command](Analyze-Command)
