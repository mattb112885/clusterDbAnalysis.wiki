## Biopython errors with genbank files

If you get errors parsing Genbank files, try upgrading your distribution of Biopython. They have fixed many issues related to Genbank files. **We require version 1.61 or better.**

If your contig names are longer than 16 characters you will need to let ITEP replace the contig names with shorter names in order to write new ones with ITEP IDs in them. This is due to a Biopython limitation.

## Database or disk is full

If you get a "database or disk is full" error and your disk is not full, try upgrading your version of SQLite - we encountered this with versions earlier than 3.7.15.2. So **We require version 3.7.15.2 or better**

If you're curious this occurs due to this bug that was fixed in that version: 

https://www.sqlite.org/src/info/e24ba5bee4

If you get a "SQLite header and source version mismatch" when installing the new version make sure you run ldconfig afterwards. See here:

http://stackoverflow.com/questions/6696861/how-do-i-upgrade-my-sqlite3-package-on-debian-lenny
