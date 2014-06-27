# Manipulating punctual receivers and sound sources
## Punctual receivers
###Create a grid of receivers

I-Simpa can creates automatically 2D grids of punctual receivers. Users have to specify:

* 'Step (line) [x,y,z]' and 'Step (row) [x,y,z]': define the space steps (vectors) according the line/row direction;
* 'Number of lines' and 'Number of rows': define the number of lines and rows (integer);
* 'Start position (x,y,z)': defines the starting position (x,y,z) of the grid.

### Rotate a group of receivers

I-Simpa can automatically rotate a group of punctual receivers. Users have to specify:

* 'Rotation angle (degree)': angle of rotation [degree];
* 'Rotation center': center of the rotation (position [x,y,z] in [m]);
* 'Rotation vector': axis of rotation [c,y,z] in [m].

Below, an example of rotation of a receivers grid in a plane XY, with 'Rotation angle (degree)'=45°, at center position 'Rotation center'=[1.,1.,0.], around axis 'Rotation vector'=[0.,0.,1.] :
Original position 	Position after rotation
	
### Translate a group of receivers

I-Simpa can automatically translate a group of punctual receivers. Users have to specify:

* 'Direction (m)': defines the direction (vector) of translation.

Below, an example of a translation of a receivers grid, in the direction [3.,0.,0.]:
Original position 	Position after translation
	
## Punctual sound sources
### Create a line of sound sources

I-Simpa can automatically create a line of sound sources. Users have to specify:
### Rotate a group of receivers

The same procedure as for the receivers is applied.
### Translate a group of receivers

The same procedure as for the receivers is applied.
