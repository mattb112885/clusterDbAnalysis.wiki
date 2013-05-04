
## Obtaining the ITEP virtual machine

TODO - link to where to download this

The Virtual machine (VM) Operating System is Ubuntu 13 with a single user "ITEP" (password is ITEP). The default size of the hard drive is 50 GB but it is dynamically allocated so as long as the host has sufficient hard drive space, it should expand to the size of your actual data. If you have a large number of genomes to analyze (more than 50 or so), we highly recommend NOT using the VM and installing ITEP and its dependencies on a Linux server instead.

## Loading the VM in VirtualBox

TODO - directions on how to load up the VM

By default the VM will only use one core. To improve the speed of database building and some of the analyses, you should allow it to use more cores.  Once you load your machine into VirtualBox, right click on it and click "settings...". Then go to "system" on the left-side menu, and click on the "processors" tab. Note that you will only be able to do this if your host machine has hardware virtualization capabilities.

## What is in the VM

The VM includes two copies of ITEP - one pre-built database containing the three genomes we will focus on in this tutorial, and one empty copy. The empty one is intended to be used with a user's own genomes. The VM also includes up-to-date versions (as of May 2013) of all of the dependencies for the ITEP scripts.

The tutorial copy is located at /home/itep/LATEST_ITEP/TUTORIAL_EXAMPLE and includes pre-computed BLAST results and samples of clustering results that you can query right away after sourcing the SourceMe.sh file. The empty ITEP database (which the user should populate using the directions in this tutorial) is located at /home/itep/LATEST_ITEP/master

To choose one of the ITEP distributions to use and automatically point to it at log in time, edit the .bashrc file and comment out one of the clearly-labeled lines at the bottom of the file.

    emacs -nw ~/.bashrc

Alternatively, just source the SourceMe.sh file for the copy that you want to use each time you log into the virtual machine (this is likely a better idea if you will be switching between them a lot).