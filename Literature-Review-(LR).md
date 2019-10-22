# Autonomous Car Literature Review (LR)

| Büşra Nur BAHADIR, Zehra KASAP <br> Department of Computer Engineering, Cankaya University Oct 20, 2019 |
| --- |
## Table of contents <br />
* [Abstract](#abstract-)
* [Introduction](#1-introduction-)
* [History of Self Driving Cars](#2history-of-self-driving-cars)
  * [Initial Initiatives for Control Automation](#21-initial-initiatives-for-control-automation-)
  * [The First Self Driving Car](#22-the-first-self-driving-car-)
  * [DARPA Grand Challenge](#23-darpa-grand-challenge-)
  * [DARPA Urban Grand Challenge](#24-darpa-urban-grand-challenge-)
  * [The First Self Driving Car Approved For Road Traffic ](#25-the-first-self-driving-car-approved-for-road-traffic-)
* [Solutions and Algorithms](#3solutions-and-algorithms)
  * [Camera Image for Environment Recognition](#31-camera-image-for-environment-recognition)
    * [Road (Traffic lane) Recognition](#311-road-traffic-lane-recognition-)
    * [Semantic Image Segmentation and Object Recognition](#312-semantic-image-segmentation-and-object-recognition)
    * [Visual SLAM (Image based environment mapping)](#313-visual-slam-image-based-environment-mapping-)
  * [Using Sensors for Environment Recognition](#32-using-sensors-for-environment-recognition)
    * [Sensor Data Based on Environment Mapping (SLAM)](#321-sensor-data-based-on-environment-mapping-slam-)
  * [Detection, Classification and Tracking of Moving Objects in a 3D Environment (DATMO)](#33-detection-classification-and-tracking-of-moving-objects-in-a-3d-environment-datmo)
  * [Decision Making and Planning](#34-decision-making-and-planning-)
    * [DDM (Driving Decision Making)](#341-ddm-driving-decision-making)
    * [Mission Planning (Route planning)](#342-mission-planning-route-planning-)
    * [Control of the Vehicle Movement](#343-control-of-the-vehicle-movement-)
    * [Artificial Intelligence for Prediction](#344-artificial-intelligence-for-prediction-)
* [Conclusion](#4conclusion-)
* [REFERENCES](#5references)

<br />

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
NVidia announced that it is possible to drive a level 5 autonomous vehicle with the driverless car system introduced as “Pegasus”. Being an expert in software makes the company stand out.<br>
**Google car** <br></br>
Little is known about Google Car, which is small and yet in testing. It is not yet known when it will be available or how much it will cost. The clearest information about the vehicle is that it is completely autonomous. It is said to be integrated with the Google Maps application that works better than most navigation systems.<br></br>
**Tesla** <br></br>
Tesla is the first brand that comes to mind when it comes to electric cars, and it is now considered the best brand in autonomous driving.

<br></br><br></br>

# 2.History of Self Driving Cars 
***

Autonomous vehicles have made many improvements to date, thanks to technological advances in both hardware and software.<br></br>

## 2.1. Initial Initiatives for Control Automation <br><br>
**1925,** Francis Houdina unveiled the radio-controlled vehicle for the first time.<br>
**1926,** The first attempt to automate vehicle control, Chandler introduced a radio-controlled vehicle by an operator sitting in another vehicle after the unmanned vehicle. This was not an important step, but it was the first time a car went on its own[2].<br></br>
**1939,** General Motors introduced the idea of autonomous vehicle design for the first time at the "FUTURAMA" exhibition at the New York World's Fair.<br></br>
**1950,** some tests and advances were seen during these years, but technology was not ready for these changes.<br></br>
**1956,** The General Mobile Firebird II is equipped with receivers for detector circuits embedded in roadways.<br></br>
**1979,** Stanford Cart, using the image processing algorithm "The Cart's Vision Algorithm", was able to move indoors without human intervention. This algorithm was inspired by the Blocks World planning method and consisted of reducing the image to the edges, but proved unsuitable for outdoor use with many complex shapes and colors. However, the 1960 Block World method is one of the best known methods in artificial intelligence planning and environmental recognition.<br></br><br></br>
## 2.2. The First Self Driving Car <br></br>
**1995,** the VaMP tool was developed. It travelled more than a thousand kilometers  without human assistance and was the first autonomous automobile to move in a particular area. He was able to drive a prototype and succeeded. The applied EMS-Vision autonomy system was based on data from bifocal camera systems mounted on biaxial platforms. The reason for these cameras is determined by high speed driving, observation of potential obstacles at larger and smaller distances, terrain unevenness and interpretation ability.
* road network map; 
* static objects on the map that were used as landmarks (waypoints); 
* statistical data (e.g. traffic lane width)[3]. <br></br>
 
Acquiring dynamic knowledge, which is used to collect data from the environment while driving, used HTC (Homogeneous Coordinate Transformation) algorithm with location and markings of objects. This algorithm enabled the creation of a virtual structure of the objects. This system had the authority to protect important objects, vehicle steering and decision making. The algorithm had priority in making decisions when the center was a problem. Specialized modules included in EMS-Vision: <br></br>
* **Road  Recognition**  -  the  algorithm  not  only  recognized  the  way,  but created  its model  from  linked  segments  and  on  this  basis  determined  the  position  of  the vehicle; <br></br><br></br>
* **Attention control** – Responsible for communication. It is about object tracking that performs jump maneuvers. It consists of a biaxial rotary head; <br></br><br></br> 
* **Navigation** - the module calculated several routes to the destination along with the start  and  end time  of the  travel, the  length of  the  route  and the  estimated travel ability  (planning  phase).  The  calculation  results  were  sent  to  the  central  unit, which decided on the route selection. The selected route was added to the task list in  the  mission plan.  The mission  plan included  tasks such  as the  selected route, tracking objects (road, landmarks) and other. It was possible to change the original mission plan during the mission, for example when an expected intersection could not be found; <br></br><br></br>
* **Vehicle Control (steering)** - the module was responsible for analyzing information coming  from  decision-making  units  and  performing  algorithms  for  feedback control,  feedforward  control  and  transitional  rules.  The  module  evaluated  the resulting sets  of equations, calculated  the corrective  variables and  controlled the actuators[4].<br></br><br></br>

## 2.3. DARPA Grand Challenge <br></br>
**2004,** The US Military announced the DARPA Grand Challenge. It was thought to help promote innovation in the field of autonomous vehicles. Since it has been shown as a way to encourage Technology to advance, a few more competitions were held in the following years.<br></br>
## 2.4. DARPA Urban Grand Challenge <br></br>
 **2007,** a competition was held in Victorville, California with the participation of 53 teams. Six teams were able to complete the course. The winner of the competition, the Tartan Racing team, allowed navigation in traffic. The Boss tool (Chevrolet Tahoe with hardware and software) used perceptual, planning and behavioral software to understand traffic conditions and decide on the way to the destination. The vehicle was equipped with various lasers, cameras and radars that allowed the planning of the route taking into account static and dynamic obstacles (moving objects). It is collected with algorithms used to find and recognize environmental information, lanes, parking limits, waypoints and more. In addition, algorithms have been applied to determine the dangerous behavior of other drives. The most important features of the technology developed by the Tartan Racing team are:<br></br>
* driving in accordance  with  the road  traffic rules (taking into account  the  priority 
rules of crossing intersections); 
* detection and tracking other vehicles over long distances; 
* finding parking spaces and parking itself; 
* maintaining safe distance to followed vehicles; 
* reacting to non-standard events (e.g. traffic jams)[5]<br><br>
**2009,** WAYMO began as the GOOGLE Self-Driving Car Project.<br></br>
**2015,** TESLA releases its Autopilot software update.
<br></br>
<p align="left"><br></br></p>

## 2.5 The First Self Driving Car Approved For Road Traffic <br></br>
Tesla launched the S model with software called Autopilot Firmware which offered the second level of automation. The description of the Automation levels according to SAE International (previously SAE- Society Of Automotive Engineers) is presented in table.<br></br>

<p align="center">
  <img width="700" height="400" src="https://user-images.githubusercontent.com/48088166/67164215-c2bc6200-f380-11e9-9650-f4f1a0cd782b.png"><br>
Figure 2 </br>
</p>


The S model was not exactly an autonomous car, but then the version allowed autonomous driving along the road, changed lanes and allowed parking on demand. At the time, a few other manufacturers that offer automation in their automobiles: Ford (lane retention aid, automatic parallel parking, accident avoidance), Mercedes, Audi and Nissan[6].<br></br>
**2016,** Google’s Self Driving Car has its first accident. The first fatal accident in the field of autonomous vehicles took place on May 7, 2016 when a Tesla Model S in Williston, Florida, was in autopilot mode. The driver did not survive the accident. According to the accident report, the tractor turns left at an intersection on an uncontrolled access road in front of Tesla, and Tesla fails to apply the brakes and the collision occurs in this way.<br></br>
**2017,** General Mobile plans to include autonomous controls in the Bolt and Super Cruise in the Cadillac CT6. Volvo Plants to launch 100 Self-Driving vehicles to customers.<br></br>

This is a summary of the history of autonomous vehicles from past to present. Different companies are joining the sector day by day and some software is aimed to be open source and contribute to the sector.<br></br>

# 3.Solutions and Algorithms
This part of the report will include basic algorithms of digital image processing, decision algorithms and information storage which are used in autonomous vehicle systems. 
Developing a fully autonomous vehicle software requires a lot of knowledge and various proven solutions since numerous events may occur on the road, image diversity and different countries has different traffic rules (Left- and right-hand traffic, signs). Almost every analysis algorithm and image processing can be used in autonomous vehicle systems. But, the number of algorithms is determined by the type of sensors used:  LIDAR, Ultrasonic Sensors, camera, LASER, GPS etc. and limited by devices capabilities. 

## 3.1. Camera Image for Environment Recognition
***

Cameras are used for recognition of traffic lanes, identification of objects and image-based environment mapping. In addition to cameras, radar sensors (insensitive to weather, dust and pollution) and more expensive laser sensors - lidars are used [7].

### 3.1.1. Road (Traffic lane) Recognition <br />
The lines on the road indicate to the driver where the lane is and as a criterion for determining which direction the vehicle should travel and how the vehicle agent interacts harmoniously on the road. Identifying lanes on the road includes finding lines that are connected at one point. <br>
<p align="center">
  <img width="800" height="250" src="https://user-images.githubusercontent.com/48088166/67161427-191aa800-f363-11e9-8d63-3887a0eabd7d.png"><br>
Figure 3
</p>

The VP (Vanishing Point) method for finding road in a desert, proposed by C. Rasmussen [8], consists in calculating the dominant orientations in image segments (image resolution 640 x 480 pixels divided into 72 segments), estimating the position of the point of convergence and tracking that point in subsequent image frames. The Rasmussen method, developed to recognize the road in a desert area, today plays an important role in detecting road lanes in an image [9] and forms the basis for more advanced algorithms [10]. 

Among of many approaches for lane tracking Hough Transform and Spatial CNN are most popular ones.

**Hough transform** <br>
<br>
The Hough transform is a technique which can be used to isolate features of a particular shape within an image. Because it requires that the desired features be specified in some parametric form, the classical Hough transform is most commonly used for the detection of regular curves such as lines, circles, ellipses, etc.[11]
 
<p align="center">
  <img width="600" height="100" src="https://user-images.githubusercontent.com/48088166/67161583-a6123100-f364-11e9-9ba7-b63bf2d336c1.png"><br>
Figure 4
</p>

**CNN and Spatial CNN** <br>
<br>
Although convolutional neural networks (CNNs) have proven to be effective features for identifying lower image layers (e.g., edges, colour gradients) and deeper complex features and entities (e.g., object recognition), they are often having difficulties representing the "poses" of these features and entities (CNN is well suited for extracting semantics from raw pixels, but does not perform well when capturing spatial relationships such as rotation and translation relationships of pixels in a frame.). In a traditional layer-by-layer CNN, each convolutional layer receives input from its previous layer, performs convolution and nonlinear activation, and then sends the output to the next layer. SCNN takes this step further by treating the rows and columns of each feature map as "layers", applying the same process in turn, allowing pixel information to pass messages between neurons in the same layer.
<p align="center">
  <img width="600" height="200" src="https://user-images.githubusercontent.com/48088166/67161641-1de05b80-f365-11e9-8474-15a8e887640a.png"><br>
Figure 5 </br>
</p>
SCNN is relatively new, published on 2018, but have already outperformed the likes of ReNet (RNN), MRFNet (MRF+CNN), much deeper ResNet architectures, and placed first on the TuSimple Benchmark Lane Detection Challenge with 96.53% accuracy[12]. 
<br><br>
<p align="center">
  <img width="800" height="200" src="https://user-images.githubusercontent.com/48088166/67161663-4ff1bd80-f365-11e9-8266-6e9a61304885.png"> <br>
Figure 6 </br>
</p>

### 3.1.2. Semantic Image Segmentation and Object Recognition
Segmentation is critical for image analysis tasks. Semantic segmentation describes the process of associating each pixel of an image with a category label, detects objects of a specific category, including people, road signs, and cars in complex images.
<br><br>
<p align="center">
  <img width="800" height="200" src="https://user-images.githubusercontent.com/48088166/67161736-09e92980-f366-11e9-8152-e19eff6c6f4a.png"><br>
Figure 7 </br>
</p>

**R-CNN** <br> </br>
R-CNN is one of the Deep learning object detection algorithms based on CNN. Based on this, there is Faster R-CNN for faster object detection, and Mask R-CNN for faster object sample segmentation (image segmentation).
<br> <br></br> </br>
**SSD (Single Shot MultiBox Detector)**
<br> </br>
SSD is a popular algorithm for object detection. Faster than R-CNN.
<br><br> </br> </br>
**YOLO (You Only Look Once)**
<br></br>
YOLO is an object detection algorithm that has recently become very popular. It is popular because it is much faster than other detection algorithms. You can use this algorithm to train any object you want to detect.
<br><br></br> </br>
**TensorFlow Object Detection API**
<br></br>
TensorFlow simplifies object detection using a pre-trained object detection model. Objects can be easily detected with pre-trained models.
<br><br></br> </br>
<p align="center">
  <img width="800" height="250" src="https://user-images.githubusercontent.com/48088166/67161857-28035980-f367-11e9-9277-091b35aadbcb.png"><br>
Figure 8 </br>
</p>

### 3.1.3. Visual SLAM (Image based environment mapping) <br>
Simultaneous Localization and Mapping (SLAM) can accurately determine the location of the user relative to the environment. Visual SLAM is a specific type of SLAM system that the trajectory of the platform and the location of all landmarks can be estimated online without any prior knowledge of the location. In the case of an algorithm that uses an image that must identify and track landmarks in each frame of the camera image, the requirements for the device (computing power) used are very strict. 
<br>
The framework is mainly composed of three modules as follows:
1. Initialization
1. Tracking
1. Mapping
<br></br>
<p align="left">
According to the purposes of applications the following two additional modules are also included in Visual SLAM algorithms:</p>

1. Relocalization
1. Global map optimization
<br></br>

Some vSLAM Algorithms:
* EKF-SLAM (EKF - Extended Kalman Filter) 
* FastSLAM algorithm which uses RBPFs (Rao-Blackwellised Particle Filters) 
* RGB-D SLAM which utilizes image and image depth (Kinect) [13].
* ORB-SLAM and ORB-SLAM2 for single images, stereo images (stereoscopic vision) and RGB-D cameras [14]. The algorithm
  utilizes the ORB (Oriented FAST and Rotated BRIEF) descriptor [15].
* LSD-SLAM an algorithm that generates depth maps from individual image frames without using landmarks [16]. 
* L-SLAM – an algorithm that reduces the dimensionality of FastSLAM algorithms [17]. 
<br></br><br></br>
## 3.2. Using Sensors for Environment Recognition
***

 The three main types of autonomous vehicle sensors are cameras, radar and lidar. Together, they provide the car with a visual effect of the surrounding environment and help it detect the speed and distance of nearby objects and their three-dimensional shape. Furthermore, sensors are called as inertial measurement unit helps to track the acceleration and position of the vehicle.<br></br><br></br>
 Radar (Radio Detection and Ranging) sensors has long been used in the automotive industry to determine the speed, range, and direction of movement of objects. Radar sensors complement camera vision during low visibility such as night driving and improve the detection capabilities of autonomous vehicles.<br></br><br></br>
 Lidars allow driverless cars to view 3D images of their surroundings. It provides shape and depth for the surrounding cars and pedestrians as well as the geographic area of the road. Moreover, like radar, it works well in low light conditions. By emitting an invisible laser at an alarming rate, the lidar sensor can draw detailed 3D images from the instantaneously bounced signal. These signals form a "point cloud" that represents the environment around the vehicle to enhance the safety and diversity of sensor data.<br></br> <br></br>
<p align="center">
  <img width="800" height="250" src="https://user-images.githubusercontent.com/48088166/67162009-cfcd5700-f368-11e9-8fb2-99eaeac440b1.png"><br>
Figure 9 </br>
</p> <br></br>
Therefore, a less advanced and relatively inexpensive set of devices such as ultrasonic sensor mounted on, for example, a car bumper (parking sensor) that measures the distance to an obstacle.<br></br>

### 3.2.1. Sensor Data Based on Environment Mapping (SLAM) <br />
SLAM always uses several different sensor types, and the functionality and limitations of the various sensor types have been the main drivers of the new algorithm. <br></br>
The SLAM algorithm can be classified by sensor type: <br></br>

**Radar:**
* GraphSLAM offline algorithm [18], based on constructing graphs and mapping environmental grid [19].
* Graph-Based  SLAM  based  on  constructing  graphs  and  finding  node configurations of minimal error [20].
* Real-Time  Radar  SLAM,  which  utilizes  FastSLAM  and  GraphSLAM, and which is performed within 45 milliseconds (IntelCore i7-3830K) [21]. 
<br></br>

**<p align="left">Lidar:</p>**

* ML-SLAM  (ML  –  Maximum  Likelihood)  based  on  maximum  likelihood estimation [22].
* Credibilist  SLAM  (or  C-SLAM)  [82]  based  on  TBM  (Transferable  Belief Model) [23]. 
* ICP-SLAM  [24]  which  utilizes  ICP  (Iteractive  Closest  Point)  method  of registering three-dimensional shapes[25]. 
* Google's  Cartographer  SLAM,  which  utilizes,  in  addition  to  a  lidar,  IMU (Inertial Measurement Unit) and images from cameras [26], [27].

The LOAM algorithm (Lidar Odometry And Mapping), which consists in using distance measurements made by a biaxial lidar moving in six degrees of freedom, is also used for environment mapping [28].

## 3.3 Detection, Classification and Tracking of Moving Objects in a 3D Environment (DATMO)
***

For an intelligent vehicle most important step is getting reliable perception of the surrounding environment. This is usually divided into two sub-tasks: simultaneous localization and mapping (SLAM) and transport detection and monitoring objects (DATMO).<br></br>
The purpose of SLAM is to provide the vehicle with a map consisting of static entities of the environment while DATMO uses that map to detect and track dynamic entities. [29]
<br></br>

<p align="center">
  <img width="800" height="450" src="https://user-images.githubusercontent.com/48088166/67162199-85e57080-f36a-11e9-99f2-294ca4093a89.png"><br>
Figure 10 </br>
</p>

## 3.4. Decision Making and Planning <br></br>
***
At the beginning self-driving vehicles were mostly semi-autonomous because their designed functions were typically limited to lane tracking, adaptive cruise control and a few other basic functions. A wider range of features were demonstrated in the 2007 DARPA Urban Challenge (DUC) [30]. Although the performance of self-driving vehicles was still far below the level of human drivers, this event shows the applicability of autonomous driving in urban environments and presents significant research challenges for autonomous driving.
<br></br>
### 3.4.1. DDM (Driving Decision Making)<br></br>

The Driving Decision Mechanism (DDM) is identified as the key technology to ensure safe driving of autonomous vehicles, which is primarily affected by vehicle status and road conditions. With the sensors, the autonomous vehicle can detect and collect traffic information, including vehicle conditions and road conditions in real time, to enter the data processing program designed for some data processing to obtain input variables of the DDM.<br></br>
Based on these input variables, DDM searches for relevant information and matches the exact driving decisions with the learning experience, and then transmits the decision order to the control system. These learning experiences refer to driving decision-making rules in DDM which are obtained by learning a large amount of actual driving experience. The control system then continues to operate the control actuators (including the steering system, pedals and automatic shifting).
<br></br>
<p align="center">
  <img width="600" height="250" src="https://user-images.githubusercontent.com/48088166/67162273-158b1f00-f36b-11e9-8aae-476f72f66c6e.png"><br>
Figure 11 </br>
</p> 

methods for decision making:
<br></br>
* Decision trees [31],[32] and diagrams [33].
* Partially Observable Markov Decision Processes (POMPD)[34].
* Machine learning: <br></br>
  * Support Vector Machine  Regression  (SVR) with  Particle Swarm Optimization (PSO)[35].
  * Markov Decision Processes (MPD) with Reinforcement Learning (RL)[36].
  * Deep Reinforcement Learning (DRL)[37].  
<br></br>
### 3.4.2 Mission Planning (Route planning) <br></br>
The route that the autonomous vehicle takes is called the route it plans. In order to find your own vehicle and determine the route on the map, you first need to apply GPS sensors and geographic location data. Additionally, there are solutions that use maps based on image semantics and 3D lidar data.<br></br>
Search algorithms (A *) are made with Lattice Planning and Reinforcement Learning. 
<br></br>
**A * (Star Search Algorithm)** -one of the algorithms used to find the shortest path.
<br></br> <br></br> 
**Lattice Planning** done by repeating the original path of the possible connection. Suitable for restricted environments, it can cause difficulties in evasive maneuvers.
<br></br><br></br> 
**Reinforcement learning** -is a behavioural-inspired machine learning approach that deals with the actions an object must take to obtain the highest rewards in the environment.
<br></br><br></br> 
**The behaviour planner** is responsible for making decisions to ensure that the vehicle follows any prescribed road rules and interacts with other agents in a routine, safe manner, while gradually evolving along the path of the mission planner.
<br></br><br></br> 
### 3.4.3. Control of the Vehicle Movement <br></br>
Control section sets the steering, speed and braking state of the vehicle.
<br></br><br></br>
**Classical Control Methods:** <br></br><br></br>
**Nonlinear control**, including tracking the trajectory of vehicle motion and maintaining the trajectory by manipulating the vehicle along a specified route.
<br></br><br></br>
Generally used controller structure in many applications is **Feedback-feedforward control**. This controller structure can reduce the negative effects of parameter changes, modelling errors and unnecessary interferences. And, also can change the transient behaviour of the system and the effects of measurement noise.
<br></br>
The most widely used feedback control method is PID (Proportional Integral Derivative) control. The steering control is based on the information of the lane tracking system. Driving results can be optimized by transferring results from the lane tracking system to other neural networks.
<br></br><br></br>
We can also use the model in the control application. The control method using system modelling to optimize the forward time interval is called **Model Predictive Control (MPC)** in the literature.
<br></br><br></br>
**Parallel autonomous systems** are providing additional security by taking on driver duties in dangerous situations. The parallel autonomous system can also take over the operation of the vehicle at the request of the driver.
<br></br><br></br>
### 3.4.4 Artificial Intelligence for Prediction <br></br>
In the Prediction part, the vehicles predict the behaviour of the particular vehicle or human being in its environment. It predicts the direction and speed of the vehicle. In this way, an autonomous vehicle can react to different events in advance. For this purpose, Recurrent Neural Network used.
<br></br> <br></br>
**Recurrent Neural Networks - Convolutional Neural Networks (CNN)** process information in specific image frames regardless of the information they have learned from previous frames. In addition, the RNN architecture supports memory so that it can benefit from past determinations when calculating future forecasts. Therefore, RNN provides a natural way to predict the next step.
<br></br>
<br></br>
# 4.Conclusion <br></br>

Self-Driving Cars use various kinds of technologies, sensors and algorithms to perceive the environment. These technologies and methods which to perform specific tasks (object recognition, mission-planning, decision-making, controlling) uses analytical algorithms and AI.<br></br>
Autonomous vehicles still can’t beat the human driving and it will absolutely take a long time to build a fully autonomous vehicle. It still has problems like ethical issues (trolley problem) and the rules of the driver's license test for such a driver for future. But today Self-driving cars constantly being developed. With the development of technology, many people and big company interested in this field.<br></br>
This literature review was aiming look deeper into the Self Driving Car algorithms and systems, so it does not provide a list of best algorithms for Self-Driving Cars. Because performance of the algorithms depends on:<br></br>
1. The computing power of the device that affects the speed at which the algorithm executes.
1. The type and quality of sensor depends on the size and purpose of the vehicle.

# 5.REFERENCES
[1] https://dergipark.org.tr/tr/download/article-file/614340<br>
[2] https://www.tekyolbilim.com/otonom-araclarin-tarihcesi/<br>
[3] https://www.businessinsider.com/google-car-project-history-2018-8 <br>
[4] Gregor R., Lutzeler M., Pellkofer M. Siedersberg K.-H, Dickmanns E. D.: EMS-Vision: A Receptual System for Autonomous Vehicles. Transactions on Intelligent Transportation Systems (3), nr 1. IEEE, 2002.<br>
[5] Cargegie Mellon University: Tartan Racing Technology. http://www.cs.cmu.edu/~tartanrace/tech.html [Retrieved: 30.08.2018].<br>
[6] Zhang B.: ELON MUSK: In 2 years your Tesla will be able to drive from New York to LA and find you. 2016. https://finance.yahoo.com/news/elon-musk-two-years-car-202858960.html [Retrieved: 30.08.2018].<br> 
[7] Hirz M., Walzel B.: Sensor and object recognition technologies for self-driving cars. Computer-Aided Design and Application. 2018. <br>
[8] Rasmussen C.: Grouping dominant orientations or Ill-structured road following. International Conference on Computer Vision and Pattern Recognition. IEEE, 2004.  <br>
[9] Miksik O.: Rapid Vanishing Point Estimation for General Road Detection. <br>
Proceedings – IEEE International Conference on Robotics and Automation. IEEE, 
2012. <br>
[10] Moon Y. Y., Geem Z. W., Han G. T.: Vanishing point detection for self-driving car 
using harmony search algorithms. Swarm and Evolutionary Computation. 2018. <br>
[11] http://homepages.inf.ed.ac.uk/rbf/HIPR2/hough.html <br>
[12] https://towardsdatascience.com/tutorial-build-a-lane-detector-679fd8953132 <br>
[13] Ebdres F., Hess J., Engelhard N.: An evaluation of the RGB-D SLAM system.
International Conference on Robotics and Automation. IEEE, 2012. <br>
[14] Mur-Artal E., Tardos J.D.: ORB-SLAM2: an Open-Source SLAM System for Monocular, Stereo and RGB-D Cameras. Transactions on Robotics PP (99). IEEE, 2016 <br>
[15] Rublee E., Rabaud V., Konolige K., Bradski G.: ORB: an efficient alternative to SIFT 
or SURF. http://www.willowgarage.com/sites/default/files/orb_final.pdf <br>
[16] Engel J., Shöps T., Cremers D.: LSD-SLAM: Large-Scale Direct Monocular SLAM. 
Computer Vision. ECCV, 2014.  <br>
[17] Petridis V., Zikos N.: L-SLAM: „Reduced dimensionality FastSLAM algorithms. The 
2010 International Joint Conference on Neutral Networks (IJCNN). 2010.  <br>
[18] Thrun S., Montemerlo M.: The GraphSLAM Algorithm with Applications to Large-Scale Mapping of Urban Structures. The International Journal of Robotics Research. 2006. <br>
[19] Colleens T., Colleens J. J., Ryan C.: Occupancy grid mapping: An empirical 
evaluation. Control & Automation. IEEE, 2007. <br>
[20] Shuster F., Keller C., Rapp M. Haueis M.: Curio C.: Landmark based radar slam using graph optimization. Intelligent Transportation Systems (ITSC). IEEE, 2016 <br>
[21] Shuster F., Keller C., Rapp M. Haueis M.: Curio C.: Landmark based radar slam using graph optimization. Intelligent Transportation Systems (ITSC). IEEE, 2016 <br>
[22] Thrun S., Burgard W., Fox D.: A real-time algorithm for mobile robot mapping with applications to multi-robot and 3D mapping. International Conference on Robotics and Automation. IEEE, 2000 <br>
[23] Smets P., Kennes R.: The transferable belief model. Artificial Inteligence (66), No. 2. Elsevier, 1994. <br>
[24] Mendes E., Koch P., Lacroix S.: ICP-based pose-graph SLAM. International Symposium on Safety, Security, and Rescue Robotics (SSRR). IEEE, 2016. <br> 
[25] Besl P. J., McKay H. D.: A method for registration of 3-D shapes,. IEEE PAMI (14), nr 2. IEEE, 1992 <br>
[26] Datta A.: Google releases SLAM tool Cartographer to open source community. Geospatial World, 2016.https://www.geospatialworld.net/blogs/google-open-sources-slam-tool-cartographer   <br> 
[27] Nuchter A., Bleier M., Schauer J., Janotta P.: Impoving Google’s Cartographer 3D Mapping by Continuous-Time SLAM. https://www.int-arch-photogramm-remote-sens-spatial-inf-sci.net/XLII-2-W3/543/2017/isprs-archives-XLII-2-W3-543-2017.pdf    <br> 
[28] Zhang J., Singh S.: LOAM: Lidar Odometry and Mapping in Real-time. Conference: Robotics: Science and Systems Conference. 2014.   <br> 
[29] https://lig-membres.imag.fr/aycard/html/Publications/2012/Azeem12.pdf   <br> 
[30] Buehler,M.;Iagnemma,K.;Singh,S. TheDARPAUrbanChallenge: AutonomousVehiclesinCityTrafﬁc;Springer: Berlin, Germany, 2009; Volume 56.   <br> 
[31] Olsson M.: Behavior Trees for decision-making in Autonomous Driving. 2016. 
http://www.diva-portal.org/smash/get/diva2:907048/FULLTEXT01.pdf   <br> 
[32] Hu M., Liao Y., Wang W.: Decision Tree-Based Maneuver Prediction for Driver Rear-
End Risk-Avoidance Behaviors in Cut-In Scenarios. Journal of Advanced 
Transportation. 2017.   <br> 
[33] Claussmann L., Carvalho A., Schildbach G.: A path planner for autonomous driving on 
highways using a human mimicry approach with binary decision diagrams. European 
Control Conference. 2015.   <br> 
[34] Ulbrich S., Mauerer M.: Probabilistic Online POMDP Decision Making for Lane 
Changes in Fully Automated Driving. 16th International IEEE Conference on 
Intelligent Transportation Systems (ITSC 2013). IEEE, 2013.   <br> 
[35] Zhang J., Liao Y., Wang S., Han J.: Study on Driving Decision-Making Mechanism of 
Autonomous Vehicle Based on an Optimized Support Vector Machine Regression. 
Applied Sciences. 2017.   <br> 
[36] Mueller M. A.: Reinforcement Learning: MDP Applied to Autonomous Navigation. 
2017. http://aircconline.com/mlaij/V4N4/4417mlaij01.pdf   <br> 
[37] Legrand N.: Deep Reinforcement Learning for Autonomous Vehicle Control among 
Human Drivers. 2017. https://ai.vub.ac.be/sites/default/files/thesis_legrand.pdf   <br> 
Figure 1 : https://medium.com/deep-learning-turkiye/otonom-araclardaki-derin-ogrenme-mantigi-nasil-calisir-9f0fb59ba0a5<br>
Figure 2 : https://www.synopsys.com/automotive/what-is-autonomous-car.html<br>
Figure 3 : https://towardsdatascience.com/tutorial-build-a-lane-detector-679fd8953132<br>
Figure 4 : http://homepages.inf.ed.ac.uk/rbf/HIPR2/hough.html<br>
Figure 5, 6 : https://towardsdatascience.com/tutorial-build-a-lane-detector-679fd8953132<br>
Figure 7 : https://www.mathworks.com/help/vision/ug/getting-started-with-semantic-segmentation-using-deep-learning.html<br>
Figure 8 : https://medium.com/deep-learning-turkiye/otonom-araclardaki-derin-ogrenme-mantigi-nasil-calisir-9f0fb59ba0a5<br>
Figure 9 : https://blogs.nvidia.com/blog/2019/04/15/how-does-a-self-driving-car-see/<br>
Figure 10 : https://lig-membres.imag.fr/aycard/html/Publications/2012/Azeem12.pdf<br>
Figure 11 : Article, Study on Driving Decision-Making Mechanism of Autonomous Vehicle Based on an Optimized Support Vector Machine Regression Junyou Zhang, Yaping Liao, Shufeng Wang  and Jian Han.