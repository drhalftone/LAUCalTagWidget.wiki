So you just downloaded, compiled, and launched the LAUCalTagWidget Qt project.  The first thing you will notice is that the widget accesses your webcam as the source for RGB video, and that this video is converted to luminance (L* = 0.2126 * r + 0.7152 * g + 0.0722 * b) and adaptively quantized to binary (0.0 and 1.0). Adaptive quantization is performed by iteratively applying a Gaussian smoother to generate a continuous tone threshold image.  The original input image is then compared to this threshold surface pixel-by-pixel, with luminance values greater than the threshold pixel set to 1.0 and lesser pixels set to 0.0. The resulting binary image is then smoothed again using a median filter, which chooses the binary value with greater numbers. 

![](https://github.com/drhalftone/LAUCalTagWidget/blob/master/Images/LAUCalTagWidget00.tiff)

You can control this adaptive quantization process using the controls in the top group box, labeled "Binarize Parameters."  The first parameter, number of iterations, determines how many times a Gaussian smoother is applied to the image with larger numbers resulting in greater smoothing.  The Gaussian Smoother Radius is the size of the Gaussian smoother applied in each iteration with larger numbers also resulting in greater smoothing.  The offset parameter adds a fixed constant to the threshold surface prior to quantizing the input image.  And the Median Filter Radius sets the size of the median filter used to post-process the quantized image.  A value of zero is equivalent to turning the median filter off.

Now notice in the figure below that I'm holding my iPhone, which is displaying a copy of the caltag.pdf target included in this repository. At this position the caltag squares are too small to be detected.  What counts as too small is determined by the parameter, "Minimum Region Area," inside the "Caltag Parameters," group box.  This parameters sets the minimum square of a checkerboard square in pixels (height * width).  The parameter, "Maximum Region Area," sets the maximum checkerboard square size, also in pixels.

![](https://github.com/drhalftone/LAUCalTagWidget/blob/master/Images/LAUCalTagWidget01.tiff)

The minimum box count parameter determines what minimum number of detected squares are necessary for us to derive a coordinate transformation from camera pixel row and column coordinate to caltag cartesian XY coordinates.  XY coordinates are in terms of checkerboard squares.  So the boundaries between checkerboards correspond to integer X or Y coordinates.

![](https://github.com/drhalftone/LAUCalTagWidget/blob/master/Images/LAUCalTagWidget02.tiff)

