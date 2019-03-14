*** Work in Progress ***

## Overview
<img align="right" src="https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp005b_img.png"></img> **A1DU5P2CP005B** is a new sensor module from Sharp Corporation for measuring the concentration of harmful substances in the air such as **formaldehyde** (HCHO) and **TVOCs** (Total Volatile Organic Compounds). The sensor module incorporates the **iS-MM-VOCs-4** sensor IC made by [MNST (Micro & Nano Sensor Technology Co., Ltd)](http://mnsenstech.com). Typical applications of A1DU5P2CP005B include:

* Air purifiers and air conditioners
* Smart home and room monitoring devices
* Air quality monitors
* Portable / wearable devices

MSNT iS-MM-VOCs-4 is a very compact MEMS sensor (3.8 x 3.8 x 1.5mm) which is capable of detecting formaldehyde, CO2, ethanol, and TVOCs. In collaboration with MNST, Sharp has released A1DU5P2CP005B as a specific configuration of the sensor in module packaging which can sense 2 of the 4 substances: formaldehyde and TVOCs. Other configurations of the sensor are possible and if you are interested in volume production you can contact [Socle Technology Corp.](http://www.socle-tech.com/) which is Sharp's agent in North America, China, and Taiwan.

You should be able to find the Sharp module at a component distributor under part number A1DU5P2CP005B.

## A1DU5P2CP005B Characteristics

Sharp A1DU5P2CP005B is designed to be used indoors. Avoid exposing the module or sensor to dust, salt, or gases such as SO2, H2S, Cl2 and NH3.

![A1DU5P2CP005B parameters](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp005b_parameters.png)

When the module is first powered on, it goes through a pre-heating initialization period lasting up to 3 minutes.

## A1DU5P2CP006B Connector

Sharp A1DU5P2CP006B uses a **6-pin connector** made by [Zhejiang Xinfuer Electronics Co., Ltd.)](http://www.xinfuer.com/):

* Module-side connector: [1.25T-6AWB](http://www.xinfuer.com/en/content/?1497.html)

![A1DU5P2CP006B connector pins](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp005b_connectorpins.png)

## Using A1DU5P2CP005B with Arduino

### Arduino Circuit - UART Example

Connect the A1DU5P2CP005B sensor module to your Arduino board as shown in the figure below. This example uses **Arduino Uno** but it should work the same with Arduino **Mega 2560**.

![Arduino circuit](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp005b_circuit_i2c.png)

The corresponding [I2C demo source code](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/sharp_a1du5p2cp006b_demo/sharp_a1du5p2cp005b_demo_i2c.ino) for the above circuit uses the Arduino [Wire library](https://www.arduino.cc/en/reference/wire) to request the formaldehyde and TVOCs concentration data from the sensor over I2C, and then display both values using the Arduino Serial Monitor.