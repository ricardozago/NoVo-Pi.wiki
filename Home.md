## Automation project using Raspberry Pi for the discipline IA 351 of the School of Electrical Engineering and Computation.

### Goal: Build an WiFi sound system powered by Raspberry Pi.

### Members:

* Arthur Zanatta da Costa RA: 116194
* Ricardo Zago RA: 118570
* Mauricio Donatti RA: 092374

### Professors:

* Lucas H. Gabrielli
* Fabiano Fruett

## Details of the project

NoVo Pi is a Wi-Fi sound system powered by Raspberry Pi. From the software point of view, the system is based on Mopidy running as a HTTP music server. Users can access Mopidy by one of the many web extensions available (we recommend Mopify), our control script or our app (currently on development). From the hardware point of view, the system has a microphone MAX9812, attached to a signal conditioner that goes into a LED PCB attached to the Raspberry. The LEDs give valuable information about the stats of NoVo Pi and, together with the microphone, are used to sync the blinking with the current music. 

## General view of the first version:

![Diagram JPG](https://github.com/ricardozago/NoVo-Pi/blob/master/Wiki_Images/Components-Datasheets-and-Schematics/diagrama.jpg)

## [Bill of Materials](https://github.com/ricardozago/NoVo-Pi/wiki/Bill-of-Materials)


## [Roadmap](https://github.com/ricardozago/NoVo-Pi/wiki/Roadmap)

## Software

The main building block of NoVo Pi is the Mopidy music server. It is an open source MPD and HTTP music server written in Python capable of run in the Raspberry Pi. In the NoVo Pi project, we mainly focus on the HTTP extension of Mopidy.
The following links teach you how to install and make your first setup of Mopidy on your Raspberry.

#### [Install Mopidy](https://docs.mopidy.com/en/latest/installation/debian/#debian-install) 
**NOTE:** We strongly suggest the use of the new Raspbian Jessie OS with Pixel

#### [Setup and run Mopidy](https://github.com/ricardozago/NoVo-Pi/wiki/Setup-and-Run-Mopidy)
 
## Hardware

The NoVo Pi Sound System includes an extension board for Raspberry Pi 40 pin header. This board contains 15 LEDs blinking based on the current music rhythm. To avoid permanent damage to RasPi GPIO system (3.3V rail can't drive more than 50mA) an ULN2003 buffer has been used. The 15 LEDs are placed like a 'V', producing a nice design.
An electret microphone with a 20dB fixed gain audio amplifier (MAX9812) sends the environment sound and music to an I2C A/D converter (PCF8591). A script has been developed to identify volume level variation and flash the LEDs.
 
#### [LED board Kicad Schematics and ICs Datasheets](https://github.com/ricardozago/NoVo-Pi/wiki/LED-board-Kicad-Schematics-and-ICs-Datasheets)

## 3D printed box

A 3D printed case has been created to protect the microphone, raspberry and A/D Converter using Inventor:
#### [3D Printed Box](https://github.com/ricardozago/NoVo-Pi/wiki/3D-Printed-Box)

## [Change log](https://github.com/ricardozago/NoVo-Pi/wiki/Change-Log)

## Android App

Currently, we are working to make NoVo Pi independent of a terminal. All the commands and configurations will be made through a smart device. The Android app can be found on [**this**](https://github.com/ArthurZC23/NoVo-Pi-App) GitHub page.

The overview and details of the app can be found at:

#### [NoVo Pi Android app](https://github.com/ricardozago/NoVo-Pi/wiki/Android-App)

## Guides

#### [Connecting to Bluetooth Speaker](https://github.com/ricardozago/NoVo-Pi/wiki/Connecting-to-Bluetooth-Speaker)

#### [Receiving Files and Audio via Bluetooth on the raspberry Pi](https://github.com/ricardozago/NoVo-Pi/wiki/Receiving-Files-and-Audio-via-Bluetooth-on-the-raspberry-Pi)

#### [Setup a fix IP address on the Raspberry](https://github.com/ricardozago/NoVo-Pi/wiki/Setup-a-fix-IP-address-on-the-Raspberry)

#### [Connecting Raspberry Pi to Eduroam (Unicamp)](https://github.com/ricardozago/NoVo-Pi/wiki/Connecting-Raspberry-Pi-to-Eduroam-(Unicamp))