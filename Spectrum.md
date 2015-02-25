## Spectrum

### Principle

* Spectrum are defined within the **'Project database\Spectrum'** folder of the **'Project' tree**, in the **'Reference'** subfolder or in the **'User'** subfolder.
* **'Reference'** spectrum can not be modified. This folder contains reference built-in material.
* User can create material in the **'User'** folder.

Spectrum are can be used either for the definition of the source emission ([see the description of a sound source](Sound-sources)), or for the definition of the background noise at a receiver ([see the description of a receiver](Punctual-receivers)). See also the instruction for [using spectrum](Spectrum-definition)

### Properties

User has to define the spectrum value for each frequency band, either in **'dB'** or in **'dB(A)'**.

> :information_source: Values in in **'dB'** and in **'dB(A)'** are linked together. Changing one value, for example in dB (respectively in dB(A)), will change the dB(A) value (respectively the dB value).

> :information_source: Changing the **'Global'** value will affect the value for each frequency band: all values are shifted in order to respect the global value.