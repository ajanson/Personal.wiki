**Author:** Andrew Janson  
**Date:** 3/21/2016

###[SCI Shared Computational Systems](https://internal.sci.utah.edu/shared-computational-systems)  
* I don't know how many of these have FreeSurfer installed  
* I use kraken.sci.utah.edu

###Accessing SCI Network from a Windows Machine
* I use 2 programs to prevent myself from having to use the command line for everything

GUI File Browser: [WinSCP Download](http://winscp.net/eng/download.php)  
Command Line Interface: [PuTTY Download](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)  

Use the WinSCP to transfer files back and forth from your computer and SCI. You can also edit text files by right-clicking on them and clicking edit (necessary to get FreeSurfer set up later). Use PuTTY to run the command line.  

[Basic UNIX Commands](http://mally.stanford.edu/~sr/computing/basic-unix.html) if you know nothing about Linux.  

####WinSCP Login
* When WinSCP starts type in the host name as: **shell.sci.utah.edu**
* Then enter your SCI username and password
* Leave everything else as default and click **Login**

####PuTTY Login
* Type in the host name as: **kraken.sci.utah.edu**
* Connection type should be **SSH**
* Click **Open** and you will be prompted for your username and password

SCI Network File Structure
* WinSCP will often log you in to the directory from your last session and I do not remember the defaultex
* Your personal directory is located at: **<root>/home/sci/username/**
      *  Do your work here. (navigate here in PuTTY)
* The Butson Lab folder is located at: **<root>/usr/sci/Butson_Lab/**
