***Note: This document is a work in progress and may be incomplete, inaccurate or hard to read in some areas***

MainWindow.cs is main window of the program, the bulk of the code is stored here. Because of this, the code is also very messy. So most of the main functions are laid out here.

*Note: See if it's possible to split the code across multiple files in future versions*

## Tabs
The editor is divided into 2 tabs, being sheets and animations. Each sheet and animation is stored in their own lists.

## Property editors
Each control on the editor for each property (textbox, checkbox, etc) is automatically generated based on the class layout for the type of item that is being edited. This is to avoid having each property individually hard-coded into the UI. Despite this, some properties still require special because of the data structure. 

Since the property name labels come from the class objects rather than the Json, PascalCase is used instead of camelCase.

*Note: I should consider having the editor change the text camelCase at some point to be more accurate to the game's code, but thats going to be very clunky and rather unnecessary*

### Updating functions
Each tab has it's own functions for updating, loading and displaying values

For example, the sheet tab has these functions:

* UpdateSheetControlValues() - Updates the values displayed in the input controls (textboxes, checkboxes, etc), called when the current sheet is changed, a sheet is added or deleted, or a new animation file is loaded
* UpdateSheetValues() - Updates the values in the objects based on what is in the input controls, called when any of the input values (excluding comboboxes) is modified.
* UpdateSheetList() - Updates the list of sheets in the combobox

### Comboboxes
Comboboxes are used for lists of objects (sheets and animations) and items with set values (such as dirs or shapeType) use comboboxes. Excluding this list combobox (the one that appears at the very top of the editor, which uses UpdateSheetList()) has their own function for updating values, which is called when the user confirms their selection.

### Strings and integers
Strings and ints use textboxes for editing, however items with set values (such as dirs or shapeType) use comboboxes.

### Booleans
Booleans use checkboxes for editing.

### Arrays
Since the arrays tend to get very big, their editor consists an edit button that leads to a separate "page". 

When this button is pressed, the controls are cleared and a new set of controls for the arrays is generated. 

Each array has a size property at the top, with the data values being below it. Some array sizes are defined based on other properties (such as dirs) and cannot be changed manually.

## Displaying and playing animations
Sheets and animations are displayed as a background on a custom panel (MetroPanelCustom), which is configured to render images in nearest neighbour interpolation.