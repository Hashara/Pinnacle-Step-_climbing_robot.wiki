Welcome to the Pinnacle-Step-_climbing_robot wiki!

# Introduction
The goal of this project is to develop a fully autonomous robot that can ascend and descend the staircase. The robot is expected to start at the bottom of a staircase, climb to the top, turn around and come back.

# Features of the robot
* 	Rapidity-Ability to ascend and descend the staircase in less time
* 	Stability-Ability to move without falling
* 	Sensing-Ability to detect steps and avoid obstacles.
* 	Decision making-Ability to decide when to move, stop and turn

# Anatomy of the robot

The frame of the robot and its links are constructed using ½ inch PVC pipes and bends. It has a rear pair of links and a pair of front links, each consisted of two pipes connected in V-shape. The links are connected to a rectangular frame. Moving links are pivoted by stainless steel nails. The motors and wheels are connected at the end of each link, with the use of stainless steel hose clips. The electronic devices are mounted on a polystyrene board, which is fixed to the rectangular frame.

# Component used

* 	Arduino-Uno board
* 	Motor controller
* 	Ultrasonic sensor
* 	Breadboard
* 	Jumper wires
* 	Tire wheel
* 	6 V, 300 rpm DC motor
* 	7.4 V Lipo battery

# Physics within the robot
Aside from the horizontal movement of the robot, what was specially designed was the mechanism of which the robot ‘escalated’ itself upon meeting a step. Simple enough - it is the pushing force given by the rear wheels.  
Upon contact between the foremost pair of wheels and the vertical surface of the step, the upward frictional force due to its rotation + the force given from the rotating wheels behind, makes the V-shaped link rotate about its pivot. As a result, all four wheels of the front pair of links get contacted with that surface of the step. Then the front pair of links move up the step, landing on the upper surface, and in the meantime, the rear pair gets in contact with the vertical surface, then moves up. 
The motion of the climbing robot is similar to the gait of a leech

# Electronics in the heart of the robot
1.	Ultrasonic sensor 
It is like the eyes of the robot. The device continuously sends pulses of ultrasonic rays by an emitter and upon meeting an obstacle, the sensor picks the reflection, by which the distance to the obstacle is measured. 
 
2.	Arduino-Uno board  
The operations of motors are controlled by this microcontroller, by the program developed and uploaded to it using the embedded software installed on the PC. It also delivers power signals to the motor controller. 
 
3.	Motor controller
 The power to the motors is delivered through this controller. It also serves the purpose of alternating the directions of rotation of the motors. With the help of it, we managed to give power to motors in two separate sub-circuits - left and right. 
 
4.	7.4 V DC Power supply pack 
It was used to power up the Arduino board as well as the motors.
