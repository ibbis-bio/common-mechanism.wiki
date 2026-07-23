# Welcome to the `commec` wiki!
<picture style="max-width: 250px; display: inline-block;">
	<source media="(prefers-color-scheme: dark)" srcset="https://ibbis.bio/wp-content/uploads/2025/06/COMMEC_Logo_Horiz_Color_IBBIS_onDark.png">
	<img align="left" alt="commec logo" style="max-width: 250px;" src="https://ibbis.bio/wp-content/uploads/2025/06/COMMEC_Logo_Horiz_Color_IBBIS_onWhite.png">
</picture>

> **commec v2.0** — for the previous release, see the [v1.0 Documentation Archive](v1.0-Documentation-Archive) and [Transitioning to v2.0](Transitioning-to-v2.0).

The `commec` package is a free, open-source, globally available tool for DNA sequence screening that is part of the [Common Mechanism for DNA Synthesis screening](https://ibbis.bio/common-mechanism/).

More information about the Common Mechanism project is available on [commec.ibbis.bio](https://commec.ibbis.bio/) and the [IBBIS project page](https://ibbis.bio/common-mechanism/), including the [Common Mechanism FAQ](https://ibbis.bio/our-work/common-mechanism/faq/).

The `commec` package offers several sub-commands through the `commec` entrypoint:

| Command | Description |
| ------- | ----------- |
| `setup`  | Download or update the reference databases required for screening |
| `screen` | Run Common Mechanism screening on an input FASTA |
| `flag`   | Parse `.screen` or `.json` files in a directory and create CSVs of flags raised |
| `list`   | Display information on available annotated control lists |

## Getting Started

This GitHub Wiki has documentation for the [`commec` package](https://github.com/ibbis-bio/common-mechanism/), including how to install it and interpret screening results.

1. [Install Guide](Install) — set up `commec` and download the reference databases
2. [Tutorial](Tutorial) — a step-by-step guide to your first screening run
3. [Command Line Usage](Command-Line-Usage) — detailed reference for all commands

New to v2.0 from an earlier release? See [Transitioning to v2.0](Transitioning-to-v2.0).

## How screening works

The `commec screen` command runs an input FASTA through the following screening steps:

1. **Biorisk search**: Fast HMM-based search against curated sequence profiles
2. **Best Match / Taxonomy search**: look for best matches to regulated pathogens using a two-step process:
   * **Protein search**: BLASTX search against custom-filtered UniRef clusters
   * **Nucleotide search**: BLASTN search against curated viral reference genomes
3. **Low concern search**: Clear earlier flags based on matches to common or conserved sequences

![Flowchart of the commec screening steps, from input FASTA through the biorisk, best match / taxonomy, and low-concern screening to a Warning, Flag, or Clear outcome.](https://raw.githubusercontent.com/ibbis-bio/common-mechanism/main/docs/images/common-mechanism-screening-flow-v2.jpg "Commec screening decision flow")

`commec` flags regulated pathogens and sequences of concern using annotated **control lists**, including the Australia Group Common Control List and national export-control lists (Brazil, China, the EU, India, and Russia). You can tailor results to a particular jurisdiction with `commec screen --regions`, and inspect the available lists with [`commec list`](Command-Line-Usage#list).

## Installation

See the [Install Guide](Install) for full details.

A lightweight version of `commec`, using only the biorisk search (`--skip-tx`) to identify certain sequences of concern, can be run in seconds on a laptop. Comprehensive screening of all regulated pathogens adds the best-match / taxonomy search; in v2.0 the complete reference database set is roughly **7 GB to download (~38 GB on disk)** and runs comfortably on a laptop.

> **Note:** the lightweight `--skip-tx` mode can add resilience to existing screening pipelines, but does not meet full regulatory compliance. Comprehensive screening requires the full best-match / taxonomy search.

## Support
For any questions or issues:
* Email: [screening@ibbis.bio](mailto:screening@ibbis.bio)
* Open an issue: [GitHub Issues](https://github.com/ibbis-bio/common-mechanism/issues)
