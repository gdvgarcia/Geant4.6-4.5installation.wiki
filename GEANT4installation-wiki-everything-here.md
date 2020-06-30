## Welcome to the GEANT4installation!

This is a step by step tutorial that show how to install the GEANT4 10.5 and 10.6  in a CentOS 7 (my CentOS 7 PC is totally new). So this is all you need to do to get the GEANT4 10.5 and 10.6 - with not so many advanced features - in your machine. Ps. G4 10.01p03 did not work so well with this procedure and it has also more requirements, so I would not recommend to follow this tutorial for that version.

If you want only the commands to put in your terminal, you can go to the code in this repertory.

This was created and tested in April 2020.

##  Prerequisites

( check if you have a cmake in your machine. To update your cmake follow these steps : 

### Updating cmake version

(If you have to update your cmake follow this instructions (here we will update to cmake 3.15.0) : 

$ cd --

$ wget https://cmake.org/files/v3.15/cmake-3.15.0.tar.gz

$ tar -zxvf cmake-3.15.0.tar.gz

$ cd cmake-3.15.0

$ sudo ./bootstrap --prefix=/usr/local

This may take a while.

$ sudo make

$ sudo make install

$ vi ~/.bash_profile PATH=/usr/local/bin:$PATH:$HOME/bin

Close your terminal. Open it again and check the version :

$ cmake --version

you're now with a good version of the cmake.)

First check that you have a GNU Compiler Collection 4.9.3 or higher with the command :

$ gcc --version

If you have to update you GNU follow the next section guide. If not, just jump next section.

### GNU Compiler Collection updating

### GCC for GEANT4 10.5 - the 10.6 version way is just after this sub-section

Log as root and check if you have all necessary packages for the updating.

$ ssh root@IP_Address -p Port_number 

(to find your IP address try : 

$ hostname -I 

take the first one (there might be more than one if you are using a virtual machine and they are separated by blank space. The port number can be found with 

$ getent services ssh 

The number that appears in the text line after the command will be your port number.)

$ yum -y update

This may take a few minutes.

Now install GCC from the official repertory :

$ yum -y install gcc

This would probably do nothing, because the official repertory does not contain updates GCC. Now update c++ in your gcc.

$ yum -y install gcc-c++

This would probably do nothing again, but, now, we can continue, first is recommended to open a screen : 

$ yum install screen

$ screen -U -S gcc

Now we download the source, unzip it and go to its directory : 

$ wget http://ftp.mirrorservice.org/sites/sourceware.org/pub/gcc/releases/gcc-9.3.0/gcc-9.3.0.tar.gz

$ tar zxf gcc-9.3.0.tar.gz

$ cd gcc-9.3.0

Now install prerequisites : 

$ yum -y install bzip2

$ ./contrib/download_prerequisites

Now, start configuring the GCC build environment : 

$ ./configure --disable-multilib --enable-languages=c,c++

Once it is completed, run the following commands to compile the source code. 

$ make -j N

Where N is the number of cores you have in your computer. For me is 2.

It may take a few hours.

$ make install

Now, just verify if you have it updated with : 

$ gcc --version

You should be good to go.

### GCC for GEANT4 10.6 

Log as root and check if you have all necessary packages for the updating.

$ ssh root@IP_Address -p Port_number

(to find your IP address try :

$ hostname -I

take the first one (there might be more than one if you are using a virtual machine and they are separated by blank space. The port number can be found with

$ getent services ssh

The number that appears in the text line after the command will be your port number.)

$ yum -y update

This may take a few minutes.

Now install the repertory where you can get the latest versions of the GCC : 

$ sudo yum install centos-release-scl

Now download the GCC (here I choose the version 7, but you are free to take the 9 or 6 or etc. if you want) : 

$ sudo yum install devtoolset-7

To enable the GCC version use this : 

$ scl enable devtoolset-7 bash

For every new terminal, GCC will come back to the official CentOS 7 version, so you have to enable again if you want to use a newer version. Check if everything work fine with : 

$ gcc --version

You should be good to go.

### GNU maker version

First check that you have a GNU maker 4.3 or higher with the command :

$ make --version

If you have to update your GNU follow the next section guide. If not, just jump next section.

### GNU maker updating

Log as root : 

$ ssh root@IP_Address -p Port_number 

(to find your IP address try : 

$ hostname -I 

take the first one (there might be more than one if you are using a virtual machine and they are separated by blank space. The port number can be found with 

$ getent services ssh 

The number that appears in the text line after the command will be your port number.)

Install the source and unzip it : 

$ wget http://ftp.gnu.org/gnu/make/make-4.3.tar.gz

$ tar xvf make-4.3.tar.gz

Now we can build it : 

$ cd make-4.3/

Now, start configuring the GNU build environment : 

$ ./configure

Once it is completed, run the following commands to compile the source code. 

$ make

$ make install

Now, just verify if you have it updated with : 

$ make --version

Exit the root user and close your terminal. Check your version again. If not updated, repeat the procedure again without logging as root this time and with a little change that is : 

$ sudo make install

And close your terminal and check the version again. This time it should work for sure.

## Packages necessary to install before building

You would need these packages for building the GEANT 4 with the a bit of advanced features that are highly recommended.

$ sudo yum install expat

$ sudo yum install expat-devel

$ sudo yum install zlib

$ sudo yum install zlib-devel

$ sudo yum -y install bzip2

$ sudo yum install xerces-c 

$ sudo yum install xerces-c-devel

$ sudo yum install motif

$ sudo yum install openmotif-devel

$ sudo yum install qt5-qtbase-devel

$ sudo yum install libXmu

$ sudo yum install libX11-devel

$ sudo yum install freeglut-devel


## Building the GEANT 4

Download the source at https://geant4.web.cern.ch/support/download_archive - Geant4 10.5 (or 10.6 if you want, but remember to replace 5 with 6 in the following commands) - GNU or Linux tar format (32.8Mb, 34413415 bytes). Create a directory where to put the downloaded source :

$ mkdir geant4

Put your downloaded source there and then in your terminal : 

$ cd geant4

Decompress the file : 

$ tar xvf geant4.10.05.p01.tar.gz

$ mkdir geant4.10.05-build

$ cd geant4.10.05-build

Here we are going to build with cmake : 

$ cmake -DCMAKE_INSTALL_PREFIX=/home/[insert-here-your-user-name]/geant4/geant4.10.05-install /home/[insert-here-your-user-name]/geant4/geant4.10.05.p01

Now we start to put the basic advanced features in it :

$ cmake -DGEANT4_INSTALL_DATA=ON .

$ cmake -DGEANT4_USE_GDML=ON .

$ cmake -DGEANT4_USE_QT=ON .

$ cmake -DGEANT4_USE_OPENGL_X11=ON .

$ cmake -DGEANT4_USE_XM=ON .

Optional 

$ cmake -DGEANT4_USE_RAYTRACER_X11=ON .

Then we can finally make it (N the number of cores in your machine): 

$ make -jN

This may take a few hours.

Once the build has completed, you can install Geant4  : 

$ make install

And you finished the installation.

### Postinstall Setup

Assuming you are at /home/[insert-here-your-user-name]/geant4/geant4.10.05-install/bin, you can configure your Geant4 to run your applications with (you have to do it every time you open a new terminal) :

$ . geant4.sh

Or you can make it possible to open the application at the terminal always editing the bashrc with : 

$ gedit ~/.bashrc

Then add this line of code to a new last line of the bash document : 

$ source /home/[insert-here-your-user-name]/geant4/geant4.10.05-install/geant4.sh

Save the document and close the terminal.

Now you can try to run your first examples to test your Geant4 : 

http://geant4-userdoc.web.cern.ch/geant4-userdoc/UsersGuides/InstallationGuide/html/quickstart.html

Here you can find how to create the simple example B1 that comes already with the Geant4 download.

Good luck with your simulation!

### My sources :

https://linuxhostsupport.com/blog/how-to-install-gcc-on-centos-7/

http://geant4-userdoc.web.cern.ch/geant4-userdoc/UsersGuides/InstallationGuide/html/

https://linuxize.com/post/how-to-install-gcc-compiler-on-centos-7/

https://www.youtube.com/watch?v=dVF1MWGEcxg


And this is the way I installed, so I tested that it works.

Remember that it can get outdated. 

Last test : April 2020.

Keywords : Download geant4 for Centos 7. install geant4 for Centos 7. dowloading geant4 for Centos 7. build geant4 for Centos 7 . building geant4 for Centos 7. geant4 in for Centos 7. Full download geant4 explanation.