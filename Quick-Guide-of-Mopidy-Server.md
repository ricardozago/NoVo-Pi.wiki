#Quick guide of Mopidy server

## Setup a MPD server with Mopidy on Raspberry to play your local files or Spotify streaming

##General notes

Mopidy has different commands and configuration files for use as client or server. The general form of a mopidy command running as a service is:

    sudo mopidyctl <subcommand>. 

The configuration files for Mopidy  server are located at 

    /etc/mopidy/mopidy.conf.

The basic command for Mopidy server are:

    sudo service mopidy start
    sudo service mopidy stop
    sudo service mopidy restart

To check if the server is running and it status, run:

    sudo service mopidy status


### MPDroid

MPDroid is a MPD client for smartphone/tablet running Android OS. It's available at Google Play Store for free.

Download it [here](https://play.google.com/store/apps/details?id=com.namelessdev.mpdroid&hl=pt_BR)

### Local files

The extension for playing local files is bundled in the default installation of Mopody. When adding or deleting songs, it's necessary to update Mopidy local library with the command:

    sudo mopidyctl local scan

More details can be found [here](https://docs.mopidy.com/en/latest/ext/local/)

### Spotify

The extension for streaming from Spotify is bundled in the default installation of Mopody. It's necessary to have a premium account to use this feature. Before using it, it's necessary to set up the user and the password in the configuration file...  

More details can be found [here](https://github.com/mopidy/mopidy-spotify)

### Spotify tunigo

Extension based on the Tunigo API to add browsing capabilities to the Spotify control. To install it, use the command sudo apt-get install mopidy-spotify-tunigo. It's not necessary to modify the configuration file to run it.

More details can be found [here](https://github.com/trygveaa/mopidy-spotify-tunigo) 


### The result

**post video**


