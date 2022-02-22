See step-by-step tutorials for protocol usage below.

## Count the number of nuclei

*How many nuclei are there? Are there differences in nuclear size? Are there more nuclei in these pictures? How round are the nuclei?*

A step-by-step tutorial for counting the number of nuclei in the image. The tutorial will use the image below as an example. Download the image below by right-clicking with a mouse and selecting "Save image...".

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/Cells_counting.png)

### 1. Import the image

We have one image of nuclei. Drag and drop the image from the file browser to the Tonga main window. (You can also import the image from the menu bar, by selecting Tonga -> Import images -> As new images and then finding the image from the pop-up window.)

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/T_S_01.png)

### 2. Select the protocol

After the image has been imported, it appears in the Images-list. As you only imported one layer, the image will only have one layer visible in the Layers-list, which is by default called "Original". Select the protocol for cell counting from the menu bar, by selecting Protocols -> For nuclei -> Count the number of nuclei.

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/T_S_02.png)

### 3. Set up the protocol

After the protocol has been selected, its parameters will appear in the protocol panel. For this protocol, the only input needed is the layer where the nuclei stained with a nuclear stain (DAPI etc.) are. This is the "Original" layer, which is selected by default. The parameters for excluding nuclei which are touching the image edges, and removing dead/dividing cells can be switched on/off at will. In this case, we want details of every nucleus in the image, so we will select the "Report results as individual objects". After that, we will execute the protocol by pressing the "Run for single" button.

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/T_S_03.png)

### 4. Results

The protocol is now executed for the selected image, and the result image with nucleus masks and the result table with numerical data are displayed once the processing is ready. The masks will appear in the Layers-list as a new layer, called "Nuclei". The location, size, and roundness information for each nucleus in the image are visible in the table, which can be saved or transferred to Excel from the buttons below the table.

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/T_S_04.png)

## Count the ratio of positive nuclei

*How many of these cells have this dye visible? Do the cells in the image set A have more positive cells for this dye than in the image set B?*

A step-by-step tutorial for counting the ratio of positive nuclei in the image. The tutorial will use the images below as an example. Download the images below by right-clicking with a mouse and selecting "Save image...".

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/Cells_positive1.png)
![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/Cells_positive2.png)

### 1. Import the images

In this case we have an image with two layers, which are stored in separate png-files. Import the images to the same layer from the menu bar, by selecting Tonga -> Import images -> As an image with layers. Find the folder where the files are located, and select multiple files at once by holding down the Ctrl-key (Windows) or Command-key (Mac). (You can also just drag and drop both images at once to the Tonga main window.)

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/T_P_01.png)

### 2. Select the protocol

After the image has been imported, it appears in the Images-list. As we imported two separate files, the image will have two layers, called "Original" and "Layer". Select the protocol for cell positivity from the menu bar, by selecting Protocols -> For nuclei -> Count the ratio of positive nuclei.

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/T_P_02.png)

### 3. Set up the protocol

After the protocol has been selected, its parameters will appear in the protocol panel. For this protocol, we need two input layers, once with a dye staining all the nuclei (DAPI etc., the blue image) and one with the stain we want to assess the positivity with (the white image). They should be correctly selected by default, if the image was imported successfully. The parameter "Intensity to consider positive (%)" needs to be manually adjusted. In this case even a little amount of visible staining should be considered positive, so a low value of "5" is selected. The parameters for subtracting the background, excluding nuclei which are touching the image edges, and removing dead/dividing cells can be switched on/off at will. We want all the nuclei, so the "Ignore nuclei touching the edges" is switched off. After that, we will execute the protocol by pressing the "Run for single" button.

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/T_P_03.png)

### 4. Results

The protocol is now executed for the selected image, and the result image with nucleus masks and the result table with numerical data are displayed once the processing is ready. The mask has positive nuclei in white colour, and negative in grey. The mask will appear in the Layers-list as a new layer, called "Positive Nuclei". The total number of nuclei, the number of positive nuclei, and the ratio are visible in the table for each image (in this case only row as there was only once image). The table can be saved or transferred to Excel from the buttons below the table.

![](https://raw.githubusercontent.com/avritchie/tonga/master/images/tutorial/T_P_04.png)