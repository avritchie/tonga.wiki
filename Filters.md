Tonga contains various filters for basic image processing tasks, such as thresholding, gamma and illumination correction, blurring, edge detection, and morphological operations. The purpose and parameters of each filter are described below.

## Basic

* Colourize
  * Convert the image to a colour by using the luminance. The hue of every pixel will be set to the hue of the selected colour.
* Reduce
  * Reduce the depth of the brightness to x levels.
* Invert
  * Invert the image values (make negative).
* Replace a colour with another
  * Pick a colour from the image and replace it with another colour. Pixels, which are exactly the colour selected as **Replace which colour** will be changed to **Replace with which colour**.
* Copy areas to another
  * Pick a colour from the image and merge it to another image. Pixels, which are exactly the colour selected as **The mask is masked with which colour** are copied from the layer selected as **Get mask from which layer**, and pasted onto the layer selected as **Merge mask into which layer**, changing their colour to the colour selected as **The merged mask should be which colour**.
* Extract a colour to a new layer
  * Extract a certain colour from an image and place it into a new layer (as grayscale). The more similar a pixel colour will be to the selected colour, the brighter it will appear in the new layer.
* Separate ARGB into channels
  * A typical image file has three or four colour channels: red, green, blue, and alpha (transparency). This filter can be used to separate these four channels from a single layer into four separate layers. **The source layer** should be an image with multiple colours. In the parameters you can select which channels of the four to separate (**Red**, **Green**, **Blue**, **Alpha**). Alpha is rarely used in microscopy and not selected by default. By default the channels are separated as they are, with their colours, but by selecting the **Output as brightness** option, they can be outputted as grayscale images.

### Correction

* Gamma correction
  * A general gamma correction for the image with a user-selected gamma (γ).
* Illumination correction
  * Correct uneven background lighting by approximating the average brightness locally and globally, and subtracting the difference between the local and global brightness from the brightness of each pixel. Works optimally in images with objects such as organoids or nuclei. Supports colour.

### Multiply

* Multiply pixel values
  * Multiply raw pixel values of the image with a user-selected factor. Every colour channel of the image (red, green, blue) will be multiplied and the image will become brighter.
* Multiply colour and brightness
  * Multiply colour and brightness of the image with a user-selected factor. The saturation and brightness of every pixel will be multiplied.

### Extremize

* Extreme colour
  * Make every pixel have maximum colour. I.e. the saturation of every pixel will become 100%.
* Extreme colour & brightness
  * Make every pixel completely bright and maximum colour. I.e. the brightness and saturation of every pixel will become 100%.
* Extreme brightness
  * Make every pixel completely bright. I.e. the brightness of every pixel will become 100%.

### Alpha

* Darkness to alpha
  * Transform the darkness into the alpha, treating black as transparent and white as opaque.
* Brightness to alpha
  * Transform the brightness into the alpha, treating white as transparent and black as opaque.
* Convert colour to alpha
  * Transform the selected colour into the alpha channel.
* Make opaque
  * Remove the alpha channel completely.

### Grayscale

* Brightness
  * Convert the image to grayscale based on the brightest colour of a pixel.
* Luminance
  * Convert the image to grayscale based on the relative luminance of all the colours.
* Lightness
  * Convert the image to grayscale based on the combination of colour brightnesses of a pixel.
* Saturation
  * Convert the image to grayscale based on the colour saturation.
* Hue
  * Convert the image to grayscale based on the hue of the colour of a pixel.

## Scaling

* Limit between a range by scaling darkness
  * Set a minimum darkness and maximum brightness limit. Dark values will be scaled smoothly, bright values will be discarded without scaling.
* Limit between a range by scaling brightness
  * Set a minimum darkness and maximum brightness limit. Bright values will be scaled smoothly, dark values will be discarded without scaling.
* Scale darkness to the highest peak
  * Calculate the highest peak and make that the new darkest value.
* Scale brightness to the highest peak
  * Calculate the highest peak and make that the new brightest value.
* Limit the darkest values
  * Make almost black areas black by removing % of the darkest values.
* Limit the highest values
  * Make brightest areas less bright by removing % of the brightest values.
* Scale brightness to range
  * Set a minimum darkness and maximum brightness limit, and scale the pixel values smoothly to this range. Values darker than **Minimum** will all become black. Values brighter than **Maximum will all become white.
* Scale brightness to maximum
  * Same as above, but detect the minimum and maximum automatically, so that no data is lost. The darkest pixel of the image will become black, and the brightest pixel will become white.
* Scale brightness to maximum with adaptation
  * Same as above, but ignore certain percentage of the darkest and brightest values to remove noise and bright dots.
* Scale brightness to maximum with pixel limit
  * Same as above, but use the absolute number of outlier pixels instead of percentage.
* Scale colors to maximum
  * Scale the colour values to maximize the saturation in the image.

## Blurring

* Gaussian blur (approximation)
  * Gaussian blurring approximated by multiple passes of box blur in a given radius. Supports colour, but unless colour is needed, it is recommended to select the **Process as grayscale** option, as it is significantly faster.
* Gaussian blur (precise)
  * Precise Gaussian blurring without approximation. This is very slow and should generally never be used.
* Box blur
  * Implementation of the box blur in a given radius. Supports colour, but unless colour is needed, it is recommended to select the **Process as grayscale** option, as it is significantly faster.
* Blur brightness
  * Mean value of the brightness on neighbouring pixels in a given radius. Hue is unaffected.

## Thresholding

* Global threshold
  * Global thresholding for the image brightness.
* Global relative threshold
  * Global thresholding for the relative luminance.
* Global lightness threshold
  * Global thresholding for the average of brightness and darkness.
* Global double threshold
  * Global thresholding for the image brightness, with three levels instead of two.
* Local threshold
  * Local thresholding for the image brightness with mean.
* Local Niblack threshold
  * Local thresholding for the image brightness with mean and standard deviation.

## Edge detection

* Maximum difference
  * Maximum difference in the neighbouring pixels in a given radius in either brightness, hue, or saturation. Can be globally thresholded immediately by selecting the **Binarize** option and a threshold.
* Standard deviation
  * Standard deviation of the brightness in the neighbouring pixels in a given radius.
* Difference of Gaussians
  * Two Gaussian blurs are substracted from each other to produce a detection for objects. Select the radiuses separately for both passes. The **Reversed** parameter defines, whether the values of the first pass are subtracted from the second pass, or vice versa.
* Difference of boxes
  * Two passes of box blur are substracted from each other to produce a detection for objects. Select the radiuses separately for both passes. The **Reversed** parameter defines, whether the values of the first pass are subtracted from the second pass, or vice versa.

## Binary

These filters are aimed for manipulating binarized images with only two colours (generally black and white, but any colours are supported as well).

* Segment
  * Perform a concave-point detection -based segmentation to separate objects from each other. The objects in any other colour than the **Background colour** are traced for concave points, and the detected points are connected with lines to separate them into smaller (typically circular or round) objects. The approximate diameter of the target objects to detect is defined in the **Average object diameter (pixels)**. **Perform twice** enables a secondary segmentation immediately after the first segmentation.

### Remove

* Solitary dots
  * Remove single pixels which are surrounded by background on all sides.
* Connected dots
  * Remove pixels which are surrounded by background pixels on both sides vertically or horizontally.
* Inner holes (all)
  * Remove holes inside the objects.
* Inner holes (by shape and size)
  * Remove holes inside the objects by defining a minimum size and minimum roundness.
* Inner holes (by intensity)
  * Remove inner holes if the hole area intensity on another image is above a limit.
* Inner holes on object edges
  * Remove small circular holes breaking the object edges, while not being completely inside the objects.
* Small objects (by area size)
  * Remove small objects by defining a minimum size.
* Small objects (by dimensions)
  * Remove small objects by defining minimum dimensions.
* Small objects (by size and dimensions)
  * Combination of the two options above.
* Small objects (by shape and size)
  * Remove small objects by defining a minimum size and minimum roundness.
* Dim objects (by intensity)
  * Remove objects if the object area intensity on another image is below a limit.
* Objects touching the edges
  * Remove objects if they are touching the image edges.

### Morphology

* Dilate
  * Extend the edges of the objects.
* Erode
  * Reduce the edges of the objects.
* Sharpen
  * Sharpen edges of the objects.
* Connect edges
  * Connect closeby pixels.
* Smoothen edges
  * Smoothen edges of the objects by removing sharp pixels.
* Smoothen corners
  * Smoothen edges of the objects by removing sharp corners.
* Smoothen iteratively
  * Perform several smoothing operations iteratively.

### Find

* Edges
  * Highlight the object edges (outer and inner) with colour.
* Distance to the edges
  * Create a distance map by calculating the distance to the closest edge for every pixel.
* Extended edges
  * Dilate the objects on a certain radius and render this dilated area.
* Inner areas
  * Only get the areas located completely inside other objects.
* Object overlap
  * Find the overlapping area between two objects within a certain radius from their edges.
* Separated objects
  * Identify objects which have been separated compared to an unseparated image.
* Common objects
  * Identify objects which are present on both of two images.

## Merge

* Render a stack
  * Merge the currently selected channels with the currently selected stack mode (**Stack mode** in the General-tab settings).
* Blend image with another
  * Render images on top of each other with a certain blend mode. These blend modes function exactly the same way as the stack modes above, except for the **Subtract** mode, which is not available as a stack mode.