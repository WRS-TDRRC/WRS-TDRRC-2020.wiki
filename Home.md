Welcome to the WRS-TDRRC-2020 wiki!

## Branches in this repository.  
You can find 4 branches in this repository.  
Each branch name means dates of matches.  
You can choose from the final match, the semi-final match, or preliminaries by switching the branch.  
Preliminaries are easy, Final is the maximum hard.  

| Branch | Match Date | Stage |
| :-  | :-: | :-: |
|1007| 7th Oct. 2021 | 1st Preliminary |
|1008| 8th Oct. 2021 | 2nd Preliminary |
|1009| 9th Oct. 2021 | Semi Final |
|1010| 10th Oct. 2021 | Final |

## Before starting every pytyon script with ROS.....  
### The roscore have to be run in a terminal.  
    $ roscore  

### The joystick node also have to be run in another terminal.  
    $ cd ~/catkin_ws  
    $ source devel/setup.bash  
    $ rosrun choreonoid_joy node  

## TS1  
### Field Image  
![TS1 field overview image](wiki/img/WRS2020-TS1-Overview.png)  

### Python Script WITH ROS  
    $ cd ~/catkin_ws  
    $ source devel/setup.bash  
    $ rosrun choreonoid_ros choreonoid devel/share/choreonoid-1.8/WRS2020/script/TS1-DoubleArmV7A-ROS.py  

### Python Script WITHOUT ROS  
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/WRS2020/script/TS1-DoubleArmV7A.py  

## TS2  
### Field Image  
![TS2 field overview image](wiki/img/WRS2020-TS2-Overview.png)  

### Python Script WITH ROS  
    $ cd ~/catkin_ws  
    $ source devel/setup.bash  
    $ rosrun choreonoid_ros choreonoid devel/share/choreonoid-1.8/WRS2020/script/TS2-DoubleArmV7A-ROS.py  

### Python Script WITHOUT ROS  
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/WRS2020/script/TS2-DoubleArmV7A.py  

## TS3  
### Field Image  
![TS3 field overview image](wiki/img/WRS2020-TS3-Overview.png)  

### Python Script WITH ROS  
    $ cd ~/catkin_ws  
    $ source devel/setup.bash  
    $ rosrun choreonoid_ros choreonoid devel/share/choreonoid-1.8/WRS2020/script/TS3-DoubleArmV7A-ROS.py  

### Python Script WITHOUT ROS  
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/WRS2020/script/TS3-DoubleArmV7A.py  

## TS4  
### Field Image  
![TS4 field overview image](wiki/img/WRS2020-TS4-Overview.png)  

### Python Script WITH ROS  
    $ cd ~/catkin_ws  
    $ source devel/setup.bash  
    $ rosrun choreonoid_ros choreonoid devel/share/choreonoid-1.8/WRS2020/script/TS4-DoubleArmV7A-ROS.py  

### Python Script WITHOUT ROS  
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/WRS2020/script/TS4-DoubleArmV7A.py  

Edited: 25th Oct. 2021
