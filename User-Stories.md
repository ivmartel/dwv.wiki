The dwv is a DICOM Web Viewer. Here is an intent at listing User Stories or Requirements Specification.

# 1. I/O
Definitions:
* DICOM data: a single or multiple DICOM files.
* Image data: a single or multiple image files in JPG or PNG format.
* Local: the data is present on the machine running the application. It is accessed via its file path.
* Remote: the data is available on an allowed private network (the user has permission) or on a server that publishes the data so that same origin policy does not apply. It is accessed via a file URL, either a query (`root?key=value`) or direct link (`root/file.png`).

**1.00 Local DICOM**: The user can load local DICOM data.

**1.10 Local Image**: The user can load local image data.

**1.20 Remote DICOM**: The user can load remote DICOM data.

**1.30 Remote Image**: The user can load remote image data.

# 2. Display 
**2.00 Image**: the image is displayed in a window. 

**2.10 Overlay information**: the user can view the current window and level, the zoom level, the X and Y coordinates and the pixel intensity overlayed on the image.

**2.20 Histogram**: the user can view the histogram of the image data.

**2.30 DICOM information**: the user can choose to view a table of the full DICOM information except the pixel data.

# 3. Tools
**3.00 Window/Level**: the user can change the window/level of the displayed data. The default interaction is using the mouse drag: up/down changes the window, left/right changes the level. The window/level values must be displayed to the user. Specific data pre-sets must be made available. 

**3.10 Zoom/Pan**: the user can zoom/pan the displayed data. The default interaction is using the mouse drag for panning and the mouse wheel for zooming. The zoom value must be displayed to the user. The user must be able to reset the zoom/pan value to their original values.

**3.20 Undo/Redo**: the user can undo/redo all effects of tools using CRTL-Z and CRTL-Y.

**3.30 Drawing**: the user can draw shapes on the displayed data. Possible shapes are: rectangle, circle, free hand region of interest and line. The user must be able to change the colour of the drawing.

**3.40 Livewire**: the user can draw a region of interest while guided with a [livewire segmentation technique](http://en.wikipedia.org/wiki/Livewire_Segmentation_Technique).

**3.50 Image filtering**: the user can filter the input image using thresholding, contrast enhancement and contour extraction filters.

# 4. Under the hood
**4.00 Web Application**: The application is a web application, a browser without any extensions must be sufficient to run the application. Supported browsers are listed in the [Platform-support](https://github.com/ivmartel/dwv/wiki/Platform-support) wiki page.

**4.10 Third parties**: The third parties used by the application are: [jquery](/ivmartel/dwv/blob/master/ext/jquery/readme.md) (core, ui, mobile and qunit), [flot](/ivmartel/dwv/blob/master/ext/flot/readme.md) and [openjpeg](/ivmartel/dwv/blob/master/ext/openjpeg/readme.md). See the [ext](https://github.com/ivmartel/dwv/tree/master/ext) folder in the repository.