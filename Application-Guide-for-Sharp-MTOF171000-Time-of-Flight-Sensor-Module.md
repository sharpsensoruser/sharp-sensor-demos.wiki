# Application Guide for Sharp MTOF171000 Time-of-Flight Sensor Module

*** Work In Progress ***

## Overview
**MTOF171000** is the **module** version of Sharp's **GP2AP01VT10F** Time-of-Flight (**TOF**) distance ranging sensor which is designed to measure absolute distances from 5cm to 120cm. Sharp GP2AP01VT10F is a very compact I2C sensor commonly used in smartphone applications such as camera auto-focus.

![TOF sensor and module](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_mtof171000_tofsensor.png)

The **TOF Module** is more than simply a breakout board though as it incorporates a cover lens, connector-based design with mounting holes, and an easy-to-use digital **UART** interface in addition to I2C. The MTOF171000 module can be used in applications such as:
* Automatic faucets
* User detection for ATMs and kiosks
* Robotics obstacle detection
* Copier, vending machine, video game machine
* Automatic control of lighting
* Factory automation
* Robotic vacuums

![TOF module](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_mtof171000_img.png)

## PSD versus TOF Sensors

Sharp's **DMS** (Distance Measuring Sensor) models such as GP2Y0A41SK0F and GP2Y0A02YK0F use **PSD** (Position Sensitive Detector) technology to determine the distance to an object. This type of sensor emits an **IR** (Infra-Red) beam of light which reflects off a target object and is received by the sensor's PSD component. The received location on the PSD and the amplitude of the detected signal are used to compute the distance.

On the other hand, Sharp's GP2AP01VT10F time-of-flight sensor uses a **Class 1 laser** with a wavelength of **940nm**. This TOF sensor emits a laser pulse and measures the time it takes for the light to be reflected off a target object and received back at the sensor. The well-known formula you learned in school, _distance = speed x time_, is then used to compute the absolute distance, where _speed_ equals the **speed-of-light**.

![compare PSD with TOF sensor](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_mtof171000_comparepsd.png)
