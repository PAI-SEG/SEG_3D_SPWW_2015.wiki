Welcome to the SEG_3D_SPWW_2015 wiki!

Feel free to refactor this wiki into individual pages if it gets unwieldy. 

# Installing Madagascar

* https://www.macports.org/ 
* http://www.ahay.org/wiki/Installation
* http://www.ahay.org/wiki/Advanced_Installation
* http://www.ahay.org/wiki/Advanced_Installation#Mac_OS_X discusses using macports to fftw and quartz

# Installing Python API for Madagascar

There are different levels of Python integration used in Madagascar. Here we are trying to use Python to develop new processing routines. A simpler goal would be to use Scons to run existing Madagascar programs in a flow. 

Step 1 is to install Python with a full suite of scientific libraries. I used Anaconda which I downloaded from http://continuum.io/downloads

Then in a MacOSX terminal I used 'conda' to install the Python notebook application

    conda update conda
    conda install scons
    conda update ipython ipython-notebook

# To use port you need MacPorts
Source Installation
If on the other hand you decide to install MacPorts from source, there are still a couple of things you will need to do after downloading the tarball before you can start installing ports, namely compiling and installing MacPorts itself:

“cd” into the directory where you downloaded the package and run “tar xjvf MacPorts-2.3.3.tar.bz2” or “tar xzvf MacPorts-2.3.3.tar.gz”, depending on whether you downloaded the bz2 tarball or the gz one, respectively.
Build and install the recently unpacked sources:
cd MacPorts-2.3.3
./configure && make && sudo make install
Optionally:
cd ../
rm -rf MacPorts-2.3.3*
These steps need to be perfomed from an administrator account, for which “sudo” will ask the password upon installation. This procedure will install a pristine MacPorts system and, if the optional steps are taken, remove the as of now unnecessary MacPorts-2.3.3 source directory and corresponding tarball.

To customize your installation you should read the output of “./configure --help | more” and pass the appropriate options for the settings you wish to tweak to the configuration script in the steps detailed above.

You will need to manually adapt your shell's environment to work with MacPorts and your chosen installation prefix (the value passed to configure's --prefix flag, defaulting to /opt/local):

Add ${prefix}/bin and ${prefix}/sbin to the start of your PATH environment variable so that MacPorts-installed programs take precedence over system-provided programs of the same name.
If a standard MANPATH environment variable already exists (that is, one that doesn't contain any empty components), add the ${prefix}/share/man path to it so that MacPorts-installed man pages are found by your shell.
For Tiger and earlier only, add an appropriate X11 DISPLAY environment variable to run X11-dependent programs, as Leopard takes care of this requirement on its own.
Lastly, you need to synchronize your installation with the MacPorts rsync server:

sudo port -v selfupdate
Upon completion MacPorts will be ready to install ports!

It is recommended to run the above command on a regular basis to keep your installation current. Type “man port” at the command line prompt and/or browse over to our Guide to find out more information about using MacPorts. Help is also available.

To use the Python API you need Swig 
 
    sudo port selfupdate
    sudo port install swig
    sudo port install swig-python

Now you can install Madagascar 

    ./configure --prefix=/Users/duncan/bin/mad CC=/usr/bin/clang CXX=/usr/bin/clang++ API=Python
    scons
    scons install 

I tried to install scons using a version of conda that I had installed last year. It complained about pycosat. In the end I had to uninstall Anaconda by deleting the directory it was installed in and starting over with a fresh install. Before I did that I tried this which I saw in a blog post. It didn't work for me though. 

    conda update conda
    conda install -c https://conda.binstar.org/anaconda scons
    conda install --no-deps pycosat-0.6.1-py27_0.tar.bz2 

# My .bash_profile
********************************************************************************************************
This is my .bash_profile , i couldn't figure out the path until i did this....
PATH=/Users/mohamadkreidieh/RSFROOT/bin:/Users/mohamadkreidieh/Madagascar1.7/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/X11/bin
export RSFROOT=/Users/mohamadkreidieh/RSFROOT
source /Users/mohamadkreidieh/RSFROOT/share/madagascar/etc/env.sh
********************************************************************************************************