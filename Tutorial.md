This tutorial will guide you through your first DNA sequence screening using commec. We'll start with fast mode screening and then explore more advanced features.

## Fast Mode Quickstart
For most users, this is the fastest way to get started:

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
You can now run fast mode screening on an input FASTA of your choice with:
```bash
commec screen --fast input.fasta -y config.yaml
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
  benign:
    cm:
      path: '{default}benign_db/benign.cm'
    fasta:
      path: '{default}benign_db/benign.fasta'
    hmm:
      path: '{default}benign_db/benign.hmm'
  biorisk_hmm:
    path: '{default}biorisk_db/biorisk.hmm'
  regulated_nt:
    path: '{default}nt_blast/nt'
  regulated_protein:
    blast:
      path: '{default}nr_blast/nr'
    diamond:
      path: '{default}nr_dmnd/nr.dmnd'
  taxonomy:
      path: "{default}taxonomy/"
      regulated_taxids: "{default}biorisk_db/reg_taxids.txt"
      benign_taxids: "{default}benign_db/vax_taxids.txt"
threads: 1
diamond_jobs: null
do_cleanup: False
force: False
in_fast_mode: False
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
commec screen --fast input.fasta -y default_override.yaml
commec screen --fast input.fasta -d /mnt/cloud-user/data/commec-dbs/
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

## Understanding commec flag outputs

The `commec flag` command produces 3 CSVs. Each line in each CSV corresponds to a screen results (i.e. a `.screen` file).

### flags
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

### flags_recommended
The **flags_recommended** CSV just has two columns, without a header, containing the filename and the overall "F" or "P" for the file. The recommendation is based on the following decision flow:

![Flowchart showing decision-making by the common mechanism flag module.](https://ibbis.bio/wp-content/uploads/2024/05/common-mechanism-screening-flowcharts-decision-support.jpg "Decision Flow")


### screen_pipeline_status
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
