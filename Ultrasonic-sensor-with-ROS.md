# Requirements   
* Arduino IDE installed on Linux.   
* ROS    
* HC-SR04 Ultrasonic sensor    
# Basics of Ultrasonic sensor HC-SR04  
## Working  
The module emits ultrasonic waves of frequency 40 KHz,which travel through air.If there is an object or obstacle on its path it will bounce back to the module.Considering the travel time and the speed of the sound you can calculate the distance.
## Pins of HC-SR04
The module has 4 pins:
* Ground  
* Vcc (5 V) 
* Trigger   
* echo       
The Ground and the VCC pins of the module needs to be connected to the Ground and the 5 volts pins on the Arduino Board respectively and the trig and echo pins to any Digital I/O pin on the Arduino Board.      
In order to generate the ultrasound we need to set the Trig on a High State for 10 µs. That will send out an 8 cycle sonic burst which will travel at the speed sound and it will be received in the Echo pin. The Echo pin will output the time in microseconds the sound wave travelled.   
# Code to read ultrasonic sensor data using Arduino
Refer link:http://howtomechatronics.com/tutorials/arduino/ultrasonic-sensor-hc-sr04/   
# Publishing data from ultrasonic sensor HC-SR04 on ROS topic  
## Integrating Arduino and ROS   
Refer ROS wiki:http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup   
For more tutorials,refer:http://wiki.ros.org/rosserial_arduino/Tutorials   
In the above code,arduino function 'pulseIn' is used.For more details,refer:https://www.arduino.cc/en/Reference.PulseIn    
## Code   
With the help of the arduino code from the above mentioned links and the ROS wiki tutorials,a code can be written to publish sensor data on a topic.   
The attached code publishes float data on topic 'chatter'. 
### Steps to follow
#####1) Open a new Arduino sketch and copy the following code in it 

`#include <ros.h>`                 
`#include <std_msgs/Float64.h>`    

`ros::NodeHandle nh;`                 
`std_msgs::Float64 Distance;`                  
`ros::Publisher chatter("chatter",&Distance);`              

`// defines pins numbers`                
`const int trigPin = 9;`            
`const int echoPin = 10;`          

`// defines variables`                     
`long duration;`               
`float distance;`             
 
`void setup() {`              
`nh.initNode();`                  
`nh.advertise(chatter);`                                          
`pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output`              
`pinMode(echoPin, INPUT); // Sets the echoPin as an Input`              
`Serial.begin(57600); // Starts the serial communication`          
`}`                    

`void loop() {`                         
`// Clears the trigPin`                        
`digitalWrite(trigPin, LOW);`                 
`delayMicroseconds(2);`               

`// Sets the trigPin on HIGH state for 10 micro seconds`                  
`digitalWrite(trigPin, HIGH);`             
`delayMicroseconds(10);`                   
`digitalWrite(trigPin, LOW);`                 

`// Reads the echoPin, returns the sound wave travel time in microseconds`       
`duration = pulseIn(echoPin, HIGH);`              

`// Calculating the distance`                   
`distance= duration*0.034/2;`                  
`//publishing data`                       

`Distance.data=distance;`                     
`chatter.publish(&Distance);`                      
`nh.spinOnce();`                
`// Prints the distance on the Serial Monitor`                
`//Serial.print("Distance: ");`               
`//Serial.println(distance);`               
`delay(1000);`                  
`}`           

#####2) Upload the sketch to your Arduino
#####3) Run the code
#######3.1) Open terminal and enter `roscore`
#######3.2) Open another terminal and enter `rosrun rosserial_python serial_node.py /dev/ttyUSB0`
Note: Check your serial port. It may not be /dev/ttyUSB0. In my case, it was /dev/ttyACM0. So I replaced /dev/ttyUSB0 with /dev/ttyACM0
#######3.3) Open another terminal and enter `rostopic echo chatter`     
Note: If you get an error namely No such file or directory `#include <ros.h>` , It means you haven't installed rosserial properly. Follow [this](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup) page properly.
                
# Range and accuracy    
As per the data sheet,the range of the sensor is 2 cm to 450 cm with an accuracy of 0.3 cm.
However when tested,the sensor could measure the distance greater than 5 cm with an accuracy of 0.3 cm.For distance less that 5 cm ,the error increased. 





     