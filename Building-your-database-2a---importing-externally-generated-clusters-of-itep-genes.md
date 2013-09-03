This section describes how you can use other methods that are not directly supported by ITEP to cluster data and then import the results into the ITEP database to perform any analysis that can be done with native analysis (e.g. MCL). Other clustering methods are numerous but include neighborhood-based clustering, phylogenetic approaches, clustering bidirectional-best blast hits only (such as in [this example](https://github.com/mattb112885/clusterDbAnalysis/wiki/Obtaining-a-list-of-bidirectional-best-blast-hits)), and so on.

**The most important requirement for using externally generated clustering results is that the gene IDs for all of your clusters must be ITEP gene IDs (matching fig\|\d+\.\d+\.peg\.\d+).** This must be done so that it is possible to match up the clustering results with the gene information that is imported into the database in the first step. To help with this task, you can convert other formats such as locus tags into ITEP IDs, or you can use ITEP scripts to export the data in common formats such as FASTA that include the correct IDs in them.

## Importing externally generated clusters

The import script, importExternalClustering.py, accepts clusters in two formats, the "flat" format and the "line" format. The "line" format is outputted by some clustering programs (including MCL) and is simply a tab-delimited file containing gene IDs, with one line per cluster. In the following example, geneid1, 2, and 3 are in one cluster, while geneid4 and 5 are in a second cluster.

    [geneid1] [geneid2] [geneid3]
    [geneid4] [geneid5]

The "flat" format, on the other hand, consists of exactly three columns: a run ID (specifying how the clustering was performed and an ID from which to grab exactly the result you imported), a cluster id (one for each cluster) and a gene ID. The following file contains an equivalent clustering result to the one above.

    [runid] 1 [geneid1]
    [runid] 1 [geneid2]
    [runid] 1 [geneid3]
    [runid] 2 [geneid4]
    [runid] 2 [geneid5]

You must specify the format of your input file when calling importExternalClustering.py. The script will check your input format (though it isn't completely foolproof it should be fairly robust) and then copy the input file to the expected location and run the SQL necessary to import the data into ITEP for further analysis.

## Example: Clustering bidirectional-best hits only and importing the results

Suppose that you want to run MCL only on bidirectional-best BLAST hits. You can do this by first generating a list of bidirectional-best BLAST hits, then running MCL on the results, and finally importing the results using importExternalClustering.py.

As described [in another tutorial](https://github.com/mattb112885/clusterDbAnalysis/wiki/Obtaining-a-list-of-bidirectional-best-blast-hits), bidirectional best blast hits for all of the genomes in the ITEP database can be obtained using a single call. Lets use "maxbit" as a criterion for what is considered "best", because MCL requires a symmetric score to work properly and E_values are not symmetric (not the same from query to target as from target to query).

    $ db_bidirectionalBestHits.py -m maxbit > best_hits

This output file contains the three pieces of information that are necessary for running MCL: The IDs of the two nodes and the weight. MCL expects a three-column table (id1, id2, weight) so lets reformat this

    $ cat best_hits | cut -f 1,2,4 > best_hits_reformatted

After doing this, run MCL (I use the default inflation parameter of 2.0) as follows:

    $ cat best_hits_reformatted | mcl - --abc -I 2.0 -o bbh_clustered;

This results in a "line"-formatted file that can be imported into ITEP. I used a run ID "bbh_clustering_mcl_I_2.0_maxbit" to specify how the clustering was done:

    $ importExternalClustering.py -l -r bbh_clustering_mcl_I_2.0_maxbit bbh_clustered;

If all goes well you will see it in your list of cluster runs:

    $ db_getAllClusterRuns.py
    bbh_clustering_mcl_I_2.0_maxbit