# Setup and Installation

## Ubuntu

### Arduino IDE Install (ver. 2.3.5)
1. go to [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)
2. select `Linux AppImage 64 bits (X86-64)`
3. download appimage to desktop
4. right click on appimage file
5. select properties, go to the permissions tab
6. enable `Allow this file to be run as executable`
7. close the properties window and right click on the appimage
8. select "Run as a Program" or "Execute", whichever of the 2 appears

### If nothing happens?
9. open a terminal and cd to the desktop
10. execute the appimage directly such like `./arduino-ide_...AppImage`
11. you may see a message saying `dlopen(): error loading libfuse.so.2`
12. if so, you may be required to install libfuse2
13. run `sudo apt update && sudo apt install libfuse2`
14. afterwards, try executing directly again
15. agree to the lisence requirements and the ide will install
16. once it has finished and opened properly, close the ide and terminal
17. now right click the appimage on desktop and select "Run as a Program"

### Arduino IDE Setup -> [https://nwgat.ninja/rp2040-lora/](https://nwgat.ninja/rp2040-lora/)
1. On the top bar, open `File > Preferences`
2. Locate the `Additional boards manager URLs` box
3. Paste this link into the box: [https://github.com/earlephilhower/arduino-pico/releases/download/4.1.1/package_rp2040_index.json](https://github.com/earlephilhower/arduino-pico/releases/download/4.1.1/package_rp2040_index.json?ref=nwgat.ninja)
4. Wait for a minute to let it download, (this may appear instant with UoL WiFi)
5. Open the `Boards Manager` on the left menu
6. Search for `Earle` and install version 4.1.1
7. Go to `Tools > Board > Raspberry Pi Pico/RP2040/RP2350` and select `WaveShare RP2040 One`
8. Open the `Library Manager` on the left menu
9. Search for `RadioLib` and install version 7.1.2 by Jan Gromes

### Connecting to the Board
1. Plug the board into the device and identify the dev address (likely ot be `/dev/ttyACM0`)
2. On the top bar, click on the drop down menu
3. Identify the connection with the same address, it may appear as: Unconfirmed board (/dev/ttyACM0)
4. On the popup, select the Waveshare RP2040 One, and the appropriate Serial Port (USB)
5. The dropdown menu should now appear with the dev as the correct device type
6. At this point, you can open the serial monitor at `Tools > Serial Monitor`
7. On the serial monitor, you should now be seeing messages appearing

### Writing to the Board
1. Unplug the usb cable and open the board's case
2. Find the button labelled `BOOT` and hold it down
3. Whilst holding the button plug in the usb cable
4. Leave it held for a second, then you can release the BOOT button
5. If you open your file browser, you should now see a new USB drive named `RPI-RP2`
6. In the Arduino IDE, you should now seethe Waveshare RP2040 One selected in the dropdown menu
7. At this stage, the serial monitor should have a yellow box stating `Not Connected...`
8. Paste the code from [auto_shepherd_communications/simple_script.ino](https://raw.githubusercontent.com/Iranaphor/auto_shepherd_communications/refs/heads/main/simple_script.ino?token=GHSAT0AAAAAAC7P4CATK53FAKAX4G4TUM54Z7VNMNA) into the window
9. Around line 19, add a unique device name to the script: 
```c
String deviceID = "my_unique_device_name";
```
10. Click on the `Upload` icon in the top left of the IDE (the right-pointing arrow)
11. In the Output window th the bottom of the IDE, you should see an output such like:
```sh
Sketch uses 87868 bytes (2%) of program storage space. Maximum is 4190208 bytes.
Global variables use 10760 bytes (4%) of dynamic memory, leaving 251384 bytes for local variables. Maximum is 262144 bytes.
Resetting /dev/ttyACM0
Converting to uf2, output size: 209920, start address: 0x2000
Scanning for RP2040 devices
Flashing /media/james/RPI-RP2 (RPI-RP2)
Wrote 209920 bytes to /media/james/RPI-RP2/NEW.UF2
```
12. The serial monitor should now be outputting messages again

#### the script doesnt currently work... i broke it yesterday... but its the same process

