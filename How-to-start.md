This is a guide for **GNU/Linux only**, but OpenGOO can run also on _Windows and Mac OSX **(guide incoming)**_

## Compiling the source (better way)
In this way you'll have the last version possible of OpenGOO with all new features.
 
### What you need
* A standard develop environment 
* CMake 
* Qt4 with header files 
* OpenAL and freealut
* Box2D v2.2.1 
* OpenGOO source

### Set up build environment 
First at all you have to set up your build environment, to do this you have:

* to install the standard develop tools (gcc make ...) from repository
    + on Ubuntu: `sudo apt-get install build-essential`
    + on Fedora: `yum groupinstall ‘Development Tools’` and `yum groupinstall ‘Development Libraries’`

* to install cmake from repository
    + on Ubuntu: `sudo apt-get install cmake`
    + on Fedora: `yum install cmake`

* to install OpenAL and FreeALUT from repository:
    + on Fedora: `yum install openal-devel freealut-devel`

* to install Qt4 with the header files from repository
    + on Ubuntu: `sudo apt-get install libqt4-core libqt4-gui libqt4-xml libqt4-dev libqt4-opengl libqt4-opengl-dev`
    + on Fedora: `yum install qt`

### Install Box2D v2.2.1
In some distribution (like **ArchLinux**) the last version **(v2.2.1)** is in the repository (so you can check with your package manager) but in the majority of the distribution the repository version is too old (like v2.0.1). **So you probably need to compile and install it!**

**USE CONSOLE**

* Download the source in your home `wget http://box2d.googlecode.com/files/Box2D_v2.2.1.zip`
* Unzip it `unzip Box2D_v2.2.1.zip`
* Configure 
    + `cd Box2D_v2.2.1/` 
    + `cmake -DCMAKE_INSTALL_PREFIX=/usr -DBOX2D_BUILD_SHARED=ON -DBOX2D_BUILD_STATIC=OFF -DBOX2D_BUILD_EXAMPLES=OFF .`

* Compile and install library
    + `make`
    + `sudo make install` or `su -c "make install"`
  
    **NOTE UNDER FEDORA THE LIB FILES (*.so) MUST BE RELINKED IN THE /usr/lib64 (if you use 64bit)**

### Building OpenGOO
This is the procedure to compile the **last git** _(development)_ version of OpenGOO (**WARNING** sometimes could have serious bug and doesn't work! **Give us feed back!**). 

**If you want update your version of OpenGOO you have to redo this procedure!**

**USE CONSOLE**

* Move in your home directory _(not obligatory the **home directory** but in this tutorial we use it)_

    `cd ~`

* Download the code 
 
    `git clone git://github.com/Mandarancio/OpenGOO.git`
     
* Configure and compile it

    * `cd ~/OpenGOO/`
    * `qmake OpenGOO.pro` in some distribution like Fedora `qmake-qt4 OpenGOO.pro`
    * `make`  

* Install **(is not obligatory you can use OpenGOO from the source folder)**

    * `sudo -s` or `su` (check you are in the same directory of beafore) 
    * `mkdir /opt/OpenGOO` (create game directory in opt)
    * `mv OpenGOO /opt/OpenGOO/OpenGOO.bin` (move the executable)
    * `mv *.index` and `mv *.level` and `mv *.svg` (move the resurce)
    * Create a script for run OpenGOO 
        * `touch /usr/bin/OpenGOO` (create file)
        * modify it with your favorite text editor (I use nano) `nano /usr/bin/OpenGOO` and add this 

              `#!/bin/sh`
               
               `cd /opt/OpenGOO/`
              
              `./OpenGOO`
        
        * make it executable `chmod +x /usr/bin/OpenGOO`
    * Clean the build directory 
        * `exit` (you return normal user)
        * `cd ~` or `cd WHERE_YOU_DOWNLOAD_THE_SOURCE`
        * `rm -rf OpenGOO/`

##Enjoy It
Now you can run **OpenGOO** directly from your console simply with `OpenGOO` command!

There are some flag that you can use:

    -debug  (for more debug output)
    -fps    (to show courrent fps)
    -opengl (use opengl for more performances)
    example:
    ./OpenGOO -opengl -debug

**Enjoy!**



## Installation in Foresight
  `sudo conary install opengoo=gameway.rpath.org@fl:2`

Start it from menu entry or use 'opengoo' in console

## Using the Ubuntu packages

## And now?

Now enjoy the game, if you wanna build new level this is the wiki page : 
Else if you wanna try new levels go here [GET NEW LEVELS](https://github.com/Mandarancio/OpenGOO/wiki/Get-new-levels)