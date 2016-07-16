Yes, you can download Anura from [their wiki](https://github.com/anura-engine/anura/wiki/Prebuilt-Binaries), but the build-bot isn't perfect and breaks from time to time. Also, if you're impatient it may be better if you can build stuff yourself. Besides, once it's working, you can really easily update stuff.

If you can get that binary working, just skip down to the [Downloading Elemedals](#elem-download) section.

# Table of Contents
+ [Compilation Instructions](#compile)
 + [Debian](#debian)
 + [OpenSUSE](#OpenSUSE)
+ [Building Specific Libraries](#libs)
 + [SDL](#SDL)
 + [Boost](#Boost)
+ [Getting Anura](#anura)
 + [Building Anura](#anura-build)
    + [Installing Anura](#anura-install)
+ [Getting/Configuring Elemedals](#elem)
 + [Downloading Elemedals](#elem-download)
    + [Using Anura](#elem-download-anura)
    + [Using Git](#elem-download-git)
 + [Finishing the Elemedals Installation](#elem-install)
+ [Final Notes](#notes)

<a name="compile"/>
# Compilation Instructions
I'm going to assume you are able to download packages via a package manager. I've done this on Debian and on OpenSUSE. Since Anura uses the latest stable version of Boost, you'll need to build it unless you're using something like ArchLinux. **ALSO: I'm assuming you have the git packages installed.**

<a name="debian"/>
## Debian
Make sure you have the development libraries in the list. I have links to the official websites, and also the names of the Debian packages. If you're not using Debian, your distro's package names are probably different. (Keep in mind that Ubuntu is based on Debian, so your package names are probably similar, if not identical.)

- [g++](https://packages.debian.org/jessie/g++) (Known as gcc-c++ on OpenSUSE)
- [libsdl2-dev](https://www.libsdl.org/) (2.0.4 at minimum)
- [libsdl2-image-devv](https://www.libsdl.org/projects/SDL_image/)
- [libsdl2-ttf-dev](https://www.libsdl.org/projects/SDL_ttf/)
- [libsdl2-mixer-dev](https://www.libsdl.org/projects/SDL_mixer/)
- [libboost-all-dev](http://www.boost.org/) >= Version 1.58.0 (Older might work. If your distro's Boost doesn't work, see below for building instructions.)
- ccache (recommended)
- libcairo2-dev
- libglew-dev
- libglw1-mesa-dev (probably required...but you may want to skip this if possible. I've had it conflict with an Nvidia driver at one point. That was a while ago and I don't recall how I resolved the issue. I don't seem to get the problem again on new systems.)

<a name="OpenSUSE"/>
## OpenSUSE
I was able to get Anura to build on OpenSUSE. I needed to get ALL of the packages listed above (but with different names!), and I also needed to install `libicu-devel`.


*The remainder of this guide applies to any distro.*

<a name="libs"/>
# Building Specific Libraries
You only need this section if you cannot get new enough packages via your distro's package manager. 

<a name="SDL"/>
## Building SDL
Compiling SDL is pretty straight forward, but you usually can just get it from your package manager. If you can't click the links above, and in each you'll have to extract it and run `./configure`, `make`, and `sudo make install`.

As a special note, for Anura to play any sound effects or music, SDL2_mixer **must** have support for ogg and wav files, so if you get a warning that either of those are unavailable, *go get the missing packages*. Once that's done, restart the compile steps for SDL_mixer. (Run `make clean` if you need to.)

<a name="Boost"/>
## Building Boost
However, boost is kind of confusing to compile. This is because there are MANY different pieces in the full library, and I usually run into difficulties compiling all of them. Fortunately, Anura only needs a few. Before you start, make sure you have the development packages for **bzip2** and **libz**. (`zlib1g-dev` and `libbz2-dev` in Debian.) After downloading and extracting boost, run this:

````
./bootstrap.sh
./b2 --with-iostreams --with-filesystem --with-regex --with-system --with-locale
sudo ./b2 install --with-iostreams --with-filesystem --with-regex --with-system --with-locale
sudo ldconfig
````

I haven't had this fail. You might get a few warnings along the way, but this is normal.

<a name="anura"/>
# Getting Anura
If you've made it this far, great! During the next step, if something doesn't work, you're almost certainly missing a library. If you get a more cryptic error (like...it tells you that Anura has a syntax error), either your g++ version is too old (g++ version 4.8.5 has worked) or one of your libraries is too old. If seems at all related to Boost or SDL, go back and compile them. If it doesn't, they might **still** be related, so I suggest you try that if you're distro's packages seem old.

If you're tired of hitting your head on the wall, your best bet may be to go to the `#frogatto` channel on `irc.freenode.net`. (Grab [HexChat](https://hexchat.github.io/) if you don't have an IRC client yet.)

<a name="anura-build"/>
## Building Anura
Run this:
````
git clone https://github.com/anura-engine/anura
cd anura
make
````

That should successfully build Anura. If there's ever a new version of Anura that you want to build, run
````
cd anura
git pull
make
````

If you get no errors (warnings are okay), you've had success! Even if you try running Anura at this point, it won't open anything. This is normal because Anura comes with no games. However, Anura **can** install various games off its server, or you can download them yourself. (More on that in the below.)

<a name="anura-install"/>
### Installing Anura
I leave Anura in my home directory, and create scripts to run each of my modules. Therefor, I cannot vouch that this will work.

If you'd like to be able to run Anura easily from the command line, you can move the whole Anura folder to `/usr/local`, and then just make a symbolic link to it within `/usr/local/bin`. Keep in mind that I've never done this. If you do this, Anura can still install and update Elemedals. (By default, it will install the game in $HOME/.elemedals/dlc)


<a name="elem"/>
# Getting/Configuring Elemedals
At this point, you should be able to run the `anura` executable you ran. It won't do anything other than print stuff to your console, but that's good! It just needs a module to run.

<a name="elem-download"/>
## Downloading Elemedals
You have two options (all paths are assuming Anura is in your home directory):

<a name="elem-download-anura"/>
### Using Anura
This is the more user-friendly, hands-free method. This is fine for most people. Run
````
./anura --utility=install_module elemedals
````

After this does its magic, skip down to [Finishing the Elemedals Installation](#elem-install).

<a name="elem-download-git"/>
### Using Git
This lets you update the game whenever you want, and will typically be more bleeding-edge than the other option. Of course, this may not always be stable, but if you want to help develop the game (or any game with Anura), this is the best way to go. **Beware! Doing this will stop Anura from auto-updating the game! (See the [Note on Anura's update feature](#updates))**

To use git, run
````
cd ~/anura/modules
git clone https://github.com/Autofire/elemedals.git
````
  To update the game:
````
cd ~/anura/modules/elemedals
git pull
````

**Note for developers:** If you used git to download ANY module, Anura will NOT automatically update that module unless you force it to. However, if you do let Anura download/update at ANY point a module, it downloads the stuff to `$HOME/.<module_name>/dlc`. If Anura finds this first folder, it will **ignore** the folder located in `<anura_root_folder>/modules/<module_name>`. **If you are a game developer, be extra careful about this!**

<a name="elem-install"/>
## Finishing the Elemedals Installation
You can run Elemedals by invoking `./anura --module=elemedals` from the Anura directory. Not only is this tedious, it doesn't invoke the auto-update feature. There's a better way: place [this file](https://raw.githubusercontent.com/Autofire/elemedals/master/master-config.cfg) in the folder where the `anura` executable is located. If done successfully, you can now run Elemedals just by running `./anura`.

<a name="notes"/>
# Final Notes
Keep in mind that the instructions given here apply to just about every module. So...anywhere where you see *elemedals*, you could substitute it with the name of another module. So...you could run `./anura --utility=install_module citadel` to install that game, and then you could run it with `./anura --module=citadel`. Fun stuff!