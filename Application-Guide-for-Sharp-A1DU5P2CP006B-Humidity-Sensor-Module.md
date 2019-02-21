## Overview
<img align="right" src="https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp006b_img.png"></img>
**A1DU5P2CP006B** is a new **relative humidity** and **temperature** sensor module from Sharp Corporation which incorporates the [ENS210](https://ams.com/ens210) sensor IC made by AMS. Typical applications of A1DU5P2CP006B include:

* Air purifiers and air conditioners
* Smart home devices and thermostats
* Room monitoring devices
* Air quality monitors
* Portable / wearable devices

ENS210 is a very compact **I2C** sensor (2.0 x 2.0 x 0.75mm) which has a recommended application circuit consisting of a capacitor and two resistors. Sharp's module format makes the sensor easier to use by incorporating the necessary circuitry and providing a connector-based interface. The module also includes a rectangular cover which shields the actual sensor from light and dust. With the cover removed, you can see the actual ENS210 sensor as shown in the picture below.

![Module with cover removed](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp006b_cover.png)

You should be able to find the Sharp module at a component distributor under part number A1DU5P2CP006B or ENS210.

## A1DU5P2CP006B connector cable

Sharp A1DU5P2CP006B uses a **4-pin connector** made by [JWT (Jowle Technology Co. Ltd)](http://www.jwt.com.tw/index.asp?web_type=english):

* Module-side connector: [JWT A2001WR2-4P-JT](http://www.jwt.com.tw/pro_pdf/A2001.pdf)

![A1DU5P2CP006B connector pins](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp006b_connectorpins.png)

## Using A1DU5P2CP006B with Arduino

### Arduino Circuit

Connect the A1DU5P2CP006B sensor module to your Arduino board as shown in the figure below. This example uses **Arduino Uno** but it should work the same with Arduino **Mega 2560**.

![Arduino circuit](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp006b_circuit.png)

The corresponding [demo source code](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/sharp_a1du5p2cp006b_demo/sharp_a1du5p2cp006b_demo.ino) for the above circuit uses the Arduino [Wire library](https://www.arduino.cc/en/reference/wire) to request the relative humidity and temperature values from the ENS210 sensor, and then display both values using the Arduino Serial Monitor.

The demo code uses the **Single Shot** mode of ENS210 which takes a measurement and returns the sensor to a low power standy state. The sensor actually supports a wide range of functions and I2C registers. You can easily find more complete source code for ENS210 elsewhere on github. There is also some sample code on the ENS210 datasheet itself from AMS.

### Example Serial Monitor Output

If you are switching between different Arduino boards, make sure you go to the Arduino IDE **Tools** menu and set **Board** and **Port** appropriately before compiling or uploading the code. The following screen capture shows example output from the A1DU5P2CP006B sensor module as displayed on the Arduino Serial Monitor.

![Example serial monitor output](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_a1du5p2cp006b_monitor.png)

## See also
* [Sharp A1DU5P2CP006B Specification](http://www.socle-tech.com/doc/IC%20Channel%20Product/A1DU5P2CP006B_SPECIFICATION.pdf)
* [AMS ENS210 Home Page](https://ams.com/ens210)
* [AMS ENS210 Datasheet](https://ams.com/documents/20143/36005/ENS210_DS000470_2-00.pdf/be1ecbe3-0707-f127-73ec-970356e2392e)
