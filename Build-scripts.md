For the developer's convenience, there are several script that help to compile **enroute** for various platforms.

## buildscript-android-release.sh

This script builds **enroute flight navigation** for the Android platform in *Release mode*, as a Multi-Architecture-APK that is ready for upload to the Google Play Store (Note: as of Qt 5.14, there are still issues with the AAB package format). Binaries for the following platforms are included in the APK:

* armeabi-v7a

* arm64-v8a

The script is meant to be run on a linux host. It expects that the current working directory is the root of the source tree (= the same place where the script resides).  The script will create a directory **build-android-debug** where compilation takes place and where the binaries will be placed.

### Environment variables 

#### Mandatory variables

It also expects that the following environment variables are set.

* **ANDROID_NDK_ROOT** full path to a current installation of an Android NDK bundle

* **ANDROID_SDK_ROOT** full path to a current installation of an Android SDK

* **Qt5_DIR_ANDROID** full path to a binary installation of Qt for Android

#### Optional variables

If the following variables are set, then the script will sign the APK

* **ANDROID_KEYSTORE_FILE** full path to the Android Keystore

* **ANDROID_KEYSTORE_PASS** password for the Android Keystore

#### Sample values

On the author's machine, the following variables are set in **.bashrc**.

    export ANDROID_KEYSTORE_FILE=$HOME/.android-keystore/android.jks
    export ANDROID_KEYSTORE_PASS=NotGonnaTell
    export ANDROID_NDK_ROOT=/home/kebekus/Software/buildsystems/Android-SDK/ndk-bundle
    export ANDROID_SDK_ROOT=/home/kebekus/Software/buildsystems/Android-SDK
    export Qt5_DIR_ANDROID=/home/kebekus/Software/buildsystems/Qt/5.14.1/android


## buildscript-linux-debug.sh

This script builds **enroute flight navigation** for the Linux desktop in *Debug mode*.  The **Address Sanitizer" and **Undefined Sanitizer** are switched on. The script expects a system-wide Qt development installation, as is commonly found on Linux systems. format) and uses the LLVM compiler suite.  It expects that the current working directory is the root of the source tree (= the same place where the script resides).  The script will create a directory **build-linux-debug** where compilation takes place and where the binaries will be placed.