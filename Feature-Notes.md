- Describes some of the implemented features and notes limitations
- Note, you may also want to refer to the [screen shots page](screenShots/Screen-Shots) for reference.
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