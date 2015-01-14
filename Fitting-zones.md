## Fitting zones

The element **'Fitting zone'** allows to define one or more volumes of the geometry that contain scattering objects, producing acoustics diffusion. This phenomenon can have an important effect on the sound level distribution, as well as on other acoustical parameters (like reverberation time), in rooms such as in industrial hall, with many objects on the floor.

Most of time, the diffusion process is modelled using the concept of **mean free path** (noted Lambda or λ [m]) with **a statistical approach** defined by a **diffusion law**). On the same time, **acoustical absorption** (noted Alpha or α, between 0 and 1) can also occurred on the scattering object.

Within I-Simpa, the diffusion in a fitting zone, can be defined using two methods (right click on the folder **'Fitting zone'** and **Select** the option in the contextual menu):
* by creating a **rectangular volume** in the 3D scene (**'Define rectangular fitted zone'**) and by setting the diffusion parameters in the corresponding zone;
* by **detecting one or more volumes** in the 3D scene (**'Define scene fitted zone'**) and by setting the diffusion parameters in the corresponding zones.

### Rectangular fitting zone

The rectangular fitting zone is defined by the following parameters:

* **'Acoustic parameters'**: defines the mean free path Lambda [m], the absorption Alpha (between 0 and 1) and the diffusion law, for each frequency band of interest;
* **'Destination'**: defines the position (x,y,z) [m] of the first point of the rectangular zone;
* **'Display'**:
    * **'Color'**: defines color of the fitting zone in the 3D view;
    * **'Opacity'**: defines opacity of the fitting zone in the 3D view;
    * **'Render mode'**: in the 3D view, the fitting zone can be represented by a zone with face (**'Volume'**) or a contour (**'Borders'**);
    * **'Show name'**: displays the name of the fitting zone in the center of volume.
* **'Origin'**: defines the position (x,y,z) [m] of the extremity of the rectangular zone;
* **'Properties'**: defines several options of the fitting zone:
    * **'Active fitting zone'**: enables/disables the fitting zone.
    * **'Description'**: defines a short description of the zone (for information).

### Scene fitting zone

The fitting zone can also be created using the CAD software, as a closed volume (*i.e.* a scene fitting zone) with a complex shape (not rectangular). Within I-Simpa, users can then defined such volumes as fitting zones, following two ways:

1. Automatically: users can used the element **'Volumes'** to automatically detect all possible closed volume in the 3D geometry, and then to convert each one as a fitting zone (see the description of the element **'Volumes'**)
2. By hand: by selecting by hand all the faces around a given volume and a point inside the volume.

> :warning: The volume must be a closed space.

The scene fitting zone is defined by the following parameters:

* **'Acoustic parameters'**: defines the mean free path Lambda [m], the absorption Alpha (between 0 and 1) and the diffusion law, for each frequency band of interest;
* **'Display'**:
    * **'Color'**: defines color of the fitting zone in the 3D view;
    * **'Opacity'**: defines opacity of the fitting zone in the 3D view;
    * **'Render mode'**: in the 3D view, the fitting zone can be represented by a zone with face ('Volume') or a contour ('Borders');
    * **'Inside position'**: defines a point inside the volume.
* **'Origin'**: defines the position (x,y,z) [m] of the extremity of the rectangular zone;
* **'Properties'**: defines several option of the fitting zone:
    * **'Active fitting zone'**: enables/disables the fitting zone.
    * **'Description'**: defines a short description of the zone (for information).
* **'Surface'**: defines a group of surfaces delimiting the volume. [The procedure for the face selection is presented here](Data-tree).