Welcome to the bigcat wiki!

![](https://github.com/saalfeldlab/bigcat/wiki/IMG_20150707_120314692.jpg)
![](https://github.com/saalfeldlab/bigcat/wiki/IMG_20150707_163715497.jpg)

## Composition Modes
![Fig. 1: Additive Composition](https://github.com/saalfeldlab/bigcat/wiki/alpha-accumulate1.png)

*Fig. 1*: Additive Composition.  Label overlay intensity can be dimmed two ways: (1) make the label colors darker, (2) change their alpha value.  Each pixel has an independent alpha value which enables highlighting individual labels by simple changing their corresponding alpha value in the label-index to ARGB color lookup table.  Note that this mode leads to 'bleached' intensities of the underlying EM data if the label intensity is stronger.

![Fig. 2: YCbCr Composition](https://github.com/saalfeldlab/bigcat/wiki/ycbcr-accumulate1.png)

*Fig. 2*: YCbCr Composition.  Label overlay intensity can be dimmed two ways: (1) make the label colors darker, (2) change their alpha value.  Each pixel has an independent alpha value which enables highlighting individual labels by simple changing their corresponding alpha value in the label-index to ARGB color lookup table.  Note that this mode better preserves the intensities of the underlying EM data despite the label colors being better saturated.


