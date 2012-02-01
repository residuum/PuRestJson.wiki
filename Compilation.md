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

###ad 4: 
If you are on a Debian-based system, you can run `equivs-build debian/control` to create a .deb package for the use with Pd-vanilla (package `puredata`). Edit the file debian/control to match your architecture. You can also change the install paths from /usr/lib/puredata to /usr/lib/pd for use of the package with Pd-extended packages.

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

## Compilation on Mac OS X

(TODO)

## Cross-compilation for MinGW on Linux

(TODO, working on it)