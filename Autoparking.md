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

[(VIDEO) Autoparking - v1](https://www.youtube.com/watch?v=5xiJs42iINU)
 
But there are some problems that need to be solved if we want a robust solution. For example, with this code, if there aren't any cars parked in front of the free space, our car never aligns with nothing. Also we need to see more cases, but that's something I'll expand in the next section.

## 2.3 Improvements
ToDo...

# 3. Autoparking B - Realistic approach