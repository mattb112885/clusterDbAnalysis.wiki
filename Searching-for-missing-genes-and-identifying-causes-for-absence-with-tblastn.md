## tBLASTn primer

tBLASTn is a powerful tool that searches for proteins in a nucleotide sequence (such as the sequence of a whole contig) by translating it in all six possible frames (3 per strand) and then running a BLASTP against all of those translated regions. It has been used in tools such as GenePRIMP to identify and try to fix missing genes. However, it is useful to be able to identify such problems on-the-fly, and the tBLASTn program does not natively attempt to identify whether the hit regions correspond to any called proteins or (if so) how much overlap they have.

## ITEP wrapper for tBLASTn

We have included a program called db_TBlastN_wrapper.py that solves these problems by generating tBLASTn databases for contigs on the fly (from a specified set of organisms to run against), running tBLASTn against a set of input proteins and looking for overlaps with existing called genes. 

As an example, we searched for ribosomal protein L20 in Acetobacterium woodii (which does not have an annotated copy in the RefSeq annotation of Acetobacterium woodii) using the C. beijerinckii gene (Cbei_1571) as a seed.

$ db_getGenesWithAnnotation.py "L20" | grep "Cbei" | db_TBlastN_wrapper.py -o 931626.1 > tblastn_results

fig|290402.1.peg.1555   359     931626.1.NC_016894.1    Acetobacterium woodii DSM 1030  2362582 2362229 353     98.33   8e-33    132    -3      NOGENE                                  TBLASTN_CONTIG_931626.1.NC_016894.1_START_2362582_STOP_2362229

This indicates that there is a strong hit with length 353 (to a protein with length 359) in a region with no called gene. 

## Getting the amino acid sequence for a tBLASTn hit

We can get the amino acid sequence for this uncalled region using:

$ cat tblastn_results | db_getSequencesFromBlastResults.py -c -i 3 -s 5 -e 6 -t

(We will describe the db_getSequencesFromBlastResults.py function more in the tutorial "Extracting DNA and amino acid sequences from a region of a genome, gene or protein")

This command appends the following sequence to the tBLASTn results table:

IMRIKKGVNAKKKHKKVLKLAKGFYGAKSKLYRSANEAVMRAQRSSYVGRKEKKRNFRRLWITRINAGARMYDLSYSKFMFGLKQAGVEIDRKILADLAMNDINAFKDLVEVSKKNLN

This sequence can easily be added to an alignment of L20 proteins to confirm that it is very similar along the entire length.