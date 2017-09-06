Mostly for linux users, but if you run windows, please feel free to provide a windows translation.


1. Download (and extract) or clone the source
2. Navigate into /Vegastrike-taose/engine
3. Create a directory called **build** and navigate into it.
4. Open up the Terminal/Command line. Install cmake if you haven't done so already and use the command "cmake ../"
5. Once finished type "make". This may take time, get a cup of your favourite warm beverage.
6. Navigate out of /build back to /engine and make another directory called **bin**
7. Type in the following command `cp ../engine/build/{vegastrike,vegaserver,setup/vssetup,objconv/mesh_tool} bin/.`

My information is based on a [post](https://forums.vega-strike.org/viewtopic.php?f=1&t=18088) by Klauss a long time contributor to the Vega Strike project. 

### Contents
1. [Fedora 26+](https://github.com/Taose/Vegastrike-taose/wiki/How-to-Build#fedora-26-workstation-edition)
2. [Ubuntu 16.04](https://github.com/Taose/Vegastrike-taose/wiki/How-to-Build#ubuntu-1604)
3. [Ubuntu 16.10+](https://github.com/Taose/Vegastrike-taose/wiki/How-to-Build#ubuntu-1610-incomplete)

# Fedora 26+ (Workstation Edition)
_Please Note: We will be using the [terminal](https://help.gnome.org/users/gnome-terminal/stable/introduction.html.en) for this guide, code snippets will be provided to copy and paste exactly. Use the ctrl+shift+c and ctrl+shift+v commands to do so. We are also assuming that you are using the standard graphical installation. Please read the instructions through at least one before doing them._

## Pre-requisites
1. You may require `sudo` level access in order to get a number of the pre-requisites.
2. Install cmake, compilers, python and various other necessary stuff.

       sudo dnf install git cmake gcc gcc-c++ python python-devel freeglut-devel openal-soft-devel SDL-devel libvorbis-devel libjpeg-devel libpng-devel expat-devel gtk2-devel libXmu-devel 

### Additional
1. There is a known compatibility issue between Python3 and Vega Strike, Vega Strike was designed with Python2.7 in mind and it is important that you have the right version otherwise a work around may be required. [(Work around implemented.)](https://github.com/Taose/Vegastrike-taose/issues/86)


## Instructions

1. Get and install Fedora and configure to your desires. (We're assuming a basic set up)
2. Type `terminal` into the search bar and press `enter`
3. Check if `git` is installed, it is usually installed by default. If not, install it.
4. Clone Vegastrike-taose by typing: 

       git clone https://github.com/Taose/Vegastrike-taose.git

   this will download all the data and the necessary engine files. Wait until fully completed.
5. Descend into Vegastrike-taose/engine

       cd Vegastrike-taose/engine

6. Create a directory called 'build'

       mkdir build

7. Descend into 'build'

       cd build

8. Now activate cmake. This shouldn't take that long.

       cmake ../

9. Activate make. This may very well take a while.

       make

10. Navigate to Vegastrike-taose

        cd ../../

11. Create a new directory called `bin`

        mkdir bin

12. Copy the executables in the build directory to the bin directory. 

        cp engine/build/{vegastrike,vegaserver,setup/vssetup,objconv/mesh_tool} bin/.

13. Run Vegastrike by issuing the following command:

        .bin/vegastrike

# Ubuntu 16.04
_Please Note: We will be using the [terminal](https://help.gnome.org/users/gnome-terminal/stable/introduction.html.en) for this guide, code snippets will be provided to copy and paste exactly. Use the ctrl+shift+c and ctrl+shift+v commands to do so. We are also assuming that you are using the standard graphical installation. Please read the instructions through at least one before doing them._

## Pre-requisites
1. You may require `sudo` level access in order to get a number of the pre-requisites.
2. Install cmake, compilers, python and various other necessary stuff:

       sudo apt-get install git, cmake, gcc, g++, python, python-dev, libgtk2.0-dev, libglu1-mesa-dev, freeglut3-dev, mesa-common-dev, libopenal-dev, libsdl2-dev, libvorbis-dev, libjpeg-dev, libpng-dev, libxmu-dev

## Instructions

Follow the steps at the top of this page.

# Ubuntu 16.10 (Incomplete)
_Please Note: We will be using the [terminal](https://help.gnome.org/users/gnome-terminal/stable/introduction.html.en) for this guide, code snippets will be provided to copy and paste exactly. Use the ctrl+shift+c and ctrl+shift+v commands to do so. We are also assuming that you are using the standard graphical installation. Please read the instructions through at least one before doing them._

## Pre-requisites
1. You may require `sudo` level access in order to get a number of the pre-requisites.
2. Install cmake, compilers, python and various other necessary stuff.

       sudo apt-get install git cmake gcc gcc-c++ python python-dev libglu1-mesa-dev freeglut3-dev mesa-common-dev install libopenal0a libopenal-dev libsdl2-dev  libvorbis-dev libjpeg-dev libpng-dev

## Instructions
