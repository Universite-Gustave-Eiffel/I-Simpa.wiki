#Menu 'File'

**'New project'**<br\>Create a new project (empty project)

**'Open project'**<br\>Open an existing project with the I-Simpa file format *.proj

**'Import new scene'**<br\>Import a new 3D geometry in the existing project. Some [import options](https://github.com/Ifsttar/I-Simpa/wiki/import-options) are available at this step.

tip Except the geometry, all data (sources, receivers, materials…) of the current project are unchanged. You can use this option if you want to keep all current data, and just import a new geometry. If you want to remove all data, you need to create a new project.

important Numerical codes within I-Simpa (like SPPS) are very sensitive to the quality of the import geometry. Although I-Simpa can correct some defaults during importation of a geometry, it is recommended to pay a particular attention to the creation of the geometry. [Few recommendations are given at this page.](https://github.com/Ifsttar/I-Simpa/wiki/Few-recommendations-are-given-at-this-page.)

### **Import file formats:**
* .3DS ([http://en.wikipedia.org/wiki/.3ds](http://en.wikipedia.org/wiki/.3ds)): keep all surface groups and texture;
* .PLY ([http://en.wikipedia.org/wiki/PLY_%28file_format%29](http://en.wikipedia.org/wiki/PLY_%28file_format%29)): ASCII and BIN format, keep all surface groups;
* .POLY ([http://tetgen.berlios.de/fformats.poly.html](http://tetgen.berlios.de/fformats.poly.html))
* .STL ([http://en.wikipedia.org/wiki/STL_%28file_format%29](http://en.wikipedia.org/wiki/STL_%28file_format%29))

**'Export scene'**<br\>Export the current 3D geometry from the current project (without additional data)

### **Export file formats:**

* .PLY ([http://en.wikipedia.org/wiki/PLY_%28file_format%29](http://en.wikipedia.org/wiki/PLY_%28file_format%29))
* .MAT.PLY: same as PLY, with surface groups
* .POLY ([http://tetgen.berlios.de/fformats.poly.html](http://tetgen.berlios.de/fformats.poly.html))
* .MESH ([http://www.ann.jussieu.fr/frey/software.html](http://www.ann.jussieu.fr/frey/software.html))
* .NFF ([http://paulbourke.net/dataformats/nff/nff2.html](http://paulbourke.net/dataformats/nff/nff2.html))
* .BIN: I-Simpa file format
* .ASC

**'New scene'**<br\>This option able to create a rectangular scene. This is the simple way to create a 3D scene in I-Simpa. This can be useful for starting with I-Simpa. For more realistic scenes, users have to build 3D scenes using CAD software, and then, importing the geometry using one the possible import file format.

info Using the built-in option for creating a rectangular geometry, each main face of the geometry (i.e. there are 6 main faces), is split into 2 triangular face elements. This mean that, when defining the acoustical material for each face, you will only have the possibility to affect two different materials for each main face (one on each triangular face). Most of times, users will consider on single material for each main face (i.e. affecting the same material for both triangular face elements of a main face). If users need to define different material for each mean face (a door, a window, a part of a wall…), it is necessary to create the geometry with a CAD software (see 'Import new scene' above), will all needed part of a main surface.

**'Save project'**<br\>Save the current project with the current filename.

**'Save project as'**<br\>Save the current project with a new/given filename.

**'Save copy of project'**<br\>Save the current project with a new filename, by default, in the same folder as the original project.

**'Recent projects'**<br\>Show the more recent projects. Load a project by selecting the file in the list.

**'Leave'**<br\>Leave I-Simpa. When launching I-Simpa, the last project (if available) will be load automatically.
