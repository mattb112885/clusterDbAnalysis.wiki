## Biopython errors with genbank files

If you get errors parsing Genbank files, try upgrading your distribution of Biopython. They have fixed many issues related to Genbank files. **We require version 1.61 or better.**

If your contig names are longer than 16 characters you will need to let ITEP replace the contig names with shorter names in order to write new ones with ITEP IDs in them. This is due to a Biopython limitation.

## Database or disk is full

If you get a "database or disk is full" error and your disk is not full, try upgrading your version of SQLite - we encountered this with versions earlier than 3.7.15.2. So **We require version 3.7.15.2 or better**

