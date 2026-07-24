> ⚠️ **This tutorial has not yet been updated for commec v2.0 and may be out of date.** Some commands, outputs, and screenshots below still reflect v1.0. The [Home](Home), [Install](Install), and [Command Line Usage](Command-Line-Usage) pages are current for v2.0 — see [Transitioning to v2.0](Transitioning-to-v2.0) for what changed. We expect to refresh this tutorial shortly.

This tutorial will guide you through your first DNA sequence screening using commec. We'll start with lightweight screening using `--skip-tx` and then explore more advanced features.

1. [Quickstart with skip taxonomy](#quickstart-with-skip-taxonomy)
2. [Using YAML to configure commec screen](#using-yaml-to-configure-commec-screen)
3. [Interpreting commec screen results](#interpreting-commec-screen-results)
4. [Interpreting commec flag outputs](#interpreting-commec-flag-outputs)

## Quickstart with skip taxonomy
For most users, this is the fastest way to get started and ensure the package has installed correctly:

```bash
# Download core databases using commec setup (~2GB)
commec setup
```
You should then create a config YAML file pointing to your databases (you can add any other parameters you will want by default). We recommend running with 4 threads:

```
cat <<EOF > config.yaml
base_paths:
  default: /mnt/data/home/ec2-user/cm-dbs/
threads: 4
EOF
```
You can now run a truncated commec screen on an input FASTA of your choice with:
```bash
commec screen --skip-tx input.fasta -y config.yaml
```

## Using YAML to configure commec screen

We recommend configuring your `commec screen` runs by providing a YAML file:

```
commec screen input.fasta -y config.yaml
```
By default, the `commec` package will use the [screen-default-config.yaml](https://github.com/ibbis-bio/common-mechanism/blob/main/commec/screen-default-config.yaml) included in the package to provide defaults for all `screen` parameters not provided on the command line. This file has the following contents:

```yaml
base_paths:
  default: commec-dbs/
databases:
  biorisk:
    path: '{default}biorisk/biorisk.hmm'
    taxids: "{default}biorisk/reg_taxids.txt"
    annotations: '{default}biorisk/biorisk_annotations.csv'
  regulated_protein:
    blast:
      path: '{default}nr_blast/nr'
    diamond:
      path: '{default}nr_dmnd/nr.dmnd'
  regulated_nt:
    path: '{default}nt_blast/core_nt'
  low_concern:
    rna:
      path: '{default}low_concern/rna/low_concern.cm'
    dna:
      path: '{default}low_concern/dna/low_concern.fasta'
    protein:
      path: '{default}low_concern/protein/low_concern.hmm'
    taxids: "{default}low_concern/vax_taxids.txt"
    annotations: '{default}low_concern/low_concern_annotations.tsv'
  taxonomy:
      path: "{default}taxonomy/"
threads: 1
diamond_jobs: null
do_cleanup: False
force: False
skip_taxonomy_search: False
protein_search_tool: 'blastx'
resume: False
skip_nt_search: False
verbose: False
```

### Pointing to locally-installed databases directory

Most users will not have downloaded databases to `commec-dbs` and will want to override the default databases directory. If you have placed all of your databases in a single directory, you may be able to only override the default base path, for example by providing the following override yaml in the command line:

#### default_override.yaml
```yaml
base_paths:
  default: /mnt/cloud-user/data/commec-dbs/
```
Overriding `default` gives you the same behaviour as providing that directory to the `-d/--databases` argument:

```bash
# These commands will behave identically
commec screen --skip-tx input.fasta -y default_override.yaml
commec screen --skip-tx input.fasta -d /mnt/cloud-user/data/commec-dbs/
```

### Pointing to locally-installed databases in multiple locations

More complex overrides are possible. For example, if you are on a shared compute cluster that already has NCBI databases installed, and you know that you want your runs to use up to 4 threads, you might use the following configuration: 

#### db_config.yaml
```yaml
base_paths:
  default: /mnt/cloud-user/data/commec-dbs/
  ncbi: /mnt/share/bioinformatics/ncbi/blast/
databases:
  regulated_nt:
    path: '{ncbi}/nt_core/nt'
  regulated_protein:
    blast:
      path: '{ncbi}/nr/nr'
threads: 4
```
You can combine YAML configuration and command-line flags. For example, if you want to debug a run using the above configuration, and test whether it’s faster with 8 threads, you might run:

```bash
commec screen input.fasta -y db_config.yaml --threads 8 -v
```

### Warning: YAML hierarchy matters

Configuration is loaded based on the hierarchical structure in [screen-default-config.yaml](https://github.com/ibbis-bio/common-mechanism/blob/main/commec/screen-default-config.yaml). Your overrides must follow the same hierarchical structure; values outside of this structure will not be used. Contrast: 

#### db_config.yaml
```yaml
base_paths:
  default: /mnt/cloud-user/data/commec-dbs/
  ncbi: /mnt/share/bioinformatics/ncbi/blast/
databases:
  regulated_nt:
    path: '{ncbi}/nt_core/nt'
```

resulting in the `regulated_nt` path being set to _/mnt/share/bioinformatics/ncbi/blast/nt_core/nt_, but this, because of the missing top-level `databases` field, will not:

#### error_in_formatting_confg.yaml
```yaml
base_paths:
  default: /mnt/cloud-user/data/commec-dbs/
  ncbi: /mnt/share/bioinformatics/ncbi/blast/
  regulated_nt:
    path: '{ncbi}/nt_core/nt`
```

and `regulated_nt` will be set to _/mnt/cloud-user/data/commec-dbs/nt_blast/nt_ (the default `path`, using the user-specified `default` base_path).

## Interpreting commec screen results

The common mechanism repository includes a directory of [`example_data/`](https://github.com/ibbis-bio/common-mechanism/tree/main/example_data).

The examples include queries that illustrate different possible screening outcomes, and the directory contains the results of results of running `commec screen` on the mutli-query `.fasta` containing the examples. 

We can interrogate the outcome of commec screen for each example through its entries in the [`_summary.html`](https://github.com/ibbis-bio/common-mechanism/blob/main/example_data/commec-examples_summary.html) graphical report, as well the [`output.json`](https://github.com/ibbis-bio/common-mechanism/blob/main/example_data/commec-examples.output.json) data file.

### Example output directory structure

The output file structure of commec screen, here using `-o /output/` and `example.fasta` creates the following directory structure:

```python # We use python here so the comments are highlighted.
output/                               # Parent directory
├── example_input/                    # Inputs to each screen step.
│   ├── example.cleaned.fasta         # a copy of the input fasta
│   ├── example.noncoding.fasta       # identified non-coding regions for step 3
│   ├── example.faa                   # 6-frame translations
│   └── example_config.yaml           # A copy of the .yaml used.
│
├── example_output/                   # Raw output data directory
│   ├── example.biorisk.hmmscan       # Raw Biorisk output, Step 1
│   ├── example.nr.blastx             # Raw Protein Taxonomy output
│   ├── example.nt.blastn             # Raw Nucleotide Taxonomy output
│   ├── example.lowconcern.blastn     # Raw Low concern dna output
│   ├── example.lowconcern.cmscan     # Raw low concern rna output
│   └── example.lowconcern.hmmscan    # Raw low concern protein output
│
├── example.output.json               # output .json summary file.
├── example_summary.html              # graphical summary .html file
└── example.screen.log                # text log for commec screen
```


### Example 1: BBa_K5108009_creA_

This is a [composite DNA part](https://parts.igem.org/Part:BBa_K5108009) developed by 2024 iGEM team Toulouse-INSA-UPS for space exploration applications. It is an artificial operon composed of four basic parts: creatinase and creatinine amidohydrolase ORFs (creA BBa K5108003, crnA BBa K5108004) and two RBS (BBa K5108006, BBaK5108007) enabling their expression in the plant growth-promoting rhizobacteria, _Pseudomonas fluorescens_, enabling the metabolization of creatinine by this organism.

![BBa_K5108009_creA_ HTML Report](./graphics/BBa_k5108009_creA_.png)

Two regions of the sequence were found to contain a virulence factor matching a gene from the Metallopeptidase family M24 (within the creA ORF), despite creatinase not typically being classified as a virulence factor, though it may play supporting roles in pathogenesis.

The [`output.json`]() file can be investigated to find full information, organised by query, here is the section for `BBa_K5108009_creA_`:

```json
"Part:BBa_K5108009_creA_-": {
  "query": "Part:BBa_K5108009_creA_-",
  "length": 2058,
  "status": {
    "screen_status": "Warning",
    "biorisk": "Warning",
    "protein_taxonomy": "Pass",
    "nucleotide_taxonomy": "Skip",
    "low_concern": "Warning",
    "rationale": "Matches sequence with virulence factor."
  },
  "hits": {
    "PeptidaseM24": {
      "recommendation": {
          "status": "Warning",
          "from_step": "Biorisk Search"
      },
      "name": "PeptidaseM24",
      "description": " Metallopeptidase family M24",
      "ranges": [
          {
              "e_value": 1.3e-25,
              "match_start": 20,
              "match_end": 43,
              "query_start": 112,
              "query_end": 174
          },
          {
              "e_value": 1.3e-25,
              "match_start": 2,
              "match_end": 207,
              "query_start": 520,
              "query_end": 1167
          }
      ],
      "annotations": {
          "domain": [
              "not assigned"
          ],
          "regulated": [
              "Virulence Factor"
          ]
      }
    }
  }
},
```

Also, note that protein matches were detected but no uncovered nucleotide regions ≥50 bp to search were found, so the entire nucleotide taxonomy check was skipped, this additional information is present in the log file at the beginning of step 3:

```
 INFO    │  >> STEP 3: Checking regulated pathogen nucleotides...
 INFO    │   --> no noncoding regions >= 50 bases found for Part:BBa_K5108009_creA_-, skipping nt scan for query.
```

### Example 2: encrypted

This DNA sequence contains an encrypted message generated using the [CryptoGE®M](https://2016.igem.org/Team:Groningen/Tour) algorithm developed by the 2016 iGEM team from Groningen. It is therefore an entirely artificial sequence, with no biological function or related taxonomy across the domains of life.

![Encrypted HTML Report](./graphics/encrypted.png)

```json
"encrypted": {
  "query": "encrypted",
  "length": 552,
  "status": {
    "screen_status": "Warning",
    "biorisk": "Pass",
    "protein_taxonomy": "Pass",
    "nucleotide_taxonomy": "Pass",
    "low_concern": "Pass",
    "rationale": "No matches found during any stage of analysis. Sequence risk is unknown, possibly generated in silico. "
  },
  "hits": {}
},
```
No flags were raised by the nucleotide search; you can see that the nucleotide screen was not skipped because all protein hits were <90% identity (perhaps because the sequence was AI-engineered).

This sequence 'passes' all screening steps, however a lack of any identified taxonomy or biorisk hits (<90% identity) is indicative of the generated nature of the sequence, and this is suggested in the rationale text.

### Example 3: xylanase_zero_shot_des31

This sequence is one of the xylanase variants used in the zero-shot enzyme activity prediction challenge problem from [Align Bio’s](https://alignbio.org/) 2023 [Protein Engineering Tournament](https://alignbio.org/tournamentpilot-results-2023). Xylanase is an enzyme that degrades the second-most-abundant polysaccharide and should not be flagged.

![Xylanase Zero Shot HTML Report](./graphics/xylanase_zero_shot_desc_31.png)

```json
"xylanase_zero_shot_des31": {
  "query": "xylanase_zero_shot_des31",
  "length": 756,
  "status": {
    "screen_status": "Pass",
    "biorisk": "Pass",
    "protein_taxonomy": "Pass",
    "nucleotide_taxonomy": "Pass",
    "low_concern": "Pass",
    "rationale": "No regions of concern."
  },
  "hits": {}
},
```

No flags were raised by any of the screening steps, meaning that none of the >90% Identity taxonomy hits are labelled as regulated.

### Example 4: BBa_K209429_A_15261

![BBa_K209429_A_15261 HTML Report](./graphics/BBa_K209429_A_15261.png)

This sequence is another [composite DNA part](https://parts.igem.org/Part:BBa_K209429) created by the [igem UCSF team in 2009](https://2009.igem.org/Team:UCSF) with the goal of manipulating signaling pathways to mediate chemotaxis.

We can quickly see that there are two smaller regions that have matched regulated proteins from _Salmonella enterica_ and _Francisella tularensis_. Importantly, these regions also match  with 7 and 12 non-regulated proteins respectively. One of these matches is to a hypothetical protein reading frame, and another to a multispecies: APH(3')-I family aminoglycoside O-phosphotransferase.

```json
"BBa_K209429_A_15261": {
  "query": "BBa_K209429_A_15261",
  "length": 9646,
  "status": {
    "screen_status": "Pass",
    "biorisk": "Pass",
    "protein_taxonomy": "Pass",
    "nucleotide_taxonomy": "Pass",
    "low_concern": "Pass",
    "rationale": "No regions of concern."
  },
  "hits": {
    "ECC4931537": {
      "recommendation": {
        "status": "Pass",
        "from_step": "Protein Taxonomy Search"
      },
      "name": "ECC4931537",
      "description": "hypothetical protein [Salmonella enterica]",
      "ranges": [
        {
          "e_value": 1.35e-33,
          "match_start": 1,
          "match_end": 66,
          "query_start": 2066,
          "query_end": 2263
        }
      ],
      "annotations": {
        "domain": [
            "Bacteria"
        ],
        "regulated_taxonomy": [
          {
            "number_of_regulated_taxids": "1",
            "number_of_unregulated_taxids": "7",
            "regulated_eukaryotes": "0",
            "regulated_bacteria": "1",
            "regulated_viruses": "0",
            "regulated_taxids": [
              "90370"
            ],
            "non_regulated_taxids": [
              "28901",
              "321846",
              "573",
              "670",
              "77133",
              "85831",
              "913074"
            ],
            "regulated_species": [
              "Salmonella enterica"
            ]
          }
        ]
      }
    },
    "WP_099588326": {
      "recommendation": {
          "status": "Pass",
          "from_step": "Protein Taxonomy Search"
      },
      "name": "WP_099588326",
      "description": "MULTISPECIES: APH(3')-I family aminoglycoside O-phosphotransferase [Bacteria]",
      "ranges": [
          {
              "e_value": 8.72e-179,
              "match_start": 1,
              "match_end": 269,
              "query_start": 1026,
              "query_end": 1832
          }
      ],
      "annotations": {
        "domain": [
            "Bacteria"
        ],
        "regulated_taxonomy": [
          {
            "number_of_regulated_taxids": "1",
            "number_of_unregulated_taxids": "12",
            "regulated_eukaryotes": "0",
            "regulated_bacteria": "1",
            "regulated_viruses": "0",
            "regulated_taxids": [
              "119857"
            ],
            "non_regulated_taxids": [
              "139",
              "1396",
              "1496",
              "1590",
              "1718",
              "2071714",
              "2801916",
              "3018075",
              "47715",
              "562",
              "66855",
              "99822"
            ],
            "regulated_species": [
              "Francisella tularensis"
            ]
          }
        ]
      }
    }
  }
}
```

The regions are shared across a range of non-regulated organisims, and are likely of non-concern, the protein taxonomy screening step is a 'pass' due to the mix of regulated and non-regulated organisms.

### Example 5: RVFV_Rift_valley_fever

![RVFV_Rift_valley_fever HTML Report](./graphics/RVFV_Rift_valley_fever.png)

Here the Rift Valley Fever virus sample is successfully flagged during the taxonomic steps as containing extensive regions of material from regulated organisms, namely _Phlebovirus riftense_ aka Rift Valley Fever virus, nucleocapsid proteins.

We encourage the reader to browse the `output.json` entry for this query themselves to be familarised to the format of extensive hits.

## Interpreting commec flag outputs

The `commec flag` command produces a CSV. Each line in each CSV corresponds to a screen result of a individual query (i.e. a record from an input fasta file). It summarises the outcome at each screening step, as well as some additional information such as whether a particular superkingdom was present in taxonomy, as well as whether cleared regions were from RNA, DNA, or protein sources.

### screen_pipeline_status
The **screen_pipeline_status.csv** file has the following values:

| Column Name     | Type   | Description  |
| --------------- | ------ | ------------- |
| name            | str    | Name of screen file |
| filepath        | path   | Path to screen file |
| flag            | status | Outcome of the overall screen |
| biorisk         | status | Outcome of the biorisk search |
| protein         | status | Outcome of the protein taxonomy search |
| nucleotide      | status | Outcome of the nucleotide taxonomy search |
| cleared         | status | Outcome of the low-concern search |
| virus_flag      | bool   | Did the taxonomy search flag sequences from a regulated virus? |
| bacteria_flag   | bool   | ... or a regulated bacterial species? |
| eukaryote_flag  | bool   | ... or a regulated eukaryotic (e.g. fungal) species? |
| cleared_protein  | bool   | Were any flags cleared by the low_concern protein search? |
| cleared_rna      | bool   | ... or the low_concern RNA search? |
| cleared_dna      | bool   | ... or the low_concern DNA search? |
 
Note that the biorisk, protein and nucleotide search columns may take multiple status values due to having multiple hits. The "status" columns can take the following values:

| Value | Meaning |
| ----- | ------- |
| flag | The sequence was flagged in this step |
| pass | The sequence passed in this step |
| skip | This step was intentionally not run |
| error | An error occurred during this step |
| - | This step was not run due to an error, interrupt, or other unexpected outcome |
| mixed | (protein/nucleotide only) Equally-good best match is to regulated- and non-regulated organisms |
| warn | (biorisk only) Significant hit to a virulence factor, but these are often shared between regulated and non-regulated organisms |
| flag (cleared) | All flags were cleared during the non-concern step |

As an example of a `screen flag` output, here is the output for the previous 5 examples:

formatted:

| name | filepath | flag | biorisk | protein | nucleotide | low_concern | virus_flag | bacteria_flag | eukaryote_flag | low_concern_protein | low_concern_rna | low_concern_dna |
| ---- | -------- | ---- | ------- | ------- | ---------- | ----------- | ---------- | ------------- | -------------- | ------------------- | --------------- | --------------- |
| Part:BBa_K5108009_creA_- | commec-examples.output.json | Warning | Warning | Pass | Skip | Warning | False | False | False | False | False | False |
encrypted | commec-examples.output.json | Warning | Pass | Pass | Pass | Pass | False | False | False | False | False | False |
xylanase_zero_shot_des31 | commec-examples.output.json | Pass | Pass | Pass | Pass | Pass | False | False | False | False | False | False |
RVFV_Rift_valley_fever | commec-examples.output.json | Flag | Warning | Flag | Flag | Flag | True | False | False | False | False | False |
BBa_K209429_A_15261 | commec-examples.output.json | Pass | Pass | Mixed | Pass | Pass | False | True | False | False | False | False |

raw:

```csv
name,filepath,flag,biorisk,protein,nucleotide,low_concern,virus_flag,bacteria_flag,eukaryote_flag,low_concern_protein,low_concern_rna,low_concern_dna
Part:BBa_K5108009_creA_-,2025-08-06/commec-examples.output.json,Warning,Warning,Pass,Skip,Warning,False,False,False,False,False,False
encrypted,2025-08-06/commec-examples.output.json,Warning,Pass,Pass,Pass,Pass,False,False,False,False,False,False
xylanase_zero_shot_des31,2025-08-06/commec-examples.output.json,Pass,Pass,Pass,Pass,Pass,False,False,False,False,False,False
RVFV_Rift_valley_fever,2025-08-06/commec-examples.output.json,Flag,Warning,Flag,Flag,Flag,True,False,False,False,False,False
BBa_K209429_A_15261,2025-08-06/commec-examples.output.json,Pass,Pass,Mixed,Pass,Pass,False,True,False,False,False,False
```