The following databases will need to be installed prior to running the CommonMechanism pipeline. Please place all databases in the same folder (this folder can contain other databases or scripts). The resulting file structure (and required storage space) will be as follows:

    databases/
    databases/nr_dmnd (~276 Gb) 
    databases/nr_blast (~375 Gb)   (optional)
    databases/nt_blast (~280 Gb) 
    databases/benign_db (~350 Mb)
    databases/biorisk_db (~1.0 Gb)
    databases/nodes.dmp (~100 Mb)
    databases/names.dmp (~200 Mb)

## Benign and Biorisk Databases 
The benign_db database can be downloaded [here](https://bham-my.sharepoint.com/personal/n_wheeler_bham_ac_uk/_layouts/15/guestaccess.aspx?share=EixvesiY0ylNlUWP6-KxR1sBFruv5mRBbWIdTharAR2xgA&e=gywBC9).

The biorisk_db files can be downloaded [here](http://biodata.digital/) - please make sure the files are downloaded to the right folder, so the Common Mechanism can find them. 

Any HMM database needs to be formatted with hmmpress before it can be used. 

## BLAST Database
The Common Mechanism requires the BLAST nt database. The files for the BLAST nt database are located at https://ftp.ncbi.nlm.nih.gov/blast/db/. Users can download the BLAST database (including 700+ files) within the `nt_blast/` folder by using the following command:

      update_blastdb.pl --passive --decompress nt
   
This command requires the BLAST executables to be installed (see [BLAST Download](#blast-aligner))

If you are having trouble running the command after installing BLAST with conda, edit the first line of the update_blastdb.pl script in your environment bin to use /usr/bin/env perl instead of /usr/bin/perl.


Users can also download the BLAST nr database to check the relative speed and accuracy of BLAST vs DIAMOND search on their machine:

      update_blastdb.pl --passive --decompress nr

## DIAMOND Database
The CommonMechanism database will be provided via Amazon AWS. Please email Jennifer Lu (jennifer.lu717@gmail.com) for instructions to download the database. 

## NCBI taxonomy database
Please download the NCBI taxonomy database using the following commands:

      wget -c ftp://ftp.ncbi.nih.gov/pub/taxonomy/taxdump.tar.gz 
      tar -zxvf taxdump.tar.gz

