This guide will walk you through the process of installing `commec` and its dependencies.

## Quick Start
For most users, this is the fastest way to get started:

```bash
# Set up conda channels
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict

# Create and activate a new environment with commec
conda create -n commec-env commec
conda activate commec-env

# Download the reference databases (~7 GB download, ~38 GB on disk).
# This also writes a ready-to-use config.yaml into the database directory.
commec setup -d ~/commec-dbs/
```

`commec setup` writes a `config.yaml` into your database directory with the correct paths already filled in. You can screen an input FASTA of your choice with:

```bash
commec screen -y ~/commec-dbs/config.yaml input.fasta
```

To run a fast, lightweight check that skips the best-match / taxonomy search (using only the biorisk database), add `--skip-tx`:

```bash
commec screen -y ~/commec-dbs/config.yaml --skip-tx input.fasta
```

The best-match search is faster with more CPU threads. Set a default in your `config.yaml` (`threads: 4`) or pass `--threads 4` on the command line.

## System Requirements
- **Operating system**: `commec` is tested on Linux; it can also be run on Windows or macOS through a Docker biocontainer (see below).
- **Software**: Python >=3.10 (and <3.14) and Conda (we recommend either [Miniconda](https://docs.conda.io/en/latest/miniconda.html) or [Miniforge](https://github.com/conda-forge/miniforge)).
- **Disk space**: the full v2.0 reference database set is ~7 GB to download and ~38 GB once extracted. Additional space is required to store the output of runs. (The lightweight `--skip-tx` mode uses only a small subset of the databases.)
- **Memory / CPU**: `commec` v2.0 runs comfortably on a modern laptop. The best-match / taxonomy search benefits from multiple CPU threads (`threads: 4` is a good starting point).

> **Maintainer note:** the previous "~275–650 GB / 100 GB RAM / HPC environment" requirements applied to the v1 NCBI `nr`/`nt` databases and no longer apply — v2.0 uses much smaller curated databases. Add a specific RAM figure here if you have measured one.

## Installing the `commec` package

The `commec` package has both Python and command-line dependencies, as the pipeline makes use of bioinformatics tools such as `BLAST`, `hmmer`, and `infernal`.

As such, we recommend creating a `conda` environment and installing the package into it. You will need to install conda, then make sure [your channels, including bioconda and conda-forge, are configured correctly](http://bioconda.github.io/).

### Install from Bioconda (recommended)
We recommend installing `commec` as a [bioconda package](https://anaconda.org/bioconda/commec/). First, follow the [bioconda setup instructions](https://bioconda.github.io/). Then run:

```bash
# Configure channels
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict

# Create and activate new environment
conda create -n commec-env commec
conda activate commec-env

# Verify installation
commec --help
```

To update the bioconda install, run:
```bash
conda activate commec-env
conda update commec
```

### Install using Docker Biocontainer
On Windows or macOS, you can run `commec` through a Docker [biocontainer](https://biocontainers-edu.readthedocs.io/en/latest/what_is_biocontainers.html). First, ensure Docker is set up on your system.

`commec` biocontainers are published at [quay.io/biocontainers/commec](https://quay.io/repository/biocontainers/commec?tab=tags). Pick the tag matching the version you want (use the latest `2.0.0` tag or newer):

```bash
# Replace <tag> with the current tag from the registry, e.g. 2.0.0--pyhdfd78af_0
docker pull quay.io/biocontainers/commec:<tag>
docker run quay.io/biocontainers/commec:<tag> commec --help
```

To run `commec` with Docker, set up your databases and then mount them into the container. For example, if you downloaded the databases and placed them (and the FASTA you want to screen) in `Documents\Commec`, run:
```bash
docker run -it -v "Documents\Commec:/mnt/files" quay.io/biocontainers/commec:<tag>
```
You can keep databases (and FASTA files) in multiple locations by mounting each separately:
```bash
docker run -it -v "your\path\to\folder:/mnt/files" -v "your\other\path:/mnt/files2" quay.io/biocontainers/commec:<tag>
```
Within the container you can then run, for example:
```bash
commec screen -y /mnt/files/commec-dbs/config.yaml /mnt/files/sequence.fasta --skip-tx
```

> **Maintainer note:** confirm and pin the exact v2.0 biocontainer tag once it is published on quay.io.

### Install from source

You can install from source, which may be useful for development. The `main` branch should contain release-ready code, while feature development should begin from the `develop` branch.

```bash
# Clone repository
git clone https://github.com/ibbis-bio/common-mechanism.git
cd common-mechanism

# Create conda environment from environment.yaml
conda env create -f environment.yaml
conda activate commec-dev
```

From here you will have an interactive version of the package installed via `pip -e .`, along with the necessary shell dependencies. To update a locally-installed package:
```bash
conda activate commec-dev
conda env update -f environment.yaml --prune
```
You can give the environment a custom name (other than `commec-dev`) by adding `--name custom-name` to both the `env create` and `env update` commands.

### Troubleshooting

If you see an error like:

     BLAST Database error: Error: Not a valid version 4 database.

it is likely because the `defaults` conda channel contains outdated versions of dependencies such as BLAST, and so if you don't set a strict channel priority that includes `conda-forge` at the top, you can end up with a version that is too old.

This can be solved by running the following commands in order (which is part of [Bioconda setup](https://bioconda.github.io/#usage)):

    conda config --add channels bioconda
    conda config --add channels conda-forge
    conda config --set channel_priority strict

For further assistance, please open an issue on our [GitHub repository](https://github.com/ibbis-bio/common-mechanism/issues).

## Installing the `commec` databases

Before running the Common Mechanism, you must install the reference databases used for sequence screening. In v2.0 these are downloaded and kept up to date entirely through `commec setup` — there are no manual NCBI downloads.

### Download with `commec setup`

`commec setup` retrieves the databases from [databases.commec.io](https://databases.commec.io) as checksum-verified archives and extracts them into a directory of your choice:

```bash
commec setup -d ~/commec-dbs/
```

`commec setup` requires a target — either `-d <directory>` or `-y <config.yaml>`. It writes a ready-to-use `config.yaml` into the database directory. Useful options:

| Option | Description |
| ------ | ----------- |
| `-d, --databases` | Directory to download or update the databases in |
| `-y, --config` | Use the database location(s) from an existing `config.yaml` |
| `-m, --mock` | Dry run — show what would be downloaded or updated, without downloading |
| `-e, --experimental` | Download the latest experimental databases (not intended for general use) |
| `-r, --restore` | Point at a previous `commec screen` output JSON to reproduce the exact database revisions it used |

You can also set `auto_update_databases: true` in your `config.yaml` to have `commec screen` check for database updates before each run.

After installation, your database directory will look like this:
```
[databases_path]/
├── biorisk/
├── best_match/
│   ├── protein/
│   └── nucleotide/
├── low_concern/
│   ├── dna/
│   ├── rna/
│   └── protein/
├── control_lists/
└── config.yaml
```

- **`biorisk/`** and **`low_concern/`** support the biorisk and low-concern searches. These (plus `control_lists/`) are all that is needed for a lightweight `--skip-tx` run.
- **`best_match/`** holds the protein (BLASTX, custom-filtered UniRef clusters) and nucleotide (BLASTN, curated viral reference genomes) databases used by the best-match / taxonomy search.
- **`control_lists/`** holds the annotated national and international control lists used to flag regulated pathogens (see [`commec list`](Command-Line-Usage#list)).

> The NCBI `nr`, `nt`/`core_nt`, and taxonomy databases required by v1 are **no longer needed** — v2.0 replaces them with the curated best-match databases and control-list annotations.

## Next Steps

- Try the [Tutorial](Tutorial) for a guided walkthrough
- Review [Command Line Usage](Command-Line-Usage) for available options
- Open a [GitHub Issue](https://github.com/ibbis-bio/common-mechanism/issues) if you encounter any difficulty
