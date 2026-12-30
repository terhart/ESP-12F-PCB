# ESP-12X PCB

Gerber files for the ESP-12X PCB.
This repository contains all the files necessary to build your own ESP-12X board for use with the BigTreeTech SKR3 printer control board. The board plugs directly into the WiFi module slot on the SKR3.
The "SKR3-ESP-12X-WifiBoard-Gerber.zip" file contains the Gerber files you need to order the PCB from JLCPCB.com or another PCB manufacturer.
Although you only need one board, most PCB manufacturers have a minimum order quantity of five boards. Consider the other four as spares. I have already managed to turn one board into a smoke generator, so having a few spares isn't such a bad idea after all! 
Once the necessary firmware and configuration files are in place, you can communicate with RepRapFirmware and control and monitor your 3D printer through a web browser on your PC, phone or iPad.
You can use either an ESP-12E or an ESP-12F module. The latter is simply a newer version of the original ESP-12E. Both modules are based on the ESP8266 microcontroller. The ESP-12X provides sufficient GPIO pins to interface with the SKR3. In fact, the pins along the bottom of the module are not required and therefore do not need to be soldered to the PCB.

## Soldering the ESP-12X

Soldering the ESP-12X to the PCB is relatively easy. Start by applying flux to the solder pads on the PCB.
Next, apply a small amount of solder to just one pad, preferably somewhere near the middle of either side of the PCB. Position the ESP module carefully and hold it in place. Check its orientation before soldering: make sure you don't accidentally mount it upside down!
Now solder the first contact. This will hold the ESP module in position, allowing you to solder the remaining 15 contacts.
Before proceeding, check once again that the ESP module is correctly positioned on the PCB. Then solder one contact on the opposite side of the module. This ensures that the ESP module stays flat against the PCB.
After that, go ahead and solder the remaining contacts on the left and right sides of the ESP module. The contacts along the bottom are not used and do not need to be soldered.

## Soldering the pin headers

Next, install the pin headers. I recommend using two different colours for the headers. On the SKR3 board, the two headers have different colours too: red and black. This makes it easier to insert the WiFi board in the correct orientation.
I strongly recommend doing the same with your ESP-12X PCB. Use a red pin header on the left-hand side of the board when looking at it from above. Check the pictures I've included for clarification.
Solder the pin headers in place. To ensure the correct spacing between the two headers, place the PCB with the headers inserted into a breadboard. The breadboard will keep the headers properly aligned while you solder them.
Once everything is ready, you can plug your new ESP-12X board into the WiFi module socket on the SKR3.

## SKR3 and RepRapFirmware settings

You need to tell the firmware what kind of board is installed in the WiFi slot on the SKR3. You also need to upload the appropriate firmware to the ESP-12X.
Here's how to do that:
1. Remove the SD card from the SKR3 and insert it into your computer.
2. Open the `board.txt` file in the `\sys` folder of the SD card.
3. Replace any existing reference to `wifi.moduleType` with the following:
   `wifi.moduleType=esp8266`

   Leave all other lines in `board.txt` unchanged.
4. Save `board.txt` in the `\sys` folder.
5. Go to the `\firmware` folder on the SD card and look for a file named `WiFiModule_esp8266.bin`.
   If the file is already there, leave it as it is. If it isn't, download it from the [TeamGloomy website](https://teamgloomy.github.io/) and copy it to the `\firmware` folder on the SD card.
   Make sure you download the correct file!
6. Reinsert the SD card into the slot on the SKR3.
7. Connect your 3D printer to your computer using an USB cable.
8. You now need a terminal program to communicate with your printer. You can use any terminal program; Tera Term is a good choice ([Tera Term website](https://teratermproject.github.io/index-en.html)).
9. Set up a terminal connection to your 3D printer. Test the connection by sending the `M115` command. This should return the version number of your RepRapFirmware installation.
10. Now send the following command:
    `M997 S1`

    If everything is configured correctly, the SKR3 should start transferring the ESP firmware to the ESP-12X module. The terminal will show the progress of the transfer.
11. After the firmware has been updated, you need to configure the WiFi connection and IP address. I strongly recommend using a static IP address.
    To do this, follow these steps:

    **a.** Put the WiFi module into idle mode:

    `M552 S0`

    **b.** Clear any previously saved WiFi credentials (recommended to prevent conflicts):

    `M588 P"*"`

    **c.** Save your network credentials and static IP settings to the ESP module's flash memory:

    `M587 S"Your_WiFi_SSID" P"Your_WiFi_Password" I192.168.1.50 J192.168.1.1 K255.255.255.0`

    Replace the example values with your own network settings:

    - `Your_WiFi_SSID`: Your WiFi network name.
    - `Your_WiFi_Password`: Your WiFi password.
    - `I192.168.1.50`: The static IP address you want to assign to your printer.
    - `J192.168.1.1`: Your router's IP address (gateway).
    - `K255.255.255.0`: Your subnet mask.

12. Restart your 3D printer and check whether you can access the RepRapFirmware web interface through your browser using the new IP address.

### Disclaimer

This PCB design is provided "AS IS", without any warranty of any kind.
The author accepts no responsibility for any damage, loss or injury resulting from the use, assembly or modification of this design.
Use this design entirely at your own risk.
By downloading or using these files, you accept these conditions.
