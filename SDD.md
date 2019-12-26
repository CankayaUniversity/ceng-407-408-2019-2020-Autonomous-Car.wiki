# Autonomous Car Software Design Description Report (SDD)

| Büşra Nur BAHADIR, Zehra KASAP <br> Department of Computer Engineering, Cankaya University Dec 7, 2019 |
| --- |
## Table of contents <br />
* [1. Introduction](#1-introduction)
  * [1.1. Purpose](#11-purpose)
  * [1.2. Project Scope](#12-project-scope)
  * [1.3. Definitions, acronyms, and abbreviations (Glossary / Terminology)](#13-definitions-acronyms-and-abbreviations-glossary--terminology)
  * [1.4. Overview of the Document](#14-overview-of-the-document)
  * [1.5. Motivation](#15-motivation)
* [2. Architecture Design](#2-architecture-design)
  * [2.1. Description of Problem](#21-description-of-problem)
  * [2.2. Technologies Used](#22-technologies-used)
  * [2.3. Architecture Design of AutoCar ](#23-architecture-design-of-autocar) 
* [3. Environment](#3-environment)
  * [ 3.1. Modelling Environment ](#31-modelling-environment)
* [4. References](#4-references)

<br>

# 1. Introduction

This Software Design Description Report provides detailed information about the requirements of the AutoCar system software. This document includes the working principles of the proposed methods, and designs of the simulation.

## 1.1. Purpose
Our main purpose is "Increasing the survival rate of the patients or people on the emergency situations by clearing the emergency vehicle's way with adding emergency vehicle priority awareness feature to autonomous cars". We may cannot apply this project to our lives since generally people do not use autonomous cars today, but it may help to humans in the future when all cars on the roads become autonomous.
<br><br/>

## 1.2. Project Scope

On this project we aimed to add emergency vehicle priority awareness feature to autonomous cars. The autonomous car that we simulate will be able to detect the emergency vehicles, and their location and direction. The autonomous car will use visual information; therefore, it is required to have multiple cameras mounted on the vehicle.

Our system will include:

* Lane detecting and following 
* Object recognition and auto brake  
* Virtual drive assistant
* Route Planning
* Emergency vehicle priority awareness

Current autonomous cars already have the first four of these features. We will add fifth one as a new feature to autonomous cars.

To be able to success on this project our car at least needs to follow the lane, not hit objects on the road and let the emergency vehicle pass by changing lanes. Other features may change according to the possibilities of the simulator.

 <br></br>
## 1.3. Definitions, acronyms, and abbreviations (Glossary / Terminology)

| Terminology  | Definition |
| ------------- | ------------- |
| User  | A person who interacts with the system.  |
| SDD  | The report that provides an overview of system's design.  |
| Autonomous Driving | A control mode which a vehicle doesn't need a driver attention.  |
| Emergency Vehicle  | An emergency vehicle is any vehicle that is designated and authorized to respond to an emergency in a life-threatening situation [1].  |
| Vehicle Priority | When a vehicle with higher priority approaches, all other traffic must stop or move to the right side to allow the vehicles pass through.   |
| System  | System software is a type of computer program that is designed to run a computer's hardware and application programs [2].  |
| Control Unit  | The control unit (CU) is a component of a computer's central processing unit (CPU) that directs the operation of the processor [3].  |
| ADAS  | Advanced driver-assistance systems. |
| LIDAR  | Light Detection and Ranging, is a remote sensing method that uses light in the form of a pulsed laser to measure ranges (variable distances) to the Earth.[4] |
| GPS  | The Global Positioning System (GPS), originally NAVSTAR GPS, is a satellite-based radio navigation system owned by the United States government. [5] |

## 1.4. Overview of the Document

The remaining sections and their contents are listed below. 
Section 2 is the Architectural Design that defines the stage of project development. The subheading of this topic includes the identification and explanation of the problem and the technologies used. The architect details the general diagrams of the simulator program as a subtitle of the Design section. Sequence Diagram, Activity Diagram and Class Diagram. The continuation of section 2 includes the elaboration and detailed explanation of the project plan.
Section 3 Environment. In this section, we have detailed and demonstrated the tools in the simulation environment.

## 1.5. Motivation

In this project, we chose today's one of the most popular topic: Autonomous Vehicle. This project, which many engineers are curious about, was very suitable both for developing and keeping up with today's technology. We examined the studies on this subject. In order to keep up with this technology, we followed current developments and improved our knowledge on this field. Since we wanted to obtain more accurate results, we decided to use simulation environments rather than building the system with limited hardware. For this purpose, we have searched simulators and chose the most appropriate one which is 'Webots'. 'Webots' provides environment sound, radar sensor, Lidar sensor, map support etc.

# 2. ARCHITECTURE DESIGN

## 2.1 Description of Problem

Emergency vehicle priority is an important issue in the traffic. If we clear the way for emergency vehicles as quickly as possible, we can increase the survival rate of the patients or people on the emergency situations. Our project aiming to add vehicle priority awareness feature to autonomous cars. Of course, autonomous cars not common for today but in the future, everyone expected to use them.
 <br></br>

## 2.2 Technologies Used 

This software will be developed with Webots Simulator and its libraries for autonomous cars in Python.

## 2.3 Architecture Design of AutoCar

**2.3.1.1 Sequence Diagram**
<br><br/>

<p align="center">
  <img width="1900" height="600" src="https://user-images.githubusercontent.com/47923320/70381005-9b335000-1954-11ea-9f92-710881e6c9e8.jpg"><br>
Figure 1 Sequence Diagram of our project. </br>
</p>
<br></br>
Figure 1 shows sequence diagram of our project. The user gives order to voice assistant to choose the route and start it. After it starts Main controller handles everything by obtaining data from sensors and sends them to sub modules, takes necessarily actions.
<br></br>

<br><br/>

**2.3.1.2 Activity Diagram**
<br><br/>

<p align="center">
  <img width="600" height="400" src="https://user-images.githubusercontent.com/47923320/70380960-0af50b00-1954-11ea-9d94-4f65564999b0.jpg"><br>
Figure 2 Activity Diagram of our project. </br>
</p>
<br></br>
Figure 2 shows activity flows in our program. User gives order to system by voice assistant after system starts to run it tries to reach destination by itself.
<br></br>

<br><br/>

**2.3.1.3. Class Diagram**
<br><br/>

<p align="center">
  <img width="600" height="400" src="https://user-images.githubusercontent.com/47923320/71491722-70e1fd80-2843-11ea-89e4-e28d2da96d0d.jpg"><br>
Figure 3 Class Diagram of our project. </br>
</p>
<br></br>

**2.3.1.4. Database Diagram**
<br><br/>

<p align="center">
  <img width="600" height="400" src="https://user-images.githubusercontent.com/47923320/70818659-55a7d480-1de5-11ea-8827-ef0f3aac1ee7.jpg"><br>
Figure 4 Database Diagram of our project. </br>
</p>
<br></br>

In our Database we have ‘DataBag’, ‘Scenario’, ‘TrafficPrimitive’ and ‘Behavior’ tables to relate all the driving data. We don’t need prior knowledge of driving scenarios and primitives, but we need manually deﬁned several hypo-thetical scenario conditions.

## 2.3.2 Architecture Design of AutoCar

**2.3.2.1 Create Route**
<br><br/>

**Summary:** The user can select his/her location, determine the target position. With giving order by voice assistant. <br><br/>
**Actor:** User
<br><br/>
**Precondition:** The car must be connected to the Internet and keep the location settings open. 
<br><br/>
Basic Sequence:
1. The user calls voice assistant to start it.
1. The user tells desired destination location.
1. The user can select when to start travel.
1. The user can cancel the route.
<br><br/>
**Exception:**	
* Location error due to cellular data or another external factor. 
* Incorrect orientation if map information is out of date.
<br><br/>
**Post Conditions:** User must tell destination location information. <br><br/>
**Priority:** Medium

***

**2.3.2.2. Driving State** <br><br/>

**Summary:** The car will try to reach the destination. <br><br/>
**Actor:** None <br><br/>
**Precondition:** The car must be connected to the Internet and keep the location settings open. <br><br/>
Basic Sequence: <br><br/>
1.Start engine.
1. Follow the path to the destination.
1. Avoid collisions.
1. Consider traffic rules.
1. Clear the way if emergency vehicle approaches. <br><br/>
**Exception:** None	 <br><br/>
**Post Conditions:** Sensors need to work well.<br><br/>
**Priority:** High

***

**2.3.2.3. Change Direction** <br><br/>

**Summary:** The user can change the path with giving order by voice assistant. <br><br/>
**Actor:** User <br><br/>
**Precondition:** The car must be connected to the Internet and keep the location settings open. <br><br/>
Basic Sequence: <br><br/>
1. The user calls voice assistant to start it.
1. The user tells desired direction or lane.
1. The route will recalculate by system.
1. The car follows the new path. 
<br><br/>
**Exception:** If there is not such a lane (ex: one right lane when there is not exists.) or direction (ex: when user orders to turn left but there is no way.).
<br><br/>	 
**Post Conditions:** Sensors need to work well.
<br><br/>
**Priority:** Medium

***

**2.3.3 Project Plan** <br><br/>

In our work plan everything is clearly described from start and finish dates to owner of the work and given workday for the job. After every documentation finished, we had sprints. At the total we made 4 sprints. If there are any tasks which are not completed on the time, 2 extra days, which are weekends, have been reserved for the purpose of completing these tasks.
<br><br/>

<p align="center">
  <img width="1200" height="400" src="https://user-images.githubusercontent.com/47923320/70381107-eef26900-1955-11ea-8ba5-cf1194ef0e4b.png"><br>
Figure 5 Work Plan of our project. </br>
</p>
<br></br>

# 3. ENVIRONMENT 

## 3.1. Modelling Environment

In our project we will use simulation to be able to test our codes. Among of many self-driving simulators. Webots is a professional mobile robot simulation software package. It offers a rapid prototyping environment, that allows the user to create 3D virtual worlds with physics properties such as mass, joints, friction coefficients, etc. [6]. We chose Webots because it is cross platform, open source, supports many languages including Python and has environment sound. Its also provides tools as OpenStreeMap to create our own world and SUMO (Simulation of Urban MObility) interface to simulate traffic and sensors as LIDAR, radar, GPS etc.
 We will create emergency vehicle models in Blender and transfer them to Webots because its car assets are limited.
<p align="center">
  <img width="600" height="500" src="https://user-images.githubusercontent.com/47923320/70390029-26095e80-19d8-11ea-9e34-8784cefc643b.png"><br>
Figure 6 A car using LIDAR from sample Webots world. </br>
</p>
<br></br>

# 4. REFERENCES

* This document is written in GitHub flavored Markdown.
* IEEE Std 830™-1998(R2009) Recommended Practice for Software Requirements Specifications.

[1] https://en.wikipedia.org/wiki/Emergency_vehicle  <br></br>
[2] https://whatis.techtarget.com/definition/system-software  <br></br>
[3] https://en.wikipedia.org/wiki/Control_unit <br></br>
[4] https://oceanservice.noaa.gov/facts/lidar.html  <br></br>
[5] https://en.wikipedia.org/wiki/Global_Positioning_System  <br></br>
[6] https://cyberbotics.com/doc/guide/introduction-to-webots  <br></br>

