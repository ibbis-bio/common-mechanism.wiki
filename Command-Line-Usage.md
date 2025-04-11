This guide provides instructions on how to use `commec` for DNA sequence screening. `commec` provides four subcommands: [screen](#screen), [flag](#flag), [split](#split) and [setup](#setup).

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

### Required Arguments

You must provide a database path either through the `-d` argument of via a configuration YAML file.

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| fasta_file  | Required | FASTA file to screen. Should only contain a single query  |
| -d DATABASE_DIR, --databases DATABASE_DIR | Required (unless -y specified)  | Path to directory containing reference databases (e.g. taxonomy, protein, HMM)  |
| -y CONFIG_YAML, --config CONFIG_YAML  | Required (unless -d specified) | Configuration for screen run in YAML format, including custom database paths  |
| **Screen  run logic options** |
| -f, --fast   | Optional flag | Run in fast mode and skip taxonomy homology search |
| -p {blastx,diamond}, --protein-search-tool {blastx,diamond} | Optional | Tool for protein homology search to identify regulated pathogens (default: blastx) |
| -n, --skip-nt  | Optional flag | Skip nucleotide search (regulated pathogens will only be identified based on protein hits) |
| **Parallelisation options** |
| -t THREADS, --threads THREADS | Optional | Maximum number of CPU threads to use. Passed to search tools. (default: 1) |
|  -j DIAMOND_JOBS, --diamond-jobs DIAMOND_JOBS | Optional, diamond-only | Number of runs to do in parallel on split Diamond database (to increase speed, DIAMOND databases have been split into several parts) |
| **Output options** |
| -v, --verbose  | Optional flag | Output verbose (i.e. DEBUG-level) logs |
| -o OUTPUT_PREFIX, --output OUTPUT_PREFIX | Optional | Prefix for output files. Can be a string (interpreted as output basename) or a directory (files will be output there, names determined from input FASTA). Defaults to location of input FASTA.  |
| -c, --cleanup  | Optional flag |Delete intermediate output files for run |
| -F, --force  | Optional flag |Overwrite any pre-existing output for run (cannot be used with --resume) |
| -R, --resume  | Optional flag |Re-use any pre-existing output run (cannot be used with --force) |


### Examples
See Tutorial for information on [Using YAML to configure your commec runs](https://github.com/ibbis-bio/common-mechanism/wiki/Tutorial#using-yaml-to-configure-commec-screen) (recommended).

```bash
# Fast mode screening
commec screen -d ~/databases --fast input.fasta

# Multi-threaded full analysis with DIAMOND
commec screen -d ~/databases -t 8 -p diamond input.fasta

# Custom output location, skip nucleotide search
commec screen -d ~/databases -o results/my-screen -n input.fasta

# All configuration can be done through YAML (recommended)
commec screen -y config.yaml input.fasta
```


## flag

The `flag` command produceds 3 CSVs. Each line in each CSV corresponds to a .screen file.

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| directory  | Required | Directory containing .screen files to summarize  |
| -o OUTPUT, --output OUTPUT  | Optional | Output directory name (defaults to directory name if not provided) |
| -r, --recursive | Optional flag  | Search directory recursively for screen files  |

### Example
```bash
commec flag -r ~/commec-results/2025-04/ -o ./flags-2025-04-03
```

### Details on flags CSVs
The **flags.csv** file has the following columns:

| Column Name | Description  |
| ----------- | ------------- |
| filename                    | Path to screen file |
| biorisk                     | Did the biorisk search flag a sequence of concern? |
| virulence_factor            | Did the biorisk search flag a virulence factor (lower-concern)? |
| regulated_virus             | Did the taxonomy search flag sequences from a regulated virus? |
| regulated_bacteria          | ... or a regulated bacterial species? |
| regulated_eukaryote         | ... or a regulated eukaryotic (e.g. fungal) species? |
| mixed_regulated_and_non_reg | Did the taxonomy search identify any sequences that were equally-good matches to regualted and non-regulated organisms? |
| benign                      | Did the benign search clear all the flags identified in the taxonomy search? |

Which can take the following possible values:

| Value | Meaning  |
| ----------- | ------------- |
| F           | This type of flag was raised for one or more sequences _(or, in the case of the benign column, flags were not cleared)_ |
| P           | There were no flags of this type _(or, in the case of the benign column, all flags were cleared)_ |
| -           | No result, as the related search step was not run |
| Err         | An error was logged in the related search step |


The **flags_recommended** CSV just has two columns, without a header, containing the filename and the overall "F" or "P" for the file. The recommendation is based on the following decision flow:

![Flowchart showing decision-making by the common mechanism flag module.](https://ibbis.bio/wp-content/uploads/2024/05/common-mechanism-screening-flowcharts-decision-support.jpg "Decision Flow")


The **screen_pipeline_status.csv** file has the following values:


| Column Name     | Type   | Description  |
| --------------- | ------ | ------------- |
| name            | str    | Name of screen file |
| filepath        | path   | Path to screen file |
| biorisk         | status | Outcome of the biorisk search |
| protein         | status | Outcome of the protein taxonomy search |
| nucleotide      | status | Outcome of the nucleotide taxonomy search |
| benign          | status | Outcome of the benign search |
| virus_flag      | bool   | Did the taxonomy search flag sequences from a regulated virus? |
| bacteria_flag   | bool   | ... or a regulated bacterial species? |
| eukaryote_flag  | bool   | ... or a regulated eukaryotic (e.g. fungal) species? |
| benign_protein  | bool   | Were any flags cleared by the benign protein search? |
| benign_rna      | bool   | ... or the benign RNA search? |
| benign_dna      | bool   | ... or the benign DNA search? |
 
Note that the biorisk, protein and nucleotide search columns may take multiple status values due to having multiple hits. The "status" columns can take the following values:

| Value | Meaning |
| ----- | ------- |
| flag | The sequence was flagged in this step |
| pass | The sequence passed in this step |
| skip | This step was intentionally not run |
| error | An error occurred during this step |
| - | This step was not run due to an error, interrupt, or other unexpected outcome |
| mix | (protein/nucleotide only) Equally-good best match is to regulated- and non-regulated organisms |
| warn | (biorisk only) Significant hit to a virulence factor, but these are often shared between regulated and non-regulated organisms |
| cleared | (benign only) Earlier flags were all cleared |
| not cleared | (benign only) Earlier flags were not all cleared |

## setup

This is an interactive helper script for downloading the databases required for running `screen`

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| -a, --auto  | Optional flag | Don't ask for user input, and use default options for everything  |

### Example
```bash
commec flag -r ~/commec-results/2025-04/ -o ./flags-2025-04-03
```

## split

This is a small helper script to split a multi-record FASTA file into individual files, one for each record, as `commec` currently expects a single-record FASTA file.

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| fasta_file  | Required | FASTA file to split  |

### Example
```bash
commec split multi_record.fasta
```
