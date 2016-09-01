# Introduction

# Architecture

I-SIMPA is a multi-module project. Some modules requires other to be built. 

All intermediate files (platform dependent build files) are not pushed to git. Only CMake remain in order to build platform specific project files (Visual C++ for windows, makefile under linux/macos)

# Build I-SIMPA under Windows

## Download applications

At the time of writing this tutorial the last Visual C++ compiler is Visual C++ Community 2015. Download it freely on microsoft website.

Download and execute CMake setup on official website (cmake.org).

## Download binary dependency

The first step is to download all dependency as CMake will not do it for you.

 - Visual C++ Express binary version of Boost (boost_1_60_0-msvc-14.0-64.exe for 64 bits) 
http://sourceforge.net/projects/boost/files/boost-binaries/
- Python 2.7 64 bits
- wxWidgets 3.1.0 wxMSW-3.1.0_vc140_x64_Dev.7z https://github.com/wxWidgets/wxWidgets/releases/tag/v3.1.0
- SWIG 3.0.8

## Set path

Add the following environment variables: (change path to your installed path)

BOOST_LIBRARYDIR D:\user\libs\boost_1_60_0\lib64-msvc-14.0
BOOST_ROOT D:\user\libs\boost_1_60_0
wxWidgets_INCLUDE_DIRS D:\user\libs\wxWidgets\include
wxWidgets_LIBRARIES D:\user\github\wxWidgets\lib\vc_x64_lib
PATH C:\Python27_64;D:\user\libs\swigwin-3.0.8
wxWidgets_ROOT_DIR D:\user\github\wxWidgets

## Make Visual C++ solution file

Run CMake, select the source folder I-SIMPA (git root directory) and an empty folder (ex: on your desktop)

Click on **Configure**, select Visual Studio Win64 (for 64 bits builds). Click on **Generate** to make VisualC project.

Open the isimpa.sln project with visual studio. The project is ready to compile.

The INSTALL goal will create a complete I-SIMPA build into the bin directory

