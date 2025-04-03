# Welcome to the `commec` wiki!
`commec` is a free, open-source tool for DNA sequence screening that identifies sequences of concern and regulated pathogens. It is run by the International Biosecurity and Biosafety Initiative for Science (IBBIS) under the[ Common Mechanism](https://ibbis.bio/common-mechanism/) project.

![Common Mechanism banner](https://ibbis.bio/wp-content/uploads/2024/05/commec-v0.1.0-banner.png)

## Getting Started
1. [Install Guide](https://github.com/DNA-Screening/CommonMechanism/wiki/install) - quickstart, set up commec and required databases
2. [Tutorial](https://github.com/DNA-Screening/CommonMechanism/wiki/tutorial) - Step-by-step guide to your first screening run
3. [Command Line Usage](https://github.com/DNA-Screening/CommonMechanism/wiki/Command-Line-Usage) - Detailed reference for all commands

## Features
`commec` is designed to:

* Screen sequences down to 50 base pairs in length.
* Sensitively identify sequences of concern known to contribute to pathogenicity
* Flag regulated pathogens, including those listed on the Australia Group Common Control List and
  a variety of national control lists, including those from India, China, and South Africa.

The tool provides four subcommands:

1. `screen`: Run Common Mechanism screening on an input FASTA file.
2. `flag`: Parse all `.screen` files in a directory and create two CSV files of flags raised.
3. `split`: Split a multi-record FASTA file into individual files, one for each record.
4. `setup`: Download core databases needed for commec screening.

The `commec screen` command runs a sequence through the following screening steps:

1. **Biorisk search **: Fast HMM-based scan against curated sequence profiles
2. **Taxonomy Search**: look for best matches to regulated pathogens using a two-step process:
    * **Protein scan**: BLASTX/DIAMOND search against NCBI nr
    *  **Nucleotide scan**: BLASTN search against NCBI nt (optional)
3. **Benign search**: Clear earlier flags based on matches to house-keeping or benign sequences

With `--fast` mode, the biorisk scan to identify sequences of concern can be run in seconds on a laptop using under 1 Gb of curated databases. This can be used to add resilience to existing screening pipelines. Comprehensive screening of all regulated pathogens requires the taxonomy search, and expected to be run in a high-performance bioinformatics computing environment, requiring 275-650 Gb of reference databases and at least 20 Gb of RAM. See [Install Guide](Install) for more details.

## Support
For any questions or issues:
* Email: [screening@ibbis.bio](mailto:screening@ibbis.bio)
* Open an issue: [GitHub Issues](https://github.com/ibbis-screening/common-mechanism/issues)