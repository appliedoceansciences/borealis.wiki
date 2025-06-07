Borealis consists of a many parts that all need to work together for it to work smoothly.

In the event of an issue: here is a list of things to try. 

First: check to see if the borealis's mote is connected to the bristlemouth bus.

Issue a ```bm topo``` command at the spotter's command line

Then issue a ```bm info``` command to check to see if the mote has the borealis firmware running

In the version string look for borealis.

![image](https://github.com/user-attachments/assets/3fdc606f-e250-4cac-a008-a0c039e91a88)

If something else is in the version string, please reflash the mote with the borealis firmware.

Next: lets move on to talking to the Data AcQuistion System (DAQ) in borealis. 

First lets check comms between the DAQ and the Mote
At the spotter console issue a publish command with the following arguments
<br/> 
<br/> 
```bm pub borealis hello 1 1```
<br/> 
<br/> 
![image](https://github.com/user-attachments/assets/b54ef88f-a9e0-4c40-acd5-0059c58f3265)
<br/> 
If successful, the DAQ will respond with "hi"

If not successful,
Opening the enclosure will be necessary. Open the top cap as instructed in {insert link}.
First check to see if the ribbon cable connecting the mote carrier board to the DAQ is firmly seated.
If it is, next look at the LED marked in the image with the red arrow.
<br/> 
![image](https://github.com/user-attachments/assets/3858a382-bb56-4fc7-9354-606aa8011fca)
<br/> 

It should be blinking once every 4 seconds. If its not, double click the reset button (marked with blue arrow) and the microcontroller should enter bootloader mode and slowly pulse. 

If the DAQ LED does not turn on, next try to power the DAQ independently.
Remove the 16 wire rainbow ribbon cable from the DAQ. Plug in a usb cable to the DAQ to see if LED begins. If it does, there is an issue with the mote carrier board providing power. Please contact support@appliedoceansciences.com for next steps.

If the DAQ LED does turn on, 
Turn off spotter and reconnect the ribbon cable. Power on spotter and open the console. Click the reset button on the DAQ. 
The DAQ will send diagnostic text to spotter's console. 
<br/> 
![image](https://github.com/user-attachments/assets/085e588d-72a1-4eb0-b113-d963289fe65b)
<br/> 
If the diagnostic text does not appear try reflashing the DAQ firmware to the board. See guide.

If it does appear, check to see if the unit is working normally.