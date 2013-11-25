## Getting the source
Unless you're new to GitHub, you probably know what to do here.  It's easy:
`$ git clone https://github.com/KerryL/Converter.git`

## Prerequisites
Converter depends on only one 3rd party library:
* [wxWidgets](http://wxwidgets.org/) (currently using v2.8.12, although anything after 2.8.0 should work OK)

wxWidgets recently released a new major update to version 3.0.0.  I haven't tried linking against it yet, but I did read the changelog, and I don't forsee any major issues.  Converter will probably be built using the new wxWidgets release in the near future.

Converter will work with either the ANSI or unicode builds of wxWidgets.

### Windows
If building Converter without modifying the project configuration, the relationships shown in the following table need to be observed:

Converter Configuration | wxWidgets Configuration | MSVC Runtime Library
------------------------|-------------------------|---------------------
Release                 | Unicode Release         | Multi-threaded (/MT)
Debug                   | DLL Unicode Debug       | Multi-threaded Debug DLL (/MDd)

Note that the ANSI (non-unicode) versions will work as well, but using them will necessitate changing the specified libraries in Converter's property pages.  Also, the preprocesser flag _UNICODE_ will need to be removed in the property pages.

To prevent requiring users to download and install the MSVC++ redistributable, the Release configuration of Converter builds with static linking to the MS runtime library.  This means that the Release version of wxWidgets needs to be built that way, too (see above table).  wxWidgets does not ship with this flag set by default.  You'll need to navigate to C/C++ -> Code Generation for each project and change Runtime Library to _Multi-threaded (/MT)_.  If using the Debug configuration, wxWidgets defaults are fine.

As an alternative, you can change the Runtime Library setting in the Converter project to _Multi-threaded DLL (/MD)_, but users will be required to download and install the redistributable package from Microsoft.

Another gotcha, is that Converter was built with MSVC++ 2010.  wxWidgets doesn't ship with MSVC++ project files that can be opened in MSVC++ 2010, so you'll need to download the 2008 version as well, just to convert the projects into a format recognized by the 2010 version.  Sorry.

As for actually building wxWidgets, the [guide at the wxWidgets wiki](http://wiki.wxwidgets.org/Microsoft_Visual_C%2B%2B_Guide) is pretty good.

After getting wxWidgets built, you'll need to define an environment variable _WXWIN_ pointing to your root wxWidgets directory.  To do this, go to the _Property Manager_ tab (bottom of Solution Explorer, by default), expand the project and a configuration (either one works), then right-click on _Microsoft.Cpp.Win32.User_ and choose _Properties_.  Go to _User Macros_, click _Add Macro_, and define _WXWIN_ to point to the location of your wxWidgets directory.  Be sure to check _Set this macro as an environment variable in the build environment_ before clicking OK.

Now you're ready to [build Converter](Developers#Building).

### Linux

#### Beginners
If you're new to Linux development, the following steps will get your system set up to build Converter and the it's dependencies.
`$ sudo apt-get install git build-essential gnome-devel`

#### Building wxWidgets
With recent versions of Ubuntu, I haven't had much luck with the pre-built packages (or they don't exist), so I always end up building wxWidgets from source.  If starting from a fresh install of Ubuntu, the entire process took about 30 minutes on a modest machine.  Here are the required steps to accomplish this:

1. Download the [source tarball here](http://wxwidgets.org/downloads/) (2.8.12 or 3.0.0 should both work fine).
2.  Extract the tarball to your location of choice, then build and install the libraries and development files:
```
$ tar -xjf wxWidgets-3.0.0.tar.bz2
$ cd wxWidgets-3.0.0
$ mkdir gtk-build
$ cd gtk-build
$ ../configure
$ make
$ sudo make install
```

You can move on to [building Converter](Developers#Building).

### Mac
Currently not supported - but it might not take much to get it working!  If you're interested in porting to Mac, let me know.

## Building
### Windows
If you're at all familiar with MSVC++, building on Windows should be a snap.  Just select your desired configuration, and build.  Compiling and linking should complete without any warnings.  You'll need to move the _conversions.xml_ file into the same directory as the binary before running.

### Linux
There is a _makefile_ and a _makfile.inc_ included in the repository.  These are set up to use the GNU toolchain.  Just type _make_ to build and _make clean_ to clean.  Compiling and liking should complete without any warnings.  By default, the object files will be put in _.obj/_ and the binary will be put in _bin/_.  You'll need to move the _conversions.xml_ file into the same directory as the binary before running.

In order to execute Converter on my system, I had to edit my ~/.bashrc file to include the following:
`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib`