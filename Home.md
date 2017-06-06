# Welcome to the A2Steam-Sensor-System wiki!

More about this project: http://wovenwind.wixsite.com/woven-wind/a2-steam-project

## System Overview

The overall goal of the sensing system is to provide wind turbine and weather metrics to the students of A2Steam Elementary School. The sensor system consists of three sensors: an anemometer for wind speed, a hall-effect sensor for blade speed and a temperature sensor.

![](https://github.com/hsiehju/A2Steam-Sensor-System/blob/master/docs/sensor_diagram.png)

The Arduino and breadboard in the system are located in the nacelle of the wind turbine
contained in a plastic box. The temperature sensor is inside the wind turbine near a corner. The
hall-effect sensor is attached to the shaft of the transmission and to the floor of the nacelle. The
anemometer wires exit out of the nacelle into the pole and leave out of a hole 3 feet below the
nacelle. The anemometer is mounted onto a rod connected to the structure in order to measure
accurate wind speed. All sensors will be powered by the 5V (VCC) of the Arduino and attached
to the ground of the Arduino. The Arduino also has Ethernet capabilities that allows it to push
data to our website hosted on a Raspberry Pi. The Arduino in the nacelle will be powered over POE (Power over
Ethernet). We will use a POE splitter to draw the 12V power line from the Ethernet wire and
attach it to the power jack of the Arduino.

## Materials

## Design Specifications

### Raspberry Pi Server
The purpose of the Raspberry Pi is to store the metrics into a database and host a website that graphically displays the data. Students and teachers are able to access the website locally on the school's network.

#### Configuring PHPMyAdmin
#### Database and Website Interaction


### Sensing System



### Wiring
