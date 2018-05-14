So you just downloaded, compiled, and launched the LAUCalTagWidget Qt project.  The first thing you will notice is that the widget accesses your webcam as the source for RGB video, and that this video is converted to luminance (L* = 0.2126 * r + 0.7152 * g + 0.0722 * b) and adaptively quantized to binary (0.0 and 1.0). Adaptive quantization is performed by iteratively applying a Gaussian smoother to generate a continuous tone threshold image.  The original input image is then compared to this threshold surface pixel-by-pixel, with luminance values greater than the threshold pixel set to 1.0 and lesser pixels set to 0.0. The resulting binary image is then smoothed again using a median filter, which chooses the binary value with greater numbers. 

![](https://github.com/drhalftone/LAUCalTagWidget/blob/master/Images/LAUCalTagWidget00.tiff)

You can control this adaptive quantization process using the controls in the top group box, labeled "Binarize Parameters."  The first parameter, number of iterations, determines how many times a Gaussian smoother is applied to the image with larger numbers resulting in greater smoothing.  The Gaussian Smoother Radius is the size of the Gaussian smoother applied in each iteration with larger numbers also resulting in greater smoothing.  The offset parameter adds a fixed constant to the threshold surface prior to quantizing the input image.  And the Median Filter Radius sets the size of the median filter used to post-process the quantized image.  A value of zero is equivalent to turning the median filter off.

![](https://github.com/drhalftone/LAUCalTagWidget/blob/master/Images/LAUCalTagWidget01.tiff)


![](https://github.com/drhalftone/LAUCalTagWidget/blob/master/Images/LAUCalTagWidget02.tiff)


