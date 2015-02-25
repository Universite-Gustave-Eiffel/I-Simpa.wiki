# Calculation tab

This tab allows to choose and to define the acoustic calculation. This tab contains all calculation codes that are linked to I-Simpa. By default, two numerical codes are given:
* **'TCR'**: apply the Classical Theory of Reverberation for room acoustics. It applies Sabine and Eyring formulae. This code must be used only for closed spaces.
* **'SPPS'**: this code is based on a particle tracing method, in respect with the geometrical and energetical hypothesis. This code can be applied in most of situations in room acoustics, as well as in open field, including urban area.

> :warning: Read the corresponding documentation before using these codes.

# Calculation configuration
Depending of the numerical code that will be apply, several information must be given.

## Frequency band
This allows to define the frequency band that will be used for the calculation. This can be done:
* by hand, by checking/unchecking the frequency to be considered;
* automatically (**'Automatic selection'**), by using the contextual menu on the element **'Frequency band'** of the chossen code:
  * **'Unselect all'**: uncheck all frequency bands;
  * **'Select all'**: check all frequency bands;
  * **'Octave'**: check third ocave bands that are centred on the corresponding octave bands, considering:
     * **'All'**: all octave band on the whole frequency range;
     * **'Building/Road'**: all octave band between 125Hz and 4000Hz;
  * **'Thirs octave'**: check the third ocave bands, considering:
     * **'All'**: all thrid octave band on the whole frequency range;
     * **'Building/Road'**: all octave band between 100Hz and 5000Hz.

## Meshing

Some calculation codes may require a domain meshing (SPPS for example). I-Simpa used the [TetGen meshing code (A Quality Tetrahedral Mesh Generator and a 3D Delaunay Triangulator)](http://wias-berlin.de/software/tetgen/). See the documentation for more information/

Within I-Simpa, TetGen can be paramatrized:
* **'debugmode'**: Check/uncheck for activate the debug mode of TetGen;

> :warning: With the debug mode, the meshing is not realized.

* **'minratio'**: Defines the ratio between the radius of the sphere that would contain a mesh and the lenght of the mesh. This parameter could be useful in order to avoid long meshes;
* **'userdefineparams'**: defines new parameters by replacing default parameters;
* **'appendparams'**: Add parameters to the dafault parameters;
* **'preprocess'**: Check/uncheck for trying to repair the 3D scene if possible;
* **'maxvol'**: Maximun accepted value of a mesh volume (m3). The value can be modified only if the **'ismaxvol'** parameter is check;
* **'ismaxvol'**: Check/uncheck for using a given maximum value of the mesh volume **'maxvol'**;
* **'constraintrecepteurss'**: Maximun accepted value of the mesh surface (m2) for a surface receiver. The value can be modified only if the **'isareaconstraint'** parameter is checked;
* **'isareaconstraint'**: Check/uncheck for using a given value of the mesh surface **'constraintrecepteurss'**;