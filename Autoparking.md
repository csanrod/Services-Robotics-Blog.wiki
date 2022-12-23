# 1. Introduction

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/intro_autop.png" alt="Autoparking intro" width="800"/>
</p>

In this task, we need to program a car that self parks, using the given sensors. To make it work, I decided to use a state machine where commands different linear and angular velocities, depending on whats the car state.

# 2. Autoparking A - Simple approach
## 2.1 Sensors
For the first problem, the car haves 3 lasers (front, right and back) of 180 degrees, oriented like this:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/laserdata_autop.png" alt="Laser data" width="400"/>
</p>
<p align="center">
Fig 2.1 Laser data.
</p>

So, the first step is to process the data given by them. For my solution, I use the **mean of a certain range** of values to compare with prefixed reference values, in order to establish the correct state.

## 2.2 State machine
For my initial code, I develop this logic:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/statev1_autp.png" alt="Autoparking state machine" width="600"/>
</p>
<p align="center">
Fig 2.2 State machine - v1.
</p>

Where:
1. Looks for a free space.
2. Align with the next car.
3. Perform maneuvers.
4. Centers the car leaving same distance between front and back car.

[Autoparking - v1](https://www.youtube.com/watch?v=5xiJs42iINU)
 
But there are some problems that need to be solved if we want a robust solution. For example, with this code, if there aren't any cars parked in front of the free space, our car never aligns with nothing. Also we need to see more cases, but that's something I'll expand in the next section.

## 2.3 Improvements
The next step is to make a robust solution which includes as many cases as we can, to do it I treat the different cases separately.

In general terms, I had to reorganize the previous state machine to make it more extensible. Also I added another measure into the equations, which is an "inf" counter to know how many lasers aren't in range. The final result of that is this:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/Autoparking-states.png" alt="Definitive state machine" width="800"/>
</p>
<p align="center">
Fig 2.3.1 State machine - Final
</p>

With the standard case shown in this video:

[Autoparking - Standard Case](https://www.youtube.com/watch?v=HBb56IzAD4s)

### Back space
To look if it is available to park into a free space that is behind our car, I added a state that checks it and jumps into aligning the car to start back maneuver.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/Autoparking-BackFree.png" alt="Back space" width="600"/>
</p>
<p align="center">
Fig 2.3.2 Back space case.
</p>

And here the video:

[Autoparking - With back free space](https://www.youtube.com/watch?v=cOnWZnSi5E8)

### Tinny space
Adjusting the centering movement (front and back) we can fit the car inside tighter gaps.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/Autoparking-Tiny.png" alt="Tiny space" width="600"/>
</p>
<p align="center">
Fig 2.3.3 Tiny space case.
</p>

Demostration:

[Autoparking - Tinny Space](https://www.youtube.com/watch?v=r2wp7OHiEaE)

### No front car reference
In this case, I develop a front maneuver that takes the reference from the back car.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/Autoparking-NoFront.png" alt="No front car" width="600"/>
</p>
<p align="center">
Fig 2.3.4 No front car case.
</p>

Like is shown here:

[Autoparking - Without front car (back car reference)](https://www.youtube.com/watch?v=9dVJmzRR5YE)

### No references
If we dont have references, the car will seek for one following the order of movement, until finds one and does the common maneuver with that reference.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/Autoparking-NoRef.png" alt="No references" width="600"/>
</p>
<p align="center">
Fig 2.3.5 No references car case.
</p>

Resulting this:

[Autoparking - Without cars to take references initially](https://www.youtube.com/watch?v=_nfiQovHncc)

### Extra - Alignement
For all the solutions, is necessary to be aligned, so I tried to align the car with the road using other cars and lasers info but my solution was inaccurate, so it isn't included.
