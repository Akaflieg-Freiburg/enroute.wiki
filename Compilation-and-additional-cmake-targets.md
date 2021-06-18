## 1. Compilation

**Enroute flight navigation** is a fairly large, but fairly standard Qt application that can be built on a standard Linux system. The build relies on **cmake**. The author uses Fedora Linux. Builds on Windows or MacOS hosts have never been attempted.

### 1.1 Building a desktop app

On a standard Linux system, the following commands will build a desktop version
of the app. The commands produce a single binary at **./src/enroute** that links
to Qt dynamically, but contains all the data required to run.

```shell
# In source directory
git submodule init
git submodule update

# Create build directory
mkdir build
cd build

# Configure
cmake ..

# Build
make -j5

# Enjoy
./src/enroute
```

We include a script, **buildscript-linux-debug.sh** that will build a debug
binary of **Enroute Flight Navigation** with LLVM's address-sanitizer and undefined-sanitizer
included. The CLANG compiler set must be available.

```shell
# Go to the main 'enroute' directory
cd <wherever you git cloned the directory>/enroute

# Build. This will cread a directory 'build-debug' and create the binary there
./buildscript-linux-debug.sh

# Run the binary, with memory leak detection disabled
export ASAN_OPTIONS=detect_leaks=0
./build-debug/src/enroute
```

### 1.2 Building an Android app

The author uses Qt Creator to build Android apps.

### 1.3 Dependencies

* **Qt development libraries**, version ≥ 5.12 for the desktop app and version ≥
    5.14 for the Android app.

* **CMake**, version ≥ 3.13 for the desktop app and version ≥ 3.15 for the
    Android app.

* Command line utilities: **Doxygen** and **dot** (to build documentation)

# 2. Other cmake targets

To aid development, the **cmake** scripts include a number of non-obvious
targets.

## 2.1 Target: distributeQtSource

To comply with legal regulations, we need to make a copy of the Qt sources
available on the internet. This target does that automatically. Run the
following command on one of Stefan Kebekus' machines:

```bash
make DistributeQtSource
```

This will download the sources for the precise Qt version used for building this
binary and will make them available at
[https://cplx.vm.uni-freiburg.de/storage/QtSources](https://cplx.vm.uni-freiburg.de/storage/QtSources).


## 2.2 Target: generatedSources

This subdirectories of generatedSources contain source files that have been
generated from other sources, for instance icons in PNG format that have been
generated from scalable vector graphics. We include these generated sources in
our GIT repository because the tools required to build them are not universally
available on all platforms.

There exists a special CMake target, **generatedSources** that re-builds the
source files in this directory. This target will also run the script 
./generatedSources/generateAttributions.py that will scan the source tree for 
software and data, and update the texts 

- 3rdParty/enrouteText/manual/04-appendix/licenses_overview.rst
- generatedSources/generateAttributions.py


## 2.3 Target: screenshots

This target compiles **Enroute Flight Navigation** and then runs it in demo mode,
to create screenshots for inclusion in the manual. The screenshots are automatically
copied to the appropriate subdirectories of 3rdParts/enrouteText/manual.


## 2.4 Target: flatpak-binary

This target compiles the program as a flatpak package. If required the package
can then be run or uploaded to flathub.org


## 2.5 Target: snap-binary

This target compiles the program as a snap package. If required the package
can then be installed or uploaded to snapcraft.io


## 2.6 Target: flatpak-publish

This target publishes the app on flathub. This requires write access to the flathub repository and is meant to work only on Kebekus's machine.


## 2.7 Target: snap-publish

This target publishes the app on snapcraft. This requires write access to the enrouteSnap repository and is meant to work only on Kebekus's machine.


## 2.8 Target: publish

This is a convenience target publishes comprises the following

- distributeQtSource
- flatpak-publish
- snap-publish


