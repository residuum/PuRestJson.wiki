# Basic Compilation steps
The library uses the template for Pd-extended. Drop the library in a new folder "purest_json" in the "external" path of the Pd-extended source code and run make in the folder. libcurl and json-c is needed.

## The Basic Steps
All these steps will be explained for each platform in detail.

1. Download the sources of Pd-extended from http://puredata.info/community/projects/software/pd-extended

2. Create a subfolder in the extracted source Pd-0.42.5-extended/externals with the name purest_json and gut the sources of purest_json in there.

3. Make sure to have the header files for libcurl and json-c installed. 

4. Now run "make" inside the folder Pd-0.42.5-extended/externals/purest_json/ and you should get a file purest_json.EXT, where EXT is the library file extension for your platform (dll, pd_darwin, pd_linux). The help patchesare the *.pd files in the root folder.

5. Some example patches are in the examples folder.

## Compilation on Linux systems

## Compilation on Windows systems with MinGW

## Compilation on Mac OS X

## Cross-compilation for MinGW on Linux