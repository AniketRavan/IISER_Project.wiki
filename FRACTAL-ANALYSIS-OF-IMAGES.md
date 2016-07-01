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

Results of eight iterations of the algorithm are shown below (increasing from left to right):

![](https://github.com/AniketRavan/IISER_Project/blob/Images/HausTriBW.jpg)

### Box Counting Method for measuring Hausdorff Dimension: ###
Measurement of Hausdorff dimension of imaging data did not elicit interesting results. In the absence of an accurate code to detect edges of cells in the DIC data, cell-boundaries were drawn manually at an interval of one hour to obtain black and white images. The MATLAB [code](https://github.com/AniketRavan/IISER_Project/blob/master/hausDim.m) for measuring Hausdorff dimension (found [online](http://in.mathworks.com/matlabcentral/fileexchange/15918-hausdorff-dimension-by-the-box-counting-method)) was used on these binary images.

Two of the frames captured from the [video](http://neurite.embl.de/html/microtubule-associated_protein2.html) are depicted below:

![1](https://github.com/AniketRavan/IISER_Project/blob/Images/Neurites2.PNG) ![1](https://github.com/AniketRavan/IISER_Project/blob/Images/Neurites3.PNG) 

The figure below shows the output of this measurement:

![Hausdorff Cells](https://github.com/AniketRavan/IISER_Project/blob/Images/Hausdorf_Cells.jpg)

Measures of the Hausdorff dimension on the Koch Snowflake and on circles/squares gave unexpected results. Not only was their Hausdorff dimension significantly different from that expected (1.26 for the snowflake; 2 for a filled object and 1 for its boundary in case of circles and squares), but it also depended on the area occupied by the object in the image.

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


