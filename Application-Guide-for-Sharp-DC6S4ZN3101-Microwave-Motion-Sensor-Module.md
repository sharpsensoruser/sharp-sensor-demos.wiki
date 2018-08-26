# Application Guide for Sharp DC6S4ZN3101 Microwave Motion Sensor Module

(***WORK IN PROGRESS***)

## Overview
**DC6S4ZN3101** is the new microwave sensor (**MWS**) module from Sharp Corporation. This sensor module transmits and receives microwaves using antennas and digitally outputs a motion signal of a person by using the **Doppler effect**.

![MWS module](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_dc6s4zn3101_img.png)

_DC6S4ZN3101 is currently available as a demo kit for evaluation and is scheduled to go into mass production in late 2018 or early 2019_.

### Features

Sharp's MWS module is a compact, next-generation model with the following features:

* Operating frequency of 24GHz-ISM-Band
* Supply voltage is 3.3V
* Detects speed and direction of moving objects or persons
* Wide angle detection area (Field of View)
* Body motion and walking speed up to 5km/h can be detected
* Resists the effects of ambient light and temperature
* Sensor module can be completely enclosed within a resin casing
* Built-in RF circuit, analog signal processing, and microcomputer (MCU)
* Digital UART interface

### Applications
* General motion sensing for home and building security
* Human presence or absence detection
* Automatic doors opening and closing
* User detection for ATMs and kiosks
* Automatic control of lighting
* Washroom facilities automation
* Detecting hand or arm movement

## How does the Sharp Microwave Sensor work?

Sharp's microwave sensor operates using the principles of the **Doppler effect**. The sensor module has 4 transmitting and 4 receiving antenna elements for sending out microwave signals and detecting the reflected signals. The frequency, phase shift, and amplitude of the returned signals can be used to determine the speed and direction of motion.

Sharp uses the following example of sending out radio waves to determine the speed of an approaching baseball. As the ball approaches the sensor, the reflected radio waves have a higher frequency than the original transmitted signal. This effect is very much similar to the high pitch of an ambulance siren that you hear as the vehicle approaches you. 

![Speed of baseball example](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_dc6s4zn3101_speedball.png)

Although microwave sensors are a relatively new technology, microwaves are actually just a type of **radio frequency (RF)** wave with a very high frequency. Sharp Corporation has a lot of experience with RF technology. They have been developing RF products such as TV tuners and LNB devices for many years.

## Compare PIR Sensors with MWS

Passive Infra-Red (**PIR**) or pyroelectric sensors are commonly used for motion detection. Instead of directly replacing PIR sensors, you would want to use MWS sensors in applications and scenarios that can take advantage of their strengths, such as good resistance to environmental effects and the ability to be completely hidden within a resin case without the need for a cover or hole.

![Compare PIR with MWS](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_dc6s4zn3101_compare.png)

## Sharp MWS Demo Kit

### Demo Kit contents

The Sharp MWS Module is available as a demo kit consisting of:

1. Sharp DC6S4ZN3101 Microwave Sensor Module
2. UART-to-USB converter board which connects the MWS Module to a Windows PC
3. MWS Demo Software (consisting of a PC Waveform Viewer program)

Also required is a **Mini USB Type B cable** for connecting the USB board to your Windows PC. This cable is _not included_ in the demo kit, and your Windows PC must be running **Windows 7 or higher** (Windows XP will not work). If you have a Mac, look into dual-boot options or try using virtual machine software such as Parallels Desktop.

![Sharp MWS Demo Kit contents](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_dc6s4zn3101_demokita.png)

Sharp's MWS Demo Kit is a very good way to get familiar with the capabilities of the sensor module. You can use it for demonstration purposes or as a development tool to help you when you are coding directly against the UART specification (see the Arduino section for more details).

### Setting up the MWS Demo Kit

Once you've unpacked the demo kit and verified the contents, follow these setup steps:

1. Connect the USB board to your PC using the Mini USB cable. Make sure you are using a fully functional cable and not a Charge-Only cable.
2. Open the **Control Panel** in Windows and go to the **Device Manager**. 
3. Expand **Ports** and you should see a _USB Serial Port (COM7)_ added (or similar).

![Demo Kit setup](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_dc6s4zn3101_demokitb.png)

If you don't see the COM port, try installing the USB FTDI drivers: http://www.ftdichip.com/Drivers/VCP.htm

### Starting the MWS Viewer Program

1. On your Windows PC, go to the **Sharp MWS Demo Software** folder.
2. Run the application **MicroWave_sample.exe**.

![Starting the MWS Viewer program](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_dc6s4zn3101_demokitc.png)

3. Once the **MWS Viewer** program is running, click the **Setting** button in the top-right corner.

![Click the Setting button](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_dc6s4zn3101_demokitd.png)

4. In the Setting dialog, select the last COM port. Then click the **X** to close the dialog.

![Select the COM port](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_dc6s4zn3101_demokite.png)

5. Click the **Start** button in the top-right corner. You should start seeing microwave signal waveforms displayed in the **MWS Viewer**.

![Click the Start button](https://github.com/sharpsensoruser/sharp-sensor-demos/blob/master/images/sharp_dc6s4zn3101_demokitf.png)

### Using the MWS Viewer Program

* The MWS Module produces UART output as well as optional digital Hi/Low output.
* It is of course possible to connect directly to the MWS Module and communicate with it via UART (i.e., instead of using the USB board and a PC). 
* However, the USB board and the MWS Viewer program is provided for demonstration purposes and also to serve as a development tool.
* You can use the MWS Viewer program to monitor the microwave signal waveforms, alarms, alarm thresholds, and even issue UART commands.
