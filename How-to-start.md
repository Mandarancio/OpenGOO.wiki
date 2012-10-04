This is a guide for **GNU/Linux only**, but OpenGOO can also run on _Windows and Mac OSX_  
Help us writing the guide for these platforms!

## Compile the source
In this way you'll have the latest version on repository of OpenGOO with all new features. 
Mind it could be unstable or buggy and the compilation process could not finish too!

With the first alpha we'll provide the binaries.
 
### What you need
* A standard development environment
* CMake 
* Qt4 with header files 
* OpenAL and freealut
* OpenGOO source

### Set up the build environment
First of all you'll have to set up your build environment:

* install the standard development tools (gcc make ...) from repository
    + on Ubuntu: `sudo apt-get install build-essential`
    + on Fedora: `yum groupinstall ‘Development Tools’` and `yum groupinstall ‘Development Libraries’` 
    
* install cmake from repository
    + on Ubuntu: `sudo apt-get install cmake`
    + on Fedora: `yum install cmake`  

* install OpenAL and FreeALUT from repository:
    + on Fedora: `yum install openal-devel freealut-devel`  

* install Qt4 with the header files from repository
    + on Ubuntu: `sudo apt-get install libqt4-core libqt4-gui libqt4-xml libqt4-dev libqt4-opengl libqt4-opengl-dev`
    + on Fedora: `yum install qt`

### Build OpenGOO
This is the procedure to compile the **last git** _(development)_ version of OpenGOO, repeat the procedure every time you want to update the game.

**USE THE CONSOLE**

* Move into your home directory or any folder you like

    `cd ~`

* Download the code 
 
    * With git: `git clone git://github.com/Mandarancio/OpenGOO.git`
    * Without git: [Zip archive](https://github.com/Mandarancio/OpenGOO/zipball/master), [Tar archive](https://github.com/Mandarancio/OpenGOO/tarball/master) and extract the files.  
     
* Configure and compile the game

    * `cd ~/OpenGOO/`
    * `qmake OpenGOO.pro` in some distribution like Fedora type `qmake-qt4 OpenGOO.pro`
    * `make`  

* Install **(optional)**

    * `sudo -s` or `su` 
    * `mkdir /opt/OpenGOO` (creates the game directory in /opt)
    * `mv OpenGOO /opt/OpenGOO/OpenGOO.bin` (moves the executable)
    * `mv *.index` and `mv *.level` and `mv *.svg` (moves the resurces)
    * Create a script for running OpenGOO 
        * `touch /usr/bin/OpenGOO` (creates an empty text file)
        * modify it with your favorite text editor (I use nano) `nano /usr/bin/OpenGOO` and add this 

              `#!/bin/sh`
               
               `cd /opt/OpenGOO/`
              
              `./OpenGOO`
        
        * make it executable `chmod +x /usr/bin/OpenGOO`
    * Clean the build directory 
        * `exit` (returns to normal user)
        * `cd ~` or `cd WHERE_YOU_DOWNLOAD_THE_SOURCE`
        * `rm -rf OpenGOO/`

##Enjoy It
Now you can run **OpenGOO** directly from your console simply typing the `OpenGOO` command!

There are some flags you can use:

    -debug  (for more debug output)
    -fps    (to show current fps)
    -opengl (use opengl for a higher performance)
    example:
    ./OpenGOO -opengl -debug

**Enjoy!**


## Installation in Foresight
  `sudo conary install opengoo=gameway.rpath.org@fl:2`

Start the game from the menu entry or use 'opengoo' in console

## Use the Ubuntu packages
They are located into the 'Packages' folder but they are very old.

## And now?

Now enjoy the game, you can create and share your own [levels](https://github.com/Mandarancio/OpenGOO/wiki/Get-new-levels), or help us improving the game!