# Overview

SMILe is developed on Linux platform, therefore it is considered the primary platform. However, it should be possible to run SMILe on other platforms supported by OMNET++ (Windows and macOS).

## Requirements

* [OMNET++](https://omnetpp.org/) version 5.3 or later
* [INET](https://inet.omnetpp.org/) 3.6 or later

## Linux

This section discusses installation on Ubutnu 18.04. If you run other Linux distribution some steps may be slightly different (e.g. depend on different package manager).

1. Install OMNET++ according to [official instructions](https://omnetpp.org/doc/omnetpp/InstallGuide.pdf), but during installation apply following changes
    1. Following OMNET++ features may be skipped because SMILe does not require them
        * Support for parallel simulation (MPI)
        * Support for 3D visualization, OpenSceneGraph and osgEarth 
        * Support for PCAP
    2. Update `configure.user`
        1. Uncomment `CFLAGS_RELEASE` and `CFLAGS_DEBUG`
        2. Uncomment `CXXFLAGS` and change it to `CXXFLAGS=-std=c++14`
        3. Set `WITH_OSG`, `WITH_OSGEARTH` and `WITH_PARSIM` accordingly
3. Create directory for SMILe framework and projects e.g. `/home/[user_name]/indoor_loc`
2. Launch OMNET++ IDE
    1. Select newly created `indoor_loc` directory as default workspace for OMNET++ IDE
    2. Close `First Steps` dialog (do not let OMNET++ IDE to install INET for you)
4. Download and extract INET tarball to `indoor_loc`
5. In OMNET++ IDE import INET project
    1. `FILE` -> `Import...`
    2. Choose `General` -> `Existing projects into Workspace`
    3. In next window choose `Select root directory` and set it to `indoor_loc/inet`
6. Build INET project
    1. Open context menu for `inet` on `Project Explorer` pane and click `Build Project`