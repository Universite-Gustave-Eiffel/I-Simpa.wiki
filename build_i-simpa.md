# Introduction

# Architecture

I-SIMPA is a multi-module project. Some modules requires other to be built. 

TODO dependency graph

All intermediate files (platform dependent build files) are not pushed to git. Only CMake remain in order to build platform specific project files (Visual C++ for windows, makefile under linux/macos)

# Build I-SIMPA under Windows

## Download binary dependency

The first step is to download all dependency as CMake will not do it for you.

Visual C++ Express binary version of Boost
http://sourceforge.net/projects/boost/files/boost-binaries/

