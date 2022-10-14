# Maps
First of all, we need to extract the PNG image of the map, in order to localize and track the vacuum cleaner. To do it, we have to create a navigation matrix where we will analyze **visited/unvisited** cells and **posible/imposible** cells to go in.

So, the first step is to think a design for the navigation matrix. A good approach is to make cell measure as the radius of the robot (to avoid collisions while navigating). 

After that, we have to make a correlation between the navigation matrix and the real pose of the robot.