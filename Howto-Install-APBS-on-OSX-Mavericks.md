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
* Check for other dependancies the application may have using otool   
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
* Homebrew installs into `/usr/local/lib` by default, but _this_ app wants thins in `/usr/lib`, so we need to alias everything ourselves.   
```
  sudo ln -s /usr/local/Cellar/open-mpi/1.8.1/lib/libmpi_cxx.1.dylib /usr/lib/libmpi_cxx.0.dylib   
  sudo ln -s /usr/local/Cellar/open-mpi/1.8.1/libmpi.1.dylib /usr/lib/libmpi.0.dylib   
  sudo ln -s /usr/local/Cellar/open-mpi/1.8.1/lib/libopen-rte.7.dylib /usr/lib/libopen-rte.0.dylib   
  sudo ln -s /usr/local/Cellar/open-mpi/1.8.1/lib/libopen-pal.6.dylib /usr/lib/libopen-pal.0.dylib   
```   
* The app also doesn't seem to know where it's own libraries are, so move them into the same directory as the binary   
```
  cp /usr/local/var/apbs-1.4/lib/* /usr/local/var/apbs-1.4/bin/.
```
* Verify that everything is in the right place and that the application runs by running the test program   
```
  python /usr/local/var/apbs-1.4/share/apbs/tests/apbs_tester.py   
```
* Other links that were helpful in figuring this out, even though not directly usable:   
  [How to use dylab in OSX](http://stackoverflow.com/questions/4677044/how-to-use-dylib-in-mac-os-x-c)   
  [Linking and installing libraries](https://mikeash.com/pyblog/friday-qa-2009-11-06-linking-and-install-names.html)