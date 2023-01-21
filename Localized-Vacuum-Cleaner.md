# 1. Introduction
<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/LVC_intro.jpg" alt="Introduction" width="800"/>
</p>

In this project we will develop an application for a high end vacuum cleaner. It consist in a robot that cleans the floor of the house systematically, using offline navigation techniques like BSA, or Backtracking Spiral Algorithm.

# 2. Maps
## 2.1. Modeling grid map
First of all, we need to extract the PNG image of the map, in order to localize and track the vacuum cleaner. To do it, we have to create a navigation matrix where we will analyze **visited/unvisited** cells and **posible/imposible** cells to go in.

So, the first step is to think a design for the navigation matrix. A good approach is to make the robot fit inside the cell (to avoid collisions while navigating), resulting in a 17x17 grid map. 

After that, we have to make a correlation between the navigation matrix and the real pose of the robot.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/grid_fill.png" alt="grid modeling" width="600"/>
</p>
<p align="center">
Fig 2.1 Grid modeling
</p>

## 2.2. Coordinate correspondence
The next step consist in making a relation between the gazebo robot coordinates and the grid map ones. 

To do it, I use linear regression techniques to predict (x_grid, y_grid). We need to adjust two lines to correlate x_gazebo with x_grid and y_gazebo with y_grid.

This is done manually, moving the robot to known positions and extracting the data to make the regressions. Then I obtain the equations using matlab tools like **fitlm()**. The more points used, the better precision we obtain.

# 3. Movement
## 3.1. Turning and orientating the robot
Another thing to do, is to establish the correct orientation in depend what situation, so a program this function that solves 2 tasks:
1. Orient the robot wherever we want.
2. Maintain the orientation while moving.

```Python3
def turning_control(robot_yaw, orientation, w=0.45, tolerance=0.06):
```

The parameters mean the following:
- **robot_yaw** is the current angle of the robot.
- **orientation** parameter, tells the robot where it have to face.
- **w** is to set a turning velocity, it must be positive.
- **tolerance** is to avoid oscillation once the robot is more or less orientated.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/turnNexample.png" alt="Turn N example" width="600"/>
</p>
<p align="center">
Fig 3. Turn N example
</p>

## 3.2. BSA - Backtracking Spiral Algorithm
This is the algorithm we will use to cover and clean all the house. To do it, we establish some rules:
- Robot goes forward if it's oriented and there is no obstacle in front.
- If obstacle in front, the robot check right pose and if it's also obstaculized, check left pose.
- Finally, if all poses are obstaculized, moves to the nearest free position in the grid map and starts again.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/BSA_spiral.gif" alt="Spiral behavior" width="200"/>
</p>
<p align="center">
Fig 3.1 Spiral behavior
</p>

# 4. Revisiting localized vacuum cleaner
After trying last solutions, my algorithms wasn't consistent enough, so I had to make some changes.

## 4.1. Maps
In this part, I develop a better solution by creating a navigation map using occupancy cells, where if it's any **obstacle pixel** detected inside the cell, all the cell will be converted into an obstacle inside the navigation map.

The idea behind is to avoid collisions. Also, and in addition with the erosion, allows a safer navigation for our vacuum cleaner.

Here is how it's done graphically:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/LVC_map_to_nav.png" alt="Obstacle occupancy" width="800"/>
</p>
<p align="center">
Fig 4.1 Obstacle occupancy
</p>

## 4.2. Localization and navigation
In this case, instead of using prediction models, I try coding some useful transformations to relate either reference systems. I had to rotate and traslate the gazebo reference system, and then I had to scale the result (because I need to transform gazebo meters into navigation pixels).

Down below it's post an image that summarizes what was explain before:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/LVC_transformation.png" alt="Transformation" width="500"/>
</p>
<p align="center">
Fig 4.2.1 Reference systems
</p>

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/LVC_transformation_mat.png" alt="Transformation matrix" width="400"/>
</p>
<p align="center">
Fig 4.2.2 Transformations
</p>

To scale it, I need to obtain the relation between pixels and meters, so in order to do that, I take the 3 corners of the map which I certainly know what coordinates are them:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/LVC_corners.png" alt="Corners" width="250"/>
</p>
<p align="center">
Fig 4.2.3 Reference points
</p>

## 4.3. BSA
Last time, I used a self-created variant of this algorithm, which mades spirals but not in the way we want.

Now, I reprogram this part using specifically the documentation given [in this paper](https://ieeexplore.ieee.org/document/1570413). To do it, I followed this instructions:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/LVC_BSA.png" alt="BSA" width="400"/>
</p>
<p align="center">
Fig 4.3.1 BSA pseudocode
</p>

After implementing it, and in addition with the previously used **Breath First Search**, we get a succesfully coverage of the house floor:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/LVC_bsagif.gif" alt="32x32 example" width="300"/>
</p>
<p align="center">
Fig 4.3.2 (32x32) example
</p>

## 4.4. Transforming into movement
Finally, I reused the movement code that I had done for the first aproach, which translates orders into actions like moving forward and rotating.

Here I encounter some **problems**. The main one was that the vacuum doesn't locates itself perfectly, so sometimes, when it fails, it detects that it's in the neighbour cell instead in the one it should be.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/LVC_delocalization.gif" alt="Delocalization problem" width="300"/>
</p>
<p align="center">
Fig 4.4 Delocalization problem
</p>

To solve it, I tried different things:

1. Tunning the meter to pixel conversion.
2. Tunning the tolerance of the orientation.
3. Changing grid size.
4. Adding virtual walls to increase distance in some points and avoid collisions.

## 4.5. Conclusions and improvements
After applying that changes we see the next:

It turns out that if we have smaller cells, the vacuum cleaner cleans better than the other way, but it's more susceptible delocalization problems. Also, it's slower cleaning the house, because it has to cover more cells. On the other hand, we see that if the cells are too big, 
the robot collides more often, with the elements of the house.

It is worth to mention that the system **works well against collisions**, because it reorientates if the robot isn't perfectly aligned with the cardinal axes.

Finally I notice that this algorithm can be improved by making a **recovery behavior** when the vacuum cleaner is delocalized, in order to increase the sturdiness.

## 4.6. Final results
Finally and after some testing here are the different attempts I get, using some mentioned configurations:

<p align="center">
<a href="https://www.youtube.com/watch?v=9HRSWfNWE8s"> Attempt 1 (32x32) - 58 %</a>
</p>

<p align="center">
<a href="https://www.youtube.com/watch?v=zj4IP3xqawQ"> Attempt 2 (60x60) adjusted - 58 %</a>
</p>

<p align="center">
<a href="https://www.youtube.com/watch?v=gS-ZFdJ1Dp8"> Attempt 3 (20x20) adjusted - 38 % (full cover)</a>
</p>

<p align="center">
<a href="https://www.youtube.com/watch?v=yq6-xcGQ-Bs"> Attempt 4 (32x32) adjusted - 67 % (full cover) - FINAL</a>
</p>
