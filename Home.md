Welcome to the SEG_3D_SPWW_2015 wiki!

Feel free to refactor this wiki into individual pages if it gets unwieldy. 

# Installing Python API for Madagascar

There are different levels of Python integration used in Madagascar. Here we are trying to use Python to develop new processing routines. A simpler goal would be to use Scons to run existing Madagascar programs in a flow. 

    install anaconda http://continuum.io/downloads
    conda update conda
    conda install scons
    conda update ipython ipython-notebook
 
    sudo port install swig (3.0.7?)
    sudo port selfupdate
    sudo port install swig-python

    ./configure --prefix=/Users/duncan/bin/mad CC=/usr/bin/clang CXX=/usr/bin/clang++ API=Python
    scons
    scons install 

I tried to install scons using a version of conda that I had installed last year. It complained about pycosat. In the end I had to uninstall Anaconda by deleting the directory it was installed in and starting over with a fresh install. Before I did that I tried this which I saw in a blog post. It didn't work for me though. 

    conda update conda
    conda install -c https://conda.binstar.org/anaconda scons
    conda install --no-deps pycosat-0.6.1-py27_0.tar.bz2 


