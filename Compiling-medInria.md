## Pre-requisites

### Windows

* Visual Studio Professional 2010 (2008 should work, 2012 is unsupported at the moment)
* DirectX SDK (http://www.microsoft.com/en-us/download/details.aspx?id=6812)
* CMake 2.8.10+ (during installation, click Yes to add to path)
* gitbash (same, add to path manually if necessary)
* Subversion (same, add to path manually if necessary)
* Qt 4 (Qt 5 is currently unsupported)
* Boost (http://www.boost.org/users/download/). Unpack, and run bootstrap.bat, then run b2.exe 

If you want a 64bit compilation, you will need to compile Qt since there is no installer for Qt4-64bit. You will need 64bit version of OpenSSL as well. Just follow this instructons :

* Set up the 64 bit environment for Visual Studio by executing: 
`Path_to_visual_studio_2010\VC\bin\amd64\vcvars64.bat`
* Get and install Win64 openSSL from here : http://slproweb.com/products/Win32OpenSSL.html 
* Get qt-everywhere-opensource-src from here http://download.qt-project.org/official_releases/qt/4.8
* Go to the source directory of Qt using the Visual studio Win64 command prompt and configure it with the win64 version of openSSL  : 
``` configure -plugin-sql-sqlite -no-qt3support -nomake examples -nomake demos 
```  ```-openssl -I path_to_OpenSSL-Win64\include -L path_to_OpenSSL-Win64 ```
* Compile and install Qt (very long, it will take a couple of hours) : 
`nmake INSTALL`

### Mac

* XCode 4+
* CMake 2.8.12 especially for Mavericks
* Qt 4 (Qt 5 is currently unsupported)
* on Mavericks: you need XCode 5+, you need to replace the ITK directory of the superbuild with the ITK Git and you also need to patch VTK with the following one:
[vtk-58.patch](https://gist.github.com/ocommowi/7545348) by running the following command at the top of the VTK source directory:
`patch -p0 < path/to/vtk-58.patch`

### Linux

You'll need to install the appropriate packages that provide the following software :

* GCC and G++
* Git
* Subversion
* CMake 2.8.10+
* Qt4 developpement tools and headers

On Deb based distributions (Debian, Ubuntu, Mint...) :

`aptitude install gcc g++ git subversion cmake qt4-dev-tools libxt-dev libzip-dev`

On RPM based distributions (Fedora, Red-Hat, OpenSUSE...) :

`yum install gcc gcc-g++ gcc-c++ git subversion cmake qt-devel libXt-devel`

These need to be run as the root user, or using sudo.

Make sure your version of cmake is 2.8.10 or higher :

`cmake --version`

If not, you will need to install the latest version from <http://www.cmake.org/cmake/resources/software.html>

## Compiling medInria in 5 steps

1. Get the superproject's sources

    `git clone https://github.com/medInria/medinria-superproject.git`

2. Go into medinria-superproject, and create a build directory 

    `cd medinria-superproject && mkdir build`

3. Enter the build directory : 

    `cd build`

4. Configure

    `cmake ..`

    You may want to run cmake-gui or ccmake instead if you need to fill in variables, such as the path to qmake on Windows.

5. Compile

    `cmake --build . --config RelWithDebInfo`


It will take a while. When it's done, you can run it using :

Linux & Mac : `./medInria.sh`  
Windows : `medInria.bat RelWithDebInfo` or to open in Visual Studio : `medInria-dev.bat`