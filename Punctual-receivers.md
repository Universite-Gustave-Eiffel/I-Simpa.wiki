## Punctual receivers

### Contextual menu

A right click on a receiver folder (such as **'Punctual receivers'** or subfolders with a different name) will open the contextual menu:

* **'New receiver'**: create one receiver in a folder;
* **'New group'**: creates a new folder for punctual receivers. tip Use this option, if you want to organize the receivers, to associate receivers with workplaces…
* **'Build a receiver grid'**: creates a grid of receiver ([see here for the manipulation of receivers](https://github.com/Ifsttar/I-Simpa/wiki/Manipulating-punctual-receivers-and-sound-sources)). After creation, each receiver can be individually modified;
* **'Rotation of receivers'**: rotates a set of receivers ([see here for the manipulation of receivers](https://github.com/Ifsttar/I-Simpa/wiki/Manipulating-punctual-receivers-and-sound-sources));
* **'Translation of receivers'**: rotates a set of receivers ([see here for the manipulation of receivers](https://github.com/Ifsttar/I-Simpa/wiki/Manipulating-punctual-receivers-and-sound-sources));
* **'Orient the group to...'**: orients all the receivers to a specific position (it opens a Dialog box; user have to define the position (x,y,z) to point);
* **'Copy/Paste'**: Copy or pase a (group of) receiver(s).
> :warning: When a receiver or a group of receivers is copy/paste, the name of the receivers is unchanged (by default), but each receiver is unique. In practice, it is recommended to rename one of the (group of) receivers.

### Description

A punctual (or point) receiver is defined by the following elements:

* **'Background noise'**: for the calculation of acoustical parameters (such as in room acoustics), the knowledge of the background noise can be necessary. In I-Simpa, the background noise is defined as a noise spectrum. [See the definition of spectrum within I-Simpa](Spectrum-definition);
* **'Direction'**: defines the orientation of the receivers. The receiver can point either to a specific (x,y,z) position, either to a sound source. In this last case, from the corresponding contextual menu, users can choose the source where to point. tip This is useful for the calculation of several acoustical parameters. In this case, a receiver is linked to the source: if the source is moved, the orientation is modified. todo This element is linked to the **'Direction X'** (**'Direction Y'** and **'Direction Z'**) values of the element **'Properties'**.
* **'Display'**: choose the 'Color' of the receivers as well as the possibility to display the name of the receivers on the 3D view ('Show name');
* **'Position'**: position (x,y,z) [m] of the receiver;
* **'Properties'**:
    * **'Description'**: a short description of the receiver;
    * **'Direction X'**, **'Direction Y'**, **'Direction Z'**: define the direction of observation. 
> :high_brightness: These properties are linked to the 'Direction' element;
    * **'Directivity'**: defines the directivity of the receivers.

In addition, receivers and group of receivers can be manipulated (rotation, translation) ([see here for the manipulation of receivers](Manipulate-receivers)).