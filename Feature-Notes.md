- Describes some of the implemented features and notes limitations
- Note, you may also want to refer to the [screen shots page](Screen-Shots) for reference.
### Region of Interest

##### Polygon selection
- Works in both zoom and main windows but only in main window when it's in 1 to 1 mode.
- Start with mouse left click and hold down outside of the locator rectangle on an image.
- Once mouse changes to a plus sign "+" keep holding the mouse button and drag the mouse to draw a polygon
- To end drawing release mouse button, new region should appear in the Region of Interest window (see below).

##### Single pixel selection
- Works only in zoom window.
- Begin selecting pixels with a right mouse click, cursor changes to pointing finger, that pixel is selected.
- Continue selecting pixels with subsequent right mouse clicks.
- Left mouse click to end pixel selection, new region should appear in the Region of Interest window (see below).
- Changing zoom level while selecting pixels will also end the pixel selection process but selected pixels will be captured and appear in the Region of Interest window (see below).

##### Region of Interest window
- Displays the list of all the regions you have created.
- Click on the region's color indicator and you get a popup menu for the region where you can:
	- Toggle it off and on.
	- Bring up it's Band Stats.
	- Close it, that is delete it permanently.  Removes associated display on the image and the band stats window if open.
	- Save it, write it out to a file.
- Click on the region's name to edit the name.  Note the name in title of band stats should update too.
- Closing the Region of Interest window will remove all the regions and close any band stats plots currently open.

### 9/6/2019 master branch updates
### Sub Cube
- A subset of a data file can be save to a new data file and an updated header file will be generated to match.
- This feature can be accessed via the File -> Save menu item.
- When activated a save dialog window will open.  If a band or file was selected in the band list window that file will appear in the save dialog in the "Original File" drop down.  If no bands or files were selected and multiple files are open all open files will be available in the "Original File" drop down and one of them will need to be selected to proceed.
- When an "Original File" has been selected either by the user or by default the rest of the dialog will be populated with the source file's dimensions and interleave type.
- The user can then select the desired dimensions for the new data cube.
	- Line and sample ranges need to be contiguous and the UI will enforce this.
	- Bands can be selected with a combination or ranges and/or individual bands.  For example to select bands 1 through 5, 13 and 15, and 18 through 20 enter "1-5,13,15,18-20" in the "Bands" edit field.
- Once the new sub cube dimensions are defined hit the "Save" button to write it to the file system.
- A default name based on the source file name and dimensions of the new cube will be generated but the user can name it as they like.
- After saving the dialog will remain open in case adjustments are needed.  Hit "Cancel" or the platform specific window close button to dismiss the dialog.

### Band List improvements
- Selection of bands or files in the "Band List" window have been improved a bit particularly when in "RGB mode".  The UI will enforce selection of the three bands all be from the same file.  
- If bands have been selected and then a file or band from another file is selected the previously selected bands will be un-selected.

### Closing files
- File open in the "Band List" window can now be closed.  With one or more bands from a file or the file itself selected use the File -> Close menu item to close the file.
- Closing a file will also close any open images, plots, or regions of interest associated with the file.
- At this time **no** warning is presented before closing the open items.