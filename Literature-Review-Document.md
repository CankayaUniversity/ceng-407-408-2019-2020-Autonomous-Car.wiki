
## Abstract <br></br>
In recent years, autonomous vehicles which are capable of travelling without human intervention are the last point reached in the light of intelligent systems and can perform almost all tasks successfully in controlled environments. Road and traffic situation in autonomous vehicles are modelled with the help of communication systems and sensors, then the motion of the vehicle is designed by implementing various techniques and algorithms[1].<br></br>
Autonomous vehicles are equipped with cameras, sensors and communication systems that enable them to produce enormous amounts of data. In this way, a lot of data will be produced to help the vehicle see, hear, and think while driving. According to Gartner, by 2020, 250 million cars will connect with each other and the surrounding infrastructure through various communication systems.<br></br>

So, while all these developments are happening, what do we aim in this project?<br></br>
In our project, apart from these features, we thought of using the transition priority feature to the vehicles. When the vehicle is moving on the road, it will have the feature of passing through the other lane when there are vehicles with priority of passing behind (ambulance, fire department, police, etc.).
# 1. Introduction <br></br>
***
The most remarkable vehicle technology in today's technology is undoubtedly autonomous vehicles. This technology, which will direct the future, is actively developing and being used in the world, albeit limited. In this part of our article we will give brief information about autonomous vehicle technology.<br></br>
Autonomous vehicles are automobiles that can move without any intervention by detecting the road, traffic flow and surrounding objects without the need of a driver thanks to the control system they have. These vehicles can detect objects around them by using technologies and techniques such as RADAR, LIDAR, GPS, Odometry, Computer Vision.<br></br>
The autopilot drive of autonomous vehicles starts briefly with the ultrasonic sensors on its wheels detecting the positions of vehicles that are braking or parked, and data from a wide range of sensors are analyzed with a central computer system, and events such as steering control, braking and acceleration are performed. This event can only be described as a beginning. With the technology becoming cheaper, the future of driverless vehicles becomes increasingly realizable. Though still in its infancy, self-driving technology is becoming increasingly common and could radically transform our transportation system (and by extension, our economy and society).<br></br>

<p align="center">
  <img width="500" height="300" src="https://user-images.githubusercontent.com/48219924/67163565-335f8080-f379-11e9-8150-df5a5edc11d4.png"><br>
Figure 1 </br>
</p>

<br></br>
With the increase in competition among firms in the automotive sector and the increase in the number of traffic accidents caused by driver error, investment in this field has increased and artificial intelligence has entered this field. Samples of autonomous vehicles are slowly released into traffic, and sales are scheduled to begin in 2020. Some examples:<br></br>
**Pegasus** <br></br>
NVidia announced that it is possible to drive a level 5 autonomous vehicle with the driverless car system introduced as “Pegasus”. Being an expert in software makes the company stand out.<br><br>
<p align="center">
  <img width="500" height="300" src="https://user-images.githubusercontent.com/48219924/67641849-c159df00-f916-11e9-8fa2-b8fe0da67281.png"><br>
Figure 2 </br>
</p>
Automation levels According to SAE:<br><br>
Level 0 : No Automation Complete Lack of Automation : All decisions and actions are taken by the driver.<br>
Level 1 : Driver Assistance : Systems support the driver, but no take control.<br>
Level 2 : Partical Automation : The Systems of level : 1 are assumed autonomous, but the driver must monitör the environment continously[2]. <br>
Level 3 : Conditional Automation : The vehicle is driven by automatic systems, but the driver is obliged to react when users considers the decision of automatic system to be incorrect[3].<br>
Level 4 : High Automation : The vehicle is driven by automatic systems even when the driver does not respond appropriately in a suspicious situation[4].<br>
Level 5 : Full Automation : Full autonomy. The vehicle is able to perform all driving tasks under any conditions. The driver may still be able to control the vehicle[5].<br>

**Google car** <br></br>
Waymo began as the Google Self-Driving Car Project in 2009. Little is known about Google Car, which is small and yet in testing. It is not yet known when it will be available or how much it will cost. The clearest information about the vehicle is that it is completely autonomous. It is said to be integrated with the Google Maps application that works better than most navigation systems.<br></br>
**Tesla** <br></br>
Tesla is the first brand that comes to mind when it comes to electric cars, and it is now considered the best brand in autonomous driving.

<br></br><br></br>

# 2.History of Self Driving Cars 
***

Autonomous vehicles have made many improvements to date, thanks to technological advances in both hardware and software.<br></br>

## 2.1. Initial Initiatives for Control Automation <br><br>
**1925,** Francis Houdina unveiled the radio-controlled vehicle for the first time.<br>
**1926,** The first attempt to automate vehicle control, Chandler introduced a radio-controlled vehicle by an operator sitting in another vehicle after the unmanned vehicle. This was not an important step, but it was the first time a car went on its own[6].<br></br>
**1939,** General Motors introduced the idea of autonomous vehicle design for the first time at the "FUTURAMA" exhibition at the New York World's Fair.<br></br>
**1950,** some tests and advances were seen during these years, but technology was not ready for these changes.<br></br>
**1956,** The General Mobile Firebird II is equipped with receivers for detector circuits embedded in roadways.<br></br>
**1979,** Stanford Cart, using the image processing algorithm "The Cart's Vision Algorithm", was able to move indoors without human intervention. This algorithm was inspired by the Blocks World planning method and consisted of reducing the image to the edges, but proved unsuitable for outdoor use with many complex shapes and colors. However, the 1960 Block World method is one of the best known methods in artificial intelligence planning and environmental recognition[7].<br></br><br></br>
## 2.2. The First Self Driving Car <br></br>
**1995,** the VaMP tool was developed. It travelled more than a thousand kilometers  without human assistance and was the first autonomous automobile to move in a particular area. He was able to drive a prototype and succeeded. The applied EMS-Vision autonomy system was based on data from bifocal camera systems mounted on biaxial platforms. The reason for these cameras is determined by high speed driving, observation of potential obstacles at larger and smaller distances, terrain unevenness and interpretation ability[8].
* Road network map; 
* Static objects on the map that were used as landmarks (waypoints); 
* Statistical data (e.g. traffic lane width)[9]. <br></br>
 
Acquiring dynamic knowledge, which is used to collect data from the environment while driving, used HTC (Homogeneous Coordinate Transformation) algorithm with location and markings of objects. This algorithm enabled the creation of a virtual structure of the objects. This system had the authority to protect important objects, vehicle steering and decision making. The algorithm had priority in making decisions when the center was a problem. Specialized modules included in EMS-Vision: <br></br>
* **Road  Recognition**  -  the  algorithm  not  only  recognized  the  way,  but created  its model  from  linked  segments  and  on  this  basis  determined  the  position  of  the vehicle[10]; <br></br><br></br>
* **Attention control** – Responsible for communication. It is about object tracking that performs jump maneuvers. It consists of a biaxial rotary head[11]; <br></br><br></br> 
* **Navigation** - the module calculated several routes to the destination along with the start  and  end time  of the  travel, the  length of  the  route  and the  estimated travel ability  (planning  phase).  The  calculation  results  were  sent  to  the  central  unit, which decided on the route selection. The selected route was added to the task list in  the  mission plan.  The mission  plan included  tasks such  as the  selected route, tracking objects (road, landmarks) and other. It was possible to change the original mission plan during the mission, for example when an expected intersection could not be found[12]; <br></br><br></br>
* **Vehicle Control (steering)** - the module was responsible for analyzing information coming  from  decision-making  units  and  performing  algorithms  for  feedback control,  feedforward  control  and  transitional  rules.  The  module  evaluated  the resulting sets  of equations, calculated  the corrective  variables and  controlled the actuators[13].<br></br><br></br>

## 2.3. DARPA Grand Challenge <br></br>
**2004,** The US Military announced the DARPA Grand Challenge. It was thought to help promote innovation in the field of autonomous vehicles. Since it has been shown as a way to encourage Technology to advance, a few more competitions were held in the following years.<br></br>
## 2.4. DARPA Urban Grand Challenge <br></br>
 **2007,** a competition was held in Victorville, California with the participation of 53 teams. Six teams were able to complete the course. The winner of the competition, the Tartan Racing team, allowed navigation in traffic. The Boss tool (Chevrolet Tahoe with hardware and software) used perceptual, planning and behavioral software to understand traffic conditions and decide on the way to the destination. The vehicle was equipped with various lasers, cameras and radars that allowed the planning of the route taking into account static and dynamic obstacles (moving objects). It is collected with algorithms used to find and recognize environmental information, lanes, parking limits, waypoints and more. In addition, algorithms have been applied to determine the dangerous behavior of other drives. The most important features of the technology developed by the Tartan Racing team are:<br></br>
* driving in accordance  with  the road  traffic rules (taking into account  the  priority 
rules of crossing intersections); 
* detection and tracking other vehicles over long distances; 
* finding parking spaces and parking itself; 
* maintaining safe distance to followed vehicles; 
* reacting to non-standard events (e.g. traffic jams)[14]<br><br>
**2009,** WAYMO began as the GOOGLE Self-Driving Car Project.<br></br>
**2015,** TESLA releases its Autopilot software update.
<br></br>
<p align="left"><br></br></p>

## 2.5 The First Self Driving Car Approved For Road Traffic <br></br>
Tesla launched the S model with software called Autopilot Firmware which offered the second level of automation. The description of the Automation levels according to SAE International (previously SAE- Society Of Automotive Engineers) is presented in table.<br></br>

<p align="center">
  <img width="700" height="400" src="https://user-images.githubusercontent.com/48088166/67164215-c2bc6200-f380-11e9-9650-f4f1a0cd782b.png"><br>
Figure 3 </br>
</p>


The S model was not exactly an autonomous car, but then the version allowed autonomous driving along the road, changed lanes and allowed parking on demand. At the time, a few other manufacturers that offer automation in their automobiles: Ford (lane retention aid, automatic parallel parking, accident avoidance), Mercedes, Audi and Nissan[15].<br></br>
**2016,** Google’s Self Driving Car has its first accident. The first fatal accident in the field of autonomous vehicles took place on May 7, 2016 when a Tesla Model S in Williston, Florida, was in autopilot mode. The driver did not survive the accident. According to the accident report, the tractor turns left at an intersection on an uncontrolled access road in front of Tesla, and Tesla fails to apply the brakes and the collision occurs in this way.<br></br>
**2017,** General Mobile plans to include autonomous controls in the Bolt and Super Cruise in the Cadillac CT6. Volvo Plants to launch 100 Self-Driving vehicles to customers.<br></br>

This is a summary of the history of autonomous vehicles from past to present. Different companies are joining the sector day by day and some software is aimed to be open source and contribute to the sector.<br></br>
# 5. References <br></br>
***
[1] https://dergipark.org.tr/tr/download/article-file/614340
[2]https://www.researchgate.net/publication/331866114_ALGORITHMS_APPLIED_IN_AUTONOMOUS_VEHICLE_SYSTEMS
[3]https://www.researchgate.net/publication/331866114_ALGORITHMS_APPLIED_IN_AUTONOMOUS_VEHICLE_SYSTEMS
[4]https://www.researchgate.net/publication/331866114_ALGORITHMS_APPLIED_IN_AUTONOMOUS_VEHICLE_SYSTEMS<br>
[5] Felton R.: The Man Who Tested The First Driverless Car in 1925 Had A Bizarre Feud With Harry Houdini. https://jalopnik.com/the-man-who-tested-the-first-driverless-car-in-1925-had-1792312207 [Retrieved: 31.08.2018]. .<br>
[6]CyberneticZoo.com: 1960 – Stanford Cart. http://cyberneticzoo.com/cyberneticanimals/1960-stanford-cart-american/ [Retrieved: 28.08.2018].<br>
[7] Dickmanns E. D.: Vehicles Capable of Dynamic Vision. Proceedings of the Fifteenth International Joint Conference on Artificial Intelligence. Nagoya, 1997.<br>
[8]https://www.researchgate.net/publication/331866114_ALGORITHMS_APPLIED_IN_AUTONOMOUS_VEHICLE_SYSTEMS<br>
[9]Gregor R., Lutzeler M., Pellkofer M. Siedersberg K.-H, Dickmanns E. D.: EMS-Vision: A Receptual System for Autonomous Vehicles. Transactions on Intelligent Transportation Systems (3), nr 1. IEEE, 2002.<br>
[10] Gregor R., Lutzeler M., Pellkofer M. Siedersberg K.-H, Dickmanns E. D.: EMS-Vision: A Receptual System for Autonomous Vehicles. Transactions on Intelligent Transportation Systems (3), nr 1. IEEE, 2002.<br>
[11] Gregor R., Lutzeler M., Pellkofer M. Siedersberg K.-H, Dickmanns E. D.: EMS-Vision: A Receptual System for Autonomous Vehicles. Transactions on Intelligent Transportation Systems (3), nr 1. IEEE, 2002<br>
[12] Gregor R., Lutzeler M., Pellkofer M. Siedersberg K.-H, Dickmanns E. D.: EMS-Vision: A Receptual System for Autonomous Vehicles. Transactions on Intelligent Transportation Systems (3), nr 1. IEEE, 2002<br>
[13] Gregor R., Lutzeler M., Pellkofer M. Siedersberg K.-H, Dickmanns E. D.: EMS-Vision: A Receptual System for Autonomous Vehicles. Transactions on Intelligent Transportation Systems (3), nr 1. IEEE, 2002.<br>
[14] Cargegie Mellon University: Tartan Racing Technology. http://www.cs.cmu.edu/~tartanrace/tech.html [Retrieved: 30.08.2018].<br>
[15] Tregaskis S.: The first generation of self-driving cars – in pictures. 2014. https://www.theguardian.com/technology/gallery/2014/may/29/first-generation-self-driving-cars-google-in-pictures.<br> 
**FIGURE**<br>
Fıgure 1: https://medium.com/deep-learning-turkiye/otonom-araclardaki-derin-ogrenme-mantigi-nasil-calisir-9f0fb59ba0a5<br>
Figure 2: https://www.bmw.com/en/automotive-life/autonomous-driving.html<br>
Figure 3: https://www.synopsys.com/automotive/what-is-autonomous-car.html<br>
