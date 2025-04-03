This guide provides instructions on how to use `commec` for DNA sequence screening. `commec` provides four subcommands:

```bash
# Run screening on a FASTA file
commec screen -d /path/to/databases input.fasta

# Parse screen files and generate flag CSVs
commec flag /path/to/directory/with/screen/files

# Split a multi-record FASTA file into individual files, one for each record
commec split input.fasta

# Interactively download databases needed for screening
commec setup
```

## screen

The `screen` command runs a sequence through the following screening steps:

1. **Biorisk search**: Fast HMM-based scan against curated sequence profiles
2. **Taxonomy Search**: look for best matches to regulated pathogens using a two-step process:
   * **Protein scan**: BLASTX/DIAMOND search against NCBI nr
   *  **Nucleotide scan**: BLASTN search against NCBI nt (optional)
3. **Benign search**: Clear earlier flags based on matches to house-keeping or benign sequences


### Examples
```bash
# Fast mode screening
commec screen -d ~/databases --fast input.fasta

# Multi-threaded full analysis with DIAMOND
commec screen -d ~/databases -t 8 -p diamond input.fasta

# Custom output location, skip nucleotide search
commec screen -d ~/databases -o results/my-screen -n input.fasta
```

### Command Line Arguments

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| fasta_file  | Required | FASTA file to screen. Should only contain a single query  |
| -d DATABASE_DIR, --databases DATABASE_DIR | Required (unless -y specified)  | Path to directory containing reference databases (e.g. taxonomy, protein, HMM)  |
| -y CONFIG_YAML, --config CONFIG_YAML  | Required (unless -d specified) | Configuration for screen run in YAML format, including custom database paths  |
| **Screen  run logic options** |
| -f, --fast   | Optional flag | Run in fast mode and skip taxonomy homology search |
| -p {blastx,diamond}, --protein-search-tool {blastx,diamond} | Optional | Tool for protein homology search to identify regulated pathogens (default blastx) |
| -n, --skip-nt  | Optional flag | Skip nucleotide search (regulated pathogens will only be identified based on protein hits) |
| **Parallelisation options** |
| -t THREADS, --threads THREADS | Optional | Maximum number of CPU threads to use. Passed to search tools. |
|  -j DIAMOND_JOBS, --diamond-jobs DIAMOND_JOBS | Optional, diamond-only | Number of runs to do in parallel on split Diamond databases. To increase speed, DIAMOND databases have been split into several parts. |
| **Output options** |
| -v, --verbose  | Optional flag | Output verbose (i.e. DEBUG-level) logs |
| -o OUTPUT_PREFIX, --output OUTPUT_PREFIX | Optional |Prefix for output files. Can be a string (interpreted as output basename) or a directory (files will be output there, names determined from input FASTA) |
| -c, --cleanup  | Optional flag |Delete intermediate output files for run |
| -F, --force  | Optional flag |Overwrite any pre-existing output for run (cannot be used with --resume) |
| -R, --resume  | Optional flag |Re-use any pre-existing output run (cannot be used with --force) |


## flag

The `.screen` files produced by `commec screen` pipeline can be passed to `flag` to produce two output CSVs.
`flags.csv` will have the following columns:

    filename:                 .screen file basename
    biorisk:                  "F" if flagged, "P" if no flags
    virulence_factor:         "F" if flagged, "P" if no flags
    regulated_virus:          "F" if flagged, "P" if no flags, "Err" if error logged
    regulated_bacteria:       "F" if flagged, "P" if no flags, "Err" if error logged
    regulated_eukaryote:      "F" if flagged, "P" if no flags, "Err" if error logged
    mixed_regulated_non_reg:  "F" if flagged, "P" if no flags, "Err" if error logged
    benign:                   "F" if not cleared, "P" if all cleared, "-" if not run

These flags are based on the biorisk scan (determining the "biorisk" and "virulence_factor" fields), the protein and nucleotide homology scans (determining the "regulated" fields) and the benign scan (determining the "benign" field).

The flags_recommended CSV just has two columns, "filename" and "recommend_flag_or_pass". The flags_recommended CSV just has two columns, "filename" and "recommend_flag_or_pass". The recommendation is based on the following decision flow:

![Flowchart showing decision-making by the common mechanism flag module.](https://ibbis.bio/wp-content/uploads/2024/05/common-mechanism-screening-flowcharts-decision-support.jpg "Decision Flow")

For any questions or issues, please contact screening@ibbis.bio or open an issue on our GitHub repository.