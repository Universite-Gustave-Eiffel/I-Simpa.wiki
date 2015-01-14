## Surface receivers

It is common during an acoustic study to focus on the distribution of sound levels on a surface (noise mapping). The concept of noise mapping for sound level can also be generalized to the surface representation of any acoustic parameters (reverberation time, clarity...). I-Simpa allows to define surfaces for the representation of such maps, following two approaches:
* by selecting some surfaces of the scene;
• by defining specific horizontal planes (a rectangular grid).

### Contextual menu

The contextual menu associated with surface receivers (by right clicking on the root folder) defines two types of surface receiver:
* **'New scene face receiver'**: some surface elements of the scene (not necessarily joints) can be selected for the realization of a soundmap;
* **'New plane receiver'**: a plane receiver is a rectangular area defined by three vertex A, B and C.

### Scene face receiver
* **'Properties'**: defines some properties of the surface receiver:
	* **'Description'**: text to describe the surface receiver.
* **'Surface'**: This folder contains the surface elements defining the congestion zone. [The procedure for the face selection is presented here](Data-tree).

### Plane receiver
* **'Display'**: This item determines the display properties of a surface cut receiver in the 3D view:
	* **'Show the grid'**:  check/uncheck to display (or not) the grid surface on the 3D view;
	* **'Show vertex names'**: display the name of the vertex A, B and C in the 3D view;
	* **'Color'**: opens a dialog box to select the color of the grid;
* **'Properties'**:
  * **'Description'**:Description: string to describe the surface receptor;
  * **'Enable'**: Enable/Disable the plane surface;
  * **'Resolution (m)'**: size of the grid element [m];
* **'Vertex A'**: sets the coordinates (x, y, z) [m] of point A of the surface receiver;
* **'Vertex B'**: sets the coordinates (x, y, z) [m] of point B of the cutting receiver;
* **'Vertex C'**: sets the coordinates (x, y, z) [m] of point B of the cutting receiver.


