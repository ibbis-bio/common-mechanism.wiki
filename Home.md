# Welcome to the `commec` wiki!
<picture style="max-width: 250px; display: inline-block;">
	<source media="(prefers-color-scheme: dark)" srcset="https://ibbis.bio/wp-content/uploads/2025/06/COMMEC_Logo_Horiz_Color_IBBIS_onDark.png">
	<img align="left" alt="commec logo" style="max-width: 250px;" src="https://ibbis.bio/wp-content/uploads/2025/06/COMMEC_Logo_Horiz_Color_IBBIS_onWhite.png">
</picture>

The `commec` package is a free, open-source, globally available tool for DNA sequence screening. More information about the tool is available on [commec.ibbis.bio](https://commec.ibbis.bio/) and the IBBIS project page on the [Common Mechanism](https://ibbis.bio/common-mechanism/).

The package offers several sub-commands through the `commec` entrypoint:

    setup   Download or update the reference databases required for screening
    screen  Run Common Mechanism screening on an input FASTA.
    flag    Parse .screen or .json files in a directory and create CSVs of flags raised
    list    Display information on available annotated control lists
    gui     Run the browser-based screening interface

## Getting Started

This [GitHub Wiki](https://github.com/ibbis-bio/common-mechanism/wiki) has documentation for the [package](https://github.com/ibbis-bio/common-mechanism/), including including how to install `commec` and interpret screening results.


1. [Install Guide](Install) - quickstart, set up commec and required databases
2. [Tutorial](Tutorial) - Step-by-step guide to your first screening run
3. [Command Line Usage](Command-Line-Usage) - Detailed reference for all commands
4. [Browser GUI](GUI) - Run screens locally or from another trusted computer

> **commec v2.0** — see [Transitioning to v2.0](Transitioning-to-v2.0) and documentation for the previous release in the [v1.0 Wiki Archive](v1.0-Wiki-Archive)

## How screening works

The `commec screen` command runs an input FASTA through the following screening steps:

1. **Biorisk search**: Fast HMM-based search against curated sequence profiles
2. **Best Match / Taxonomy Search**: look for best matches to regulated pathogens using a two-step process:
   * **Protein search**: BLASTX search against custom-filtered UniRef clusters
   * **Nucleotide search**: BLASTN search against curated viral reference genomes
3. **Low concern search**: Clear earlier flags based on matches to common or conserved sequences

![Flowchart of the commec screening steps, from input FASTA through the biorisk, best match / taxonomy, and low-concern screening to a Warning, Flag, or Clear outcome.](https://raw.githubusercontent.com/ibbis-bio/common-mechanism/main/docs/images/common-mechanism-screening-flow-v2.jpg "Commec screening decision flow")

Protein (amino acid) FASTA files can be screened directly using the `--protein` flag. Protein sequences are passed to hmmscan and BLASTP without 6-frame translation; nucleotide-only steps (BLASTN taxonomy and low-concern) are skipped. See [Command Line Usage](Command-Line-Usage#screen) for details.

![Flowchart of the commec screening steps for protein input, showing that biorisk uses hmmscan, best match uses BLASTP, and nucleotide steps are skipped.](https://raw.githubusercontent.com/ibbis-bio/common-mechanism/main/docs/images/commec-protein-input-flow.png "Commec screening decision flow for protein input")


In the best match / taxonomy search, `commec` flags regulated pathogens and sequences of concern using annotated **control lists**, which currently cover US and UK synthesis screening guidance and export controls from Brazil, China, the EU, India, the Australia Group, and Russia. You can tailor results to a particular jurisdiction with `commec screen --regions`, and inspect the available lists with [`commec list`](Command-Line-Usage#list).

## Installation

See the [Install Guide](Install) for full details.

Screening with `commec` requires downloading a set of custom databases. In v2.0 the reference database set is roughly **8 GB to download (~40 GB on disk)** and `commec` runs comfortably on a modern laptop.

## Support
For any questions or issues:
* Email: [screening@ibbis.bio](mailto:screening@ibbis.bio)
* Open an issue: [GitHub Issues](https://github.com/ibbis-bio/common-mechanism/issues)
