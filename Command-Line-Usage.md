This guide provides a reference for using `commec` for DNA sequence screening. `commec` provides four subcommands: [setup](#setup), [screen](#screen), [flag](#flag), and [list](#list).

```bash
# Download or update the reference databases
commec setup -d /path/to/databases

# Run screening on a FASTA file
commec screen -y config.yaml input.fasta

# Parse screen output files and generate flag CSVs
commec flag /path/to/directory/with/output/files

# Display information on the available annotated control lists
commec list -l -y config.yaml
```

You can see the options for any subcommand with `--help`, e.g. `commec screen --help`.

## screen

The `screen` command runs a sequence through the following screening steps:

1. **Biorisk search**: Fast HMM-based search against curated sequence profiles
2. **Best Match / Taxonomy search**: look for best matches to regulated pathogens using a two-step process:
   * **Protein search**: BLASTX search against custom-filtered UniRef clusters
   * **Nucleotide search**: BLASTN search against curated viral reference genomes
3. **Low-concern search**: Clear earlier flags based on matches to housekeeping or low-concern sequences

### Required arguments

You must provide a database location, either through the `-d` argument or a configuration YAML file (`-y`).

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| `fasta_file`  | Required | FASTA file to screen. May contain multiple records; each is screened independently. |
| `-d DATABASE_DIR`, `--databases DATABASE_DIR` | Required (unless `-y` specified)  | Path to directory containing reference databases (biorisk, best match, low concern, control lists) |
| `-y CONFIG_YAML`, `--config CONFIG_YAML`  | Required (unless `-d` specified) | Configuration for the screen run in YAML format, including custom database paths |

### Screen run logic options

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| `--skip-tx`  | Optional flag | Skip the best-match / taxonomy homology search. Only the biorisk database is used, to flag toxins and other sequences of concern. |
| `--skip-nt`  | Optional flag | Skip the nucleotide search (regulated pathogens will only be identified from the biorisk database and protein hits) |
| `-r REGIONS`, `--regions REGIONS` | Optional | **Comma-separated** list of countries or regions to add control-list context, e.g. `NZ,US,CH`. Defaults to all lists. |

### Parallelisation options

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| `-t THREADS`, `--threads THREADS` | Optional | Maximum number of CPU threads to use. Passed to the search tools. |

### Output options

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| `-o OUTPUT_PREFIX`, `--output OUTPUT_PREFIX` | Optional | Prefix for output files. Can be a string (interpreted as output basename) or a directory (files will be output there, names determined from the input FASTA). Defaults to the location of the input FASTA. |
| `-c`, `--cleanup`  | Optional flag | Delete intermediate output files for the run |
| `-F`, `--force`  | Optional flag | Overwrite any pre-existing output for the run (cannot be used with `--resume`) |
| `-R`, `--resume`  | Optional flag | Re-use any pre-existing output for the run (cannot be used with `--force`) |
| `-v`, `--verbose`  | Optional flag | Output verbose (i.e. DEBUG-level) logs |

### Deprecated options

DIAMOND support was removed in v2.0; protein search always uses BLASTX. These flags are retained as no-ops for backwards compatibility and have no effect:

| Argument  | Description |
| ------------- | ------------- |
| `-p {blastx,diamond}`, `--protein-search-tool {blastx,diamond}` | (Deprecated) protein search now always uses BLASTX |
| `-j DIAMOND_JOBS`, `--diamond-jobs DIAMOND_JOBS` | (Deprecated) DIAMOND is not supported in this version, so this has no effect |

### Examples

See the Tutorial for [using YAML to configure your commec runs](Tutorial#using-yaml-to-configure-commec-screen) (recommended).

```bash
# Lightweight biorisk-only screen (skip the taxonomy search)
commec screen -y config.yaml --skip-tx input.fasta

# Full screen using 8 threads
commec screen -y config.yaml -t 8 input.fasta

# Add regional control-list context (Brazil + EU)
commec screen -y config.yaml --regions BR,EU input.fasta

# Custom output location, skip the nucleotide search
commec screen -y config.yaml -o results/my-screen --skip-nt input.fasta

# Provide the database directory directly instead of a config file
commec screen -d ~/commec-dbs input.fasta
```

## flag

The `flag` command parses the `.output.json` files produced by `screen` and produces a CSV summary, with one row per query (i.e. per record from an input FASTA).

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| `directory`  | Required | Directory containing `.output.json` files to summarise |
| `-r`, `--recursive` | Optional flag  | Search the directory recursively for output files |
| `-o OUTPUT`, `--output OUTPUT`  | Optional | Output directory (defaults to the input directory if not provided) |
| `-e`, `--evalportal-format` | Optional flag | Produce output compatible with the IBBIS screening evaluation portal |

### Example
```bash
commec flag -r ~/commec-results/2025-04/ -o ./flags-2025-04
```
See the Tutorial for [interpreting commec flag outputs](Tutorial#interpreting-commec-flag-outputs).

## setup

Downloads or updates the reference databases required for screening, retrieving them from [databases.commec.io](https://databases.commec.io) as checksum-verified archives. `commec setup` **requires** a target — either `-d` or `-y`. It writes a ready-to-use `config.yaml` into the database directory.

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| `-d DATABASE_DIR`, `--databases DATABASE_DIR`  | Required (unless `-y` specified) | Directory to download or update the databases in |
| `-y CONFIG_YAML`, `--config CONFIG_YAML`  | Required (unless `-d` specified) | Use the database location(s) from an existing `config.yaml` |
| `-m`, `--mock`  | Optional flag | Dry run — show what would be downloaded or updated, without downloading |
| `-e`, `--experimental`  | Optional flag | Download the latest experimental databases (not intended for general use) |
| `-r RESTORE_JSON`, `--restore RESTORE_JSON`  | Optional | Point at a previous `commec screen` output JSON to reproduce the exact database revisions it used |

### Example
```bash
commec setup -d ~/commec-dbs/
```

## list

The `list` command displays information about the annotated control lists used during screening — which lists are available, which regions they apply to, and how particular accessions are treated. Point it at your databases with `-d` or `-y`.

| Argument  | Type | Description |
| ------------- | ------------- | ------------- |
| `-d DATABASE_DIR`, `--databases DATABASE_DIR` | Optional (unless `-y` specified) | Path to the parent directory containing the control-list databases (containing a `region_definitions.json`) |
| `-y CONFIG_YAML`, `--config CONFIG_YAML` | Optional (unless `-d` specified) | Use the control-list configuration from a `commec screen` config YAML |
| `-l`, `--list` | Optional flag | Print a summary of all imported control lists |
| `-a ACC [ACC ...]`, `--accessions ACC [ACC ...]` | Optional | Display available control-list information for the given accessions |
| `-r REGION [REGION ...]`, `--regions REGION [REGION ...]` | Optional | **Space-separated** list of countries or regions for context, e.g. `NZ US` (note: `screen`'s `--regions` is comma-separated) |
| `-o OUTPUT_PREFIX`, `--output_prefix OUTPUT_PREFIX` | Optional | Save a summary of all ingested control-list information to files with this prefix |
| `-v`, `--verbose` | Optional flag | Output additional debug logs |

### Example
```bash
# Summarise all control lists available in your databases
commec list -l -y ~/commec-dbs/config.yaml
```
