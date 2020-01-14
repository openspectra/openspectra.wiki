- Describes some of the implemented features and notes limitations arranged from oldest to newest down the page.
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

### OpenSpectra version 1.0 release notes, 1/13/2020

* Dependencies for the project have been updated in requirements.txt.  You'll need to run 

      pip install -r requirements.txt

  again from the top level project directory.
* Menu system updates
  * Most user interactions can now be performed via the menu system which includes keyboard short cuts for all actions.
  * Menus are context sensitive based on the currently selected window in the application.  So if menu action doesn't apply in the current context it will be disabled or have no effect.  Some menu actions also have different functionality depending on the selected window.  For example Save will open the "Save Sub Cube" dialog if the Band List window is selected or the save image dialog if an image is selected.
  * Zoom controls have been removed from the zoom image window and should now be acessed via the menu system or keyboard shortcuts under the Window menu when a zoom image window is the active window.
  * Zoom factor can now also be adjusted via a slider control that can be opened under the Window menu.
  * Spectral and histogram plots are now only open on demand via their menu items under the Plot menu when an image window is the currently selected window.

* Smoothing for zoomed images was disabled so individual pixels could be more easily identified when the image is zoomed in.
* Added the ability to save an image as a .jpg, .png, or .xmp using the Save menu item when an image window is the current window.
* Added support for opening image files using a worker thread to prevent the UI from locking up when opening large images.  Other operations would benefit from similar support and will be addressed in future releases.  In case this feature fails to function correctly it can disabled via the app's configuration file found at,

	`OpenSpectra/openspectra/config/openspectra.properties`

by setting 

	ThreadingEnabled=False

* Region of interest cooridinates calculation has been fixed.  Previously the calculation was adjusting for rotation in the wrong direction.
* Error handling has been improved to try to prevent common errors from crashing the application entirely.  These error should now be caught and displayed to the user via a simple dialog box that contains an error message and a stack trace in the details section.
* Logging has been reduced to the level of INFO and is now much less verbose.  Logging levels can be adjusted via the configuration file at,

	`OpenSpectra/openspectra/config/logging.conf`

* User will now be warned if they try to open a data file with the same name as one that is already opened.
* Various bug fixes, see the Issues section.
* Old or obsolete code and comments have been removed to reduce clutter.