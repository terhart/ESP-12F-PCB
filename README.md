# ESP-12X-PCB

KiCad design files and Gerber files for the ESP-12X PCB.
This repository contains all the files necessary to build your own ESP-12X board for use with the BigTreeTech SKR3 printer control board. The board plugs directly into the WiFi module slot on the SKR3.
Once the necessary firmware and configuration files are in place, you can communicate with RepRapFirmware and control and monitor your 3D printer through a web browser on your PC, phone or iPad.
You can use either an ESP-12E or an ESP-12F module. The latter is simply a newer version of the original ESP-12E. Both modules are based on the ESP8266 microcontroller. The ESP-12X provides sufficient GPIO pins to interface with the SKR3. In fact, the pins along the bottom of the module are not required and therefore do not need to be soldered to the PCB.

**Soldering the ESP-12X**
Soldering the ESP-12X to the PCB is relatively easy. Start by applying flux to the solder pads on the PCB.
Next, apply a small amount of solder to just one pad, preferably somewhere near the middle of either side of the PCB. Position the ESP module carefully and hold it in place. Check its orientation before soldering: make sure you don't accidentally mount it upside down!
Now solder the first contact. This will hold the ESP module in position, allowing you to solder the remaining 15 contacts.
Before proceeding, check once again that the ESP module is correctly positioned on the PCB. Then solder one contact on the opposite side of the module. This ensures that the ESP module stays flat against the PCB.
After that, go ahead and solder the remaining contacts on the left and right sides of the ESP module. The contacts along the bottom are not used and do not need to be soldered.

**Soldering the pin headers**
Next, install the pin headers. I recommend using two different colours for the headers. On the SKR3 board, the two headers have different colours too, red and black. This makes it easier to insert the WiFi board in the correct orientation.
I strongly recommend doing the same with your ESP-12X PCB. Use a red pin header on the left-hand side of the board when looking at it from above. Check the pictures I've included for clarification.
Solder the pin headers in place. To ensure the correct spacing between the two headers, place the PCB with the headers inserted into a breadboard. The breadboard will keep the headers properly aligned while you solder them.
Once everything is ready, you can plug your new ESP-12X board into the WiFi module socket on the SKR3.

**SKR3 and RepRap settings**
You have to tell the firmware what kind of board is in the WiFi slot of the SKR3 and you also have to upload the firmware for the ESP-12X
Here's how to do that:
  1:   Take the SD-Card out of the SKR3 and insert it in your computer.
  2:   In the \sys folder of the SDCard, open teh file board.txt
  3:   Replace any reference to the wifi.moduleType with: wifi.moduleType=esp8266. Leave aal other lines on board.txt as they are.
  4:   Save board.txt to the \sys folder
  5:   Go to the \firmware folder on the SDCard and look for a file named: WiFiModule_esp8266.bin. If it's there, leave it if it's not there
       Download the file from https://teamgloomy.github.io/ and download it to the \firmware folder of the SDCard. Take care you download the right file.
  6:   Replace the SDCard in teh slot on the SKR3.
  7:   Connect your 3D printer with a USB cable to your computer. 
  8:   You have to use a terminal program now to communicate with your board. You can use any terminal program, TerraTerm is a good choice (https://teratermproject.github.io/index-en.html).
  9:   Setup a terminal-connection to your 3D printer. Test it with M115. This should tell you the version number of your RepRap firmware. 
  10:  Now use the command M997 S1. If everything is all right, teh SKR3 should now start transferring the ESP firmware to teh ESP-12X board. It will tell you hwo far it is in the rpeocess.
  11:  After upgrading the firmware you have to tell it the IP-address it should use. I higghly recommend you use a static IP address. To do that, do the following steps:
          a: Put the WiFi module into idle mode:gcode
                            M552 S0
          b: Clear existing saved WiFi credentials (recommended to prevent conflicts):gcode
                            M588 P"*"
          c: Save your network credentials and static IP settings to the ESP module's flash memory:gcode
                            M587 S"Your_WiFi_SSID" P"Your_WiFi_Password" I192.168.1.50 J192.168.1.1 K255.255.255. (Replace data between parentisys with your own data)
  12: Now restart you 3D printer and check the webpage.
  
     
