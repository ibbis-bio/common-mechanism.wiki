> ⚠️ **This page has not yet been fully updated for commec v2.0 and may be out of date.** Some database folder and file names below reflect the v1.0 layout; see the [Install](Install) guide for the current v2.0 database layout.

You can easily extend the Common Mechanism to include your own databases. 

## Taxon IDs to flag

If you want to add additional taxon IDs for the Common Mechanism to flag if it finds a best match, you can add them to `reg_taxids.txt` in the `biorisk_db` folder. 

## Taxon IDs to clear

If you want to add additional taxon IDs for the Common Mechanism to clear if it finds a best match to a sub-variant of a regulated pathogen that is safe to order (e.g. a vaccine strain), you can add them to `vax_taxids` in the `biorisk_db` folder. 

## Protein families to flag

If you want to make additional profile HMMs for the Common Mechanism to search for, simply create a multifasta of your protein sequences, and run [`build_hmms.sh`](https://github.com/nwheeler443/build_hmms/). You can then add the models to the biorisk database in the `biorisk` folder:

Usage:
``` 
build_hmms.sh -f [multifasta.fasta] -n database_name
sort database_name.hmm biorisk.hmm > biorisk.hmm
rm biorisk.hmm.h*
hmmpress biorisk.hmm
```

Dependencies: [`mmseqs`](https://mmseqs.com/), [`hmmer`](http://hmmer.org/)

You will then need to add rows to the `biorisk_annotations.csv` file. The rows must contain the names of the HMMs, a description, and a **Must flag** designation.

- **Must flag** = `TRUE`, the protein families will be flagged if they are detected in an order.
- **Must flag** = `FALSE`, they will only be flagged if the region also contains a best match to a regulated pathogen, and will be marked with a `WARNING` otherwise. 

## Protein families to clear

If you want to incorporate your own collection of known low concern proteins, you can follow a similar process in the `low_concern` folder:

``` 
build_hmms.sh -f [multifasta.fasta] -n database_name
cat database_name.hmm benign.hmm > benign.hmm
rm biorisk.hmm.h*
hmmpress benign.hmm
```