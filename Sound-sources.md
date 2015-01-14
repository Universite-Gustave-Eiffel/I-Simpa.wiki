## Sound sources

### Contextual menu

A right click on a sound source folder (such as **'Sound sources'** or subfolders with a different name) will open the contextual menu:

* **'New source'**: creates a new sound source in the folder;
* **'New group'**: creates a new group of sound source in the folder;
> :high_brightness: Use this option, if you want to organize the sound source, for example to associate all elemental sources of a a given source (an engine for example).
> :information_source: Sources can move from a group to another one, by drag & drop.
* **'Create a line of sound sources'**: creates a line of sound sources ([see here for the manipulation of sound sources](Manipulate-sources)). After creation, each sound source can be individually modified.

 > :high_brightness: By changing the **'Time delay (s)'** of each sound source, a line source can also be used to model a movable sound source.

* **'All sources'**: this option opens a new contextual menu, only if the folder is not empty:
    * **'Enable'**: enables all sound sources in the folder;
    * **'Disable'**: disables all sound sources in the folder;
    * **'Rotation'**: rotates all sound sources in the folder ([see here for the manipulation of sound sources](Manipulating-sources-and-receivers));
    * **'Translation'**: translates all sound sources in the folder ([see here for the manipulation of sound sources](Manipulating-sources-and-receivers));
* **'Copy'/'Paste'**: Copy/Paste (group of) sound sources.

	> :warning: When a source or a group of source is Copy/Paste, the name of the sources is unchanged, but each source is unique. In practice, it is recommended to rename one of the sources.


### Description

A punctual (or point) source is defined by the following elements:
* **'Display'**:
  * **'Display label'**: check(uncheck) the option for (not) displaying the sound source label on the 3D view;
  * **'Color'**: color of the sound source;
* **'Position'**: (x,y,z) position of the sound source [m];
* **'Properties'**:
  * **'Active source'**: Activate/Desactivate the sound source;
  * **'Description'**: text for the description of the source;
  * **'Direction X'**: orientation of the sound source on the X-axis (for an 'Unidirectional' directivity only);
  * **'Direction Y'**: orientation of the sound source on the Y-axis (for an 'Unidirectional' directivity only);
  * **'Direction Z'**: orientation of the sound source on the Z-axis (for an 'Unidirectional' directivity only);
  * **'Directivity'**: selection of the source directivity;
    * **'XY plan'**: 2D directivity in the XY plane;
    * **'XZ plan'**: 2D directivity in the XZ plane;
    * **'YZ plan'**: 2D directivity in the YZ plane;
    * **'Unidirectional'**: emission in a given direction (given by the parameters **'Direction X'**, **'Direction Y'** and **'Direction Z'**;
    * **'Omnidirectional'**: omnidirectional emission;
  * **'Time delay'**: delay for the activation of the sound source [s]
* **'Sound power'**: set the sound power of the source by frequency band and/or with a global value. See the [Spectrum definition page](Spectrum-definition) for more details for setting the sound power.