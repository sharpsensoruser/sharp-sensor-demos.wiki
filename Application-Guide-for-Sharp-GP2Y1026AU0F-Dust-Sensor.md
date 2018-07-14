# Application Guide for Sharp GP2Y1026AU0F Dust Sensor
## Overview
Designed for use in commerical air purifiers, Sharp Corporation dust sensors have proven popular over the years with electronics hobbyists and researchers interested in building air quality and pollution monitors. In particular, Sharp’s GP2Y1010AU0F dust sensor model is the subject of many electronics projects due to its low cost and ease of availability through components distributors. Since the introduction of GP2Y1010AU0F, Sharp has released newer models such as GP2Y1014AU0F and GP2Y1026AU0F which offer improvements in design and function. Sharp GP2Y1026AU0F is a digital UART sensor featuring a built-in microcomputer (MCU) which handles some of the processing you would normally need to provide yourself such as offset calibration, temperature correction, LED pulsing, and averaging of data values to minimize noise.

## How do Sharp dust sensors work?
Sharp dust sensors operate on the principle of light scattering. A photo-detector and LED emitter oppose each other at an angle within the rectangular package of the sensor which has a dust through hole on either side. Air containing dust particles flows into the sensor chamber and causes the light from the LED emitter to be scattered towards the photo-detector. The dust sensor outputs a voltage value which varies according to the intensity of light scattered which in turn corresponds to the level of dust in the sensor chamber. The actual dust density (or dust concentration) can then be calculated from the output voltage value using a linear relation.
![dust sensor principles](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_gp2y1026au0f_dustsensorprinciples.png)

## Key concepts and terminology
![key concepts](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_gp2y1026au0f_keyconcepts.png)

## Comparing GP2Y1010AU0F and GP2Y1026AU0F 
![compare GP2Y1010AU0F and GP2Y1026AU0F](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_gp2y1026au0f_comparespec.png)

You can find the detailed specifications for both dust sensor models [here](http://www.socle-tech.com/SHARP_sensor_Dust%20Sensor.php).

## Airflow design recommendation
The GP2Y1026AU0F dust sensor does not include any built-in fan or internal resistor heating element to supply airflow to the sensor (and note that the specification does not indicate any airflow is required). While this can be advantageous in terms of providing flexibility in sensor orientation and positioning, it is recommended in practice to design in at least some airflow into your application so that the sensor can react quicker to changes in dust concentration and thereby provide more accurate results. For example, if your application is an air purifier or an air conditioner, you might be able to use the system’s natural airflow for this purpose. Otherwise, you can look at adding a mini 20x20mm or 25x25mm external fan. It is also advisable to use a coarse mesh filter in your application design to prevent large dust particles from entering the Sharp sensor and accumulating inside. While a light vacuum can be used to remove large dust pieces which may be attached inside the sensor, your application design may preclude such kind of maintenance access to the sensor.

## GP2Y1026AU0F connector cable
Sharp GP2Y1026AU0F uses the same type of 6-pin connector as the GP2Y1010AU0F model. Earlier iterations of the GP2Y1010AU0F sensor used the JST (Japan Solderless Terminal) connector S6B-ZR-SM4A. But all newer production versions of both sensors now use JCTC connector 11501W90-6P-S-HF which should be compatible with the old JST connector. What this all means is if you have an old cable harness for GP2Y1010AU0F, the cable should work just fine with GP2Y1026AU0F as well. The following table and figure shows the pin assignments for GP2Y1026AU0F.

![connector pin assignments](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_gp2y1026au0f_connectorpins.png)
