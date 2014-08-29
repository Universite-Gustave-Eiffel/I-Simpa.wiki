To install wxWidgets you will need first to get <a href="http://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe/download">MinGW</a>. In the Manager page select the Basic setup and in the list display check : 
* mingw-base
* gcc-g++
* msys-base

And run "Apply changes"

After that you could download <a href="https://sourceforge.net/projects/wxwindows/files/wxAll/2.9.0/wxWidgets-2.9.0.zip/download">wxWidgets</a> and extract it in your isimpa_lib directory. But don't forget to write "wxWidgets-2.9.0" in the destionation path.

As Boost, put wxWidgets path in your environment variables, with the variable name ="`WXWIN`" and variable value ="`C:\path_to_wxWidgets`".

Run Visual Studio and load the project wx from `wxWidgets\build\msw\wx.dsw`. Say yes to the conversion of these projects, and after select all of its and edit its properties. Go to configuration properties\C/C++\Code generation. Check if the configuration is "Release" and in the runtime library, select /MT. For the configuration "Debug", select /MD.

Run two time the building of wxWidgets, one in debug, one in release.
It will generate an error "`missing setup.h`", rebuild the solution again and it will work this time.

You should compile for both compilation with no project failed.

<a href="https://github.com/Ifsttar/I-Simpa/wiki/python">Next step</a>