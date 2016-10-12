# Setup a fix IP address on the Raspberry

There are two ways to setup a fix IP on Raspberry. You can ignore DHCP or you can configure DHCP on your router to always assign the same IP to the Raspberry.

## Configure static IP address on the Raspberry



## Configure DHCP to always assign the same IP

Enter in your router configs typing their IP on your browser, most likely will be 192.168.0.1 or 192.168.1.1. Do the login with pass, likely user: admin and pass: admin.

Look for a DHCP configuration. On DHCP client list, will be shown all devices connected to the router (using DHCP). Find Raspberry Pi MAC address and copy it. On the Reserved Address List add Raspberry Pi MAC address and digit the chosen IP address.

![Router Image](https://github.com/ricardozago/NoVo-Pi/blob/master/Wiki_Images/IP%20Address/tplink%20fix%20ip.png)