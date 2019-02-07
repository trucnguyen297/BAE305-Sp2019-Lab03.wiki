# Lab 3 - Circuit Analysis-KVL, KCL, Simulation

# By: Kayla Danicki and Truc Nguyen
# Summary
The lab of this goal was to use simulation software and physical components to verify Kirchhoff's Voltage Law (KVL) and Kirchoff's Current Law (KCL). Through the use of both methods, the results of the KVL and the KCL should be the same. Also, the goal was to apply Thevenin's theorem and the superposition theorem to analyze electrical circuits.  
# Materials
* Access to Partsim
* DC Voltage Source 
* Breadboard
* Wires
* Listed Values Resistors
* Digital Multimeter (DMM)
# Assembly Procedures
Provide basic summary of steps performed in lab (Do not copy and paste from lab assignment.) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.
1. This is step 1.
2. This is step 2.
3. This is step 3.
I am now including an image as an example: 
![](https://github.com/joedvorak/BAE305-Sp19-Lab1/blob/master/Repository%20Creation.png)
# Test Equipment
List multimeters and other equipment used for testing and creating results.
# Test Procedures
Referred to Assembly Procedure
# Test Results
Part 1:

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/Circuit%201,%20result%201.png?raw=true)
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab03/master/Circuit%201%2C%20result%202.png)

Part 2:

![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab03/master/Circuit%202%2C%20result%201a.png)
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab03/master/Circuit%202%2C%20result%202.png)

# Discussion
While conducting part 1 and using the Current DMM, we ran into some problems that the Current DMM was dis-functioning with us realizing. This is why there are quite big gap and consistent measured current running through each resistors in circuit 1. 
* Part 1: Question 1: Currents entering and leaving a node:

I2 = I3, I7 = I8 

I1 = I2 + I4 + I5 

I5 = I6 + I7
* Part 2: Question 2: Voltages drop in each branch:

V23 = V2 + V3

V23 = V4

V78 = V7 + V8

V78 = V6

Other branches do not have the same voltage because of voltage drop at each resistors it goes through.     
* Part 3:
When the sensor reads 3.63V, the sensor resistance is 14291.339 Ohm.
When the sensor reads 0.354V, the sensor resistance is 1393.7 Ohm.
When the sensor reads 1.09V, the sensor resistance is 4291.134 Ohm.
If the maximum current for the sensor is 0.4 mA, the sensor still can work with circuit. Maximum current for this circuit is 0.254 mA.
