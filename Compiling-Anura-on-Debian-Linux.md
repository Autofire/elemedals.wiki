Until this can be moved to Anura's wiki, this'll live here for now.

Debian (Jessie) Linux Build Instructions
========================================
I have not yet tested it, but on the Frogatto IRC I was told that you could clone Anura and run 'CXXFLAGS=-I/usr/include/SDL2/ make' after installing the dependencies. (libboost-all-dev works fine if you have bandwidth and disk space for it. See below for other dependencies.) Note, however that Elemedals is switching to Anura trunk! (And I do not know whether this person was compiling trunk or master.)

Because I will be doing a fresh install of Debian soon, I will get to go through the process step-by-step.

Debian (Wheezy) Linux Build Instructions
========================================

Getting Boost
-------------
First library to get is Boost. Don't bother to do anything else if this doesn't work. Get the latest version of Boost from the website (http://www.boost.org/), because, as of this writing, version 1.49.0 is on Debian's package manager. (1.54.0 on Sid, though. Boost 1.57.0 was used in this guide.)

Extract Boost, jump into its source dir, and run

`./bootstrap.sh`

`./b2 --with-iostreams --with-filesystem --with-regex --with-system --with-locale`

And then as root:
`./b2 install --with-iostreams --with-filesystem --with-regex --with-system --with-locale`

If you have any building problems, consider using this instead:

`$ ./bootsrap.sh --with-libraries=iostreams,filesystem,regex,system`

`$ su -c './b2 install'`

If you need to reinstall Boost, you might find useful:

`$ su -c 'rm -rf /usr/local/lib/libboost_* /usr/local/include/boost/'`

If libbost_iostreams does not get well built, check if you already configured the development packages for libz and bzip2, these are `zlib1g-dev` and `libbz2-dev`.    

If with all these still won't work, consider using Boost 1.56.0 instead of 1.57.0, because 1.57.0 can have build problems and the Anura developers are actually building against 1.56.0.

Getting SDL2
------------
Also, you'll have to compile SDL2 yourself. It follows the standard build
procedure. (See their INSTALL files.)

- https://www.libsdl.org/
- https://www.libsdl.org/projects/SDL_image/
- https://www.libsdl.org/projects/SDL_ttf/
- https://www.libsdl.org/projects/SDL_mixer/

Other Dependencies
------------------
Finally, get these through Debian's package management:
`ccache (recommended)
libcairo2-dev
libglew-dev
libglw1-mesa-dev (probably required)
libsdl-gfx1.2-dev`

Building Anura and Running Elemedals
------------------------------------
If you haven't yet, run
`git clone https://github.com/anura-engine/anura.git`

Assuming everything worked, you should be able to run `make` in anura's source folder. That will create the `anura` executable in Anura source dir. If you don't do anything else, running Anura in a terminal will tell you that it cannot find the frogatto module. If it says that, everything worked!

If you could not built Anura, you might need to upgrade GCC. Wheezy ships GCC 4.7.2, but recent changes in Anura need the use of c++11 features not present in GCC 4.7. So if you still can't build, you can download GCC 4.8.X (4.8.4 works) and build and install it following its building instructions.

After a successfull GCC building and installation without changing GCC's default PREFIX, you should have a `/usr/local/bin/g++` that might override the default `/usr/bin/g++`.

However, if you did this and compiled Anura with a custom GCC install living in `/usr/local/`, you will need to update the runtime environment accordingly. When you run `./anura` you should get a GLIBC version error, beause the system is resolving libstdc++ as `/usr/lib/i386-linux-gnu/libstdc++.so.6.0.17` or `/usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.17` (maybe an assumption here is that you installed the package `multiarch-support` somewhen) while you now will be wanting it to resolve to your new `/usr/local/lib32/libstdc++.so.6.0.XX` or `/usr/local/lib64/libstdc++.so.6.0.XX`, for example `libstdc++.so.6.0.19` if you chose to build GCC 4.8.4.

For that you could edit the symlinks `/usr/lib/libstdc++.so.6`, `/usr/lib/i386-linux-gnu/libstdc++.so.6` or `/usr/lib/x86_64-linux-gnu/libstdc++.so.6` to point to your new `/usr/local/lib32/libstdc++.so.6.0.XX` or `/usr/local/lib64/libstdc++.so.6.0.XX`, or (maybe better and safer) whenever you want to run Anura, run it as:

    $ LD_LIBRARY_PATH=/usr/local/lib32/ ./anura

or:

    $ LD_LIBRARY_PATH=/usr/local/lib64/ ./anura

instead of a plain `$ ./anura`.

This second way, not changing system symlinks, means you are not changing the default libstdc++ for all the programs in your system that might use it, hence being a lot less invasive.

With your terminal, go to the `modules` folder in Anura's directory. Try this:

`git clone https://github.com/Autofire/elemedals`

If it works, from now on, you may run `git pull` within Elemedals' directory to update it. As easy as that!

If git doesn't run, head over to the [(download page)](https://www.mediafire.com/folder/k5cao6wyuwuyf/Elemedals). Grab the latest **no-exec** version of Elemedals, and extract it into Anura's `modules` folder. You will have to do this for every update.

Either way, once you have Elemedals installed, put your terminal in Anura's directory, and try `./anura --module=elemedals` to run the game.

If running the game doesn't work...
-----------------------------------
If you get an error something (but not exactly) like this:

`ASSERTION FAILED: No definition for object hittable
At modules/lib_2d/data/classes/math.cfg 132:
lib.math.angle(p1[0], p1[1], p2[0], p2[1])`

Then grab `lib_2d.tar.gz` from the download link above, and extract its contents into the modules folder. This should fix the error. 