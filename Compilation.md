# Basic Compilation steps
The library uses the template for Pd-extended. Drop the library in a new folder "purest_json" in the "external" path of the Pd-extended source code and run make in the folder. libcurl and json-c is needed.

## The Basic Steps
Where the steps need to be explained in detail for each platforms, see the sections for it below.

1. Download the sources of Pd-extended from http://puredata.info/community/projects/software/pd-extended

2. Create a subfolder in the extracted source Pd-0.42.5-extended/externals with the name purest_json and gut the sources of purest_json in there.

3. Make sure to have the header files for libcurl and json-c installed. 

4. Now run `make` inside the folder Pd-0.42.5-extended/externals/purest_json/ and you should get a file purest_json.EXT, where EXT is the library file extension for your platform (dll, pd_darwin, pd_linux). The help patchesare the *.pd files in the root folder.

5. Some example patches are in the examples folder.

## Compilation on Linux systems

ad 3: You need a compiler, make and the libraries, e.g. on a Debian-based system, you can install these with
`apt-get install build-essentials libjson0-dev libcurl4-openssl-dev`

ad 4: If you are on a Debian-based system, you can run `equivs-build debian/control` to create a .deb package for the use with Pd-vanilla (package `puredata`).

## Compilation on Windows systems with MinGW

## Compilation on Mac OS X

## Cross-compilation for MinGW on Linux