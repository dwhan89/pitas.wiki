[Updated by DW on Oct 2nd]

This is rough scatch on how to install PITAS from scratch on NERSC cori. This instruction is mostly based on my memory of setting up NERSC account. So it might not 100% accurate, but it will give some idea what needs to be done.

# Set up `bashrc.ext`
First, we want to load a couple module. Open your '~/.bashrc.ext' and the following statements somewhere in the middle.

> module load python/2.7-anaconda-4.4
> module load openmpi
> module load latex
> module load gcc
> module load gsl
> module load cfitsio/3.410
> HEALFIX_DIR="/global/common/cori/contrib/hpcosmo/hpcports_gnu-4.0/healpix-3.30.1_62c0405b-4.0/"
> CPATH="$HEALFIX_DIR/include:$CPATH"
> LD_LIBRARY_PATH="$HEALFIX_DIR/lib:$LD_LIBRARY_PATH"
> LIBRARY_PATH="$HEALFIX_DIR/lib:$LIBRARY_PATH"


# Install 

