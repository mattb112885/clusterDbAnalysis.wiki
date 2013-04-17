## Database limits

The presence\absence analysis will not work for more than 1997 genomes by default (the maximum number of columns in a SQLite database is 2000, and 3 columns are reserved for annotation and cluster information). Unless you have a giant compute cluster it's unlikely you'll want to run BLAST all vs. all on that many genomes anyway. This maximum can be increased up to 32767 by re-compiling SQLite with certain compile flags (see https://www.sqlite.org/limits.html )

The maximum length of a contig is 1 billion base pairs because that is the largest string that can be imported into SQLite. The limit can be increased by re-compiling SQLite with certain compile flags.

## Time and memory requirements

The database grows as O(N^2) where N is the number of genomes. See BENCHMARKS for some representative database sizes and plan hard drive use accordingly. The time to set up data and build the database also grows as O(N^2) but many steps can be reduced by parallelization.