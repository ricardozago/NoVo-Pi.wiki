# LED PCB

## This page will guide you through fabricating your own PCB LED and setting the Raspberry pin in order to control it.

###LED PCB layout

The PCB layout is showed below. It's connected to the Raspberry by the header. The GPIOs: **PUT** are used to blink the rows of LEDs making the 'V' symbol to go up and down.

### Download the WiringPi library

The step by step of downloading the WiringPi library and installing it can be found [here](http://wiringpi.com/download-and-install/)

Don't forget to check the installation with:

    gpio -v
    gpio readall

