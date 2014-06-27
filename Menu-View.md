# Menu 'View'

Display modes for the 3D view of the geometry:

* **'Face'**:
    * **'Oustide'**: show faces oriented outside the geometry. If all faces are well oriented, only the exterior of the geometry should be visible;
    * **'Inside'**: show faces oriented inside the geometry. If all faces are well oriented, only the interior of the geometry should be visible;
    * **'None'**: hide all faces;
* **'Material color'**:
    * **'Original':** show faces with their original color/texture (i.e. following the CAD exportation);
     * **'Material'**: show faces with color associated with materials (i.e. following I-Simpa material assignation).
* **'Lines'**:
    * **'All'**: all lines are visible;
    * **'Contour'**: show lines around co-planar surfaces (co-planar faces are merged, only for the display);
    * **'None'**: hide all lines;

**Examples**: Mode displays ('Faces', 'Material color', 'Lines') can be mixed

***

**'Hide meshing'**<br\>
If a mesh has been generated, this option allow to hide the mesh representation in the 3D view

***

**'Reinitialize camera'**<br\>
Return to the default 3D view

**'Camera'**<br\>
Change the camera mode (use mouse or arrow keys to change the view)

* **'First person'** mode: users visualize the 3D scene with its own eyes:
    * Left clic + motion (left, right, up, down) ≡ head motion (left, right, up, down)
    * Right clic + motion (left, right) ≡ head motion (left, right)
    * Right clic + motion (up, down) ≡ zoom + and zoom -
* **'Rotation/Zoom'** mode:
    * Left clic + motion (up, down) ≡ zoom + and zoom -
    * Left clic + motion (left, right) ≡ zoom + and zoom -
    * Right clic + motion (left, right, up, down) ≡ rotation (left, right, up, down)
    * Center clic : move scene

***

Shows grids: select options to display the corresponding grid (can also be displayed using the 'XYZ axis' properties of 'Display' element of the tree 'Scene';):

* 'XY grid'
* 'XZ grid'
* 'YZ grid'

***

**'Export 3D view'**:<br\>
Allow to save the 3D view in a file ('.PNG', '.JPG', '.BMP':

* **'To file'**: open a File Dialog box for saving the 3D view in a file with a specific format and a default resolution (800×600);
* **'To a file with a specific resolution'**: open a File Dialog box for saving the 3D view in a file with a specific format and a given resolution;

***

**'Change language'**:<br\>
Open a Dialog box to select the language of the interface. The choice is enable after restarting I-Simpa.

info Multi-languages is supported by I-Simpa. Users can build their own language files or modify existing files. See the procedure here.
