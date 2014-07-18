Download the <a href="https://www.python.org/ftp/python/2.6.4/python-2.6.4.msi">Python2.6.4</a>.

You will need 3 more libraries, part of python.

* gccxml to download from <a href="https://github.com/gccxml/pygccxml. Clone it to Python26\Lib\site-packages.
To compile it you will need to use <a href="">Cmake-GUI</a>: open Cmake-Gui, put the source code path, and the  path where cmake will build the binaries, here it's Lib\site-packages\gccxml and select Visual Studio 9 2008 as generator for this project. 

Check if in Lib\site-packages\gccxml\bin you can find gccxml + gccxml_cc1plus and gccxml_vcconfig.