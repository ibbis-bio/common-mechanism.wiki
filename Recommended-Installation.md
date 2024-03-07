In addition to the CommonMechanism source code, users may need to install a number of software packages that will be called by the CommonMechanism. This section details the various dependencies. Alternatively, contact Nicole (N.Wheeler@bham.ac.uk) if you would like to receive an Apptainer with all the required dependencies set up.

## Recommended to install with conda

```
conda install -c bioconda hmmer
conda install -c bioconda emboss
conda install -c bioconda bedtools
conda install -c bioconda taxonkit
conda install -c bioconda pytaxonkit
conda install -c bioconda infernal
conda install -c bioconda blast
conda install -c bioconda diamond
conda install -c bioconda perl-list-moreutils
conda install parallel
```

## Recommended to install with pip 
The CommonMechanism pipeline has the following python package dependencies:

```
pip install pandas
pip install plotly
pip install ncbi-taxon-db
pip install matplotlib
pip install pybedtools
```