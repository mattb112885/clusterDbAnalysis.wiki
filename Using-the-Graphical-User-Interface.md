**Note:** The graphical user interface requires installation of the [easygui](http://easygui.sourceforge.net/) Python module and access to an X server.

We have implemented several of the most common analyses based on genes of interest in a user-friendly graphical interface (GUI). 

** Single Gene Analysis **

To run analysis of a single gene (family) you will need either an alias for the gene or the gene's ITEP ID. Aliases are translated to ITEP IDs using the aliases file (aliases/aliases). Begin by running

$ python gui/SingleGeneAnalysis.py

Type the locus tag or ITEP ID into the box that appears.

The following analyses are currently supported:

TODO

**Note:** If you get an error saying the gene is not found, it is probably because the alias is not in the aliases file (aliases/aliases). ITEP can only recognize Locus tags and gene names if they are found in the original Genbank file that was provided as input when it was set up.