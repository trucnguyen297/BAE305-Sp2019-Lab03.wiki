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
* Simulation: Series Circuit 
1. Open PartSim.com
2. Create a new project.
3. Create the circuit below. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/Lab3_Circuit1.jpg)

4. Click run. 
5. Open the report tab.
6. Record voltages and currents for the requested in the table below in the Simulated Column.

* Build: Series Circuit 
1. Grab a DC voltage source, a breadboard, some wires, and the resistors valued 1K, 2.2K, and 5.1K.
2. Wire the circuit as shown 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/Circuit1.jpg)

3. Set the voltage to the given voltage.
4. Grab a digital multimeter. Make sure that the settings are set to measure voltage! 
5. Measure the voltages across the components listed in the table above under measured currents. Make sure to measure the voltages by placing the DMM probes on either side of the component while still connected to the circuit.

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/VoltageDMM.jpg)
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/VoltageCurrent1.jpg)

6. Repeat for current. Make sure that the settings and wires are set to measure current! Also, make sure that you measure current by creating a break in the circuit and putting probes on either end of the break. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/CurrentDMM.jpg)
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/CurrentCircuit1.jpg)

* Simulation: Parallel Circuit 
1. Open Partsim.com
2. Create a new project
3. Create the circuit below.

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/Lab3_Circuit2.jpg)

4. Click run.
5. Open the report tab. 
6. Record voltages and currents for the requested in the table below in the Simulated Column. 

* Build: Parallel Circuit
1. Grab a DC voltage source, a breadboard, some wires, and the resistors valued 4.7K, 220, 6.8K, 10K, 2.2K, 470K, 3.3K, and 1K.
2. Wire the circuit as shown.

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/Circuit2.jpg)

3. Set the voltage to the given voltage
4. Grab a digital multimeter. Make sure that the settings are set to measure voltage! 
5. Measure the voltages (KVL) across the components listed in the table above under measured currents. Make sure to measure the voltages by placing the DMM probes on either side of the component while still connected to the circuit.

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/VoltageDMM.jpg)
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/VoltageCircuit2.jpg)

6. Repeat for current (KCL). Make sure that the settings and wires are set to measure current! Also, make sure that you measure current by creating a break in the circuit and putting probes on either end of the break. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/CurrentDMM.jpg)
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/CurrentCircuit2.jpg)

* Part 3 - Potentiometer

Think and work through the questions provided and fill out the table below.

* Part 4 -TinkerCAD
1. Login and open TinkerCAD circuits.
2. Start a simulation. 
3. Open the components drop down.
4. Click Starters.
5. Click Arduino
6. Select Blink
7. Find and run the starter analog input. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/Part4.jpg)

# Test Equipment
* Digital Multimeter (for build testing)
* Partsim (for simulation testing)

# Test Procedures
Referred to Assembly Procedure.

# Test Results
Part 1: Note that the measured currents are not correct due to a blown fuse in the digital multimeter. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/Circuit%201,%20result%201.png?raw=true)
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab03/master/Circuit%201%2C%20result%202.png)

Part 2: The first table is for KCL and the second table is for KVL. 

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
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab03/blob/master/Work.jpg)