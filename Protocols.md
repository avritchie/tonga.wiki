The inputs, parameters, and outputs for the current main protocols are described below.

## Nuclei / Count the number of nuclei

*How many nuclei are there? Are there differences in nuclear size? Are there more nuclei in these pictures? How round are the nuclei?*

Recognizes nuclei from fluorescent microscopy images, separating overlapping nuclei. Expects a dark background and nuclei stained with a nuclear dye such as DAPI or Hoechst as the input. Outputs the total number of nuclei in the image, and an estimation of their size and roundness, as well as a binary black-and-white mask where white areas represent the detected nuclei and their areas. The protocol is fully automated, and attempts to detect the size of the nuclei automatically, and remove debris and other particles which do not appear to be nuclear origin.

![](https://raw.githubusercontent.com/avritchie/tonga/master/src/resourcePackage/wizard/7_0.png)

### Parameters
* **The channel with DAPI/Hoechst** the layer of the currently selected image with the DAPI.
* **Ignore nuclei touching the edges** after recognizing the nuclei, removes any nuclei which are physically touching the edges of the image, and are only partially visible. Size and roundness can not be properly calculated for these nuclei as they are not fully in the image, so they can be excluded from the results by selecting this. If interested in the size or roundness of the nuclei, this setting should be selected (YES).
* **Detect and remove dividing/dead cells** attempt to detect nuclei, which appear to be dead or dividing, and remove them from the results. As they have different size and morphology, they might affect size and roundness measurements, and could be useful if interested in the size or roundness. The detection is based on deviant size, texture, and shape compared to the other nuclei in the image, and thus works optimally in images with a lot of nuclei, and when the interphase nuclei have mostly similar morphology. As this can vary a lot between different cell types, the option may give unexpected results with some images and cell types.
* **Report results as individual objects** you can get the results either for each image (NO), or for each nuclei (YES). In case for each image (NO), the number of nuclei in that image is calculated, together with information about the average nuclear size. This yields one result row for each processed image and is useful when simply interested in the number and average size of the nuclei. In case for each nuclei (YES), multiple rows of results are generated for each processed image, and one row represents one detected nucleus, with centroid, size, and roundness calculated for each nucleus individually.

### Output (for each image, when *Report results as individual objects* is NO)
* **Image** the name of the image this row was calculated from.
* **Objects** the total number of recognized nuclei in the image (with nuclei touching the edges of the image, or which appear dead or dividing, excluded if selected in the parameters).
* **Avg.Size** the average size of the nuclei in the image in pixels. 
* **Tot.Size** the total sum of the sizes of all the nuclei in the image (total area occupied by nuclei) in pixels.
* **Std.Size** the standard deviation of the nuclear size in the image in pixels.
* **Med.Size** the median nuclear size of the nuclei in the image in pixels.

### Output (for each nuclei, when *Report results as individual objects* is YES)
* **Image** the name of the image this nucleus was detected in.
* **Object** the unique id number of nucleus in that image. The nuclei are always detected and numbered starting from the top and towards the bottom of the image, and from the left side and towards the right side of the image. Hence, nucleus #1 is always the top-leftmost nuclei.
* **X** the X-coordinate pixel of the centroid of this nucleus in the image. If you place the mouse cursor on top of the image, you can see the XY-coordinates of the current mouse position in the bottom-right corner of the software window.
* **Y** the Y-coordinate pixel of the centroid of this nucleus in the image. If you place the mouse cursor on top of the image, you can see the XY-coordinates of the current mouse position in the bottom-right corner of the software window.
* **Area** the size of this nucleus in pixels.
* **Width** the difference between the leftmost pixel and the rightmost pixel of the mask for this nucleus.
* **Height** the difference between the topmost pixel and the bottommost pixel of the mask for this nucleus.
* **Rndnss %** an estimation of the roundness of the mask of this nucleus. This is estimated by calculating a value between 0% (not round) and 100% (perfect circle) with an equation (4 * π * size) / (perimeter ^ 2), where the perimeter of a nuclear mask is approximated as (width + height) / 2 * 3.125.

## Nuclei / Count the ratio of positive nuclei

*How many of these cells have this dye visible? Do the cells in the image set A have more positive cells for this dye than in the image set B?*

Recognizes nuclei from fluorescent microscopy images, separates overlapping nuclei, and estimates the area of each nucleus. Then calculates the stain intensities in this area for each nuclei and classifies every nucleus as either *positive* or *negative* based on the average stain intensity in the nucleus, and a user-set parameter. Expects an image with dark background and two channels, one in which the nuclei are stained with a nuclear dye such as DAPI or Hoechst as, and one in which the cells/nuclei are stained with some other fluorescent dye, which is visible in the area of the nucleus. Outputs the total number of nuclei, the number of positive cells, and the ratio of positive cells (%), as well as a black-and-white image mask with each detected nucleus visible as either grey (not positive) or white (positive), and possible areas used for background intensity estimation as dark grey. The protocol attempts to detect the size of the nuclei automatically, and remove debris and other particles which do not appear to be nuclear origin.

![](https://raw.githubusercontent.com/avritchie/tonga/master/src/resourcePackage/wizard/11_0.png)

### Parameters
* **The channel with DAPI/Hoechst** the layer of the currently selected image with the DAPI. Used to detect the nuclei and the nucleus areas.
* **The channel with the stain** the layer of the currently selected image with a staining with some fluorescent dye. The intensity is measured and used to classify the cells as positive or negative for this stain.
* **Intensity to consider positive (%)** a user-set parameter controlling the minimum intensity required to classify the nucleus positive. The scale is from 0% (every cell is considered positive) to 100% (every cell is considered negative). Low values mean that a very small amount of dye is already considered a sign of positivity. For stainings with clearly defined criteria (all cells with any level of the dye should be classified positive), a low value such as 5% is recommended. High values mean that a certain level of the dye is allowed, while still classifying the cell negative, and only the cells which are very highly stained are considered positive. As the correct value to use depends on the dye, the amount of background or bleed-through, the image exposure time, and the subjective criteria for a positive cell, it may require some testing to get it right.
* **Estimate and subtract the background** attempts to detect area(s) from the image with no cells or significant debris, and measures the average intensity of the second input channel in these areas. Then internally corrects the intensity threshold parameter above so that the nuclei with intensity equal to the background intensity are considered to have intensity of 0%. As different images may have different amounts of background noise, keeping this setting selected (YES) may help to make the comparisons more fair between images, and make it easier to find a good intensity percentage parameter to use. If the image is very crowded with nuclei, it might not be possible to estimate the background automatically as there might not be empty areas to detect.
* **Ignore nuclei touching the edges** after recognizing the nuclei, removes any nuclei which are physically touching the edges of the image, and are only partially visible. Depending on the dye and circumstances, it may be difficult and unreliable to measure the positivity for a nucleus which is only partially visible, as the intensity may vary inside a nucleus. In these cases it may be useful to remove nuclei like this from the analysis (YES) and analyze only fully visible nuclei.
* **Detect and remove dividing/dead cells** attempt to detect nuclei, which appear to be dead or dividing, and remove them from the analysis. As they have different size and morphology, the measurements may significantly differ compared to normal, alive interphase cells, and yield false positive results in some cases. The detection is based on deviant size, texture, and shape compared to the other nuclei in the image, and thus works optimally in images with a lot of nuclei, and when the interphase nuclei have mostly similar morphology. As this can vary a lot between different cell types, the option may give unexpected results with some images and cell types.

### Output
* **Image** the name of the image this row was calculated from.
* **Objects** the total number of recognized nuclei in the image, regardless of positivity (with nuclei touching the edges of the image, or which appear dead or dividing, excluded if selected in the parameters).
* **Positive** the number of nuclei classified as positive. 
* **Ratio %** the ratio of positive nuclei out of all detected nuclei. Calculated simply as (positive / all * 100).

## Nuclei / Measure staining intensity

*What is the intensity of this dye in these cells? Do the cells in the image set A have more protein expression than in the image set B?*

Recognizes nuclei from fluorescent microscopy images, separates overlapping nuclei, and estimates the area of each nucleus. Then measures the stain intensity in this area and calculates the intensity average and intensity sum for each nuclei. Expects an image with dark background and two channels, one in which the nuclei are stained with a nuclear dye such as DAPI or Hoechst as, and one in which the cells/nuclei are stained with some other fluorescent dye, which is visible in the area of the nucleus. Outputs the total number of nuclei, the average relative intensity and intensity sum for each nuclei, as well as an image mask with each detected nucleus visible as a shape with the colour ranging from white (no staining) to bright red (maximally strong staining), and possible areas used for background intensity estimation as dark grey.  The protocol attempts to detect the size of the nuclei automatically, and remove debris and other particles which do not appear to be nuclear origin.

![](https://raw.githubusercontent.com/avritchie/tonga/master/src/resourcePackage/wizard/11_1.png)

### Parameters
* **The channel with DAPI/Hoechst** the layer of the currently selected image with the DAPI. Used to detect the nuclei and the nucleus areas.
* **The channel with the stain** the layer of the currently selected image with a staining with some fluorescent dye. The intensity of this stain is measured and used to calculate the result values.
* **Estimate and subtract the background** attempts to detect area(s) from the image with no cells or significant debris, and measures the average intensity of the second input channel in these areas. Then subtracts this value from the measurements made in the individual nuclei. As different images may have different amounts of background noise, keeping this setting selected (YES) may help to make the measurements more accurately reflect the actual intensity values and differences in the cells, as well as make comparisons more fair between images. If the image is very crowded with nuclei, it might not be possible to estimate the background automatically as there might not be empty areas to detect.
* **Ignore nuclei touching the edges** after recognizing the nuclei, removes any nuclei which are physically touching the edges of the image, and are only partially visible. It is not possible to measure the intensity sum for nuclei which are only partially visible, because the total area is not known. As the intensity may also vary inside a nucleus, the average relative intensity measurements may be inaccurate as well. It may therefore be useful to remove nuclei like this from the analysis (YES) and analyze only fully visible nuclei.
* **Detect and remove dividing/dead cells** attempt to detect nuclei, which appear to be dead or dividing, and remove them from the analysis. As they have different size and morphology, especially the average relative intensity measurements are affected and will generally be higher than normally for these cells, distorting the results. The detection is based on deviant size, texture, and shape compared to the other nuclei in the image, and thus works optimally in images with a lot of nuclei, and when the interphase nuclei have mostly similar morphology. As this can vary a lot between different cell types, the option may give unexpected results with some images and cell types.
* **Results as average per image** you can get the results either for each nuclei (NO), or for each image (YES). In case for each nuclei (NO), a result table with every detected nuclei and their individual intensity measurements and centroids is generated, one nucleus per row. In case for each image (YES), the average and median intensity of all the detected nuclei in the image are calculated, and one row per image is generated. This may be useful when comparing the intensities between images of different biological conditions.

### Output (for each nuclei, when *Results as average per image* is NO and **Estimate and subtract the background** is YES)
* **Image** the name of the image this row was calculated from.
* **Object** the unique id number of nucleus in that image. The nuclei are always detected and numbered starting from the top and towards the bottom of the image, and from the left side and towards the right side of the image. Hence, nucleus #1 is always the top-leftmost nuclei.
* **X** the X-coordinate pixel of the centroid of this nucleus in the image. If you place the mouse cursor on top of the image, you can see the XY-coordinates of the current mouse position in the bottom-right corner of the software window.
* **Y** the Y-coordinate pixel of the centroid of this nucleus in the image. If you place the mouse cursor on top of the image, you can see the XY-coordinates of the current mouse position in the bottom-right corner of the software window.
* **Area** the size of this nucleus in pixels.
* **Stain %** the average relative intensity of this nucleus. Between 100% (completely saturated) and 0% (completely black). The intensity on the whole nucleus area is measured, and the average value is calculated. Therefore, the size of the nucleus does not directly affect this measurement. If two nuclei appear as equally bright, they will get the same value regardless of their size.
* **Stain % w/o background** the average relative intensity of this nucleus. Between 100% (completely saturated) and 0% (completely black). The intensity on the whole nucleus area is measured, the average value is calculated, and the average background measurement is subtracted. The size of the nucleus does not directly affect this measurement. If two nuclei appear as equally bright, they will get the same value regardless of their size.
* **Stain sum** the total relative intensity of this nucleus. Between *Area* (completely saturated) and 0 (completely black). The total relative intensity on the whole nucleus area is measured (i.e. the sum of the values of each pixel). Always depends on the size of the nucleus, thus reflecting the total intensity. If two nuclei appear as equally bright, but nucleus A is twice as big as nucleus B, nucleus A's value will be twice as high as nucleus B's.
* **Stain sum w/o background** the total relative intensity of this nucleus. Between *Area* (completely saturated) and 0 (completely black). The total relative intensity on the whole nucleus area is measured (i.e. the sum of the values of each pixel), subtracting the average relative background intensity (for each pixel). Always depends on the size of the nucleus, thus reflecting the total intensity. If two nuclei appear as equally bright, but nucleus A is twice as big as nucleus B, nucleus A's value will be twice as high as nucleus B's.

### Output (for each nuclei, when *Results as average per image* is NO and **Estimate and subtract the background** is NO)
* **Image** the name of the image this row was calculated from.
* **Object** the unique id number of nucleus in that image. The nuclei are always detected and numbered starting from the top and towards the bottom of the image, and from the left side and towards the right side of the image. Hence, nucleus #1 is always the top-leftmost nuclei.
* **X** the X-coordinate pixel of the centroid of this nucleus in the image. If you place the mouse cursor on top of the image, you can see the XY-coordinates of the current mouse position in the bottom-right corner of the software window.
* **Y** the Y-coordinate pixel of the centroid of this nucleus in the image. If you place the mouse cursor on top of the image, you can see the XY-coordinates of the current mouse position in the bottom-right corner of the software window.
* **Area** the size of this nucleus in pixels.
* **Stain %** the average relative intensity of this nucleus. Between 100% (completely saturated) and 0% (completely black). The intensity on the whole nucleus area is measured, and the average value is calculated. Therefore, the size of the nucleus does not directly affect this measurement. If two nuclei appear as equally bright, they will get the same value regardless of their size.
* **Stain sum** the total relative intensity of this nucleus. Between *Area* (completely saturated) and 0 (completely black). The total relative intensity on the whole nucleus area is measured (i.e. the sum of the values of each pixel). Always depends on the size of the nucleus, thus reflecting the total intensity. If two nuclei appear as equally bright, but nucleus A is twice as big as nucleus B, nucleus A's value will be twice as high as nucleus B's.

### Output (for each image, when *Results as average per image* is YES and **Estimate and subtract the background** is YES)
* **Image** the name of the image this row was calculated from.
* **Objects** the total number of recognized nuclei in the image (with nuclei touching the edges of the image, or which appear dead or dividing, excluded if selected in the parameters).
* **Background %** the average relative background intensity in the image. I.e. a completely dark background with no intensity at all would result in 0%, and a completely white background with highest possible intensity presentable in the image file would result in 100%. Used to calculate the background-subtracted values.
* **Avg.Stain % w/o background** the average relative intensity from all the nuclei in the image. Between 100% (completely saturated) and 0% (completely black). The intensity on the whole nucleus area for each nucleus in the image is measured, the average intensity value for each nuclei is calculated, and the average background measurement is subtracted. Then, from these individual measurements, the average value is calculated. The sizes of the nuclei does not affect this measurement.
* **Std.Stain %** the standard deviation between the nuclei of the intensity measurement above.
* **Med.Stain % w/o background** the median relative intensity from all the nuclei in the image. Between 100% (completely saturated) and 0% (completely black). Calculated otherwise identically to the *Avg.Stain % w/o background*, except after calculating the average relative intensity for each nuclei, the median nuclei from these individual measurements is chosen, instead of calculating an average.
* **Avg.Stain sum w/o background** the average relative intensity sum from all the nuclei in the image. The total relative intensity on the whole nucleus area for each nucleus in the image is measured, subtracting the average relative background intensity. Then, from these individual measurements, the average value is calculated. The size of the nuclei does affect this measurement.
* **Std.Stain sum** the standard deviation between the nuclei of the intensity measurement above.
* **Med.Stain sum w/o background** the median relative intensity sum from all the nuclei in the image. Calculated otherwise identically to the *Avg.Stain sum w/o background*, except after calculating the total relative intensity sum for each nuclei, the median nuclei from these individual measurements is chosen, instead of calculating an average.

### Output (for each image, when *Results as average per image* is YES and **Estimate and subtract the background** is NO)
* **Image** the name of the image this row was calculated from.
* **Objects** the total number of recognized nuclei in the image (with nuclei touching the edges of the image, or which appear dead or dividing, excluded if selected in the parameters).
* **Avg.Stain %** the average relative intensity from all the nuclei in the image. Between 100% (completely saturated) and 0% (completely black). The intensity on the whole nucleus area for each nucleus in the image is measured and the average intensity value for each nuclei is calculated. Then, from these individual measurements, the average value is calculated. The sizes of the nuclei does not affect this measurement.
* **Std.Stain %** the standard deviation between the nuclei of the intensity measurement above.
* **Med.Stain %** the median relative intensity from all the nuclei in the image. Between 100% (completely saturated) and 0% (completely black). Calculated otherwise identically to the *Avg.Stain % w/o background*, except after calculating the average relative intensity for each nuclei, the median nuclei from these individual measurements is chosen, instead of calculating an average.
* **Avg.Stain sum** the average relative intensity sum from all the nuclei in the image. The total relative intensity on the whole nucleus area for each nucleus in the image is measured. Then, from these individual measurements, the average value is calculated. The size of the nuclei does affect this measurement.
* **Std.Stain sum** the standard deviation between the nuclei of the intensity measurement above.
* **Med.Stain sum** the median relative intensity sum from all the nuclei in the image. Calculated otherwise identically to the *Avg.Stain sum w/o background*, except after calculating the total relative intensity sum for each nuclei, the median nuclei from these individual measurements is chosen, instead of calculating an average.

*Why are the values negative?*
* The number can be negative, in which case the measured intensity of the nucleus in lower than the average background staining.

*What does it mean that the intensity is relative?*
* The raw intensity measurement always depends on the bit depth of the image, and is generally not an informational number, unless the bit depth of the source image is also reported together with it. For example, for an object of 500 pixels in size, the raw sum measurement of 2'000'000 would result from an extremely bright object in a 12-bit image, but in a 16-bit image the same measurement would result from a very dim, almost invisible object. Therefore, the values are reported as *relative to the bit depth -dependent maximum* between 0 and 1, where 1 is always the brightest possible value for the image.

## Nuclei / Measure background staining

*How much background staining is there?*

Scans the image for areas with low intensity and low intensity gradient, in attempt to detects area(s) from the image with no cells or significant debris. Then measures the average intensity of the selected channel in these areas. Expects an image with dark background and (one or) two channels. One in which the nuclei are stained with some nuclear dye(s) (such as DAPI or Hoechst) and are clearly visible from the background, and one in which the cells/nuclei are stained with some other fluorescent dye, and for which the background will be measured. It is possible to use the same channel for both, though. Outputs the average relative background intensity, average raw background intensity, as well as the detected background area as a black-and-white image mask, with black marking the detected background, and white marking the area where all the nuclei or other objects are. If the image is very crowded with nuclei, it might not be possible to estimate the background as there might not be empty areas to detect. Also, if the image is very noisy, the background areas might not be detected correctly even with lower sensitivity settings.

### Parameters
* **Stack/DAPI etc. to use to estimate the area** the layer of the currently selected image with nuclear dye(s). Can be a channel with a single dye, such as DAPI or Hoechst, or it can be a stack image with multiple dyes. The only important thing is that in this channel, the nuclei and other objects to be considered as "non-background" are clearly visible, and the area to be considered as "background" is mostly free from objects and significant noise. Used to detect the background areas.
* **The stain to calculate the background for** the layer of the currently selected image with a staining with some dye. The intensity of this stain is measured in the background area recognized with the channel supplied in the first parameter, and used to calculate the result values.
* **Strictness** a custom parameter to set the level of noise and variation allowed, when detecting the background area from the non-background area. Essentially, lower values mean that more variation and noise in the background areas are allowed, and thus the areas considered as background in the image will typically be larger and more numerous. The downside is, that areas with some bleed from the actual staining and debris may be included as background, and the measurement may slightly elevated. Higher values mean that only the areas with a very little internal intensity variation and noise are allowed, and thus the areas considered as background in the image will typically be smaller, and only one or two might be detected. In this case there is less change of including debris and bleed-through, and the measurement is more likely to reflect the actual background staining alone. However, too strict setting might result in a very little sample area or failure to detect suitable areas, especially if the image does have a lot of noise and debris.

### Output
* **Image** the name of the image this row was calculated from.
* **Area px** the total size of the detected background area(s) in pixels. I.e. the size of the area marked as black in the output image mask.
* **Coverage %** the percentage of the detected background area(s) from the total image size. Calculated simply as (background area / total area * 100).
* **Background %** the average relative background intensity out of the maximum. I.e. a completely dark background with no intensity at all would result in 0%, and a completely white background with highest possible intensity presentable in the image file would result in 100%.
* **Background avg raw** the average raw intensity measurement. The raw intensity value of every pixel from the background area is measured and taken the average of.

## Nuclei / Estimate the average nucleus size

*What size are the nuclei in this image?*

Estimates the average size and diameter of the round objects in the image. Expects the input image to have dark background, and the objects to detect to have lighter background. No graphical output, only outputs the estimated diameter and size in pixels. Might not work optimally, if the roundness of the objects is low and they have very irregular shapes, or if the image is extremely full of objects.

### Parameters
* **The layer with the objects** the layer of the currently selected image with the objects to detect.

### Output
* **Image** the name of the image this row was calculated from.
* **Ø** the average diameter of the objects in the image in pixels.
* **Size** the average area size of the objects in the image in pixels.