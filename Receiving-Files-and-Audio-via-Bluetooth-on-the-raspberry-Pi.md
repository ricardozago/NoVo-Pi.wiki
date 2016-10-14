## Receiving Files

To receive files on the Raspberry Pi is needed a Object Push Profile (OPP) Server. You can install ObexPushD with this command:

    sudo apt-get install obexpushd

After that you need edit /etc/systemd/system/dbus-org.bluez.service file adding -C on the end of the following line to Bluez service do not interfere with OPP Server:

    ExecStart=/usr/lib/bluetooth/bluetoothd -C

This file can be edited with nano using this command:

    sudo nano /etc/systemd/system/dbus-org.bluez.service

Now you just need run OPP service to receive files:

    sudo obexpushd -B -n

## Using as Bluetooth Speaker

It's very hard configure Raspberry Pi, [this tutorial is a good start](http://raspberrypi.stackexchange.com/questions/47708/setup-raspberry-pi-3-as-bluetooth-speaker).