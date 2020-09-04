To install Geant4, get the latest distribution from the [Geant4 page](http://geant4.web.cern.ch/geant4/support/download.shtml). Unpack the Geant4 source package to a location of your choice, let's call it /path/to/geant4. Create now a different directory for the configuration and building of Geant4 and move to it:

```mkdir geant4-build```

```cd geant4-build```

Now, configure the build with the following command:

```cmake -DCMAKE_INSTALL_PREFIX=/path/to/geant4/install /path/to/geant4 -DGEANT4_USE_OPENGL_X11=ON```

where /path/to/geant4/install is the path to the installation directory and /path/to/geant4 is the path to the source directory. You may want to install geant4 in the source directory, in which case both paths are the same. The GEANT4_USE_OPENGL_X11 option enables to use the interactive mode of nexus.
In some systems, it is possible that an external installation of Expat is missing and an error is issued during the configuration. In that case, simply turn off the use of external Expat library, and GEANT4 will be built with its internal one:

```cmake -DCMAKE_INSTALL_PREFIX=/path/to/geant4/install -DGEANT4_USE_SYSTEM_EXPAT=OFF -DGEANT4_USE_OPENGL_X11=ON /path/to/geant4 ```

To run the build, simply execute make in the build directory:

`make`

and, subsequently, you can install Geant4 running:

```make install```