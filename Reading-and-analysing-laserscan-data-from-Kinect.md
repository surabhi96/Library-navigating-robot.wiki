  
   
The sensor data from laser scanner id published on /scan topic. In case of kinect, the point cloud is converted to laser scan and published on the /scan topic. The message type is sensor_msgs/LaserScan.      
Compact msg definition is      
std_msgs/Header header    
float32 angle_min      
float32 angle_max           
float32 angle_increment       
float32 time_increment        
float32 scan_time         
float32 range_min          
float32 range_max           
float32[] ranges                  
float32[] intensities                 
Refer http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html for more details of the msg type.      
So, we need to write a subscriber which subscribes to this topic. This can be done by:              
rospy.Subscriber("scan", LaserScan, callback)       
and writing required callback function.
In the call back function, we can access the data at a particular angle.    
Refer https://www.youtube.com/watch?v=RFNNsDI2b6c&t=220s .    
Relevant links:     
https://answers.ros.org/question/53960/help-how-to-avoid-obstacles-with-turtlebots-laserscan/       
     
        
