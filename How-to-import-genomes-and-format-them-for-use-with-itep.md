## Setting up data import from NCBI Genbank

1. Obtain genbank files for your organism. You can download these from ftp://ftp.ncbi.nih.gov/genomes/ and its subfolders.
1. Concatinate the genbank files if there is more than one contig (we need a “multi-genbank” file)
1. Put the genbank file in any folder EXCEPT $ROOT/genbank.

## Setting up data import from PubSEED

1. Identify the SEED ID for your organism by searching for it on the SEED website (pubseed.theseed.org)
1. Navigate to the following URL: ftp://ftp.theseed.org/genomes/genbank/
1. Download the genbank file and place it in any folder EXCEPT $ROOT/genbank

## Setting up data import from the DOE KnowledgeBase (kbase.us)

This set of directions assumes you have a FASTA file for the whole genome (unannotated) available. There is also a stand-alone version of KBase that can be used to run the IRIS commands, but the current release is very heavy-weight.

1. Obtain a Globus Online account so you can access the IRIS system through the KBase. Use one of these two links to sign up for an account (it does not matter which): https://gologin.kbase.us/SignUp or https://www.globusonline.org/ 
1. Navigate to http://www.kbase.us/services/docs/invocation/iris 
1. Log in with your Globus Online username and password.
1. Find an up-arrow button within the "file browser" box on the left side of the screen. Click on it and select your FASTA file to upload it to IRIS.
1. Run the following command in IRIS: fasta_to_genome [scientific_name] [domain] [genetic_code] < FASTA_FILE_NAME > GENOME_OBJECT_NAME
1. Run the following command in IRIS (it takes a couple minutes): annotate_genome < GENOME_OBJECT_NAME > ANNOTATED_GENOME_OBJECT_NAME
1. Find the newly-created genome object from IRIS in the file browser and click on it, then click the magnifying glass in the file browser to open it up in your web browser
1. Use your browser to save the JSON file to anywhere EXCEPT the $ROOT/genome directory (or the $ROOT/raw directory).
1. Run the following command (in ITEP) to convert it to a Genbank file. Save the genbank file anywhere EXCEPT $ROOT/genbank
$ kbaseGenomeToGenbank.py -t [taxid] ANNOTATED_GENOME_OBJECT_NAME > GENBANK_FILE_NAME.gbk

## How to format a genbank file for use with ITEP

Genbank files from any of the above sources will work with the following directions. User-supplied Genbank files should also work as long as they contain a TaxID, DNA sequences, an organism name and called genes in the appropriate places in the file.

1. Run the following command: 
$ convertGenbank2table.py -g [genbank_file] -v [versionnum]

This command will automatically copy your genbank file to $ROOT/genbank/[taxid].[versionnum].gbk, create a tab-delimited file with ITEP's required format in $ROOT/genbank/[taxid].[versionnum].txt, and add protein IDs, gene names, and locus tags from the Genbank file to an aliases file which is located in $ROOT/aliases/aliases . If you have aliases to add later that aren’t in the Genbank file you can add them manually to that file.

Run this command for each of your genbank files. If it complains about duplicated IDs and you really do have multiple genomes, run it with a different value for -v (the purpose of this is to distinguish between different organisms that are assigned the same TaxID, since NCBI no longer assigns unique TaxIDs to every organism).
