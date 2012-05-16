The dwv is a DICOM Web Viewer. Here are its Software Requirements Specification (SRS).

# 1. I/O
**1.00** DICOM data is: a DICOM file or a DICOM folder or a DICOMDIR.

**1.10** The application must be able to load local DICOM data.

**1.20** The application must be able to load remote DICOM data.

# 2. Tools
**2.00 Window/Level**: it must be possible to change the window/level of the displayed data. The default interaction is using the mouse drag: up/down changes the window, left/right changes the level. The window/level values must be displayed to the user. Specific data pre-sets must be made available. 

**2.10 Zoom/Pan**: it must be possible to zoom/pan the displayed data. The default interaction is using the mouse drag for panning and the mouse wheel for zooming. The zoom value must be displayed to the user. The user must be able to reset the zoom/pan value to their original values.

**2.20 Undo/Redo**: it must be possible to undo/redo all effects of tools using CRTL-Z and CRTL-Y.

**2.30 Drawing**: it must be possible to draw shapes on the displayed data. Possible shapes are: rectangle, circle, free hand region of interest and line. The user must be able to change the colour of the drawing.

**2.40 Image filtering**: it must be possible to filter the input image using thresholding, contrast enhancement and contour extraction filters.

# 3. Technical
**3.00**: The application is a web application, a standard browser (Mozilla Firefox, Google Chrome) without any extensions must be sufficient to run the application. 