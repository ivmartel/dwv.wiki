The dwv is a DICOM Web Viewer. Here is an intent at listing User Stories or Requirements Specification.

# I/O
Definitions:
* _DICOM data_: a single or multiple DICOM files.
* _Image data_: a single or multiple image files in JPG or PNG format.
* _Local_: the data is present on the machine running the application. It is accessed via its file path.
* _Remote_: the data is available on an allowed private network (the user has permission) or on a server that publishes the data so that same origin policy does not apply. 

**DWV-URS-IO-001 Local DICOM**: The user can load local DICOM data.

**DWV-URS-IO-002 Local Image**: The user can load local image data.

**DWV-URS-IO-003 Remote DICOM**: The user can load remote DICOM data.

**DWV-URS-IO-004 Remote Image**: The user can load remote image data.

**DWV-URS-IO-005 Multiple data**: The user can load multiple data via a key/value pair mechanism on the url. The scheme is:

`[dwv root]?input=urlencode( [dicom root]?key0=value00&key0=value01&key1=value10 )`

The `[dicom root]` part can either be a query (`root?key=value`) or a direct link (`root/file.png`). If a key is repeated (`key0` in the example above), the url will be split and resolve to the following list:

 * `[dicom root]?key0=value00&key1=value10`
 * `[dicom root]?key0=value01&key1=value10`

An optional replace mode (`dwvReplaceMode`) allows to replace the repeated key, the value `void` removing it.

# Display 
**DWV-URS-UI-001 Display**: the user can view the image data in an optimised way according to the browser window properties. 

**DWV-URS-UI-002 Interaction**: the user can control the application with a computer mouse or with touch enabled devices. 

**DWV-URS-UI-003 Overlay information**: the user can view the current window and level, the zoom level, the X and Y coordinates and the pixel intensity overlayed on the image.

**DWV-URS-UI-004 Histogram**: the user can view the histogram of the image data.

**DWV-URS-UI-005 DICOM information**: the user can choose to view a table of the full DICOM information except the pixel data.

# Tools
**DWV-URS-UI-006 Window/Level**: the user can change the window/level of the displayed data.  The window/level values must be displayed to the user. The default interaction are:
 * `left click drag up/down` or `one touch drag up/down` changes the window,
 * `left click drag left/right` or `one touch drag up/down` changes the level,
 * `double left click` or `double touch` centre's the window/level on the clicked intensity,
 * `left click` or `touch` shows the position and intensity.

**DWV-URS-UI-007 Window/Level presets**: specific window/level data pre-sets must be made available. They are modality specific. For examples see: [radiantviewer](http://www.radiantviewer.com/dicom-viewer-manual/change_brightness_contrast.htm) or this [thread](http://forum.dicom-cd.de/viewtopic.php?p=9998&sid=28bfed23e680aae327c66d5ab7d28396).

**DWV-URS-UI-008 Slice scroll**: the user can scroll the different slices of a multi-slice data using `left click drag` or `one touch drag`. 

**DWV-URS-UI-009 Zoom/Pan**: the user can zoom/pan the displayed data. The zoom value must be displayed to the user. The user must be able to reset the zoom/pan value to their original values. The default interaction are:
 * `left click drag` or `one touch drag` for panning,
 * `mouse scroll` or `pinch` for zooming.

**DWV-URS-UI-010 Drawing**: the user can draw shapes on the displayed data. Possible shapes are: rectangle, circle, free hand region of interest and line. The user must be able to change the colour of the drawing.

**DWV-URS-UI-011 Livewire**: the user can draw a region of interest while guided with a [livewire segmentation technique](http://en.wikipedia.org/wiki/Livewire_Segmentation_Technique).

**DWV-URS-UI-012 Image filtering**: the user can filter the input image using thresholding, contrast enhancement and contour extraction filters.

**DWV-URS-UI-013 Undo/Redo**: the user can undo/redo all effects of tools using `CRTL-Z` and `CRTL-Y` or special buttons on touch enabled devices.

# Under the hood
**DWV-URS-FUNC-001 Web Application**: the application is a web application, a browser without any extensions must be sufficient to run the application. Supported browsers are listed in the [Platform-support](https://github.com/ivmartel/dwv/wiki/Platform-support) wiki page.

**DWV-URS-FUNC-002 Third parties**: the third parties used by the application are: [jquery](/ivmartel/dwv/blob/master/ext/jquery/readme.md) (core, ui, mobile and qunit), [flot](/ivmartel/dwv/blob/master/ext/flot/readme.md) and [openjpeg](/ivmartel/dwv/blob/master/ext/openjpeg/readme.md). See the [ext](https://github.com/ivmartel/dwv/tree/master/ext) folder in the repository.

## Reference
 * [numbering](http://scietec.blogspot.com.es/2011/11/automatic-requirements-numbering.html), [numbering traps](http://www.smartmatix.com/Resources/RQMTipsTraps/NumberingTraps.aspx)
