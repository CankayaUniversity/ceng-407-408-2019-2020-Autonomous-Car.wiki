# Autonomous Car Literature Review (LR)

| Büşra Nur BAHADIR, Zehra KASAP <br> Department of Computer Engineering, Cankaya University Oct 20, 2019 |
| --- |
## Table of contents <br />
* [Abstract](#abstract-)
* [1. Introduction](#1-introduction-)
* [2. History of Self Driving Cars](#2history-of-self-driving-cars)
  * [2.1. The First Attempts to Automate Vehicle Control](#21-first-attempts-to-automate-vehicle-control-)
  * [2.2. The First Self Driving Car](#22-the-first-self-driving-car-)
  * [2.3. DARPA Grand Challenge](#23-darpa-grand-challenge-)
  * [2.4. DARPA Urban Grand Challenge](#24-darpa-urban-grand-challenge-)
  * [2.5. The First Self Driving Car Approved For Road Traffic ](#25-the-first-self-driving-car-approved-for-road-traffic-)
* [3. Solutions and Algorithms](#3solutions-and-algorithms)
  * [3.1. Camera Image for Environment Recognition](#31-camera-image-for-environment-recognition)
    * [3.1.1. Road (Traffic lane) Recognition](#311-road-traffic-lane-recognition-)
    * [3.1.2. Semantic Image Segmentation and Object Recognition](#312-semantic-image-segmentation-and-object-recognition)
    * [3.1.3. Visual SLAM (Image based environment mapping)](#313-visual-slam-image-based-environment-mapping-)
  * [3.2. Using Sensors for Environment Recognition](#32-using-sensors-for-environment-recognition)
    * [3.2.1. Sensor Data Based on Environment Mapping (SLAM)](#321-sensor-data-based-on-environment-mapping-slam-)
  * [3.3. Sensor Data Fusion](#33-sensor-data-fusion)
    * [3.3.1. Detection, Classification and Tracking of Moving Objects in a 3D Environment (DATMO)](#331-detection-classification-and-tracking-of-moving-objects-in-a-3d-environment-datmo)
  * [3.4. Decision Making and Planning](#34-decision-making-and-planning-)
    * [3.4.1. DDM (Driving Decision Making)](#341-ddm-driving-decision-making)
    * [3.4.2. Mission Planning (Route planning)](#342-mission-planning-route-planning-)
    * [3.4.3. Control of the Vehicle Movement](#343-control-of-the-vehicle-movement-)
    * [3.4.4. Artificial Intelligence for Prediction](#344-artificial-intelligence-for-prediction-)
* [4. Conclusion](#4conclusion-)
* [5. REFERENCES](#5references)

<br />

## Abstract
***

In recent years, autonomous vehicles which can travel without human intervention are the last point reached in the light of intelligent systems and can perform almost all tasks successfully in controlled environments. Road and traffic situation in autonomous vehicles are modelled with the help of communication systems and sensors, then the motion of the vehicle is designed by implementing various techniques and algorithms [1]. <br></br>
Autonomous vehicles are equipped with cameras, sensors and communication systems that enable them to produce enormous amounts of data. In this way, a lot of data will be produced to help the vehicle see, hear, and think while driving. According to Gartner, by 2020, 250 million cars will connect with each other and the surrounding infrastructure through various communication systems. <br></br>

On this project we aimed to add emergency vehicle priority awareness feature to autonomous cars. When an emergency vehicle approaches, all other traffic must stop or move to the right side to allow the emergency vehicles pass through. But today's autonomous cars don’t have sensors to recognize emergency vehicles. In order to solve this problem, we will use audio and light sensors. Firstly, our cars will check all lanes if one right side is available it will start driving from there to be able to balance the traffic on the all lanes. With audio sensors the vehicle will recognise sirens and with light sensor it will check if emergency vehicle is behind of the car and not on the opposite side of the road, with Doppler effect after emergency vehicle move away the car will return its previous lane. Furthermore, autonomous cars can be effective on recording video of the roads for security. Police Force can use these records to detect traffic rule violations. Military Force can use for delivering Humanitarian Aids to war zones and collecting informations with records.

# 1. Introduction
***

The most remarkable vehicle technology in today is undoubtedly autonomous vehicles. This technology, which will direct the future, is actively developing and being used in the world. In this part of our report we will include brief information about autonomous vehicle technology. <br></br>
Autonomous vehicles are automobiles that can move without any intervention by detecting the road, traffic flow and surrounding objects without the need of a driver with the help of the control system they have. These vehicles can detect objects around them by using technologies and techniques such as RADAR, LIDAR, GPS, Odometry, Computer Vision. <br></br>
The autopilot drive of autonomous vehicles starts briefly with the ultrasonic sensors on its wheels, detecting the positions of vehicles that are braking or parked, and data from a wide range of sensors are analysed with a central computer system and events such as steering control, braking and acceleration are performed. This event can only be described as a beginning. As the computer technologies are more accessible and cheaper the future of driverless cars becomes more achievable. Though still in its infancy, self-driving technology is becoming increasingly common and could radically transform our transportation system (and by extension, our economy and society). <br></br>

<p align="center">
  <img width="500" height="300" src="https://user-images.githubusercontent.com/48219924/67163565-335f8080-f379-11e9-8150-df5a5edc11d4.png"><br>
Figure 1 Shows Sensor Technologies on the Autonomous Car. </br>
</p>
<br></br>

The Self Driving Cars have 5 different levels of driving automation. <br></br>

**Level 0-**
At the level zero, there is no automation. All tasks have been done by the driver. <br></br>

**Level 1-**
At the level One, the vehicle has Driver Assistance but there is still need to a driver to do the primary tasks like accelerating, braking and monitoring. The vehicle can assist with simple functions for example braking a little bit more when you get too close to another car on the road. <br></br>

**Level 2-**
The Level Two, also known as Partial Automation, steering, acceleration functions assisted by the vehicle. The drivers disengaged from some of their tasks but must be ready to take control of the vehicle in the emergency situations. <br></br>

**Level 3-**
At the Level Three (Conditional Automation), most important improvement is the vehicle started to use sensors (LIDAR, Radar etc.) to control all monitoring of the it's environment. A Driver is still needed but on safety critical functions the vehicle can respond itself.
<br></br> 

**Level 4-**
At the Level Four (High Automation), besides to other levels features vehicle can determine when to change lanes, turn and use signals. But it cannot determine traffic congestion or merge onto the highway.
<br></br> 

**Level 5-**
The Level Five is Complete Automation. There is no need to a human driver to control any task of the vehicle. So, there is not a steering wheel, pedals or brakes. All tasks are handled by the vehicle's itself.
<br></br> 

With the increase in competition among firms in the automotive sector and the increase in the number of traffic accidents caused by driver error, investments in this field has increased and artificial intelligence has entered this field. Samples of autonomous vehicles are slowly released into traffic, and sales are scheduled to begin in 2020. <br></br>

**DRIVE AGX Pegasus -**
NVidia announced DRIVE AGX Pegasus which is an energy-efficient, high-performance AI computer for Level Five automation driverless car. Being an expert in software makes the company stand out. <br></br>

**Waymo -** 
Waymo, formerly known as Google Car, which is a small, cute prototype autonomous vehicle. The exact date for release and its cost is still unknown. The clearest information about the vehicle is that it is completely autonomous. It is said to be integrated with the Google Maps application that works better than most navigation systems. <br></br>

**Tesla -** 
Tesla is the first brand that comes to mind when it comes to electric cars, and it is now considered the best brand in autonomous driving technology.

<br></br><br></br>

# 2. History of Self Driving Cars 
***

With the improvements on the computer technologies in both hardware and software over time, development of self-driving vehicles increased rapidly. <br></br>

## 2.1. The First Attempts to Automate Vehicle Control
***

**1925,** Francis Houdina demonstrated the radio-controlled "American Wonder" for the first time. The American Wonder was a 1926 Chandler. It had a launcher on the tonneau and operated by a second car that follows it and emits a radio pulse captured by the transmitting antenna. The antenna was introducing the signal into the circuit breaker, which operated a small electric motor to guide each movement of the car. <br></br>

**1939,** General Motors introduced the idea of autonomous vehicle design for the first time at the "FUTURAMA" exhibition at the New York World's Fair.<br></br>

**1953,** RCA Labs successfully manufactured a miniature car that was guided and controlled by wires that were laid on the laboratory floor [2]. <br></br>

**1956,** The General Mobile Firebird II is equipped with receivers for detector circuits embedded in roadways.<br></br>

**1979,** Stanford Cart was able to move indoors without human intervention with using the image processing algorithm called as The Cart's Vision Algorithm. This algorithm was inspired by the Blocks World planning method and consisted of reducing the image to the edges but proved unsuitable for outdoor use with many complex shapes and colours [3]. <br></br>
 
## 2.2. The First Self Driving Car
***
In the 1984, the first truly autonomous and self-sufficient vehicle created with the help of Carnegie Mellon University's Navlab and ALV (Autonomous Land Vehicle) projects. The vehicle could speed on road with 31 kilometres per hour. In the 1986 they added obstacle avoidance mechanism and in the 1987 the vehicle could work in the day and night conditions.


## 2.3. DARPA Grand Challenge
***
On March 13, 2004 in the Mojave Desert region of the United States, DARPA (Defense Advanced Research Projects Agency) organized a prize competition for American autonomous vehicles which named as DARPA Grand Challenge to accelerate the development of autonomous driving technologies that can be applied to military needs. Any vehicles could complete the difficult desert route. So, $1 million prize went unclaimed.

The second Grand Challenge with $2 million prize was held in the desert Southwest near the California, Nevada state line, on October 8,2015. At the total five vehicles successfully completed the challenge. 

## 2.4. DARPA Urban Grand Challenge
***
On November 3, 2007 at the site of the Southern California Logistics Airport, in California the third autonomous car competition of the DARPA Grand Challenge has been organized with $2 million. The winner was Tartan Racing, a collaborative effort by Carnegie Mellon University and General Motors Corporation, with their vehicle "Boss", a heavily modified Chevrolet Tahoe [4].
The Boss used perceptual, planning and behavioural software to understand traffic conditions and decide on the way to the destination. The vehicle was equipped with various lasers, cameras and radars that allowed the planning of the route considering static and dynamic obstacles and moving objects. It is collected with algorithms used to find and recognize environmental information, lanes, parking limits, waypoints and more. In addition, algorithms have been applied to determine the dangerous behaviours of other drives. The most important features of the technology developed by the Tartan Racing team are: 
* Driving in accordance with the road traffic rules (considering the priority rules of crossing intersections)
* Detection and tracking other vehicles over long distances
* Finding parking spaces and parking itself
* Maintaining safe distance to followed vehicles
* Reacting to non-standard events (e.g. traffic jams) [5]

## 2.5. The First Self Driving Car Approved for Road Traffic
***
The Tesla Model S is an all-electric five-door lift back sedan, produced by Tesla, Inc., and introduced on June 22, 2012. As of April 23, 2019, the Model S Long Range has an EPA range of 370 miles (600 km), higher than any other battery electric car [6]. It also has Autonomous Driving option with software called Autopilot Firmware which offered the second level of automation. Also, it has features such as Enhanced Summon which is allows the car drive through a parking lot to find you without any help from a driver, and Sentry Mode to sense and record any suspicious activity around the car. <br></br>
This is a summary of the history of autonomous vehicles from past to present. Different companies are joining the sector day by day and some software is aimed to be open source and contribute to the sector. <br></br>

# 3. Solutions and Algorithms
***

This part of the report will include basic algorithms of digital image processing, decision algorithms and information storage which are used in autonomous vehicle systems. 
Developing a fully autonomous vehicle software requires a lot of knowledge and various proven solutions since numerous events may occur on the road, image diversity and different traffic rules in different countries. Almost all analysis algorithm and image processing can be used in autonomous vehicle systems. But, the number of algorithms is determined by the type of sensors used and limited by device capabilities. 

## 3.1. Camera Image for Environment Recognition
***

Cameras are eyes of the autonomous vehicles, used for recognition of traffic lanes, identification of objects and image-based environment mapping. In addition to cameras, radar sensors (insensitive to weather, dust and pollution) and more expensive laser sensors - lidars are used [7].

### 3.1.1. Traffic Lane Detection
***

The lines on the road indicate to the driver where the lane is and as a criterion for determining which direction the vehicle should travel and how the vehicle agent interacts harmoniously on the road. Identifying lanes on the road includes finding lines that are connected at one point. <br>

<p align="center">
  <img width="800" height="250" src="https://user-images.githubusercontent.com/48088166/67161427-191aa800-f363-11e9-8d63-3887a0eabd7d.png"><br>
Figure 2 Shows line recognition of Self Driving Car.
</p>

The VP (Vanishing Point) method for finding road in a desert, proposed by C. Rasmussen [8], consists in calculating the dominant orientations in image segments (image resolution 640 x 480 pixels divided into 72 segments), estimating the position of the point of convergence and tracking that point in subsequent image frames. The Rasmussen method, developed to recognize the road in a desert area, today plays an important role in detecting road lanes in an image [9] and forms the basis for more advanced algorithms [10]. 

Among of many approaches for lane tracking Hough Transform and Spatial CNN are most popular ones.

**Hough transform** <br>
<br>
The Hough transform is a technique which can be used to isolate features of a particular shape within an image. Because it requires that the desired features be specified in some parametric form, the classical Hough transform is most commonly used for the detection of regular curves such as lines, circles, ellipses, etc. [11]
 
<p align="center">
  <img width="600" height="100" src="https://user-images.githubusercontent.com/48088166/67161583-a6123100-f364-11e9-9ba7-b63bf2d336c1.png"><br>
Figure 3 Shows Hough Transform on a given frame.
</p>

**CNN and Spatial CNN** <br>
<br>

Although convolutional neural networks (CNNs) have proven to be effective methods for identifying lower image layers (e.g., edges, colour gradients) and deeper complex features and entities (e.g., object recognition), they are often having difficulties representing the "poses" of these features and entities (CNN is well suited for extracting semantics from raw pixels, but does not perform well when capturing spatial relationships such as rotation and translation relationships of pixels in a frame.). 
In a traditional layer-by-layer CNN, each convolutional layer receives input from its previous layer, performs convolution and nonlinear activation, and then sends the output to the next layer.
Spatial convolutional neural networks (SCNN) takes this one step further by treating the rows and columns of each feature map as "layers", applying the same process in turn, allowing pixel information to pass messages between neurons in the same layer.

<p align="center">
  <img width="600" height="200" src="https://user-images.githubusercontent.com/48088166/67161641-1de05b80-f365-11e9-8474-15a8e887640a.png"><br>
Figure 4 Shows how Spatial CNN works for Traffic Scene Understanding. </br>
</p>

SCNN is relatively new, published on 2018, but have already outperformed the likes of ReNet (RNN), MRFNet (MRF+CNN), much deeper ResNet architectures, and placed first on the TuSimple Benchmark Lane Detection Challenge with 96.53% accuracy [12]. 
<br><br>

<p align="center">
  <img width="800" height="200" src="https://user-images.githubusercontent.com/48088166/67161663-4ff1bd80-f365-11e9-8266-6e9a61304885.png"> <br>
Figure 5 Shows accuracy rates among architectures. </br>
</p>

### 3.1.2. Semantic Image Segmentation and Object Recognition
***

Segmentation is critical for image analysis tasks. Semantic segmentation describes the process of associating each pixel of an image with a category label, detects objects of a specific category, including people, road signs, and cars in complex images.
<br><br>
<p align="center">
  <img width="800" height="200" src="https://user-images.githubusercontent.com/48088166/67161736-09e92980-f366-11e9-8152-e19eff6c6f4a.png"><br>
Figure 6 Semantic Segmentation </br>
</p>

**R-CNN** <br> </br>
R-CNN is one of the Deep learning object detection algorithms based on CNN. Based on this, there is Faster R-CNN for faster object detection, and Mask R-CNN for faster object sample segmentation (image segmentation).
<br> </br>

**SSD (Single Shot MultiBox Detector)**
<br> </br>
SSD is a popular algorithm for object detection. Faster than R-CNN.
<br></br>

**YOLO (You Only Look Once)**
<br></br>
YOLO is an object detection algorithm that has recently become very popular. It is popular because it is much faster than other detection algorithms. You can use this algorithm to train any object you want to detect.
<br></br>

**TensorFlow Object Detection API**
<br></br>
TensorFlow simplifies object detection using a pre-trained object detection model. Objects can be easily detected with pre-trained models.
<br></br>

<p align="center">
  <img width="800" height="250" src="https://user-images.githubusercontent.com/48088166/67161857-28035980-f367-11e9-9277-091b35aadbcb.png"><br>
Figure 7 Object Detection on Self Driving Car </br>
</p>

### 3.1.3. Visual SLAM (Image based environment mapping)
***

Simultaneous Localization and Mapping (SLAM) can accurately determine the location of the user relative to the environment. Visual SLAM is a specific type of SLAM system that the trajectory of the platform and the location of all landmarks can be estimated online without any prior knowledge of the location. In the case of an algorithm that uses an image that must identify and track landmarks in each frame of the camera image, the requirements for the device (computing power) used are very strict. 
<br>
The framework is mainly composed of three modules as follows:
1. Initialization
1. Tracking
1. Mapping
<br></br>
<p align="left">
According to the purposes of applications the following two additional modules are also included in Visual SLAM algorithms:</p>

1. Re-localization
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

 The autonomous vehicles use three main type of sensors which are cameras, radar and lidar. Using all these sensors together provides the car a visual effect of the surrounding environment and help it detect the speed and distance of nearby objects and their three-dimensional shape. Furthermore, sensors are called as inertial measurement unit helps to track the acceleration and position of the vehicle. <br></br><br></br>
 Radar (Radio Detection and Ranging) sensors has long been used in the automotive industry to determine the speed, range, and direction of movement of objects. Radar sensors complement camera vision during low visibility such as night driving and improve the detection capabilities of autonomous vehicles. <br></br><br></br>
By emitting an invisible laser at an alarming rate, the LIDAR (Light Detection and Ranging) sensors can draw detailed 3D images from the instantaneously bounced signal. These signals form a "point cloud" that represents the environment around the vehicle to enhance the safety and diversity of sensor data.
The LIDAR provides driverless cars a 360-degree view 3D images of their surroundings, shape and depth for the surrounding cars and pedestrians and finally the geographic area of the road. Moreover, like radar, it works well in low light conditions. <br></br> <br></br>
<p align="center">
  <img width="800" height="250" src="https://user-images.githubusercontent.com/48088166/67162009-cfcd5700-f368-11e9-8fb2-99eaeac440b1.png"><br>
Figure 8 Point Cloud with LIDAR</br>
</p> <br></br>
Therefore, a less advanced and relatively inexpensive set of devices such as ultrasonic sensor mounted on, for example, a car bumper (parking sensor) that measures the distance to an obstacle. <br></br>

### 3.2.1. Sensor Data Based on Environment Mapping (SLAM)
***

SLAM always uses several different sensor types, and the functionality and limitations of the various sensor types have been the main drivers of the new algorithm. <br></br>
The SLAM algorithm can be classified by sensor type: <br></br>

**Radar:**
* GraphSLAM offline algorithm [18], based on constructing graphs and mapping environmental grid [19].
* Graph-Based SLAM based on constructing graphs and finding node configurations of minimal error [20].
* Real-Time Radar SLAM, which utilizes FastSLAM and GraphSLAM, and which is performed within 45 milliseconds (IntelCore i7-3830K) [21]. 
<br></br>

**<p align="left">LIDAR:</p>**

* ML-SLAM (ML – Maximum Likelihood) based on maximum likelihood estimation [22].
* Credibilist SLAM (or C-SLAM) [23] based on TBM (Transferable Belief Model) [24]. 
* ICP-SLAM [25] which utilizes ICP (Iteractive Closest Point) method of registering three-dimensional shapes [26]. 
* Google’s Cartographer SLAM, which utilizes, in addition to a lidar, IMU (Inertial Measurement Unit) and images from cameras [27], [28].

The LOAM algorithm (Lidar Odometry And Mapping), which consists in using distance measurements made by a biaxial lidar moving in six degrees of freedom, is also used for environment mapping [29].

## 3.3. Sensor Data Fusion
***
Sensor data fusion helps combining data which delivered from multiple sensor sources and gives better information accuracy than using these sources individually. <br></br>
<p align="center">
  <img width="500" height="300" src="https://user-images.githubusercontent.com/47923320/67780223-d6e61a80-fa76-11e9-9e41-9a5cbafb8634.jpg"><br>
Figure 9 Multiple Sensor Perception System </br>
</p>
For merging multiple sensor data Kalman Filter algorithm (One of the most popular fusion algorithm) has been used since the date when it invented in 1960 by Rudolph Kalman. This algorithm also known as linear quadratic estimation (LQE), uses measurement series of a dynamic system which are observed over time, handles noise and other inaccuracies with producing unknown variables to give more accurate results by estimating a joint probability distribution over the variables for each timeframe. For example, multiple sensors can give different distance value of an object. Kalman Filter allows us to estimate real distance value with better accuracy.
<p align="center">
  <img width="500" height="400" src="https://user-images.githubusercontent.com/47923320/67780489-3512fd80-fa77-11e9-9ee7-610721bf6bef.png"><br>
Figure 10 Kalman Filter Circle</br>
</p>

### 3.3.1. Detection, Classification and Tracking of Moving Objects in a 3D Environment (DATMO)
***

Getting reliable perception of the surrounding environment is most important step of building an intelligent vehicle.
This step is usually divided into two sub-tasks: simultaneous localization and mapping (SLAM) and transport detection and monitoring objects (DATMO). <br></br>
The purpose of SLAM is to provide the vehicle with a map consisting of static entities of the environment while DATMO uses that map to detect and track dynamic entities. [30]
<br></br>

<p align="center">
  <img width="800" height="300" src="https://user-images.githubusercontent.com/47923320/67780928-d601b880-fa77-11e9-9ab2-28a247737c8e.png"><br>
Figure 11 Experimental results showing the detection, classification and tracking of moving objects</br>
</p>

## 3.4. Decision Making and Planning
***
At the beginning self-driving vehicles were mostly semi-autonomous because their designed functions were typically limited to lane tracking, adaptive cruise control and a few other basic functions. A wider range of features were demonstrated in the 2007 DARPA Urban Challenge (DUC) [31]. Although the performance of self-driving vehicles was still far below the level of human drivers, this event shows the applicability of autonomous driving in urban environments and presents significant research challenges for autonomous driving.
<br></br>
### 3.4.1. DDM (Driving Decision Making)
***

The Driving Decision Mechanism (DDM) is identified as the key technology to ensure safe driving of autonomous vehicles, which is primarily affected by vehicle status and road conditions. With the sensors, the autonomous vehicle can detect and collect traffic information, including vehicle conditions and road conditions in real time, to enter the data processing program designed for some data processing to obtain input variables of the DDM. <br></br>
Based on these input variables, DDM searches for relevant information and matches the exact driving decisions with the learning experience, and then transmits the decision order to the control system. These learning experiences refer to driving decision-making rules in DDM which are obtained by learning a large amount of actual driving experience. The control system then continues to operate the control actuators (including the steering system, pedals and automatic shifting).
<br></br>
<p align="center">
  <img width="600" height="250" src="https://user-images.githubusercontent.com/47923320/67781042-f7fb3b00-fa77-11e9-88ec-7a91799c0889.png"><br>
Figure 12 Schematic architecture of the driving decision-making process of autonomous vehicle. DDM: Driving Decision-making Mechanism. </br>
</p> 

methods for decision making:
<br></br>
* Decision trees [32],[33] and diagrams [34].
* Partially Observable Markov Decision Processes (POMPD) [35].
* Machine learning: <br></br>
  * Support Vector Machine Regression (SVR) with Particle Swarm Optimization (PSO)[36].
  * Markov Decision Processes (MPD) with Reinforcement Learning (RL) [37].
  * Deep Reinforcement Learning (DRL) [38].  
<br></br>
### 3.4.2. Mission Planning (Route planning)
***

The route that the autonomous vehicle takes is called as the route plans. In order to find your own vehicle and determine the route on the map, you first need to apply GPS sensors and geographic location data. Additionally, there are solutions that use maps based on image semantics and 3D lidar data. <br></br>

Search algorithms are made with Lattice Planning and Reinforcement Learning. 
<br></br>

**A * (Star Search Algorithm)** -one of the algorithms used to find the shortest path.
<br></br>

**Lattice Planning** done by repeating the original path of the possible connection. Suitable for restricted environments, it can cause difficulties in evasive maneuvers.
<br></br>

**Reinforcement learning** -is a behavioural-inspired machine learning approach that deals with the actions an object must take to obtain the highest rewards in the environment.
<br></br>

**The behaviour planner** is responsible for making decisions to ensure that the vehicle follows traffic rules and interacts with other agents in a routine, safe manner, while gradually evolving along the path of the mission planner.
<br></br>

### 3.4.3. Control of the Vehicle Movement
***

Control section sets the steering, speed and braking state of the vehicle.
<br></br>

**Classical Control Methods:** <br></br>

**Nonlinear control**, including tracking the trajectory of vehicle motion and maintaining the trajectory by manipulating the vehicle along a specified route.
<br></br>

Generally used controller structure in many applications is **Feedback-feedforward control**. This controller structure can reduce the negative effects of parameter changes, modelling errors and unnecessary interferences. Additionally, it can change the transient behaviour of the system and the effects of measurement noise.
<br></br>

The most widely used feedback control method is PID (Proportional Integral Derivative) control. The steering control is based on the information of the lane tracking system. Driving results can be optimized by transferring results from the lane tracking system to other neural networks.
<br></br>

We can also use the model in the control application. The control method using system modelling to optimize the forward time interval is called as **Model Predictive Control (MPC)** in the literature.
<br></br>

**Parallel autonomous systems** are providing additional security by taking on driver duties in dangerous situations. The parallel autonomous system can also take over the operation of the vehicle at the request of the driver.
<br></br>

### 3.4.4. Artificial Intelligence for Prediction
***

In the Prediction part, the vehicles predict the behaviour of the vehicle or human being in its environment. It predicts the direction and speed of the vehicle. In this way, an autonomous vehicle can react to different events in advance. For this purpose, Recurrent Neural Network used.
<br></br> 

**Recurrent Neural Networks - Convolutional Neural Networks (CNN)** process information in specific image frames regardless of the information they have learned from previous frames. In addition, the RNN architecture supports memory so that it can benefit from past determinations when calculating future forecasts. Therefore, RNN provides a natural way to predict the next step.
<br></br>


# 4. Conclusion 
***

Self-Driving Cars are one of the most important and interesting technology of the future. These cars using various kinds of sensors, analytical algorithms and AI to perform specific tasks (object recognition, mission-planning, decision-making, controlling) and perceives their environment. <br></br>
With today’s technology fully autonomous cars couldn't invented yet and big companies spending so many investments for be able to constantly develop it. And Autonomous cars still have problems like ethical issues (Trolley dilemma, is killing one person to save five people is wrong or not.) and what will be the rules of the driver's license test for such a driver for future. <br></br>
This literature review was aiming look deeper into the Self Driving Car algorithms and systems, so it does not provide a list of best algorithms for Self-Driving Cars. Because performance of the algorithms depends on:<br></br>
1. The computing power of the device that affects the speed at which the algorithm executes.
1. The type and quality of sensor depends on the size and purpose of the vehicle. <br></br>

We aimed to add emergency vehicle priority awareness feature to autonomous cars. In our project, we plan to use Artificial Intelligence, Machine Learning, Image Processing, video coding methods and test the results in simulation environment. The Autonomous Vehicle Drive Simulator that we will use need to provide us to simulate sensors such as Lidar, GPS, radar and gives potential sensor outputs, with these outputs and by trying out possible traffic scenarios we will improve the software that we will make.

According to these outputs from sensors and cameras, our primary targets are;
Lane tracking system with Hough Transform and Spatial CNN,
Identifying objects and traffic signs with Object Identification and Semantic Image Segmentation methods,
With voice recognition, the approaching emergency vehicle will be detected and with the Doppler Effect and camera data, it will determine the direction and the geographical position of the vehicle. It will calculate the possible movement of the surrounding vehicles with data fusion algorithms and use Machine Learning algorithms for planning, control mechanism. <br></br>

# 5. REFERENCES
[1] https://dergipark.org.tr/tr/download/article-file/614340 <br>
[2] https://en.wikipedia.org/wiki/Self-driving_car <br> 
[3] http://cyberneticzoo.com/cyberneticanimals/1960-stanford-cart-american/ <br>
[4] https://en.wikipedia.org/wiki/DARPA_Grand_Challenge <br> 
[5] Cargegie Mellon University: Tartan Racing Technology. http://www.cs.cmu.edu/~tartanrace/tech.html [Retrieved: 30.08.2018]. <br>
[6] https://en.wikipedia.org/wiki/Tesla_Model_S <br> 
[7] Hirz M., Walzel B.: Sensor and object recognition technologies for self-driving cars. Computer-Aided Design and Application. 2018. <br>
[8] Rasmussen C.: Grouping dominant orientations or Ill-structured road following. International Conference on Computer Vision and Pattern Recognition. IEEE, 2004.  <br>
[9] Miksik O.: Rapid Vanishing Point Estimation for General Road Detection. <br>
Proceedings – IEEE International Conference on Robotics and Automation. IEEE, 
2012. <br>
[10] Moon Y. Y., Geem Z. W., Han G. T.: Vanishing point detection for self-driving car 
using harmony search algorithms. Swarm and Evolutionary Computation. 2018. <br>
[11] http://homepages.inf.ed.ac.uk/rbf/HIPR2/hough.html <br>
[12] https://towardsdatascience.com/tutorial-build-a-lane-detector-679fd8953132 <br>
Ebdres F., Hess J., Engelhard N.: An evaluation of the RGB-D SLAM system.
[13] International Conference on Robotics and Automation. IEEE, 2012. <br>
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
[23] Trehard C., Pollard E., Bradai B., Nashashibi F.: Credibilist SLAM Performances with Different Laser Set-ups. 13th Interational Conference on Control, Automation, Robotics and Vision (ICARCV). 2014.
[24] Smets P., Kennes R.: The transferable belief model. Artificial Inteligence (66), No. 2. Elsevier, 1994. <br>
[25] Mendes E., Koch P., Lacroix S.: ICP-based pose-graph SLAM. International Symposium on Safety, Security, and Rescue Robotics (SSRR). IEEE, 2016. <br> 
[26] Besl P. J., McKay H. D.: A method for registration of 3-D shapes, IEEE PAMI (14), nr 2. IEEE, 1992 <br>
[27] Datta A.: Google releases SLAM tool Cartographer to open source community. Geospatial World, 2016.https://www.geospatialworld.net/blogs/google-open-sources-slam-tool-cartographer   <br> 
[28] Nuchter A., Bleier M., Schauer J., Janotta P.: Impoving Google’s Cartographer 3D Mapping by Continuous-Time SLAM. https://www.int-arch-photogramm-remote-sens-spatial-inf-sci.net/XLII-2-W3/543/2017/isprs-archives-XLII-2-W3-543-2017.pdf    <br> 
[29] Zhang J., Singh S.: LOAM: Lidar Odometry and Mapping in Real-time. Conference: Robotics: Science and Systems Conference. 2014.   <br> 
[30] https://lig-membres.imag.fr/aycard/html/Publications/2012/Azeem12.pdf   <br> 
[31] Buehler, M.; Iagnemma, K.; Singh, S. TheDARPAUrbanChallenge: AutonomousVehiclesinCityTrafﬁc;Springer: Berlin, Germany, 2009; Volume 56.   <br> 
[32] Olsson M.: Behavior Trees for decision-making in Autonomous Driving. 2016. 
http://www.diva-portal.org/smash/get/diva2:907048/FULLTEXT01.pdf   <br> 
[33] Hu M., Liao Y., Wang W.: Decision Tree-Based Maneuver Prediction for Driver Rear-
End Risk-Avoidance Behaviors in Cut-In Scenarios. Journal of Advanced 
Transportation. 2017.   <br> 
[34] Claussmann L., Carvalho A., Schildbach G.: A path planner for autonomous driving on 
highways using a human mimicry approach with binary decision diagrams. European 
Control Conference. 2015.   <br> 
[35] Ulbrich S., Mauerer M.: Probabilistic Online POMDP Decision Making for Lane 
Changes in Fully Automated Driving. 16th International IEEE Conference on 
Intelligent Transportation Systems (ITSC 2013). IEEE, 2013.   <br> 
[36] Zhang J., Liao Y., Wang S., Han J.: Study on Driving Decision-Making Mechanism of 
Autonomous Vehicle Based on an Optimized Support Vector Machine Regression. 
Applied Sciences. 2017.   <br> 
[37] Mueller M. A.: Reinforcement Learning: MDP Applied to Autonomous Navigation. 
2017. http://aircconline.com/mlaij/V4N4/4417mlaij01.pdf   <br> 
[38] Legrand N.: Deep Reinforcement Learning for Autonomous Vehicle Control among 
Human Drivers. 2017. https://ai.vub.ac.be/sites/default/files/thesis_legrand.pdf   <br> 
Figure 1: https://medium.com/deep-learning-turkiye/otonom-araclardaki-derin-ogrenme-mantigi-nasil-calisir-9f0fb59ba0a5<br>
Figure 2: https://towardsdatascience.com/tutorial-build-a-lane-detector-679fd8953132<br>
Figure 3: http://homepages.inf.ed.ac.uk/rbf/HIPR2/hough.html <br>
Figure 4, 5: https://towardsdatascience.com/tutorial-build-a-lane-detector-679fd8953132<br>
Figure 6: https://www.mathworks.com/help/vision/ug/getting-started-with-semantic-segmentation-using-deep-learning.html <br>
Figure 7: https://medium.com/deep-learning-turkiye/otonom-araclardaki-derin-ogrenme-mantigi-nasil-calisir-9f0fb59ba0a5<br>
Figure 8: https://blogs.nvidia.com/blog/2019/04/15/how-does-a-self-driving-car-see/ <br>
Figure 9: https://www.researchgate.net/profile/Jelena_Kocic3/publication/329153240/figure/fig2/AS:696154882842627@1542987666684/Multiple-sensor-perception-system-28.ppm<br>
Figure 10: https://medium.com/@wilburdes/sensor-fusion-algorithms-for-autonomous-driving-part-1-the-kalman-filter-and-extended-kalman-a4eab8a833dd <br>
Figure 11: https://lig-membres.imag.fr/aycard/html/Publications/2012/Azeem12.pdf<br>
Figure 12: Article, Study on Driving Decision-Making Mechanism of Autonomous Vehicle Based on an Optimized Support Vector Machine Regression Junyou Zhang, Yaping Liao, Shufeng Wang and Jian Han.

