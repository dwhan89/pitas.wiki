[Updated by DW on Oct 2nd]

This is rough scatch of how to install PITAS from scratch on NERSC cori. This instruction is mostly based on my memory of setting up NERSC account. So it might not 100% accurate, but it will give some idea what needs to be done.

# Set up `bashrc.ext`
First, we want to load a couple module. Open your '~/.bashrc.ext' and the following statements somewhere in the middle.

>     module load python/2.7-anaconda-4.4
>     module load openmpi
>     module load latex
>     module load gcc
>     module load gsl
>     module load cfitsio/3.410

**I remember I had to include numpy manually to my path....? I am not sure whether this is still the case.**

# Reinstall fftw3 (optional)

Technically, you don't need to install fftw3 in order to run PITAS. But, in the absence of fftw3, enlib uses numpy fft routine, which is significantly slower than fftw3 on Cori cluster. There is default installation of fftw3 library and pyfftw. I found that default pyfftw doesn't work (if it does work for you, I don't you recommend you reinstalling it). If you want to proceed, here is a quick instruction.

**You need to compile fftw3 three times, because pyfftw installtion requires all three options ("default", "float", "double").**

1. wget http://www.fftw.org/fftw-3.3.6-pl2.tar.gz
2. tar -zxvf fftw-3.3.6-pl2.tar.gz
3. cd fftw-3.3.6-pl2/
4. ./configure --prefix=[path2yourinstdir] --enable-threads --enable-shared
5. make -j12
6. make install
7. ./configure --prefix=[path2yourinstdir] --enable-threads --enable-shared --enable-long-double
8. make -j12
9. make install
10. ./configure --prefix=[path2yourinstdir] --enable-threads --enable-shared --enable-float
11. make -j12
12. make install
13. Update your ~/bashrc.ext to include new installation of fftw library

ex)
* CPATH="[path2yourinstdir]/include:$CPATH"
* LD_LIBRARY_PATH="[path2yourinstdir]/lib:$LD_LIBRARY_PATH"
* LIBRARY_PATH="[path2yourinstdir]/lib:$LIBRARY_PATH"

14. Force reinstall pyfftw with pip following the instruction here (https://stackoverflow.com/questions/33669846/forcing-pip-to-recompile-a-previously-installed-package-numpy-after-switchin)

# Install libsharp

There is a very concise instruction written by David Alonso for installing libsharp on NERSC, which you can find that here (https://github.com/LSSTDESC/NaMaster/blob/master/NERSC_installation.md)

Follow step (1) and step (2) in his instruction guides to install libsharp

**Note that this will compile libsharp with gnu compilers. I did some tests and you get noticeable speet-up using intel compiler instead. I don't remember the exact steps to do this with intel compilers at the moment. Once I figure it out, I will update the entry**

# Install Enlib

You can find the latest version of Enlib here (https://github.com/amaurea/enlib). Enlib doesn't provide the nersc compiler option file yet. I have my custom version, that works for me. You can find it here (https://github.com/dwhan89/pitas/blob/master/pitas/compile_opts/nersc_cori.mk). Now follow the installion instruction on Enlib repository to install Enlib.

**README: If you installed libsharp with gnu compilers**

If you installed libsharp with gnu compilers, which you did if you followed David Alonso's instruction above, you will notice that some modules that depends on libsharp throw errors when you try to compile them with nersc_cori.mk file. This is because the default compiler option on nersc_cori.mk is intel. The workaround is to install these failing modules with gnu compilers. Swap your compile option file to guu.mk and reinstall these particular modules. 
 
# Installing PITAs

```
  cd <path to pitas>/pitas
  export PITAS_COMP=<Compiler File> ! ex) export PITAS_COMP=nersc_cori
                                    ! Check pitas/compile_opts for more options
  make
  cd ..
  pip install -e . --user           ! install python module 
```
