Mostly for linux users, but if you run windows, please feel free to provide a windows translation.


1. Download (and extract) or clone the source
2. Navigate into /Vegastrike-taose/engine
3. Create a directory called **build** and navigate into it.
4. Open up the Terminal/Command line. Install cmake if you haven't done so already and use the command "cmake ../"
5. Once finished type "make". This may take time, get a cup of your favourite warm beverage.
6. Navigate out of /build back to /engine and make another directory called **bin**
7. Type in the following command `cp ../engine/build/{vegastrike,vegaserver,setup/vssetup,objconv/mesh_tool} bin/.`

My information is based on a [post](https://forums.vega-strike.org/viewtopic.php?f=1&t=18088) by Klauss a long time contributor to the Vega Strike project. 

# Fedora 26+ (Workstation Edition)
_Please Note: We will be using the [terminal](https://help.gnome.org/users/gnome-terminal/stable/introduction.html.en) for this guide, code snippets will be provided to copy and paste exactly. Use the ctrl+shift+c and ctrl+shift+v commands to do so. We are also assuming that you are using the standard graphical installation. Please read the instructions through at least one before doing them._

## Pre-requisites
1. You may require `sudo` level access in order to get a number of the pre-requisites.
2. Install cmake, compilers, python and various other necessary stuff.

       sudo dnf install git, cmake, gcc, gcc-c++, python, python-devel, freeglut-devel, openal-soft-devel, SDL-devel, libvorbis-devel, libjpeg-devel, libpng-devel, expat-devel, gtk2-devel, libXmu-devel 

### Additional
1. Vega Strike may require Python2 rather than Python3. Make sure to install the relevant Python2 and Python2-devel packages.  [Fedora Project](https://fedoraproject.org/wiki/Changes/Python_3_as_Default#Current_status)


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

8. Now activate cmake.

       cmake ../

... [to be written]