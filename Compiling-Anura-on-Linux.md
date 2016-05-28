Yes, you can download Anura from [their wiki](https://github.com/anura-engine/anura/wiki/Prebuilt-Binaries), but the build-bot isn't perfect and breaks from time to time. Also, if you're impatient it may be better if you can build stuff yourself. Besides, once it's working, you can really easily update stuff.

If you can get that binary working, just skip down to the **Downloading Elemedals** section.

Compilation Instructions
========================
I'm going to assume you are able to download packages via a package manager. I've done this on Debian and on OpenSUSE. Since Anura uses the latest stable version of Boost, you'll need to build it unless you're using something like ArchLinux. **ALSO: I'm assuming you have the git packages installed.**

Make sure you have the development libraries in the list. I have links to the official websites, and also the names of the Debian packages. If you're not using Debian, your distro's package names are probably different.

- [libsdl2-dev](https://www.libsdl.org/)
- [libsdl2-image-devv](https://www.libsdl.org/projects/SDL_image/)
- [libsdl2-ttf-dev](https://www.libsdl.org/projects/SDL_ttf/)
- [libsdl2-mixer-dev](https://www.libsdl.org/projects/SDL_mixer/)
- [libboost-all-dev](http://www.boost.org/) >= Version 1.60.0 (Older might work. See below for building instructions.)
- ccache (recommended)
- libcairo2-dev
- libglew-dev
- libglw1-mesa-dev (probably required)

Compiling SDL is pretty straight forward, but you usually can just get it from your package manager.

Building Boost
--------------
However, boost is kind of confusing to compile. This is because there are MANY different pieces in the full library, and I usually run into difficulties compiling all of them. Fortunately, Anura only needs a few. Before you start, make sure you have the development packages for **bzip2** and **libz**. (`zlib1g-dev` and `libbz2-dev` in Debian.) After downloading and extracting boost, run this:

````
./bootstrap.sh
./b2 --with-iostreams --with-filesystem --with-regex --with-system --with-locale
sudo ./b2 install --with-iostreams --with-filesystem --with-regex --with-system --with-locale
sudo ldconfig
````

I haven't had this fail. You might get a few warnings along the way, but this is normal.

Building Anura
--------------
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

Installing Anura
----------------
I leave Anura in my home directory, and create scripts to run each of my modules. Therefor, I cannot vouch that this will work.

If you'd like to be able to run Anura easily from the command line, you can move the whole Anura folder to `/usr/local`, and then just make a symbolic link to it within `/usr/local/bin`. Keep in mind that I've never done this. If you do this, Anura can still install and update Elemedals. (By default, it will install the game in $HOME/.elemedals/dlc)


Downloading Elemedals
---------------------
You have two options (all paths are assuming Anura is in your home directory):

- **Using Git**: This lets you update the game whenever you want. Of course, it may not always be stable, but if you want to help develop the game (or any game with Anura), this is the best way to go. **Beware! Doing this will stop Anura from auto-updating the game!** Run
````
cd ~/anura/modules
git clone https://github.com/Autofire/elemedals.git
````
  To update the game:
````
cd ~/anura/modules/elemedals
git pull
````

- **Letting Anura Download it**: This is the more user-friendly, hands-free method. This is fine for most people. Run
````
./anura --utility=install_module elemedals
````

Finishing the Elemedals Installation
------------------------------------
You can run Elemedals by invoking `./anura --module=elemedals` from the Anura directory, but this is tedious and doesn't invoke the auto-update feature. There's a better way: place [this file](https://raw.githubusercontent.com/Autofire/elemedals/master/master-config.cfg) in the folder where the `anura` executable is located. If done successfully, you can now run Elemedals just by running `./anura`.

Final Notes
-----------
Keep in mind that the instructions given here apply to just about every module. So...anywhere where you see *elemedals*, you could substitute it with the name of another module. So...you could run `./anura --utility=install_module citadel` to install that game, and then you could run it with `./anura --module=citadel`. Fun stuff!