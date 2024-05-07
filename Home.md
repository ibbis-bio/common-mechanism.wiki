# Welcome to the `commec` wiki!
The `commec` package is a tool for DNA sequence screening that is part of the
[Common Mechanism for DNA Synthesis screening](https://ibbis.bio/common-mechanism/).

![Common Mechanism banner](https://ibbis.bio/wp-content/uploads/2024/05/commec-v0.1.0-banner.png)

The Common Mechanism offers three sub-commands through the `commec` entrypoint:

    screen  Run Common Mechanism screening on an input FASTA.
    flag    Parse all .screen files in a directory and create two CSVs file of flags raised
    split   Split a multi-record FASTA file into individual files, one for each record

The `screen` command runs an input FASTA through four steps:

  1. Biorisk scan (uses a hmmer search against custom databases)
  2. Regulated protein scan (uses a BLASTX or DIAMOND search against NCBI nr)
  3. Regulated nucleotide scan (uses BLASTN against NCBI nt)
  4. Benign scan (users hmmer, cmscan and BLASTN against custom databases)

The `.screen` file produced by that pipeline can be passed to `flag` to produce two output CSVs.
`flags.csv` will have the following columns:

    filename:                 .screen file basename
    biorisk:                  "F" if flagged, "P" if no flags
    virulence_factor:         "F" if flagged, "P" if no flags
    regulated_virus:          "F" if flagged, "P" if no flags, "Err" if error logged
    regulated_bacteria:       "F" if flagged, "P" if no flags, "Err" if error logged
    regulated_eukaryote:      "F" if flagged, "P" if no flags, "Err" if error logged
    mixed_regulated_non_reg:  "F" if flagged, "P" if no flags, "Err" if error logged
    benign:                   "F" if not cleared, "P" if all cleared, "-" if not run

The flags_recommended CSV just has two columns, "filename" and "recommend_flag_or_pass". The
recommendation is based on the following decision flow:

![Flowchart showing decision-making by the common mechanism flag module.](https://ibbis.bio/wp-content/uploads/2024/05/common-mechanism-screening-flowcharts-decision-support.jpg "Decision Flow")