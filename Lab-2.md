# Introduction 

This is the wiki for Lab 2 for IOT Team 3.

Lab 2 goal is to interface and arduino based weather station with an MIT app builder application. Specifically, we need to be able to activate and deactivate a sensor via the application as well as render the data collected.

# Hardware Used
Arduino Yun RAV2 with board and usb connection to a laptop  
LCD Display  
Dust Sensor  
Light Sensor
Barometer sensor
Pulse Sensor
Temperature Sensor  
Android Phone

# Software Used
Arduino IO  
MIT app builder
  
# Workflow and Methods 
The first step was to connect all the sensors with Arduino Yun REV2 and make sure all sensors are functioning as expected.

## on/off UI
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/UI_sc1.png) 

## Circuit Diagram Images:
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_1.JPG)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_2.JPG)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_3.JPG)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_4.JPG)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_5.JPG)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_6.JPG)

# Video
Light, Temperature and Weather Sensor Video  
https://youtu.be/LRNOWx4hgHE

# Circuit Diagrams    
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/CircuitDiagram.png)

# What was explored
We attempted to tackle this lab using the MIT application, a raspberry pi and a motion sensor, but unfortunately, the MIT application does not have Raspberry Pi GPIO support at this time.

# What Couldn't Be Done
Due to extenuating circumstances the following could not be completed:
* Graphical Rendering of Data in MIT app (not supported)
* Physical Setup (Arduino with sensors lives in an ios only household)

# Conclusion 
With the help of this assignment, we are able to learn how to do followings:

1. Connect barometer sensor to Arduino.
2. Connect dust sensor to Arduino.
3. Connect light sensor to Arduino.
4. Connect temperature sensor to Arduino.
5. Connect UV sensor to Arduino.
6. Connect heart beat sensor to Arduino.
7. Display data collected from sensors on LCD.
8. Connect LED to indicate the sensor data(alert).
9. Connect wifi module to Arduino.
12. Turn on/off data transfer.
