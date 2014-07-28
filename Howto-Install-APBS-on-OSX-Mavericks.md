APBS (Adaptive Poisson-Boltzmann Software) and the PDB2PQR standalone software packages can be downloaded from [poissonboltzmann.org](http://www.poissonboltzmann.org/) as well as the documentation. Installation of the binaries for PDB2PQR work well, however APBS is lacking. This document will help.   

* First, download and uncompress the APBS package   
* Move the uncompressed directory to a different location and rename it   
```   
  mv APBS-1.4-osx /usr/local/var/apbs-1.4   
```   
* Create a symbolic link to the binary
```   
  cd /usr/local/var/apbs-1.4/bin/   
  ln -s /usr/local/var/apbs-1.4/bin/apbs /usr/local/bin   
```
* The app uses dylibs that it can't find, so make or add a DYLD_LIBRARY_PATH variable to your .bash_profile   
```
  export DYLD_LIBRARY_PATH=/usr/local/var/apbs-1.4/lib   
```
* You can also check for any other dependancies the application may have using otool   
```   
  otool -L /usr/local/var/apbs-1.4/bin/apbs 
  /usr/local/var/apbs-1.4/bin/apbs:
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 125.2.11)
	libmaloc.dylib (compatibility version 0.0.0, current version 0.0.0)
	/usr/lib/libz.1.dylib (compatibility version 1.0.0, current version 1.2.3)
	/usr/lib/libmpi_cxx.0.dylib (compatibility version 1.0.0, current version 1.0.0)
	/usr/lib/libmpi.0.dylib (compatibility version 1.0.0, current version 1.0.0)
	/usr/lib/libopen-rte.0.dylib (compatibility version 1.0.0, current version 1.0.0)
	/usr/lib/libopen-pal.0.dylib (compatibility version 1.0.0, current version 1.0.0)
	libapbs_generic.dylib (compatibility version 0.0.0, current version 0.0.0)
	libapbs_pmgc.dylib (compatibility version 0.0.0, current version 0.0.0)
	libapbs_mg.dylib (compatibility version 0.0.0, current version 0.0.0)  
```   
* In this case, it also requires `libmpi_cxx.0.dylib` in the system path. This is part of the `openmpi` package   
* Use Homebrew to check if it is installed and install it if not present   
```
  brew search openmpi
  brew install openmpi   
```