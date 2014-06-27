# 'Project' window: overview<br\>
## Principle

The 'Project' window allows to organize the set of needed data on three tabs 'Scene', 'Calculation' and 'Results'. It follows a natural procedure, for a classical acoustical study, which consists in giving all information (geometry, material, sound sources, receivers…), then starting the calculation (using a specific code), and lastly representing the results.

### Users should then follow the same procedure:

1.     Define all information/data in the tab 'Scene'
2.     Choose and parametrize the calculation code in the tab 'Calculation'
3.     Explore, process and represent all results in the tab 'Results'

## Definitions

All data, in each tab, are organized in **trees**, each tree containing **folders **(eventually with subfolders), each folder with **element**. Each element is defined by several parameters that are showed in the 'Properties' window. These elements can be data, check boxes, character chains, scrolling lists, trees…

important Data defined in the 'Scene' tree depend on the numerical code that will be used in the tab 'Calculation' (i.e. depending on the calculation code, it is not necessary to defined all elements. See the user guide/manual of the code for more information).

info Using Python scripts, users can add folders and elements in trees. This can be useful for integrating new numerical codes or specific process. See the scripting guide of I-Simpa for more information.

## Common functionalities
### Collapse/Expand a tree<br\>

A tree/branch can be collapsed (or expanded) by a:

* click on the - (or the +) symbol in front of a folder in a tree;
* double-click on the folder.

### Copy/Paste function in a tree<br\>

The copy/paste function is valid in many folders and elements of trees. This can used to duplicate elements and folders in tree, or to copy elements and folders in a text editor (the format of elements is 'XML'). Used the right click of the pointer ('Copy' and 'Paste' actions) to copy/paste elements.

### Copy/Paste function in a spreadsheet

All data concerning an element are descried in a spreadsheet in the 'Properties' window. All cells of the spreadsheet (for a given element) can be copy/paste to another spreadsheet for an equivalent element. Copy/Paste is also functional to export data to spreadsheet software.

### Rename an element in a tree

Excepted for predefined folders and elements, all new folders and elements created by users can be renamed, either when creating the element/folder, either after creation using the 'Rename' action (right click of pointer on the element/folder to be renamed).

### Remove an element from a tree

Excepted for predefined folders and elements, all new folders and elements created by users can be removed, using the 'Delete' action (right click of pointer on the element/folder to be renamed).

### 'Properties' window
**Display the properties of an element**

In order to display the element properties in the 'Properties' windows, users can:

* double-click on the element in the trees;
* right click on the element and select 'Properties' in the corresponding menu.

**Create diagrams from properties data**

All 'value' data in a spreadsheet can represented using a diagram. This is particular interesting for representing acoustical results and data (acoustical parameters, spectrum…). Users can:

* used copy/paste functions to create a diagram in a spreadsheet software,
* used built-in functions for creating a diagram.

The creation of diagram inside I-Simpa follows the procedure:

1.     **Select data** to be represented in the diagram with the pointer:
2.     **Right click** on the data and **Select** 'New diagram';
3.     **Define some general information** for the diagram and valid **OK**;
4.     **Right click** on the diagram, **Select** 'Display parameters', and **Change** general parameters as well as the style of the diagram.

important Diagrams are not saved. Diagram is removed by closing the corresponding tab in a window, or closing the window, or closing the project.			

Using the numerous parameters of the 'Viewing style' windows allows to create diagram with many styles: important When changing style, select first the element of the diagram (data or axis) you want to modify, in the scrolling list 'Drawing element' in the second tab of the 'Viewing style' window.

Diagram options: by right clicking on the diagram, you can access to several options:

* 'Original zoom': using the pointer (left click) you can zoom on a part of the diagram. Using the option 'Original zoom', you restore the original view of the diagram;
* 'Export': diagram can be exported as an image to a file '.PNG', '.JPG' or '.BMP' ('Export to an image file', open a File Dialog box) or to the clipboard ('Export to clipboard')
* 'Show/Hide curves': select the data you want to show: 'Show all', 'Hide all' or select available data;
* 'Display parameters': change the style of the diagram (see above).

