Download Boost from <a href="https://www.boost.org/users/history/version_1_39_0.html">here</a> and choose the windows file with .zip extension. We recommend you to create an `isimpa_lib folder` in `C:` and to use it when extracting externals libraries source.

After the end of the extraction, got to the root directory of boost, and run `bootstrap.bat`. It should create a `bjam.exe`. With Git bash, got to the directory where `bjam.exe` has been created, and run it as follow:
`bjam toolset=msvc-9.0 --build-type=complete address-model=32 stage`. It will take some minutes, you could follow the tutorial by installing <a href="https://github.com/Ifsttar/I-Simpa/wiki/GITEXTENSION">GITEXTENTION</a> while the script running.

After the end, move the directory `lib` from `boost_1_39_0\stage to boost_1_39_0\` and check if you got in `boost_1_39_0\lib` 386 files.

Before install wxWidgets, put the path for boost in your windows environment:
Open Configuration panel, System and security, System, advanced system parameters, environment variables and in the list for your own account, create a new variable with variable name = `BOOST` and variable value = `C:\path_to_boost`. Click Ok as long as the windows are still open.

<a href="https://github.com/Ifsttar/I-Simpa/wiki/GITEXTENSION">Next step</a> | <a href="https://raw.githubusercontent.com/Ifsttar/I-Simpa/master/Docs/Building.md">Return to the Building page</a>