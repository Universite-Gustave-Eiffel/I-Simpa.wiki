Download the <a href="https://www.python.org/ftp/python/2.6.4/python-2.6.4.msi">Python2.6.4</a>.

You will need 3 more libraries, part of python:

* gccxml: to download from <a href="https://github.com/gccxml/gccxml">here</a>. Clone it to Python26\Lib\site-packages.

   * To compile it you will need to use <a href="http://www.cmake.org/files/v3.0/cmake-3.0.1-win32-x86.exe">Cmake-GUI</a>: open Cmake-Gui, put the source code path, and the  path where cmake will build the binaries, here it's Lib\site-packages\gccxml and select Visual Studio 9 2008 as generator for this project.

      * You should see in the root directory a .sln project, open it with your visual studio and compile the solution in Release mode, by default it's Debug. After running you should find in bin/Release 3 executables that you have to cut paste on gccxml/bin.
    * Put the path for gccxml in your windows environment:
Open Configuration panel, System and security, System, advanced system parameters, environment variables and in the list for your own account, create a new variable with variable name = `GCCXML` and variable value = `C:\path_to_gccxml`. Click Ok as long as the windows are still open. 

* Pyplusplus
Download <a href="http://kent.dl.sourceforge.net/project/pygccxml/pyplusplus/pyplusplus-1.0/pyplusplus-1.0.0.zip">Pyplusplus</a>.

   * Extract the archive where you want, you could remove the directory after using it.

   * Go to the root directory using Git bash for example, and run setup.py as follow: <br \>`python setup.py install`.

   * It should add a pyplusplus directory to Python26\Lib\site-pakages\.

* Pygccxml

   * Download <a href="http://skylink.dl.sourceforge.net/project/pygccxml/pygccxml/pygccxml-1.0/pygccxml-1.0.0.zip">Pygccxml</a>.

   * Extract the archive where you want, you could remove the directory after using it.

   * Go to the root directory using Git bash for example, and run setup.py as follow:<br \>`python setup.py install`.

   * It should add a pygccxml directory to Python26\Lib\site-pakages\.

* Snakefood
   * Download <a href="https://pypi.python.org/packages/source/s/snakefood/snakefood-1.4.tar.gz">Snakefood</a>.

   * Extract the archive where you want, you could remove the directory after using it.

   * Go to the root directory using Git bash for example, and run setup.py as follow: <br \>`python setup.py install`.

   * It should add a snakefood directory to Python26\Lib\site-pakages\.

<a href="https://www.github.com/Ifsttar/I-Simpa/wiki/Opcode">Next step</a>