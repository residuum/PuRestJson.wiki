Compilation should be working on Linux, Windows with MinGW and Mac OS X. You will need header files of Puredata, as well as [libcurl](http://curl.haxx.se/), [json-c](https://github.com/json-c/json-c), and [liboauth](http://liboauth.sourceforge.net/).

The package build script uses the Makefile template from  [pd-lib-builder](https://github.com/pure-data/pd-lib-builder).

To enable multi-instance support, add `multi=true` to the make command.

When you use static versions of libcurl, i.e. on Windows and Mac OS X, you will need the file [cacert.pem from the libcurl website](http://curl.haxx.se/docs/caextract.html). Put the downloaded file in the directory of PuREST JSON.

If you have gotten the source code from git, you will first have to init the [uthash](http://troydhanson.github.io/uthash/) and pd-lib-builder submodule by running `git submodule update --init`.

The manual is generated from the [Github wiki](https://github.com/residuum/PuRestJson/wiki). To generate it as well, a copy of the wiki is necessary (get it via `git clone https://github.com/residuum/PuRestJson.wiki.git`). The python script is called `create_manual.py` and needs [grip](https://github.com/joeyespo/grip) and [BeautifulSoup](https://pypi.python.org/pypi/BeautifulSoup). Install those via `pip install grip beautifulsoup lxml`.

## Circle CI Builds - General Information
PuREST JSON is configured to build on [Circle CI](https://app.circleci.com/pipelines/github/residuum/PuRestJson). The bash scripts in the folder `circleci-scripts` may serve as secondary documentation for building:

- `*/before_install.sh` sets up the build environment 
- `*/script.sh` is the command to build the binaries
- `*/pack.sh` generates the manual and creates deken packages
- `upload.sh` uploads the resulting package to my personal ownCloud instance

## Linux
As a guideline, look at the scripts in the `circleci-scripts/linux64` folder, as the scripts in forder `linux32` are used to build 32 bit i386 packages on a 64 bit amd64 system.

1. You need build-essentials, header files for puredata, libjson-c, libcurl4, liboauth. If you have Debian or a derivative (e.g. Ubuntu, Linux Mint), you can install the build utils and needed headers with `apt-get install build-essential puredata-dev libjson-c-dev libcurl4-openssl-dev liboauth-dev`. If you are not root, prefix the command with `sudo`.
2. Drop the sources in a directory and run `make`. You will get files with a suffix of pd_linux for each object (json-decode.pd_linux, json-encode.pd_linux, rest.pd_linux, oauth.pd_linux). These are needed to use the library.

### Building for Different Architectures
Building for different architectures is possible. I will outline a way to do it on Debian based systems, e.g. Ubuntu.

1. Install debootstrap, e.g. via `apt-get install debootstrap`.
2. Set up a directory as the root for your new chroot, e.g. for `/tmp/buildroot` on Ubuntu Trusty for i386 with
 ```
    sudo debootstrap \
        --variant=buildd \
       	--include=build-essential \
        --arch=i386 \
        trusty /tmp/buildroot http://archive.ubuntu.com/ubuntu/
 ```
3. Install the basic build system in that directory, and install the necessary dependencies for that architecture e.g. with
 ```
    echo deb http://archive.ubuntu.com/ubuntu/ \
        $DIST restricted universe multiverse \
        | sudo tee -a /tmp/buildroot/etc/apt/sources.list
    sudo chroot /tmp/buildroot bash -c "apt-get update"
    sudo chroot /tmp/buildroot bash -c "apt-get install -qq -y build-essential \
        puredata-dev libjson-c-dev libcurl4-nss-dev liboauth-dev"
 ```
4. Copy the files to a subfolder in the chroot folder, e.g. `/tmp/buildroot/PuRestJson`
5. Run `make` via chroot:
 ```
    sudo chroot /tmp/buildroot bash -c "cd PuRestJson && make"
 ```
## Windows with MinGW
This is possible, but I have given up on it, and only cross-compile the library with MXE.

## Compilation on Mac OS X
As a guideline, look at the scripts in the `circleci-scripts/osx` folder.

1. Install [XCode](https://developer.apple.com/xcode/), and [install the command line tools](http://stackoverflow.com/a/9353468/124983) to get `gcc` and `otool`.
2. Install [Homebrew](http://brew.sh/) to later install the dependencies.
3. Install dependencies via Homebrew:
 ```
    brew update
    brew install json-c curl liboauth --universal
 ```
4. Find the path to Pd.
5. Drop the sources in a directory and run `make pdincludepath=/path/to/pd/Contents/Resources/src`

### Make a distributable
1. You are now able to use the library on a machine, if the dependencies are installed via Homebrew. To move the necessary dylibs to the current directory and change the links of the pd_darwin files, run `./osx_dependencies.sh`. This makes the whole folder distributable.
2. On the system that runs Pd, you will need SSL certificates to verify the signatures. You can [download certificates in PEM format from cURL website](http://curl.haxx.se/docs/caextract.html). Copy the file `cacert.pem` in the same directory as rest.pd_darwin and oauth.pd_darwin, as the library expects the file to reside there.

## Cross-compilation for Windows on UNIX-like systems (Linux / *BSD / Mac OS X) with MXE
As a guideline, look at the scripts in the `circleci-scripts/windows` folder.

1. Get the development version of MXE from [their Github repository](https://github.com/mxe/mxe) and setup MXE, so that the cross compilation tools are in your PATH environmental variable.
2. Build the required libraries by running `make curl json-c liboauth pthreads`.
3. Download the Windows version of Pd and unzip it in a folder. You should have the following structure of files:
 ```
    pd/src/(source files including m_pd.h)
    pd/bin/pd.dll
 ```
4. Run `make` with some environmental variables to tell the compiler to use the cross compiler, and where to find the Pd source and pd.dll. Here is an example from my setup:
 ```
    #!/bin/bash
    MXE_DIR=/usr/lib/mxe
    MXE_GCC=${MXE_DIR}/usr/bin/i686-w64-mingw32.static-gcc
    PD_DIR=/tmp/pd
    
    make \
      system=Windows \
      machine=i386 \
      uname=MINGW \
      pdincludepath=${PD_DIR}/src \
      pdbinpath=${PD_DIR}/bin \
      CC=${MXE_GCC} \
      arch.c.flags='-march=pentium4 -msse -msse2 -mfpmath=sse -I \
        "/usr/lib/mxe/usr/i686-w64-mingw32.static/include"' \
      ldflags='-L "/usr/lib/mxe/usr/i686-w64-mingw32.static/lib"'
 ```
5. On the Windows system that runs Pd, you will need SSL certificates to verify the signatures. You can  [download certificates in PEM format from cURL website](http://curl.haxx.se/docs/caextract.html). Copy the file `cacert.pem` in the same directory as rest.dll and oauth.dll, as the library expects the file to reside there.
