# Cell Edge Detection in Fluorescent Images
Task: Detecting edges of cells in fluorescent images. Currently, two approaches are being investigated. 
 1. Otsu's Algorithm and Edge Detection Algorithms
 2. Using a Standard Deviation Filter ([MATLAB code](https://github.com/AniketRavan/IISER_Project/blob/Images/Cell_Edges.m))

All codes have been written in MATLAB (R2015b)

## Otsu's Algorithm and Edge Detection Algorithms
![Edges using Otsu's Algorithm](https://github.com/AniketRavan/IISER_Project/blob/Images/Otsu.jpg?raw=true)
The *im2bw* function is used, where the argument for threshold is generated using [Otsu's Algorithm](http://in.mathworks.com/help/images/ref/graythresh.html) using *graythresh* function.
The edges lack accuracy and exclude some portion along the circumference of the cell. Similar attempts were also made using *Sobel*'s edge-detection algorithm. In this case the algorithms either catch noise from the background or fail to detect a continuous edge. In the former situation, the *bwareaopen* suffices to get rid of unwanted blobs of sizes smaller than the cell. However, to obtain a continuous edge, it becomes necessary to dilate the image which adds an error that is difficult to quantify. Also, at times, the edge merges with the noisy blobs, deforming the contour of the cell as shown below:
![Edges using Sobel](https://github.com/AniketRavan/IISER_Project/blob/Images/Sobel.jpg?raw=true)

Attempts were made to smooth the edges using morphological operations like *imopen*, *bwconvhull*, etc. but they only resulted in an inaccurate contours. 

## Using a Standard Deviation Filter 

A standard deviation filter was run through the image to enhance intensity of regions in the image having a significant variation of neighbourhood intensity. This image with an 'enhanced contrast' was then used to obtain a black and white image using Otsu's algorithm as described previously.
![Edge using Standard deviation filter](https://github.com/AniketRavan/IISER_Project/blob/Images/Standard_Deviation.jpg?raw=true)


Once the cell is detected, its area, perimeter and circularity can be found using the *regionprops* function. 


# Background Characterisation
[MATLAB code](https://github.com/AniketRavan/IISER_Project/blob/master/Background.m)

*The code is written for TIF stacks. For every stack, the user is prompted to crop a square shaped region in the image that represents the background. The user is expected to select click points in the order xmin, xmax, ymin, ymax (each representing the minimum and maximum co-ordinates on the square - vertices of the square).* **fname** *represents the name of the tif file and* **i** *is an index labelling the file in case of multiple files.*

Image intensity was scaled from 0 to 1.
Mean pixel intensity in ROIs of dimensions 150 x 150 (pixels) were analysed over time.
<img src="https://github.com/AniketRavan/IISER_Project/blob/Images/ROI.jpg?raw=true">

The deviation of each of these mean intensities from their mean has been plotted below for four different positions on the sample:

<img src="https://github.com/AniketRavan/IISER_Project/blob/Images/40x-dic-egfp-pc12-ngfxy01c2.tif.jpg?raw=true" width="430" height="310"> <img src="https://github.com/AniketRavan/IISER_Project/blob/Images/40x-dic-egfp-pc12-ngfxy02c2.tif.jpg?raw=true" width="430" height="310"> 

<img src="https://github.com/AniketRavan/IISER_Project/blob/Images/40x-dic-egfp-pc12-ngfxy06c2.tif.jpg?raw=true" width="450" height="320"> <img src="https://github.com/AniketRavan/IISER_Project/blob/Images/40x-dic-egfp-pc12-ngfxy07c2.tif.jpg?raw=true" width="430" height="310"> 


The plots show that intensities do not change significantly between frames

# Fractal Analysis of Images:
[MATLAB code (1)](https://github.com/AniketRavan/IISER_Project/blob/master/koch.m), [MATLAB code (2)](https://github.com/AniketRavan/IISER_Project/blob/master/koch_Implementation.m)

The branched nature of the neurites resembles fractal nature, which calls upon the inspection of fractal dimension of the contour of the cells. The MATLAB [code](http://in.mathworks.com/matlabcentral/fileexchange/15918-hausdorff-dimension-by-the-box-counting-method) for measuring Hausdorrf dimension was tested on objects with known fractal dimension.
The Koch snowflake (and its variations) was generated using MATLAB.

### Generating Koch Snowflake ###
The following image depicts an iteration of the algorithm:
![](https://github.com/AniketRavan/IISER_Project/blob/Images/Koch_Algorithm.png)
The algorithm is implemented in complex space for a higher efficiency.
The [Koch Snowflake](http://mathworld.wolfram.com/KochSnowflake.html) is built by starting with an equilateral triangle, removing the inner third of each side, building another equilateral triangle (without it's base) at the location where the side was removed. This process is repeated indefinitely. 
In the figure above AB is a side of one of the equilateral triangles in the ith iterations. Point O is such that AO = (1/3) x AB, s = (1/3) x AB.
The algorithm finds point P such that points P, O and O' form an equilateral triangle. 

![equation](http://www.sciweavers.org/upload/Tex2Img_1467015649/render.png), 

where the arguments of sine and cosine are written in degrees.

*MATLAB Code (1) is a function that iterates the algorithm described above. MATLAB Code (2) runs this function over a given initial configuration. An initial configuration of an equilateral triangle generates a Koch Snowflake. The code works for initial configurations that represent either open or close geometrical objects. The variable* **init** *is used to initiate the configuration. It is a vector with each entry (a complex number) representing the vertex of the initial configuration, written in cyclic order as seen in a complex plane. The object is closed if the last entry is the same as the first entry.*

![](https://github.com/AniketRavan/IISER_Project/blob/Images/HausTriBW.jpg)

### Box Counting Method for measuring Hausdorff Dimension of objects with known fractal numbers: ###
Measures of the Hausdorff dimension on the Koch Snowflake and on circles/squares elicited unexpected results. Not only was their Hausdorff dimension significantly different from that expected (1.26 for the snowflake; 2 for a filled object and 1 for its boundary in case of circles and squares), but it also depended on the area occupied by the object in the image.

The following figure shows trends in the dimension of Koch Snowflake with iterations. The dimension converges to a value near 1.3 on account of the discreteness of the image. Nevertheless, the value does not match the theoretical value of 1.26

![Trends Snowflake](https://github.com/AniketRavan/IISER_Project/blob/Images/Trends_Dimension_Snowflake.jpg)

These trends are generated using the following MATLAB code:
[code](https://github.com/AniketRavan/IISER_Project/blob/master/Trends_HD_Dimensions.m)
In order to use this code, the user is expected to load a [MATLAB data file](https://github.com/AniketRavan/IISER_Project/blob/master/Trends_HD_Dimensions.mat) which contains results obtained after running the code to generate the Koch snowflake in the form of a MATLAB cell of length 9 (**iter**). The nth entry in **iter** carries the position of vertices of the Koch Snowflake in the nth iteration.
 
![](https://github.com/AniketRavan/IISER_Project/blob/Images/HaussfdorffSquareCircleScale.png)
Following this observation, images were generated keeping the proportion of these objects constant and varying the overall size of the image, hoping that they would have the same measure of Hausdorff dimension calculated using the code. The results were still inconsistent (illustrated in the figures below), rendering the function unusable for our dataset.
![](https://github.com/AniketRavan/IISER_Project/blob/Images/HDVaryingSizes.PNG)
![](https://github.com/AniketRavan/IISER_Project/blob/Images/HDVaryingSizes1.PNG)

(The three figures above the bar graphs correspond to the first, fifth and seventh bars).

# Cellular Potts Model
In order to model the event of neurite outgrowth, the Cellular Potts model is currently being explored. 
The energy of the cell is modelled based on its mechanical properties. At present, the Hamiltonian of the cell is assumed to be quadratic in its area and in its perimeter. In order to initiate neurite outgrowth, a dependence on the local radius of curvature would necessary to be established, where a smaller radius of curvature would decrease the total energy (initiating outgrowth) until the increase in energy due to its increasing area and circumference takes over.

### Testing the MATLAB Code: ###
The MATLAB code to implement the Potts model can be found here: [Cellular Potts Model](https://github.com/AniketRavan/IISER_Project/blob/master/Potts_fine.m).

*The function Potts_fine runs the Metropolis Algorithm as dictated by the Potts model based on the pre-defined Hamiltonian. The Hamiltonian is initiated at every iteration by the variables H and H1 (Hamiltonian before and after the update respectively). The arguments of the function are* **Temperature** *(reflecting the extent of stochastic nature of the simulations),* **k1** *(depending the directly on the surface tension),* **k2** *(the young's modulus of the boundary of the object) and iterations (number of iterations). The arguments may have to be modified/added with modifications in the Hamiltonian.*

*The function generates a video with the frames capturing every 20th iteration of the run. Similarly, plots of the Hamiltonian, Circumference and Area are also generated. The video and the figures are saved with the title Temperature_k1_k2.*
Here's a sample test of the code for different parameters: [Sample_test](https://github.com/AniketRavan/IISER_Project/blob/master/Potts_Iterations.m)

The code is tested on the following event:

A thread is looped in the shape of a square and placed over a thin soap film. The part of the film inside the loop is now removed (by pricking a small hole on the inside of the loop). It is known that the thread would change its shape to a circle since the part of the soap film outside the loop seeks to have the minimum area possible (in other words, the area inside the loop is maximised). 

A Hamiltonian is constructed accordingly. In order to model the boundary as an in-extensible thread, its Young's modulus is assigned a high value. 

![Hamiltonian](http://www.sciweavers.org/upload/Tex2Img_1467197352/render.png)

Here, Aeq and Leq are the equilibrium area and length of the circumference. In order to avoid errors due to the discrete nature of images, a circle having the same perimeter as the square is generated and its area is assigned to *Aeq*, while its perimeter is assigned to *Leq* using the *regionprops* function in MATLAB.

The program was run for 4 hours with **Temperature** = 500, **k1** = 50, **k2** = 1000. The following figures are snapshots from the corresponding video generated:

![0](https://github.com/AniketRavan/IISER_Project/blob/Images/Potts.PNG)
![1](https://github.com/AniketRavan/IISER_Project/blob/Images/Potts1.PNG)
![2](https://github.com/AniketRavan/IISER_Project/blob/Images/Potts2.PNG)
![3](https://github.com/AniketRavan/IISER_Project/blob/Images/Potts3.PNG)