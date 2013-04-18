## Running main.sh

The script that automatically runs BLASTP and BLASTN all vs. all for your organisms is main.sh. It is run as

    $ ./main.sh [NCORES]

Note that this and the other "main" scripts MUST be run while you are currently in $root or they will not work. This requirement might be fixed in a later version.

For example if you have 16 cores, run

    $ ./main.sh 16

The script will do the following, in order:

1. The script first does consistency checks on the input files - checking to make sure the file names are in the correct format, that taxIDs and organism names are available for everything, that the format of the tab-delimited files in raw/ are correct, that every genbank file has a raw file, and several other sanity checks that should always pass if you ran convertGenbankToTable.py successfully on your input genbank files. (see "How to import genomes and format them for use with ITEP" for details)
1. The script then takes the tab-delimited files and makes FASTA files (nucleotide and amino acid) for each of them, and compiles each one into a BLAST database.
1. The scripts use the parallelization capabilities of Ruffus to run BLASTP and BLASTN all vs. all.
1. The scripts calculate gene neighborhoods for each gene in every organism and cache them
1. The results of all of these calculations are stored in a SQLite database that is created in $root/db/DATABASE.sqlite

Note: One reason that the FASTA files are kept separate rather than concatinating them before building the BLAST database is that it allows us to add new organisms to the ITEP database and not have to re-run BLAST all vs. all against all of the organisms that had already been run.

With only three genomes (as in this tutorial) and 9 cores (only 9 BLASTs need to be run) this step takes less than 10 minutes. The time goes up as N^2 where N is the number of organisms, so we recommend running it in a UNIX screen when you are analyzing many genomes.

Any of the analysis scripts that do not depend on genome sequences, RPSBlast or clustering results can be run after completing this step.