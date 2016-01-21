# Statement of problems the project address

In robotics, the detection of physical 3D environment has been especially treated using very sophisticated sensors such as scanning laser range finders or cameras coupled to the infrared. These types of detection are very expensive for the former and heavy in terms of treatment for the latter. They are not adaptable to all robotic systems. Indeed, the dense stream of data provided by a camera includes unnecessary mapping information. The result provided a 3D environment very accurate, giving us many details. We believe these solutions give us too much information, and they can not be processed by on-board systems, such as robots, which have another function mapping. For example, a rolling platform for domestic surveillance might work by 3D mapping: This solution would have an overall vision of the place to watch without having any blind spot. Our targets are robots that might need to know about their 3D environment but which do not benefit from computing resources and sufficient memory to accept these mapping solutions.

# The project's objectives

Our goal is to build a system to obtain a 3D mapping of an interior space. This system will be controlled by the OS ROS robotics which allows us to obtain a modular and easily implementable solution on another robot. We want our solution to make the detection of its space by standing still. The idea is to determine the physical dimensions of a fixed space. The accuracy of our results depends on how many steps our system will take in this space. if we do more measurements, calculations will take more time. The number of measurements is limited by the pitch angle of our pole motor as well as that of our booster. We must therefore choose the hardware components that will provide satisfactory precision compared to the space we want to map. Our solution will form a fixed structure looking like a small turret capable of directing the laser in three dimensional space. It must be stable, to avoid disruptions caused by the movements of the motor. We will do it as small as possible so that it is easily implementable on another system.

# Tools
## ROS

Robot Operating System (ROS) is a collection of software frameworks (Robotics middleware) for robots. ROS provides standard operating system services such as hardware abstraction, control of low-level devices, setting work of commonly used features, the transmission of messages between the processes, and the package management.

## WIFI

The Wi-Fi is already in place with any GNU / Linux ARM. Moreover, ROS runs natively on the Ethernet protocol. We bought a router in order to have our own WiFi.

## RaspberryPi

This card is very full, it allows us to do many things, as well as the upper low. In addition, network management is already implemented by the OS. We have to go on a RPi 2 Model B because its characteristics are those that suit us the most: 
CPU: 900 MHz quad ARM Cortex-A7 (ARM v7) 
Memory (SDRAM): 1 GB 
Number of USB 2.0 ports: 4 
Network Connectivity : RJ45 port 
Maximum consumption measured: 350 mA Weight: 45 g

## Hardware

Regarding the engine, we have set some constraints. The first was explained in the section on objectives. It concerns the pitch angle. Indeed, we want a satisfactory accuracy in our mapping, we must have a small angle measurement to stick to our goals. However, it is also necessary that these measurements are made in less than 3 minutes to not interfere with the user duration. The second constraint relates to the weight supported by the engine. The whole structure will rest on, so we choose the material according to its holding torque: it had to be high enough to support all the other components. We therefore chose an engine that meets these requirements: 
Engine 23HS41-1804S