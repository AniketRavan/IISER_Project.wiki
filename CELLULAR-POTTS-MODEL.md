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