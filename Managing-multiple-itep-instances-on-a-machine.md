## Motivation and getting started

One could imagine for example running two different studies looking at different groups of Bacteria (say, Lactobacillus and E. coli). You may want to run comparative analysis within each group but not between them. The current way to handle such a situation is to just make a separate ITEP database for each set of organisms.

Setting it up starts by just doing a git clone on the repository twice. Then you need to decide which copy you want to work with and source the appropriate SourceMe.sh file.

## Switching between ITEP instances

One use of the SourceMe.sh files is that it makes it easy to switch between ITEP instances in different folders. Just source the other file and you should be good to go.

## Checking which ITEP instance you are referencing

You can find the current root directory (which I will call $root in most of this tutorial) by running this simple command:

    $ db_getItepRoot.py

If it looks like you are having strange referencing issues, check this first! If it is pointing to the wrong place, you have sourced the wrong SourceMe.sh file. Note that if you wish whenever you see "$root" in this tutorial you can use the db_getItepRoot.py command directly to replace it. For example, to view the organisms file for the version of ITEP you are currently pointing at, use:

    $ cat `db_getItepRoot.py`/organisms;

To view the groups file:

    $ cat `db_getItepRoot.py`/groups;

To view the aliases file:

    $ cat `db_getItepRoot.py`/aliases/aliases;

And so on... Note the ` is a backtick, not an apostrophe.