To install wxWidgets you will need first to get <a href="http://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe/download">MinGW</a>. In the Manager page select the Basic Setup and in the list display, check: 
* mingw-base
* gcc-g++
* msys-base

and run "Apply changes".

After that, you could download <a href="https://sourceforge.net/projects/wxwindows/files/wxAll/2.9.0/wxWidgets-2.9.0.zip/download">wxWidgets 2.9.0</a> and extract it in your isimpa_lib directory. But don't forget to write "wxWidgets-2.9.0" in the destination path.

As for Boost, put wxWidgets path in your environment variables, with the variable name ="`WXWIN`" and variable value "`C:\path_to_wxWidgets`".

Run Visual Studio and load the project wx from `wxWidgets\build\msw\wx.dsw`:
* Say "Yes" to the conversion of these projects;
* Select all projects simultaneously (CTRL+selection) and edit their properties;
* Go to configuration properties "C/C++ | Code generation" and Select "Release" in the build configuration and choose `Multi-threaded (/MT)` for the "Runtime Library"; for the "Debug" configuration, select `Multi-threaded Debug (/MTd)`.

Run two times the building of wxWidgets, one in for the Debug configuration, one for the Release one.
If an error "`missing setup.h`" is generated, build the solution again.

If you experience problem with wxWidgets 2.9.0, you can use <a href="https://sourceforge.net/projects/wxwindows/files/wxAll/2.9.1/wxWidgets-2.9.1.zip/download">wxWidgets 2.9.1</a> and follow the same procedure. However, please note that, using wxWidgets 2.9.1, you can observe some minor bugs in the I-Simpa GUI.
During wxWidgets 2.9.1 compilation you can have the following error: `fatal error C1189: #error : TR1 not fully supported`. If this case, open the file `\wxWidgets-2.9.1\include\wx\defs.h` and comment the lines `#ifndef HAVE_TR1_TYPE_TRAITS...#endif` (5 lines).

<a href="https://github.com/Ifsttar/I-Simpa/wiki/python">Next step</a> | <a href="https://github.com/Ifsttar/I-Simpa/blob/master/Docs/Building.md">Return to the Building page</a>