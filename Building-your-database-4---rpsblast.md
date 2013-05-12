WARNING: The VM distribution is unable to run RPSBLAST against the full CDD due to memory limitations of a 32-bit machine (64-bit machines in VMs will only work if your host computer has sufficient virtualization capabilities, which many do not). Therefore if you try to run main4.sh it will fail unless you modify it to only search a particular database of interest (e.g. Pfam.pn instead of Cdd.pn) and not the entire CDD.

## Running RPSBLAST against NCBI's CDD database

The main4.sh script runs RPSBLAST for all of your input genomes against every conserved domain in the NCBI CDD database. It does so using Ruffus to parallelize calls. Running it takes about 1 hour for every N genomes (where N is the number of cores assigned) so it is highly recommended to run this in a UNIX screen.

Run main4.sh as follows (it must be run from $root like all the other main scripts):

    $ ./main4.sh [NCORES]

e.g. ./main4.sh 16 if you have 16 cores.

The script does the following:

1. If you have not run the script before, downloads a copy of the NCBI CDD database and unpacks it in the expected location.
1. Runs RPSBLAST against all of the conserved domains in the CDD. This includes PFAM, COG, TIGRFAM, SMART, and others.
1. Imports conserved domain data and the homology results into the ITEP database.

After running this setup, you can use several ITEP scripts to query for the conserved domain hits to proteins, get visualizations of the locations of those hits, and search for domains whose definitions match certain strings (such as "biotin" or "Ack"). See other tutorials for details.

NOTE - If you want to run RPSBLAST without putting the results in the database you can set up a folder with FASTA files in it and an RPSBLAST database, and then run Rpsblast_all_vs_one.py.