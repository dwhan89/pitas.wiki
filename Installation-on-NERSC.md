[Updated by DW on Oct 2nd]

This is rough scatch on how to install PITAS from scratch on NERSC cori. This instruction is mostly based on my memory of setting up NERSC account. So it might not 100% accurate, but it will give some idea what needs to be done.

# Set up `bashrc.ext`
First, we want to load a couple module. Open your '~/.bashrc.ext' and the following statements somewhere in the middle.

>     module load python/2.7-anaconda-4.4
>     module load openmpi
>     module load latex
>     module load gcc
>     module load gsl
>     module load cfitsio/3.410

**I remember I had to include numpy manually to my path....? Something to check**

# Install libsharp

There is a very concise instruction written by David Alonso for installing libsharp on NERSC, which you can find that here (https://github.com/LSSTDESC/NaMaster/blob/master/NERSC_installation.md)

Follow step (1) and step (2) in his instruction guides to install libsharp

**Note that this will compile libsharp with gnu compilers. I did some tests and you get noticeable speet-up using intel compiler instead. I don't remember the exact steps to do this with intel compilers at the moment. Once I figure it out, I will update the entry**

# Install Enlib

You can find the latest version of Enlib here (https://github.com/amaurea/enlib). Enlib doesn't provide the nersc compiler option file yet. I have my custom version of it, that works for me. You can find it here (https://github.com/dwhan89/pitas/blob/master/pitas/compile_opts/nersc_cori.mk). 

