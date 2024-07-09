## Database version errors

If you see one of the following errors:

     BLAST Database error: Error: Not a valid version 4 database.
     Error: Database was built with a different version of Diamond and is incompatible.

It is likely that you have a very old version of BLAST or DIAMOND installed. This is because `defaults` conda channel contains outdated versions of dependencies for both Diamond and BLAST, and so if you don't set a strict channel priority that includes `conda-forge`​ at the top, you end up stuck with really old versions of them.

This can be solved by running the following commands in order (which is part of [Bioconda setup](https://bioconda.github.io/#usage)):

    conda config --add channels defaults
    conda config --add channels bioconda
    conda config --add channels conda-forge
    conda config --set channel_priority strict