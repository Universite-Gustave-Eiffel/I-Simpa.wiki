# Principle

##  Image format

- Images must be saved in `png`, `ico` format (format
    Microsoft Windows) or `gif`
- The icons are located in the `Bitmaps` directory of the
    installation of `I-Simpa`
- The first word of the file recalls the category of the icon (*cf.*
    description below)
- The size of the icons is currently 16×16 pixels; however, the
    images can be of different sizes, with any one of them being
    aspect ratio. The Windows standards
    are however: 16×16, 32×32, 48×48, 256×256
- The same category of icons must have with the same ratio
    height/width
- It is not necessary to save the images in
    lower resolutions as the system automatically resizes the image
    icons as needed
- Each time a new icon is created, just replace the corresponding file in the icon installation directory, then restart the interface, to visualize the final result.

##  Objective

These icons should help the user to identify the function without
necessarily have recourse to the long description. To the extent that the
possible, it is necessary to try to remain homogeneous between the icons of the same
type of object. For example, the icon representing a point receiver
(*cf.* description in the table below) can be recalled in the
folder grouping together several point receptors.

## Icon categories

There are 3 categories of icons :

1. Tree icons (Control TreeView;). There are two trees structure: `Project` and `Option`
2. Icons of the `Popup` menus (accessible in right-clicking on an object in the first categories)
3. Icons associated with the `Toolbars`

## Description of the objects of type `TreeView`

These trees are used to define the properties and attributes of a large number of objects:

- 3D scene (`Scene` tab) distributed in 2 folders `Data` and `Project`
- Calculation codes (`Calculation` tab)
- Results (`Results` tab)
- 3D rendering (accessible by going to the `Tools/Options` menu).

# Description

## `Tree` icons

The `Folder` icons have two states, so two distinct images (open *open* and closed *close*). To differentiate between the two states, add _open_ or _close_ at the end of the file name corresponding to the associated icon. However, it is not always useful to have two different icons to represent an open or closed folder (on the other hand, two different files are always needed).

### `tree_fittings`
* Type: `folder`
* Function: Folder group with all fittings defined by the user
* Comment: See `tree_fitting`
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_fitting_close.png
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_fitting_open.png

### `tree_fitting`
* Type: `folder`
* Function: Fitting defined by the user
* Comment: An fitting is a volume made up of multiple obstacles. In practice this allows for example to define a set of obstacles such as a set of
chairs in a room, a set of box in an industrial room
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_fittings_close.png
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_fittings_open.png

### `tree_punctual_receivers`
* Type: `folder`
* Function: Group of punctual receivers (user)
* Comment: see `tree_punctual_receivers`
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_punctual_receivers_close.png
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_punctual_receivers_open.png

### `tree_punctual_receiver`
* Type: `folder`
* Function: Punctual receiver (user)
* Comment: A Punctual (or point) Receiver defines an observation point of the domain, for which different acoustic parameters are calculated.
A group of * Comment: A Punctual (or point) Receiver defines an observation point of the domain, for which different acoustic parameters are calculated.
Receivers can contain other groups of Point Receivers. In practice this corresponds in some ways to a measuring microphone, and can therefore be represented by a microphone.
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_punctual_receiver_close.png
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_punctual_receiver_open.png

### `tree_surface_receivers`
* Type: `folder`
* Function: Group of surface receivers (user)
* Comment: see `tree_surface_receiver`
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_surface_receivers_close.png
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_surface_receivers_open.png

### `tree_surface_receiver`
* Type: `folder`
* Function: Surface receiver (user)
* Comment: A Surface Receiver is used to define a surface for which a noise map will be generated. The representation in the form of an icon can integrate a color gradient (_i.e._ representing a noise map).
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_surface_receiver_close.png
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_surface_receiver_open.png

### `tree_sound_sources`
* Type: `folder`
* Function: Group of sound sources (user)
* Comment: see `tree_sound_source`
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_sound_sources_close.png
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_sound_sources_open.png

### `tree_sound_source`
* Type: `folder`
* Function: Sound source (user)
* Comment: A Sound Source can be represented by an object that radiates (_i.e._ emitting a wave, a vibration...).
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_sound_source_close.png
* Filename: https://github.com/Ifsttar/I-Simpa/blob/master/currentRelease/Bitmaps/tree_sound_source_open.png


## Icons of the `Popup` menus

The `Popup` menu icons can be accessed by right-clicking on items or folders in the tree structure.

## Icons associated with the `Toolbars`