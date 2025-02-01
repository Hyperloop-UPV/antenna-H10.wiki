that# CST tutorial for creating a rectangular micrstrip antenna

## 1. Creating the Project
To start designing the antenna, first we have to create a new project. We do this using the option to create a new project from template that we see when opening CST for the first time. There, we select the "Microwaves & RF/Optical" option and then "Antennas".

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/Creating_project.png">
</p>

As our antenna is a patch antenna we then select "Planar (Patch, Slot, etc.)", then "Frequency Domain". The default units are correct, so we don't change them. 

Then, we have to select our frequency range and which measurements to monitor. Our antenna is centered around 5.775 GHz (band 155), so we set our range between 5.675 and 5.875 GHz

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/settings.png">
</p>

Now we are welcomed into CST by an empty grid, which means that our project has been succesfully created and we are ready to design the antenna.

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/grid0.png">
</p>

## 2. Preparing the parameters for the design
Before actually start modeling the antenna, it is highly recommended to set up the parameters that we are going to use throughout the design, such as the measurements of the different parts of the antenna, the relative permitivity of the substrate, the freuency centre or the speed of light.
Here we can also use mathematical expressions to create parameters that always have a fixed relation to others such as: "wavelength_centre = c0/frequency_centre"

We can access this list by accesing the "Parameter List" menu in the lower part of the screen. 
In our case, the final parameter list looks like this:

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/parameter_list.png">
</p>

This allows us not only to simplify the design by using this parameters but also to easily change them when optimizing the antenna.

## 3. Creating the materials needed
This antenna only uses two materials: metal for the ground plane and the top layer and the substrate for the middle layer. 
For the metal we use PEC, which is already in CST. However, we will need to create a custom material for the substrate.

We can do this in the "Modeling" window with the "New/Edit" button $\to$ "New Material"

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/material.png">
</p>

Here we can edit the different characteristics of the material, but we will focus on the epsilon, where we can put "relative_permittivity", which we defined in the parameter list

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/material2.png">
</p>

## 4.Modeling the antenna
Our antenna is mainly formed of rectangles, so we will use the "Brick" function from the "Modeling" window.

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/brick.png">
</p>

CST makes us visually place the corners of the brick, but by pressing Esc we can set the them in a window. Here we can modify the dimensions using the parameters that we set up earlier.

First, we need to create the ground plane. We do this by creating a brick and then changing the measurements using the defined parameters like this:

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/ground.png">
</p>

**Note:** The ground plane length is extended to account for the feed line.

Following the same steps we can create the substrate and the top layer. This top layer is made of three different rectangles, the main rectangle, the feed line and the matching line.
Of course, the heights of the bricks will need to be calculated accounting for the bricks below.

Once created, we see that the feed and the matching line are located in the centre, so we need to move them. We do this with the "Transform" button after selecting the part we want to move.
Here we need to select "Translate", which is selected by default and move the desired axis (in this case Y). To calculate how much we need to move them, we will again use the parameters keeping in mind that the brick is originally centered at (0,0)
With this, the feed line and the matching line will be moved like this:

Matching line $\to$ Translate Y by -patch_length/2 - matching_line_length/2
Feed line $\to$ Translate Y by -patch_length/2 - matching_line_length - feed_line_length/2

With this we have completely designed the physical part of the antenna.

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/modeling_end.png">
</p>

## 5. Adding the port
Our antenna is finally modeled. However, if we want to simulate anything, we will have to add a port to simulate the feeding of the antenna.
In our case we can simulate an ideal port using the "Waveguide Port" function in the "Simulation" window.

We will put this port in the Y axis and select a positive orientation to match the feed line. Then with the free coordinates option we can adjust the dimensions so the port is larger than the feed line and it is in contact with both the ground and the top layer.
It is important to activate the "Free Normal Position" and set the coordinates manually so the port stays in contact with the antenna.
<p align="center">
    <div class="row">
        <div class="column">
            <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/port_options.png">
        </div>
        <div class="column">
            <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/port.png">
        </div>
    </div> 
</p>

## 6.Simulation
First we have to create a farfield monitor, as that is what we are looking for. In the "Simulation" windows, select "Field Monitor".
Here we select "Farfield/RCS" and we set the frequency centre using that parameter. An option is to place aditional monitors around the frequency centre to see how the antenna behaves at different frequencies.

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/monitor.png">
</p>

Now, we can open the "Setup Solver" (make sure it's the "Frequency Domain Solver" in the "Home" window). Here we select the minimum and maximum frequency, for example 0.7\*frequency_centre and 1.3\*frequency_centre.
In the next window we can adjust which monitors to use, as well as the range of frequencies before running the simulation.

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/simulation.png">
</p>

Now we have a long list of results such as the S-Parameters or the farfield plot.

<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/results.png">
</p>

## 7. Optimization
Finally, if we want to improve our antenna, we can use the built-in optimizer which can be accessed through the Setup Solver.
Here we can select which parameters do we want to be optimized and select their minimum and maximum value. After that, we can select the goal we want to achieve.
For example, we could change the patch length and width to get the S-Parameter to stay below -10 dB between 5.73 GHz and 5.82 GHz

<p align="center">
    <div class="row">
        <div class="column">
            <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/optimizer_parameters.png">
        </div>
        <div class="column">
            <img width="30%" src="https://github.com/HyperloopUPV-H8/antenna-H10/wiki/img/optimizer_goal.png">
        </div>
    </div> 
</p>

