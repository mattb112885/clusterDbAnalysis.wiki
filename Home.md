Welcome to the clusterDbAnalysis (ITEP) wiki!

This wiki is intended to show how to perform some useful comparative analyses using the ITEP tools. For detailed documentation for each Python script, please type [nameofscript] -h or refer to the docs/ folder of ITEP.

1. [[Introduction to ITEP]]
1. [[ITEP architecture]]
1. [[ITEP data limitations]]

## Data setup and integration

1. [[Installing ITEP on your machine]]
1. [[Managing multiple ITEP instances on a machine]]
1. **[[How to import genomes and format them for use with ITEP]]** - Includes setting up the organisms used for the rest of these tutorials
1. [[Adding and removing genomes from existing ITEP databases]]
1. [[Specifying lists of organisms to cluster]]
1. [[Building your database 1 - BLASTP and BLASTN]]
1. [[Building your database 2 - MCL Clustering]]
1. [[Building your database 3 - Contig import]]
1. [[Building your database 4 - RPSBLAST]]
1. [[Running and troubleshooting OrthoMCL]]

## Comparative genomics with ITEP

The "steps" here refer to the four steps in Building your Database covered in above tutorials. Note that some sub-sections of the below tutorials might require other steps - we recommend just running all of them before doing anything (particularly anything that refers to a cluster requires you to have run main2.sh). Step 1 in building the database is always required no matter what analyses are performed.

### Analyses that require step 1 above

1. [[Searching for genes by gene properties]]
1. [[Searching for genes by homology with other genes]]
1. [[Obtaining a list of bidirectional-best BLAST hits]]
1. [[Obtaining information about genes]]
1. [[Turning ITEP IDs into human-readable formats]]
1. [[Building alignments and trees]] (parts of this tutorial require step 2)
1. [[Analyzing gene neighborhoods]] - Includes visualizing neighborhoods on a tree (requires step 2 for best results)

### Analyses that require steps 1 and 2 above

1. [[Searching for gene families by presence and absence patterns]]
1. [[Visualizing homology patterns]]
1. [[Building a concatinated gene tree]]
1. [[Generating draft metabolic reconstructions from a reference]]

### Analyses that require steps 1 and 3 above

1. [[Extracting DNA and amino acid sequences from a region of a genome, gene or protein]]
1. [[Searching for missing genes and identifying causes for absence with tBLASTn]]
1. [[Identifying the upstream regions of homologous proteins]] (also requires step 2)

### Analyses that require steps 1 and 4 above.
1. [[Searching for functions using conserved domains]]
1. [[Visualizing hits to conserved domains]]