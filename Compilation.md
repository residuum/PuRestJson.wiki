# Compilation instructions

Compilation should be working on Linux, Windows with MinGW and Mac OS X. You will need header files of Puredata, as well as [libcurl](http://curl.haxx.se/) and [json-c](https://github.com/json-c/json-c).

## Linux
You need build-essentials, header files for puredata, libjson0, libcurl4. If you have Debian or a derivative (e.g. Ubuntu, Linux Mint), you can install the build utils and needed headers with `apt-get install build-essentials puredata-dev libjson0-dev libcurl4-openssl-dev`. If you are not root, prefix the command with `sudo`.

Drop the sources in a directory and run `make`. You will get files with a suffix of pd_linux for each object (json-decode, json-encode, rest-json) and a shared file libpurest_json.so. These are needed to use the library.

### Optional on Debian Based Distributions
Install the package devscript with `apt-get install devscript`.

Remove the file embed-MacOSX-dependencies.sh.

Run `make dpkg-deb`, you will get a deb file in the parent folder. Install this file with `dpkg -i pd-purest-json_0.7.1_i386.deb` (or whatever your file is called).

## Building the package on MinGW (UPDATE NEEDED)

###ad 1:
The linker needs the compiled version of Pd in the folder %Sources%/pd/bin. Copy the file pd.dll from your compiled version into the folder.

###ad 2:
You should have a directory layout like (only the relevant parts are shown):

    pd-extended
    |
    |-pd
    |  |-src
    |  |   |
    |  |   |-m_pd.h
    |  |
    |  |-bin
    |      |-pd.dll
    |
    |-externals
         |
         |-purest_json

###ad 3:
You need to install MinGW on your computer. Follow the instructions on http://puredata.info/docs/developer/WindowsMinGW leaving out Cygwin. If you do not plan to compile Pd-extended, you may stop after following the instructions for "MinGW extras".

Additional packages to install:

* pthreads-w32, from the commandline via `mingw-get install pthreads-w32`.

* libcurl, from http://curl.haxx.se/download.html#Win32 Choose Win32 generic, libcurl

* json-c, from http://blog.stranadurakov.com/projects/mingw-libraries/ 

Extract the latter zip files and put the contents in the correct MinGW folders.

###ad 4:
If you encounter an error with two definition of boolean, delete the line `typedef int boolean;` from the file %MinGW%/include/json/json_object.h.

While your Pd version does not include this patch (http://sourceforge.net/tracker/?func=detail&atid=478072&aid=3485016&group_id=55736) you need to build a single dll library via `make purest_json`.

## Compilation on Mac OS X

(TODO)

## Cross-compilation for MinGW on Linux
Working on it.