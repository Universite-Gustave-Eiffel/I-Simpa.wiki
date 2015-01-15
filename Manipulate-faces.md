# Manipulate faces

## Face selection

The definition of several **'Surface'** elements (such as a group of surfaces, a fitting zone, a volume...) requires to affect faces to the element. This can be done following two way:

*  From the 3D view:
 1. **Select** the **'Select'** mode of the pointer on the **'Pointer'** tool bar ([see here](Tool-bars));
 2. **Select** all the wanted surfaces by a left click on the corresponding surface (with CTRL key for a multiple selection). This will highlights the corresponding faces within the **'Surfaces'** folder (or subfolder);
 3. **Select** one of the highlighted corresponding surfaces and **moves** it to the element 'Surface' to define.

* From the **'Data'** tree:
 1. **Select** the corresponding surfaces with the pointer, within the **'Surfaces'** folder (or subfolder);
 2. **Select** one of the highlighted corresponding surfaces and **move** it to the element **'Surface'** to be defined.
   - User can used the CTRL key mode for a multiple non-successive selection of faces.
   - User can used the SHIFT key mode for a selection of successive faces.

## Face options

Depending on the folder that contents a surface, the contextual menu associated to a surface group or a single face, can propose the following options:

* **'Copy'**/**'Paste'**/**'Delete'**; Copy/Paste/Delete a group or a surface;
* ** Add a group**: creates a new group;
* **'Rename'**: renames a surface group;
* **'Empty'**: empties the surface group;
* **'Invert face normal'**: changes the orientation of the face normal. This can useful if several faces are not correctly oriented;
* **'Move to a new face group'**: creates a new group and put it the selected faces;
* **'Move to an existing face group'**: move (or copy) the face to an existing surface group (its opens a Dialog box, and users have to select the name the group);
* **'Properties'**: displays properties of the faces (the total **'Surface area (m²)'** is still given).

| Root surface contextual menu | Surface folder contextual menu  | Face element contextual menu |
|--------|--------|--------|
|   [[/images/interface/contextual_menu_surface_root.png]]     |   [[/images/interface/contextual_menu_surface_group.png]]     | [[/images/interface/contextual_menu_surface_element.png]]     |