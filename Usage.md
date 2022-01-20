## User interface

The user interface consists of the left panel listing all the imported images ("Images") and their layers ("Layers"), a zoomable main image panel, a separate zoom image panel for viewing image details, and a right tabbed panel, containing filter and protocol parameters and execution, a result panel, settings, and a histogram panel. The bottom panel consists of a progress bar and a status bar, displaying status messages and brief explanations, when hovering the mouse over various UI components or menu options. Bottom right corner also shows the current xy-coordinates of the image (hovered by the mouse) and the zoom levels for the main panel and the zoom panel.

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/screen/General.png)

## Images

Tonga is currently aimed for 2D fluorescent images, with most scientific image formats an general image formats in 8 or 16 bits per channel supported. Each image in Tonga can have one or more channels (called "layers"). Multi-channel stack images are supported, and three-dimensional Z-stack images are automatically converted into average intensity Z-projections. We highly discourage the usage of lossy formats, such as JPG, in scientific imaging and image analysis.

### Importing

Images can be imported either from the menu (Tonga -> Import) or by simply dragging and dropping the files onto the user interface. There are various options.
* **As new images** imports every file as a new image with one layer each.
* **As an image with layers** imports one new image with each file considered a layer of that image.
* **Add layers to all images** imports new layers to existing images. The number of files imported must be divisible with the current number of images. The new files will be imported to all the images equally.
An example: you have 3 images with one layer each and import 6 new images. Each image will get 2 new layers.
* **Add layers to this/these image(s)** imports all the files to the currently selected image(s) as new layers, otherwise like described above. The layer number must be divisible with the current number of selected images.
An example: you have 4 images, have selected 2, and and will import 6 new images. Each selected image will get 3 new layers.
* **Stack image(s)** imports stack files which can contain multiple images and channels in one file. This includes many common microscopy file formats, such as LIF files.
* **A multichannel image set** imports new images with multiple layers. This is useful if you have a lot of images with several channels, and all the channels are stored in a separate file. You will be asked the number of channels in the dataset, and whether the file order is based on the channel (ch1_img1,ch1_img2,ch2_img1...) or on the image (img1_ch1,img2_ch1,img1_ch2...).

When dragging and dropping files, a different importing mode is used depending on where the image was dropped.
* Dropping images on the image list ("Images") uses the **As new images** mode.
* Dropping images on the main image panel uses the **As an image with layers** mode.
* Dropping images on the layer list ("Layers") when there are other images already imported, imports new layers. If the number of files dropped is divisible with the current number of images, the **Add layers to all images** mode is used. If not, the **Add layers to this/these image(s)** mode is used.
* Dropping images on the layer list ("Layers") when there are no images imported, uses the **A multichannel image set** mode.

### Viewing

The layers can be viewed separately or together as a "stack" image. In the stack mode, you can select the stack image rendering type from the "General" tab -> "Layer settings" -> "Stack mode". Clicking a layer during the stack mode excludes/includes it from the stack. In the separate (default) mode, pressing "G" on the keyboard will change the layer to partially transparent or opaque, indicated also by the background colour of the selected layer. Multiple layers can be selected by having the "Ctrl" or "Shift" button pressed while selecting. You can also render the currently selected layer/stack combination as a new layer by right clicking the layer list and selecting "Merge into one".

### Histograms

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/screen/Panel_5.png)

The histogram for the total brightness for the currently selected image is visible in the histogram panel. You can crop the display range using the sliders and selecting "Apply", and a new scaled copy of the current layer will be created. "Auto-adjust" automatically creates a scaled copy, with any unused ranges removed. Both of these can be applied to all currently opened images as well.  

Please note that for 8-bit images the whole range can be displayed at once, but for 16-bit images scaling may be necessary to make the image visible at all. However, scaling the values does not affect the underlying 16-bit image data, intensity measurements etc., and is only a visual change to the user.

### Hotkeys and tips

* Spin the mouse wheel to zoom in/out in the zoom panel
* Keeping the Ctrl button pressed while scrolling zooms the main panel instead
* Move the zoomed main panel by dragging the image with the mouse
* Click the main panel to freeze or unfreeze the position of the zoom panel
* When the Tab key is pressed, the layer viewed previously is displayed temporarily
* Press Shift+Tab to select the layer viewed previously
* Press G to switch the layer being half transparent (on/off)
* Press S to switch the stack image mode on/off for this image
* Press Shift+S to switch the stack mode on/off for all images
* Double click a layer to select the same layer in all images (where possible)
* Keep the Ctrl button pressed to select multiple layers at once
* Press Ctrl+A after clicking the image list or layer list selects every item on the list
* Press the Delete key to delete the currently selected image(s) or layer(s)
* Press Shift+Delete key to delete the currently selected layer(s) in all images
* Press F2 to rename the currently selected image(s) or layer(s)
* Press Ctrl+Z to undo the latest action (and Ctrl+Z again to redo it)

## Image processing

The main functionality is achieved through three main components: filters, protocols, and counters.  
* Filters include general image processing tools, such as edge detection and morphological operations. Filters accept and produce one input and output image.  
* Protocols are combinations of various subsequently executed filters, additional supplementary code, and a counter. They provide a method for processing a series of images for a specific task, such as positive nuclei detection and extract numerical data. They accept and can produce one or more input and output images.  
* Counters are special functions for outputting only numerical data from the images into a results table.

The filter, protocols, and counters can be accessed and selected through the menu bar. Hovering the mouse over a menu item displays a brief description on the filter or protocol in question. The wizard feature ("Wizard" on the menu bar) can also be used to select a protocol and set up protocol parameters by answering "yes or no" type of questions with example images and further explanations.

After selecting a filter/protocol/counter, it will show up at the tabbed panel, where parameters can be selected, and the action executed for the currently selected image only, or for all the images currently imported. After the processing is done, the output images (if any) will be appended to the channel list of the image processed. Numeric results from protocols or counters will be transferred into the result table found in the "Results" tab.

### Protocol settings

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/screen/Panel_1.png)

Each protocol may have one or more parameters to control the behavior of the protocol. Each protocol also requires one or more input layers to be selected. In case multiple images will be processed, make sure that all the images have the selected layers in the same order (if you select the second layer in the settings as the input layer, the second one will be used for all images regardless of the layer name). It does not matter which layer(s) you have currently selected in the layer list on the left panel.

### Filter settings

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/screen/Panel_2.png)

The top section of the panel includes a shortcut to the available filters, by clicking the "..." button. The contents of this menu are identical to the "Filters" menu at the menu bar. The combo control lists the previously used filters and saves their parameters for quick re-access.

The filter settings work with the same principle as protocol settings, except the input layer selection. Since each filter can only accept one layer as the input, the currently selected layer(s) in the layer list on the left panel will be used as the input. If multiple layers are selected, the filter will be separately executed on all of them. If the filter is executed on all images, make sure that all the images have the selected layers in the same order (if the second layer in the list is selected, the second one will be used for all images).

### Results

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/screen/Panel_4.png)

Any results produced by the protocols or counters will appear in the result table, where they can be sorted and edited. Clicking the button in the upper right corner opens the result table in a new big window. You can export the result table as a TSV file (tab-separated values), or import them directly into Microsoft Excel, if installed. TSV files can be opened with common spreadsheet software, including Microsoft Excel.

### Working with a large number of files

If hundreds or thousands of files need to be processed, importing them can be slow, use a lot of memory, and be completely unnecessary, if the images do not need to be viewed anymore and processing parameters do not need to be tested either. For cases like this, where you simply want to execute a same filter/protocol for a large number of images, Tonga has a "work on disk" mode (also called "batch" mode). When it is enabled, the images are never imported to the software, until the processing has been started. Therefore, you can not see the images in the user interface, but importing even thousands of images is extremely fast.

The protocol and parameters are selected the same way as in the normal mode. After pressing the "Run for all" button, all the imported files will be processed normally, and the output images will be saved as PNG files to the directory of the original file. The results will appear normally in the result table after the processing is finished. The "work on disk" mode can be enabled from the "work on disk" checkbox in the "General" tab. Please note that it can only be enabled if the image list is currently empty.

### Hotkeys and tips

* You can click the number of a slider control to change its value
* Press Ctrl+F to run the filter for the current image ("Run for single")
* Press Esc during filter or protocol execution to stop the execution
* You can sort the rows by clicking the column you want to sort by
* You can also edit the values by double-clicking them
* Right click the result panel to find an option to clear the current result table

## General settings

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/screen/Panel_3.png)

* **Alpha background** renders a background color for images which have transparency.
* **Stack mode** selects the method for rendering stack images in the stack mode.
  * *Sum* simply adds the values from the layers together
  * *Difference* subtracts the layer values from each other so that the difference between the layers is displayed
  * *Multiply* multiplies all the layer values with each other, so that white is considered 1, black 0, grey 0.5 etc.
  * *Maximum* always selects the highest value of all the layers for every pixel
  * *Minimum* always selects the lowest value of all the layers for every pixel
* **Multithreading** uses multiple CPU cores and threads to execute protocols for multiple images. May provide a large speed boost. Has no effect if only one image is processed.
* **Hardware rendering** uses GPU acceleration for rendering images in the user interface. Typically stack images etc. work faster this way. On some computers the GPU acceleration does not work and graphical glitches may be introduced. In these cases switching this off may help.
* **Work on disk** enables the "batch" mode, where the images are never imported to the software, until the processing has been started, saving time and memory. This is especially beneficial for executing a large number of images at once. See the "Working with a large number of files" section from above for details.
* **Append results** normally, the result table is cleared from old results every time a new protocol with new results is executed. If this is selected, the new results will be appended to the existing result table, if the columns match.
* **Autoscaling** when 16-bit images (especially microscopy image files with multiple images) are imported, the image may appear black because the whole 16-bit range is displayed. Often, the images need to be scaled for proper viewing. 
  * *None* does no scaling automatically.
  * *Image sets* when importing a file with multiple images, adjusts the scaling so that the differences between the images will stay comparable.
  * *Every image* scales every image separately for optimal viewing. Thus, differences between the images may not be comparable.
* **Aggressive** sometimes the images may have bright dots etc. affecting the scaling, and most of the data may still not be properly visible. This option ignores such minor areas.
* **File output** this is the output directory for any files exported from Tonga. It is set automatically when images are imported, if it is empty, but it can be changed anytime.
* **Create subfolders automatically** when Tonga sets the output directory automatically, the same directory as where the original images are is used by default. With this option, a new folder called "output" will be created in the directory and all the output files will be saved in this folder by default.

## Issues

### Image importing

* A protocol wants the stainings to be separate layers, but I don't have the channels as separate files. Instead, I have just one image where different channels are different colours. How to analyze files like this?
  * You have to first do a channel separation for the image to extract the channels. Typically a single image files (PNG, JPG, TIFF etc.) have three or four channels: red, green, blue, and alpha (transparency) which can be separated losslessly. Use the separation filter which is found at Filters -> Basic -> Separate ARGB channels to do this. See the "Filters"-section for more details.

* I imported a file with multiple images. In Fiji I can see all of them, but in Tonga some of them appear black. How to make them visible?
  * The images probably have more shades of brightness than the screen can display at once (more than 8 bits), and some images in the set are darker than others. Tonga keeps the images in a set comparable to each other by default, while Fiji scales every image separately by default. Therefore, they need to be scaled to make them visible. Go to the "Histogram"-tab and select "Auto-adjust" to scale the currently selected image. In the settings, select "Every image" in the "Autoscaling" settings to scale every image in a set separately in the future automatically.

* I imported a TIFF file and it was allegedly imported successfully, but the colours are incorrect or corrupted. What to do?
  * The file probably uses unsupported colour indexing or other unsupported format, as the TIFF file format can contain very various types of image data. Try importing the image using the stack importer (Tonga -> Import images -> Stack image(s)) which has support for additional formats, instead of the default importer.

### Report bugs and send feedback

If you encounter bugs or other issues, or have other feedback or suggestions, you can send us feedback together with the log files directly through the Tonga menu bar (Tonga -> Feedback). Especially in cases when you have encountered an error message in Tonga, including the log file helps us understand what went wrong.