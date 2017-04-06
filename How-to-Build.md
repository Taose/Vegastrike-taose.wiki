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

1. Get and install Fedora and configure to your desires. (We're assuming a basic set up)
2. Type `terminal` into the search bar and press `enter`
3. Check if `git` is installed, it is usually installed by default. If not, install it.
4. Clone Vegastrike-taose by typing `git clone https://github.com/Taose/Vegastrike-taose.git`, this will download all the data and the necessary engine files.
... [to be written]