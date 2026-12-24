## 1. Compilation

**Enroute Flight Navigation** is a fairly standard Qt application that is built with **CMake**. The author develops on Linux and macOS. Builds on Windows hosts have never been attempted.

### 1.1 Dependencies

* **Qt**, version ≥ 6.9. The file [.github/qt-version](https://github.com/Akaflieg-Freiburg/enroute/blob/develop/.github/qt-version) contains the version that is used for the automatic builds; if in doubt, use that one. The [Qt online installer](https://doc.qt.io/qt-6/qt-online-installation.html) is the easiest way to get it. The files in [.github/workflows](https://github.com/Akaflieg-Freiburg/enroute/tree/develop/.github/workflows) list the additional Qt modules needed for each platform.

* **CMake**, version ≥ 3.19, and **Ninja**.

* **Git**, and a compiler that supports C++20.

* On Linux, also **pkg-config** and the development files of **libudev**. On Ubuntu, the latter are found in the package *libudev-dev*.

All other libraries, including zlib, libzip and MapLibre, are git submodules. They are pinned to a fixed version and are built together with the app, so there is nothing to install. The repository *enrouteDependencies*, which was used for this purpose in the past, is no longer needed.

If you have installed MapLibre into your Qt kit for an earlier version of the app, please remove it. The file [doc/maplibre.md](https://github.com/Akaflieg-Freiburg/enroute/blob/develop/doc/maplibre.md) explains how, and also describes our changes to MapLibre.

### 1.2 Getting the source code

Development takes place in the branch **develop**.

```shell
git clone --branch develop --recurse-submodules --shallow-submodules https://github.com/Akaflieg-Freiburg/enroute.git
```

The option `--shallow-submodules` matters: without it, git downloads the full history of the map library, which takes several gigabytes.

If you have cloned the repository already, or if you switch branches, use the following command to update the submodules. The option `--recursive` is required because MapLibre contains submodules of its own.

```shell
git submodule update --init --recursive --depth 1
```

### 1.3 Building a desktop app

Replace `<Qt kit>` by the path of your Qt installation, for instance `~/Qt/6.11.2/gcc_64` on Linux or `~/Qt/6.11.2/macos` on a Mac.

```shell
# In the source directory: configure and build
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_PREFIX_PATH="<Qt kit>"
cmake --build build

# Run the unit tests
ctest --test-dir build --output-on-failure

# Enjoy (Linux)
./build/src/enroute

# Enjoy (macOS)
open build/src/enroute.app
```

### 1.4 Building for Android and iOS

The author uses Qt Creator to build the mobile apps. To build on the command line, follow the steps in [android.yml](https://github.com/Akaflieg-Freiburg/enroute/blob/develop/.github/workflows/android.yml) and [ios.yml](https://github.com/Akaflieg-Freiburg/enroute/blob/develop/.github/workflows/ios.yml). These files also contain the versions of the Android SDK, the Android NDK and the JDK that are known to work.

### 1.5 Building the API documentation

This requires **Doxygen** and **dot**. Run `doxygen` in the directory **doc**.

# 2. Other cmake targets

To aid development, the **cmake** scripts include a number of non-obvious
targets. Build them with `cmake --build build --target <name of target>`.

## 2.1 Target: distributeQtSource

To comply with legal regulations, we need to make a copy of the Qt sources
available on the internet. This target does that automatically. Run the
following command on one of Stefan Kebekus' machines:

```bash
cmake --build build --target distributeQtSource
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

- generatedSources/licenses_overview.rst
- generatedSources/licenses_overview.html


## 2.3 Targets: screenshots4Manual, screenshots4GooglePlay

These targets compile **Enroute Flight Navigation** and then run it in demo mode,
to create screenshots for the manual and for Google Play. The screenshots are
automatically copied to the appropriate subdirectories of 3rdParty/enrouteManual
and fastlane/metadata.


## 2.4 Target: flatpak-binary

This target compiles the program as a flatpak package. If required the package
can then be run or uploaded to flathub.org


## 2.5 Target: flatpak-publish

This target publishes the app on flathub. This requires write access to the flathub repository and is meant to work only on Kebekus's machine.


## 2.6 Target: publish

This is a convenience target that comprises the following

- distributeQtSource
- flatpak-publish


