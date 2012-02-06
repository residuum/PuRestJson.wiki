# Compilation instructions
The library uses the template for Pd-extended. Drop the library in a new folder "purest_json" in the "external" path of the Pd-extended source code and run make in the folder. libcurl and json-c is needed.

## The Basic Steps
Where the steps need to be explained in detail for each platforms, see the sections for it below.

1. Download the sources of Pd-extended from http://puredata.info/community/projects/software/pd-extended and extract the sources.

2. Create a subfolder in the extracted source Pd-0.42.5-extended/externals with the name purest_json and put the sources of purest_json in there.

You should have a directory layout like (only the relevant parts are shown):

    pd-extended
    |
    |-pd
    |  |-src
    |      |
    |      |-m_pd.h
    |
    |-externals
         |
         |-purest_json

3. Make sure to have the header files for libcurl and json-c installed. 

4. Now run `make` inside the folder Pd-0.42.5-extended/externals/purest_json/ and you should get a file purest_json.EXT, where EXT is the library file extension for your platform (dll, pd_darwin, pd_linux). The help patchesare the *.pd files in the root folder.

5. Some example patches are in the examples folder.

## Compilation on Linux systems
###ad 3: 
You need a compiler, make and the libraries, e.g. on a Debian-based system, you can install these with
`apt-get install build-essentials libjson0-dev libcurl4-openssl-dev`

## Compilation on Windows systems with MinGW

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
Cross compiling for Windows on Linux is possible with the MinGW cross-compilation environment.

###ad 1:
You will need a copy of `pd.dll` for the linker. 

###ad 2: 
Your directory layout should be the same as for compilation with MinGW on Windows natively.

###ad 3:
You need a cross compiling environment from http://mingw-cross-env.nongnu.org/

The stable version download will not do, as it does not include json-c. Checkout the development branch with mercurial: `hg clone http://hg.savannah.nongnu.org/hgweb/mingw-cross-env` somewhere, e.g. to `/opt/mingw-cross-env`

Change to the directory and build the environment including the needed libraries with `make pthreads curl json-c`.

###ad 4:
You must tell make to build for MinGW, the paths to the cross compilation environment and what the prefixes via

    make UNAME=MINGW CROSS=i686-pc-mingw32 CROSS_PATH=/opt/mingw-cross-env/usr

substituting the values for `CROSS` and `CROSS_PATH` accordingly.

