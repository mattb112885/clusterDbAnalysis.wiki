## Importing contigs

## Importing contigs

Contig sequences can be imported into the ITEP database using the main3.sh function. 

To import the genome sequences run the following from the $root directory (it will only work if you run it from here):

$ ./main3.sh

It is necessary to run this command if you wish to get the DNA sequences (or their translations) for tBLASTn hits or for other regions of the genome or in order to match up tBLASTn hits with existing called genes (unless you specify the contig IDs in the same manner as they are in the database - append the organism ID to the contig IDs provided in the input Genbank files).

WARNING: The function directly imports the sequences as strings - in the future we would like to instead support searching a local file to avoid the memory footprint of this but it is not implemented at this time. Since ITEP was designed with bacteria and archaea in mind the current limit for contig length is 10 million base pairs (10 Mb). If your contigs are longer than this you will get an error to this effect and will have to go into src/internal/builddb_3.sql and increase the maximum length of the "seq" variable.