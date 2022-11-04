# 1. Introduction

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/p2_intro.png" alt="Rescue people intro" width="600"/>
</p>

The objective of this project is to seek people that is in the sea (simulating and accident).

To do it, we will use a recognition drone that takes off a boat, look for victims with computer vision techniques and transmits their coordinates to finally return again and land on the boat.

# 2. Coordinates and positions
## 2.1. Coordinates
At the beginning, we had some previous information that we need to process. The problem gives us two GPS locations (boat and survivors) that we need to convert on UTM system in order to end the processing by transforming them into gazebo poses.

The first transformations are done by hand using [this website](http://rcn.montana.edu/Resources/Converter.aspx), and the second ones, are solved correlating UTM meter difference and gazebo reference system, which results are:
- Boat → 40º16’48.2” N, 3º49’03.5” W → 430492 E, 4459162 N 
- Survivors → 40º16’47.23” N, 3º49’01.78” W → 430532 E, 4459132 N

Where the difference is 40 m and -30 m respectively. In gazebo equals to (x, y) = (40, -30), and I decide to approximate it to (32, -32) to show a better and shorter demonstration in the video.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/p2_coords.png" alt="Coords transformation" width="500"/>
</p>
<p align="center">
Fig 2. Coordinate Transformation.
</p>

It is noteworthy that in a real scenario, we don't know exactly where to go, and we have to count other relevant variables like the battery, which will determine the time we can spend seeking survivors.

## 2.2. Camera pixels
Also, we have to discover the relation between the pixels of the ventral camera (used to detect the victims), and the gazebo poses. To do it, we need to suppose that the image is perfectly center with the drone. 

Then we simply pick 2 points and we get their coordinates in gazebo using the drone's pose, to finally apply a rule of three that gives us the transformation formula.

# 3. Movement
Once the poses are all referenced to gazebo, we have to establish the drone trajectory. For my solution, I decided to make a nested state machine (control the trajectory) inside another state machine (checks if the drone is landed or not), described below:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/p2_state_machine.png" alt="State Machines" width="500"/>
</p>
<p align="center">
Fig 3. State Machines.
</p>

Basically, we do this steps:
1. Takeoff (blocking...)
2. Command position (go to seek)
3. Do spiral → W cte, V++ → Command velocity
4. Command position (go to home)
5. Land (blocking...)

# 4. Face recognition
The last element that we need complete the task, is a way to detect if there is a person or not. In this case, we make use off **Haars Cascade** face recognition technique, that is a classical method that allows us to detect faces in the image.

Nevertheless, there are some issues that need to be fixed, I mean, using this method doesn't detect rotated faces, so to solve it, I decide to modify some parameters that permits increase the detection by reducing the accuracy, which in this case isn't a problem because there aren't fake positives on the sea surface. Also, every image received, is rotated 90 degrees 4 times to ensure the detection and make the system more robust.

Here is a small demonstration of how it works:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/p2_face_detection.gif" alt="Face Detection Demonstration" width="400"/>
</p>
<p align="center">
Fig 4.1 Face Detection Demonstration.
</p>

If we make a rotation it is mandatory to take into account the pixel correspondence related with the original image, like we see in this example:

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/p2_px_eq.png" alt="Pixel Correspondence" width="500"/>
</p>
<p align="center">
Fig 4.2 Pixel Correspondence.
</p>

# 5. Rescuing people
Once we have all the ingredients, we only need to mix them correctly. For me, the best choice was to make a class Drone(), that includes all the functionality inside it. Here an API to use it:

```Python3
class Drone:
    def __init__(self, takeoff_h = 2, home_pose =  (0.0, 0.0), linear_v = DEFAULT_V, angular_v = DEFAULT_W):
        '''
        Defines the object, you can establish:
            - Takeoff height
            - Initial pose
            - Initial V and W
        '''
        pass

    def get_rescue_coords(self):
        '''
        Return accident coords, for debugging purposes...
        '''
        pass

    def get_state(self):
        '''
        Return state for the trajectory
        '''
        pass

    def takeoff(self):
        '''
        Sends take off cmd.
        '''
        pass

    def land(self):
        '''
        Sends land cmd.
        '''
        pass

    def go_to(self, location):
        '''
        Sends the drone to the specified location (string)
        '''
        pass

    def do_spiral(self, linear_v_increment = 0.1):
        '''
        Sends spiral cmd, you can modify the length of the spiral by changing the linear increment.
        '''
        pass

    def display(self, frontal, ventral):
        '''
        Shows frontal and ventral image, for debugging purposes...
        '''
        pass
```

And here is the rescue people video:
<iframe width="560" height="315" src="https://www.youtube.com/embed/Wr4tBj5sz2w" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>