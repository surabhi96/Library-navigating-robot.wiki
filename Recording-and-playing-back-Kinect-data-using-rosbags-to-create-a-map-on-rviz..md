# Basic idea
* To learn basics of rosbags,refer:http://wiki.ros.org/rosbag
* For basics of recording kinect data refer the link:http://wiki.ros.org/openni_launch/Tutorial   /BagRecordingPlayback       
* http://wiki.ros.org/slam_gmapping/Tutorials/MappingFromLoggedData 
# Recording and playing rosbags to create a map on rviz     
## Topic to recorded         
### Camera:     
* camera/depth/image_raw      
* camera/depth/camera_info     
* camera/camera_nodlet_manager/bond      
Note:You can refer topics from rviz.
### Laser scan
* /scan
### Bumper hit  
* /mobile_base/sensors/bumper_pointcloud
### Map   
* /map    
### Global map  
* /move_base/global_costmap/costmap     
* /move_base/DWAPlannerROS/global_plan     
### Local map     
* /move_base/local_costmap/costmap    
* /move_base/DWAPlannerROS/local_plan      
* /move_base/DWAPlannerROS/cost_cloud      
### AMCL  
* /particlecloud   
### Full plan   
* /move_base/DWAPlannerROS/trajectory_cloud    

## Command to record      
Assuming that the bagfiles folder is created as per rosbag tutorials.   
### Before recording    
Run     
* roslaunch turtlebot_bringup minimal.launch
* roslaunch turtlebot_navigation gmapping_demo.launch
* roslaunch turtlebot_rviz_launchers view_navigation.launch
* roslaunch turtlebot_teleop keyboard_teleop.launch
### For recording      
* cd bagfiles.
* rosbag record camera/depth/image_raw camera/depth/camera_info camera/camera_nodlet_manager/bond /map /scan  /move_base/global_costmap/costmap /move_base/DWAPlannerROS/global_plan /move_base/local_costmap/costmap /move_base/DWAPlannerROS/local_plan /move_base/DWAPlannerROS/cost_cloud /move_base/DWAPlannerROS/trajectory_cloud /particlecloud /move_base/NavfnROS/plan -o kinectmap         
## Playing the bagfiles
Disconnect the camera.    
* roslaunch turtlebot_bringup minimal.launch
* roslaunch turtlebot_navigation gmapping_demo.launch
* roslaunch turtlebot_rviz_launchers view_navigation.launch     
* cd bagfiles         
  rosbag play kinectmap.bag





 