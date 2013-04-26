## Linux

First, you'll need to install the following packages :

`sudo aptitude install gcc g++ git subversion cmake qt4-dev-tools libxt-dev`

Make sure your version of cmake is 2.8.10 or higher :

`cmake --version`

If not, you will need to install the lastest version from http://www.cmake.org/cmake/resources/software.html

Then get the superproject's sources : 

`git clone https://github.com/medInria/medinria-superproject.git`

Then go into medinria-superproject, and create a build directory : 

`cd medinria-superproject && mkdir build`

Enter the build directory : 

`cd build`

Configure and compile :

`cmake ..`
`make`

## Windows

## Mac