Welcome to the followme wiki!

Author:Kensei Demura(kendemu,@ken_demu)

# Outline
This ros software can detect and track people, and can distinguish people using the turtlebot 2 Kobuki and kinect V1 for xbox 360.  
This software uses 3 algorithms to track&detect people:  
1. **CamShift** : to detect people with color histogram features  
2. **Propotional Navigation** : to track people robust,  using the mechanism of the missile tracking  
3. **PD control** : to track people safely and robust. It is robust for the sudden change of the operator speed.  
The robot tries to sustain the constant distance between to the people when walking.
Benchmarked in RoboCup Japan Open@home SPL league, scored 181 points.  
http://www.robocup2015.org/  

# Hardware Dependencies
1. Turtlebot 2 Kobuki  
2. kinect V1 for xbox 360(not in sell anymore)    

# Software Dependencies
1. OS : Ubuntu 14.04 LTS  
2. ROS Distro : Ros Indigo   
3. ros packages :
   1. turtlebot ROS packages(http://wiki.ros.org/Robots/TurtleBot)  
   2. std_msgs  
   3. sensor_msgs  
   4. image_transport  
   5. cv_bridge  
4. other packages/software : libfreenect  

# How to run 

Setup turtlebot & sensors  
`$roslaunch turtlebot_bringup minimal.launch`
`$roslaunch turtlebot_bringup 3dsensor.launch`  
Execute human detection node  
`$rosrun followme followme_node`  
Choose the person who do you want to track by cursor.  
then execute the following command:  
`$rosrun followme distance_node`

# License
  BSD 2.0
# About the author
  news: going to participate in the RoboCup@home 2015 held in China!  
  check our robot in youtube(click the picture below):  

<a href="http://www.youtube.com/watch?feature=player_embedded&v=2QPGgHWVzUU
" target="_blank"><img src="https://scontent.xx.fbcdn.net/hphotos-xpa1/v/t1.0-9/c0.56.851.315/p851x315/11665510_1600666110213352_6901776982979633872_n.png?oh=84a4828ece56e4134d3210cb076d4733&oe=55E88FCA" 
alt="home supportive robot Mini"/></a>
