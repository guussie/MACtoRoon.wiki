Welcome to the MACtoRoon wiki!

This Wiki explains one way to send an audio stream from an Apple device (macOS, iOS, iPadOS) to ROON.

We will be using the Roon Entrypoints extension.

I a related [post](https://github.com/guussie/TurntableToROON/wiki)post we will describe in detail how to create an Entrypoint and specifically an Entrypoint for connecting a turntable to Roon, so that the output of the turntable can be played on any Roon device in the home.

These setup instructions can also be found in other places, but while following those instructions I have encountered problems for which no solutions were provided. You will find these problems plus the relevant solutions and hints in this Wiki.

The main software used that makes all this possible is Roon Entrypoints (which includes Roon Extension Manager) that can be found here: [Roon Entrypoints](https://github.com/TheAppgineer/roon-entrypoints), and Shairport-sync that can be found here: [Shairport-sync](https://github.com/mikebrady/shairport-sync).

Download the appropriate image for your version of Raspberry Pi from [DietPi](www.dietpi.com). Use the 32-bit version.

Transfer the image to a Micro SD card using Balena Etcher. Once the transfer is done, remove the card from your computer and then reintroduce it.

Open Terminal and write:

   `cd /Volumes`

   `cd "NO NAME"`

   `sudo nano dietpi.txt`

Change the setting to "AUTO_SETUP_NET_ETHERNET_ENABLED=0"
Change the setting to "AUTO_SETUP_NET_WIFI_ENABLED=1"

Change the setting for "AUTO_SETUP_NET_WIFI_COUNTRY_CODE=GB" to the country where you are located.

Close the file: ctrl-X, Y.

   `sudo nano dietpi-wifi.txt`

Enter the name of your SSID in the appropriate place.

Enter your passcode in the appropriate place.

Close the file: ctrl-X, Y.

   `exit`

Open Finder and eject the "NO NAME" drive.

Put the Micro SD card in the RPI and start it up.

