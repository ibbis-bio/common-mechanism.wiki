# System Requirements
- **Operating system**: `commec` has only been extensively tested on linux systems.
- **Disk space**: depends on use case. Note that additional space will be required to store the output of SeqScreen runs.
  - –fast mode: 2 GB custom databases
  - full search: \~275 - 650 GB, depending on protein/nt databases used
- **RAM**: while most jobs run with 20GB RAM or less, unless running in \`--fast\` mode it is best to allow 100GB for RAM-intensive queries. 8 or more threads are also recommended to improve protein homology search speed.


# Software Install

The `commec` package has both Python and command-line dependencies, as the pipeline makes use of bioinformatics tools such as `BLAST` and `hmmer`.

As such, we recommend creating a `conda` environment and installing the package into it. You will need to install conda, then make sure [your channels, including bioconda and conda-forge, are configured correctly](http://bioconda.github.io/).

## Install from bioconda

Check back soon ― we expect to have a `bioconda` package available by mid-May!

## Install from source

The latest `commec` code can be installed by cloning the git repo:

```
git clone https\://github.com/ibbis-screening/common-mechanism.git
conda env create -f environment.yml\
conda activate commec-dev

```

From here, you should have an interactive version of the package installed via (\`pip -e .\`) as well as the necessary shell dependencies.

We recommend checking out the most recent [release](https://github.com/ibbis-screening/common-mechanism/releases) of `commec`, which can be done by specifying the tagged version:

```
    git checkout tags/v0.1.0
```

# Databases

Before running the Common Mechanism, you must install the databases referenced for sequence screening. Please place all databases in the same folder (this folder can contain other databases or scripts). The resulting file structure (and required storage space) will be as follows:

```
[databases_path]/
[databases_path]/benign_db  (~350 Mb)
[databases_path]/biorisk_db (~1.0 Gb)
[databases_path]/nr_dmnd    (~276 Gb - optional)
[databases_path]/nr_blast   (~375 Gb - optional)
[databases_path]/nt_blast   (~280 Gb - optional)
[databases_path]/taxonomy   (~450 Mb - optional)
```

## Required: custom biorisk and benign databases (\~1 Gb)

These custom databases are hosted in Backblaze and can be downloaded from either of the following URLs:

- Friendly URL: <https://f005.backblazeb2.com/file/common-mechanism-dbs/common-mechanism-dbs.zip>
- S3-compatible URL: <https://common-mechanism-dbs.s3.us-east-005.backblazeb2.com/common-mechanism-dbs.zip>

Then just unzip into your databases directory.

## NCBI databases: required except by `-–fast` mode

Unless you are only planning to screen in `--fast` mode, you will need databases to perform the taxonomy search. These include: 

### BLAST nr (\~375 Gb)</a>

BLAST database files are available through the [NCBI BLAST FTP](https://ftp.ncbi.nlm.nih.gov/blast/db/) site, but since your \`commec\` conda environment should contain the `blast+` command-line tools, we recommend installing using the following commands:

```
mkdir [databases_path]/blast_nr
cd [databases_path]/blast_nr
update_blastdb.pl --passive --decompress nr
```
If you are having trouble running the command after installing BLAST with conda, edit the first line of the update\_blastdb.pl script in your environment bin to use /usr/bin/env perl instead of /usr/bin/perl.

### NCBI taxonomy (<1 Gb)

Please download the NCBI taxonomy database using the following commands:

```
mkdir [databases_path]/taxonomy
wget -c ftp\://ftp.ncbi.nih.gov/pub/taxonomy/taxdump.tar.gz 
tar -zxvf taxdump.tar.gz
cp names.dmp nodes.dmp delnodes.dmp merged.dmp [databases_path]/taxonomy
```

### BLAST nt: required except if `--skip-nt-search` (\~280 Gb)

BLAST database files are available through the [NCBI BLAST FTP](https://ftp.ncbi.nlm.nih.gov/blast/db/) site, but since your \`commec\` conda environment should contain the `blast+` command-line tools, we recommend installing using the following commands:

```
mkdir [databases_path]//blast_nt
cd [databases_path]/blast_nt
update_blastdb.pl --passive --decompress nt
```

### DIAMOND-formatted nr: only required if `--protein-search-tool 'diamond'` (\~276 Gb)

We have found that DIAMOND is faster than BLAST for some searches, especially when testing obfuscated sequences. If you wish to test the relative speed and accuracy of BLAST vs DIAMOND search on your machine, you will need a DIAMOND-formatted nr database.

You may format a database yourself if you wish, but please feel free to get in touch with the maintainers (<screening@ibbis.bio>) for an AWS S3 download link to an `nr_dmnd` folder which contains the DIAMOND database for NCBI nr (non-redundant) proteins built specifically for the Common Mechanism. The database contains 6 different parts, allowing DIAMOND to align input sequences against each section of the NCBI nr database in parallel, speeding up the search algorithm.