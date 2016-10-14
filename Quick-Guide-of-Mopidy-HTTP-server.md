#Quick guide of Mopidy HTTP server

## Setup a HTTP server with Mopidy on Raspberry to play your local files or Spotify streaming

##General notes

Mopidy has different commands and configuration files running as your own user or a service. In this tutorial, we will be focusing in the service run of Mopidy. It's assumed that the Raspberry has a [fixed IP address](https://github.com/ricardozago/NoVo-Pi/wiki/Setup-a-fix-IP-address-on-the-Raspberry) in your local network. The general form of a Mopidy command running as a service is:

    sudo mopidyctl <subcommand>. 

The configuration files for Mopidy  as a service are located at 

    /etc/mopidy/mopidy.conf

The local music library is located at

    /var/lib/mopidy/local 

The basic command for Mopidy running as a service are:

    sudo service mopidy start
    sudo service mopidy stop
    sudo service mopidy restart

To check if Mopidy is running and it status, run:

    sudo service mopidy status



### Local files
The extension for playing local files is bundled in the default installation of Mopody. When adding or deleting songs, it's necessary to update Mopidy local library with the command:

    sudo mopidyctl local scan

The local files should be put in the directory local under the path: 

    /var/lib/mopidy/local

As an example, let's do a step-by-step walkthrough of transfering a music folder from a USB flash drive to the Raspberry Pi and play it using Mopidy.

#### Step 1 - Get the name of the USB flash driver

1.1 Run the command 

    ls -l /dev/disk/by-uuid

to check the list of drivers currently on the Raspberry

1.2 Plug in the usb flash drive with the music folder in the Raspberry

1.3 Run again the command

    ls -l /dev/disk/by-uuid

to check if the new drive was recognized. It will usually refer to "/sdax", where x is an integer. 

#### Step 2 - Create a Mount Point

2.1 Create a folder to point to the content of the flash drive. We created it with the name 'flash', but you can name it as you want it.

    sudo mkdir /media/flash

2.2 Raspberry user must own this folder. To do this, use the command

    sudo chown -R pi:pi /media/flash

#### Step 3 - Mount the flash drive

To mount the drive in the flash folder, use the command:

    sudo mount /dev/sdax /media/flash -o uid=pi,gid=pi

where **x** is the integer saw in the uuid list.

#### Step 4 - Copy the Music folder from the flash drive to the Mopidy music library

4.1 Supposing the music folder it's on the root of the flash driver, copy the folder with the command

    sudo cp -r /media/flash/music_folder_name /var/lib/mopidy/local

4.2 Raspberry user must own this folder. To do this, use the command

        sudo chown -R pi:pi /var/lib/mopidy/local/music_folder_name

#### Step 5 - Update Mopidy library

5.1 Update Mopidy library with the command:

    sudo mopidyctl local scan

#### Step 6 - Unmount the flash drive

Before removing the flash drive from Raspberry, it's necessary to unmount it with the command:

    sudo umount /media/flash

#### Final Step - Open the MPdroid, create your playlist and enjoy

More details about the local file extension can be found [here](https://docs.mopidy.com/en/latest/ext/local/)

### Spotify

The extension for streaming from Spotify is bundled in the default installation of Mopody. It's necessary to have a premium account to use this feature. Before using it, it's necessary to set up the user and the password in the configuration file.
The path to the configuration file of Mopidy service is etc/mopidy/mopidy.conf. Open the file in a text editor with root privileges, as for example with nano

    sudo nano mopidy.conf

and add to the [spotify] header the following values:

username = 'spotify_username'
password = 'spotify_password'

Done. Now Mopidy it's ready to stream songs from spotify.

More details about the Mopidy Spotify extension can be found [here](https://github.com/mopidy/mopidy-spotify)

### Spotify tunigo

Extension based on the Tunigo API to add browsing capabilities to the Spotify control in your Mopidy client. To install it, use the command:

    sudo apt-get install mopidy-spotify-tunigo 

It's not necessary to modify the configuration file to run it.

More details about the Spotify tunigo for Mopidy can be found [here](https://github.com/trygveaa/mopidy-spotify-tunigo) 

### Moped

Moped is a Mopidy Web Client capable of running in the most popular browsers. The instructions to install it on your Raspberry cab be found [here](https://github.com/martijnboland/moped)

Install Moped with:

    sudo pip install Mopidy-Moped

Before using Moped, you must edit the Mopidy config header [http] with the following:

hostname = Raspberry IP address
port = 6680

To access Moped from a browser, put the following URL in the address field: hostname:port/moped

Local address will be:

    http://127.0.0.1:6680/moped/

##The final[ result]()
