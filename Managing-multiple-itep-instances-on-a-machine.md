## Motivation and getting started

One could imagine for example running two different studies looking at different groups of Bacteria (say, Lactobacillus and E. coli). You may want to run comparative analysis within each group but not between them. The current way to handle such a situation is to just make a separate ITEP database for each set of organisms.

Setting it up starts by just doing a git clone on the repository twice. Then you need to decide which copy you want to work with and source the appropriate SourceMe.sh file.

## Switching between ITEP instances

One use of the SourceMe.sh files is that it makes it easy to switch between ITEP instances in different folders. If you decide to source a particular SourceMe.sh from your .bashrc file (rather than every time before you start working), you will see this line when you log in:

The current ITEP database is located at: [Your_current_ITEP_root_directory]

Otherwise you will see the message when you source the file.

In order to change which database you are pointing at you should do the following:

1. Edit your .bashrc file to source the SourceMe.sh in a different copy of the repository
1. Log out and log back in.

After doing this all references to the database will refer to the database corresponding to the other copy of the repository.

## Checking which ITEP instance you are referencing

You can find the current root directory (which I will call $root in most of this tutorial) by running this simple command:

    $ db_getItepRoot.py

If it looks like you are having strange referencing issues, check this first! If it is pointing to the wrong place, you have sourced the wrong SourceMe.sh file.