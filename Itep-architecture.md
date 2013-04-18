## Command-line scripts

### Piping and redirection primer

ITEP includes many command line scripts in the src/ directory. Most of these scripts (most exceptions are the ones intended to be the beginning or end of workflows) accept input from standard in (stdin) and print their results to standard out (stdout).

If you have a file with data you wish to input to one of these functions, you can do so either using the cat command:

    $ cat [infile] | [command]

or by using the "<" operator

    $ [command] < [infile]

The output to any command that normally prints results to the screen can be printed to a file instead using the ">" operator (or ">>" to append to an existing file)

    $ [command] > [outfile]

The input to one command can be outputted to another using pipes (as shown in the "cat" above). In general this is done by using commands like this:

    $ [command1] | [command2] > [results_file]

This is THE SAME as doing the following (which you might want to do in some cases, for example to prevent pipelines from getting too long or to check for issues):

    $ [command1] > [intermediate_file]
    $ cat [intermediate_file] | [command2] > [results_file]

An arbitrary number of commands can be linked in either of these manner (up to UNIX string length limits).

If you just have one item (e.g. a single gene ID) you can pipe it into a command using "echo":

    $ echo "[geneid]" | [command]

Make sure you enclose any IDs provided as direct input arguments (e.g. to echo) in quotes - if they contain pipes, for example, then the pipe will be interpreted by the shell as separating two non-existent commands and you will get an error. You don't need to put quotes around them if they are in a file.

Often you will want to search through results before piping them to another function - UNIX provides many functions for manipulating text files, such as "sort" (with -u for uniquing rows), "cut", and "grep" which come in handy in many situations. See the help for those functions for details on how to use them.

### Automation with bash scripts

It is straightforward to make a "bash script" that captures all of the command-line scripts used in a particular analysis. Just copy the commands that you used in your analysis and paste them into a text file (.sh), and then when you run it again (with appropriate input arguments) it will reproduce the results that you obtained in the interactive shell. See the scripts/ directory for examples of such scripts.

## Python libraries

ITEP contains several Python libraries that can be used for programmatic access to the data in the SQLite database. The PYTHONPATH variable is automatically appended appropriately when you source the SourceMe.sh file in the root of the repository so all you have to do is use this to get access to all the functions in a particular library.

    >>> from [packagename] import *

