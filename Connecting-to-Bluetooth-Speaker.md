##Connect to Bluetooth Speaker using graphical interface

1) Update Raspbian Packages:

`sudo apt-get update`

`sudo apt-get upgrade`

2) Click on the Bluetooth symbol on the side of clock and then on "Add Device...":

![01 - Discover Bluetooth Speaker](https://github.com/ricardozago/NoVo-Pi/blob/master/Wiki_Images/Bluetooth%20Audio/01%20-%20Discover%20Bluetooth%20Speaker.png)

3) Turn on Bluetooth Speaker and put in the discovery mode:

![02 - Search Bluetooth Speaker](https://github.com/ricardozago/NoVo-Pi/blob/master/Wiki_Images/Bluetooth%20Audio/02%20-%20Search%20Bluetooth%20Speaker.png)

Successful connection:

![03 - Add Bluetooth Speaker](https://github.com/ricardozago/NoVo-Pi/blob/master/Wiki_Images/Bluetooth%20Audio/03%20-%20Add%20Bluetooth%20Speaker.png)

4) Select Bluetooth Speaker clicking with the right botton on the Speaker icon on the side of clock:

![04 - Select Bluetooth Speaker](https://github.com/ricardozago/NoVo-Pi/blob/master/Wiki_Images/Bluetooth%20Audio/04%20-%20Select%20Bluetooth%20Speaker.png)

If you have any issues with default Bluetooth support, you can install blueman following [these instructions](https://www.raspberrypi.org/magpi/bluetooth-audio-raspberry-pi-3/).

##Connect to Bluetooth Speaker using Terminal

1) Update Raspbian Packages:

`sudo apt-get update`

`sudo apt-get upgrade`

2) Open Bluetooth util:

`bluetoothctl`

3) Turn on Bluetooth:

`power on`

4) Look for devices:

`scan on`

5) Choose one of Bluetooth MAC address found and connect:

`pair MAC_address`

6) Trust MAC address (necessary to show the option in the sound settings):

`trust MAC_address`

7) Select Bluetooth Speaker clicking with the right botton on the Speaker icon on the side of clock:

![04 - Select Bluetooth Speaker](https://github.com/ricardozago/NoVo-Pi/blob/master/Wiki_Images/Bluetooth%20Audio/04%20-%20Select%20Bluetooth%20Speaker.png)

[Good link to learn more.](https://www.maker.io/en/blogs/raspberry-pi-3-how-to-configure-wi-fi-and-bluetooth/03fcd2a252914350938d8c5471cf3b63)