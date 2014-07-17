# Tab 'Scene'

In the **tree 'Data'**, users define all needed information, in a acoustic point of view, in order to be able to realize an acoustical calculation. This means, surface material, sound sources, receivers (punctual and plane), as well as other needed data in function of the numerical code (for example, SPPS can also take into account fitting zones).

In the **tree 'Project'**, users define all general information (environmental data, configuration, information…) and common database (material and spectrum).

important All data defined in the 'Scene' tree depend on the numerical code that will be used in the tab 'Calculation' (i.e. depending on the calculation code, it is not necessary to defined all elements. See the user guide/manual of the code for more information).

tip For data depending on frequency, users need to define only the data for the frequency bands of interest, i.e. the frequency bands that will used for the calculation.
	
## Tree 'Data'
### Common functionalities
**Define a position (x,y,z) from the 3D geometry**<br\>

Many elements of the three 'Data' require to define a position (x,y,z) in the 3D geometry. Data can be defined by filling the corresponding cells (x, y and z) in the 'Properties' windows, or by using the pointer.

In this last case, users have **to point the corresponding element** in the tree, **right click and select** 'Define in the 3D view' in the contextual menu. Then, in the 3D view, users point a position a visible face; this will affect the values (x,y,z) to the position on the corresponding face. Users can then adjust values in the cell of the spreadsheet.

**Face selection**<br\>

The definition of several 'Surface' elements (such as a group of surfaces, a fitting zone, a volume…) requires to affect faces to the element. This can be done following two way:

1.     From the 3D view:<br\>
        a. user **chooses** the 'Select' mode of the pointer on the 'Pointer' tool bar ([see here](https://github.com/Ifsttar/I-Simpa/wiki/Tool-bars));<br\>
        b. user **selects** all the wanted surfaces by a left click on the corresponding surface (with CTRL key for a multiple selection). This will highlight the corresponding faces within the 'Surfaces' folder (or subfolder);<br\>
        c. user selects one of the highlighted corresponding surfaces and **moves** it to the element 'Surface' to define.
2.     From the 'Data' tree:<br\>
        a. user **selects** the corresponding surfaces within the 'Surfaces' folder (or subfolder);<br\>
        b. user **selects** one of the highlighted corresponding surfaces and **move** it to the element 'Surface' to define. User can used the CTRL key for a multiple non-successive selection of faces or the SHIFT key for a set of successive face (click on the first face, then on the last face with the SHIFT key).

**Face options**<br\>

Depending on the folder that contents a surface, the contextual menu associated to a surface group, a face selection or a single face, can propose the following options:

* 'Copy'/'Paste'/'Delete';
* 'Empty': empties the group surface (folder);
* 'Invert face normal': changes the orientation of the face normal. This can useful if several faces are not correctly oriented;
* 'Send to a new face group': creates a new group and put it the selected faces;
* 'Send to an existing face group': move (or copy) the face to an existing surface group (its opens a Dialog box, and users have to select the name the group);
* 'Properties': displays properties of the faces (the 'Surface area (m²)' is given in all cases).

**Fitting zone**<br\>

The element **'Fitting zone'** allows to define one or more volume of the geometry that contains scattering objects, producing acoustics diffusion. This phenomenon can have an important effect on the sound level distribution, as well as on other acoustical parameters (like reverberation time), in room such as in industrial hall, with many objects on the floor. Most of time, the diffusion process is modelled using the concept of **mean free path** (noted Lambda or λ [m])with **a statistical approach** 'defined by a **diffusion law**). On the same time, **acoustical absorption** (noted Alpha or α, between 0 and 1) can also occurred on the scattering object.

Within I-Simpa, the diffusion in a fitting zone, can be defined using two methods (right click on the folder 'Fitting zone' and select the method in the contextual menu):

1.     by creating rectangular volume in the 3D scene ('Define rectangular fitted zone') and by affecting diffusion parameters in these zones;
2.     by detecting one or more volumes in the 3D scene ('Define scene fitted zone') and by affecting diffusion parameters in these zones.

**Rectangular fitting zone**<br\>

The rectangular fitting zone is defined by the following parameters:

* 'Acoustic parameters': define the mean free path Lambda [m], the absorption Alpha (between 0 and 1) and the diffusion law, for each frequency band of interest;
* 'Destination': defines the position (x,y,z) [m] of the first point of the rectangular zone;
* 'Display':
    * 'Color': defines color of the fitting zone in the 3D view;
    * 'Opacity': defines opacity of the fitting zone in the 3D view;
    * 'Render mode': in the 3D view, the fitting zone can be represented by a zone with face ('Volume') or a contour ('Borders');
    * 'Show name': displays the name of the fitting zone in the center of volume.
* 'Origin': defines the position (x,y,z) [m] of the extremity of the rectangular zone;
* 'Properties': defines several option of the fitting zone:
    * 'Active fitting zone': enables/disables the fitting zone.
    * 'Description': defines a short description of the zone (for information).

**Scene fitting zone**<br\>

The fitting zone can also be created using the CAD software, as a closed volume (i.e. a scene fitting zone) with a complex shape (not rectangular). Within I-Simpa, users can then defined such volumes as fitting zones, following two ways:

1.     Automatically: users can used the element 'Volumes' to automatically detect all possible closed volume in the 3D geometry, and then to convert each one as a fitting zone (see the description of the element 'Volumes')
2.     Manually: by selecting manually all the faces around a given volume and a point inside the volume.

The scene fitting zone is defined by the following parameters:

* 'Acoustic parameters': define the mean free path Lambda [m], the absorption Alpha (between 0 and 1) and the diffusion law, for each frequency band of interest;
* 'Display':
    * 'Color': defines color of the fitting zone in the 3D view;
    * 'Opacity': defines opacity of the fitting zone in the 3D view;
    * 'Render mode': in the 3D view, the fitting zone can be represented by a zone with face ('Volume') or a contour ('Borders');
    * 'Inside position': defines a point inside the volume.
* 'Origin': defines the position (x,y,z) [m] of the extremity of the rectangular zone;
* 'Properties': defines several option of the fitting zone:
    * 'Active fitting zone': enables/disables the fitting zone.
    * 'Description': defines a short description of the zone (for information).
* 'Surface': defines a group of surface delimiting the volume.

### Punctual receivers
**Contextual menu**<br\>

A right click on a receiver folder (such as 'Punctual receivers' or subfolders with different names) will open the contextual menu:

* 'New receiver': create one receiver in a folder;
* 'New group': creates a new folder for punctual receivers. tip Use this option, if you want to organize the receivers, to associate receivers with workplaces…
* 'Build a receiver grid': creates a grid of receiver ([see here for the manipulation of receivers](https://github.com/Ifsttar/I-Simpa/wiki/Manipulating-punctual-receivers-and-sound-sources)). After creation, each receiver can be individually modified;
* 'Rotation of receivers': rotates a set of receivers ([see here for the manipulation of receivers](https://github.com/Ifsttar/I-Simpa/wiki/Manipulating-punctual-receivers-and-sound-sources));
* 'Translation of receivers': rotates a set of receivers ([see here for the manipulation of receivers](https://github.com/Ifsttar/I-Simpa/wiki/Manipulating-punctual-receivers-and-sound-sources));
* 'Orient the group to…': orients all the receivers to a specific position (it opens a Dialog box; user have to define the position (x,y,z) to point);
* 'Copy/Paste': important When a receiver or a group of receivers is copy/paste, the name of the receivers is unchanged, but each receiver is unique. In practice, it is recommended to rename one of the receivers.

**Description**<br\>

A punctual (or point) receiver is defined by the following elements:

* 'Background noise': for the calculation of acoustical parameters (such as in room acoustics), the knowledge of the background noise can be necessary. In I-Simpa, the background noise is defined as a noise spectrum. See the definition of spectrum within I-Simpa;
* 'Direction': defines the orientation of the receivers. The receiver can point either to a specific (x,y,z) position, either to a sound source. In this last case, from the corresponding contextual menu, users can choose the source where to point. tip This is useful for the calculation of several acoustical parameters. In this case, a receiver is linked to the source: if the source is moved, the orientation is modified. todo This element is linked to the 'Direction X' ('Y' and 'Z') values of the element 'Properties'.
* 'Display': choose the 'Color' of the receivers as well as the possibility to display the name of the receivers on the 3D view ('Show name');
* 'Position': position (x,y,z) [m] of the receiver;
* 'Properties':
    * 'Description': a short description of the receiver;
    * 'Direction X', 'Direction Y', 'Direction Z': define the direction of observation. tip These properties are linked to the 'Direction' element;
    * 'Directivity': defines the directivity of the receivers.

### Sound sources
**Contextual menu**<br\>

A right click on a sound source folder (such as 'Sound sources' or subfolders with different names) will open the contextual menu:

* 'New source': creates a new sound source in the folder;
* 'New group': creates a new group of sound source in the folder;
* 'Create a line of sound sources': creates a line of sound sources ([see here for the manipulation of sound sources](https://github.com/Ifsttar/I-Simpa/wiki/Manipulating-punctual-receivers-and-sound-sources)). After creation, each sound source can be individually modified. tip By changing the 'Time delay (s)' of each sound source, a line source can also be used to model a movable sound source.;
* 'All sources': this option open a new contextual menu, only if the folder is not empty:
    * 'Enable': enables all sound sources in the folder;
    * 'Disable': disables all sound sources in the folder;
    * 'Rotation': rotates all sound sources in the folder ([see here for the manipulation of sound sources](https://github.com/Ifsttar/I-Simpa/wiki/Manipulating-punctual-receivers-and-sound-sources));
    * 'Translation': translates all sound sources in the folder ([see here for the manipulation of sound sources](https://github.com/Ifsttar/I-Simpa/wiki/Manipulating-punctual-receivers-and-sound-sources));
* 'Copy'/'Paste': important When a source or a group of source is copy/paste, the name of the sources is unchanged, but each source is unique. In practice, it is recommended to rename one of the sources.

**Description**<br\>

A punctual (or point) source is defined by the following elements:

* 'Display':
* 'Position':
* 'Properties':
* 'Sound power':

**Surface receivers**<br\>
Scene receiver
Plane receiver
Surfaces
Volumes
### Tree 'Project'
Configuration
Display
Environment
Information
Project database
Materials
Spectrum