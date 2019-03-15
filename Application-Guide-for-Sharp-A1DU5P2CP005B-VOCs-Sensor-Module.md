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

## A1DU5P2CP005B Connector

Sharp A1DU5P2CP005B uses a **6-pin connector** made by [Zhejiang Xinfuer Electronics Co., Ltd.)](http://www.xinfuer.com/):

* Module-side connector: [1.25T-6AWB](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/docs/Sharp%20A1DU5P2CP005B%20-%20Connector%20Specs.pdf)

![A1DU5P2CP005B connector pins](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp005b_connectorpins.png)

## Using A1DU5P2CP005B with Arduino

### Arduino Circuit - I2C Example

Connect the A1DU5P2CP005B sensor module to your Arduino board as shown in the figure below. This example uses **Arduino Uno** but it should work the same with Arduino **Mega 2560**.

![Arduino circuit](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp005b_circuit_i2c.png)

The corresponding [I2C demo source code](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/sharp_a1du5p2cp006b_demo/sharp_a1du5p2cp005b_demo_i2c.ino) for the above circuit uses the Arduino [Wire library](https://www.arduino.cc/en/reference/wire) to request the formaldehyde and TVOCs concentration data from the sensor over I2C, and then display both values using the Arduino Serial Monitor.

### Arduino Circuit - UART Example

Connect the A1DU5P2CP005B sensor module to your Arduino board as shown in the figure below. This example uses **Arduino Uno** but it should work the same with Arduino **Mega 2560**.

In the circuit, the hardware serial port is used only for printing output distances to the Arduino Serial Monitor. A **software serial port** is used for the actual communication with the A1DU5P2CP005B module (Arduino pins 10 and 11) as shown in the [UART demo source code](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/sharp_a1du5p2cp006b_demo/sharp_a1du5p2cp005b_demo_uart.ino). If you're using Arduino Mega, you can use one of the other hardware serial ports instead such as **Serial1** for communicating with the A1DU5P2CP005B module.

![Arduino circuit](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp005b_circuit_uart.png)

The [UART demo source code](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/sharp_a1du5p2cp006b_demo/sharp_a1du5p2cp005b_demo_uart.ino) shows how to request the concentration data from the sensor by sending the UART command **0x61**. A 9-byte data record is transmitted back by the sensor module which is then decoded into concentration values and printed to the Arduino Serial Monitor.

## See also
* [Sharp A1DU5P2CP005B Specification](http://www.socle-tech.com/doc/IC%20Channel%20Product/SHARP_VOCs_A1DU5P2CP005B.pdf)
* [VOCs Sensor Module Product Page](http://www.socle-tech.com/SHARP_sensorModule_VoC.php)
