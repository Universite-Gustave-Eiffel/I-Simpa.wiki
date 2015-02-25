## Material

### Principle

* Material are defined within the **'Project database\Material'** folder of the **'Project' tree**, in the **'Reference'** subfolder or in the **'User'** subfolder.
* **'Reference'** material can not be modified. This folder contains reference built-in material.
* User can create material in the **'User'** folder.

### Contextual menu

The contextual menu of a group of materials allows the following actions:
* **'New Material'**': creates a new material in the corresponding group;
* **'Create group'**: creates a new group in the corresponding group;
* **'Import from a file'**: allows to import materials from a file. Several formats are supported:
  * CATT-Acoustic Format: file used by the CATT-Acoustic software: text file with extension `.txt` (see CATT-Acoustic website at http://www.catt.se/editor);
  * Odeon Format: file  used by the software Odeon: text file with extension `.li8` (see Odeon website at http://www.odeon.dk/editor);

  > :warning: The CATT-Acoustic and Odeon data files are defined octave bands, while I-Simpa uses third octave bands. During the importation, values per octave band are attributed to the corresponding third octaves. Furthermore, since I-Simpa takes into accound  upper and lower frequency bands than the last software, data are extrapolated from the closest frquency band data.

  > :information_source: During importation, all fields are not imported from the data files.

### Properties

* **'Display'**: opens a dialog box to assign a color to the material, for the representation of the material in the scene (see [Menu view](Menu-View))
* **'Description'** of the material:
 * **'Description'**: string to describe the material;
 * **'Mass density (kg/m3)'**: density of the material (real);
 * **'Reference'**: reference associated with the material (text);
 * **'Resistivity (kN.mm-4)'**: resistivity of the material (real value);
 * **'Side of material effect'**: list for choosing how the material properties are considered in relation to the direction of propagation relative to the normal to the material:
   * **'Bilateral'**: the material has the same properties on both sides of the surface to which it is associated;
   * **'Unilateral'**: the material is transparent in one direction. The acoustic properties of the material are considered only in a propagation direction opposite to the normal to the face. See the guide of the numerical code to know how this property is used.
* **'Spectrum'**: defines the acoustic properties of the material for each frequency band:
  * **'Absorption'**: absorption coefficient of the material (real between 0 and 1);
  * **'Scattering'**: scaterring coefficient of the material (real between 0 and 1);
  * **'Transmission'**: check/uncheck for taking acoustic transmission into account;
  * **'Loss'**: transmission loss of the material (dB);
  * **'Diffusion law'**: reflection law for the diffuse part of the reflection;
    * **'Lambert'**: Diffuse Lambert reflection law (cosinus of the incident angle);
    * **'Specular'**: Specular reflection law;
    * **'Uniform'**: Uniform reflection law;
    * **'W2'**: W2 reflection law (cosinus^2 of the incident angle);
    * **'W3'**: W3 reflection law (cosinus^3 of the incident angle);
    * **'W4'**: W2 reflection law (cosinus^4 of the incident angle).

    > :information_source: For a scattering coefficient set to 0 (no diffuse reflection), the **'Diffusion law'** is set to **'Specular'**, and can not be modified;

    > :information_source: For a scattering coefficient set to 1 (full diffuse reflection), the **'Diffusion law'** is set to **'Specular'** by default, but can be changed.

> :warning: Absorption and transmission loss are linked together. Since transmission is a part of the absorption, the transmission loss can not larger than the absorption coefficient. For example, for a given absorption coefficient of 0.2, the transmission loss must be smaller than 20 dB (*i.e.* 0.2=10^(20/10)). If the transmission loss value is larger than the possible absorption, the absorption coefficient is automatically adjusted. If the absorption coefficient is changed, the transmission loss can be automatically adjusted if necessary.