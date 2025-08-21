Updating a BOREALIS requires updates to 3 subsystems: firmware on the acoustic DAQ, firmware on the BRISTLEMOUTH MOTE, and software on the raspberry pi.

### Flashing the firmware on the acoustic DAQ

The DAQ microcontroller can be updated one of two ways.

Preferred method.  

Step 1: 
Opening the pressure vessel
First remove the locking cord from the end of the unit closest to the hydrophone.  

<img width="544" height="561" alt="Screenshot 2025-08-21 at 6 45 44 PM" src="https://github.com/user-attachments/assets/22c6a912-8800-4ef9-bc32-e7ec066c8ca4" />



Step 2:
Slow pull on the endcap, without twisting, to remove the hydrophone subassembly. Do not use a screwdriver to pry open the gap - use a plastic pry tool if necessary. The endcap assembly is connected to the rest of SCARI by a ribbon cable. Remove rainbow ribbon from top-assembly. 

<img width="328" height="572" alt="Screenshot 2025-08-21 at 6 18 08 PM" src="https://github.com/user-attachments/assets/a34209c9-2b8a-4162-84fe-0e99926e3471" />


Step 3: 
Insert a microusb cable into the DAQ unit and double click (twice within 1 second)  the button to put the unit into bootloader mode. The LED should change from flashing once every 4s to a slow fade in and out.

<img width="265" height="369" alt="Screenshot 2025-08-21 at 6 18 50 PM" src="https://github.com/user-attachments/assets/c972915a-0216-463b-8bfa-8ee0527a3692" />


Step 4:
Clone UF2 tool to flash the unit.
https://github.com/microsoft/uf2.git
Within the repository, in the utils folder there is a uf2conv.py script that can be used to flash the unit.

The firmware is often distributed as a bzip2 compressed file. Please expand the bzip2 -d the file before flashing. The firmware should end with the file extension .bin when ready to flash.
On a mac / graphical linux the microcontroller should mount as a usb drive automatically. On headless linux such as a rasp pi, you may need to mount the drive manually. 
Call the script with the following arguments to flash the unit.
python3 uf2conv.py -b 0x4000 scari_firmware_XXXX.bin

If this does not work, check the LED to make sure it is still slow pulsing and in bootloader mode.

If uf2conv doesn’t work, bossac can be used as a backup (installed via the bossa-cli package) with the following command: bossac -i -d --port=/dev/ttyPORTNAME -U -i --offset=0x4000 -w -v scari_firmware_XXXX.bin -R

See closing guide for instructions on how to close unit after firmware update.

https://github.com/appliedoceansciences/borealis/wiki/Opening-and-Maintenance#closing 
  


Secondary method (if primary did not work)

Log on to the raspberry pi. See https://github.com/appliedoceansciences/borealis/wiki/Linux-SBC#instructions

Clone UF2 tool to flash the unit.
https://github.com/microsoft/uf2.git
Within the repository, in the utils folder there is a uf2conv.py script that can be used to flash the unit.


Connect to the spotter console via usb cable. Put the acoustic DAQ in bootloader mode by issuing `bm pub borealis flash 1 1` on the Bristlemouth bus. 

Confirm the DAQ is in bootloader mode by typing lsusb into the command line.

On headless Linux, you MAY have to then manually mount the fake USB mass storage device exposed by the bootloader. As root, this will look something like `mkdir -p /mnt/uf2 && mount /dev/sda /mnt/uf2`, assuming the device has enumerated as `/dev/sda`.

If relevant, make sure you uncompress the binary using `bunzip2 scari.bin.bz2` to get a `scari.bin` file before proceeding to the next step.

Once the bootloader is running, flash the compiled firmware by running the following command, assuming the [uf2conv.py](https://github.com/microsoft/uf2/) repository has been cloned at the given path: `~/Downloads/uf2/utils/uf2conv.py -b 0x4000 scari.bin`.

If `uf2conv.py` is not available or the mass storage cannot be mounted, `bossac` can be used as a backup (installed via the `bossa-cli` package) with the following command, as root: `bossac -i -d --port=/dev/ttyACM0 -U -i --offset=0x4000 -w -v scari.bin -R`

### Flashing the firmware on the Mote

Obtain the latest borealis firmware from the bm_protocol releases 

Go to the following and link and scroll down to the assets area. Download the borealis-vXX.zip where XX is the newest release version compatible with your spotter system. See bristlemouth documentation for compatibility guide.

https://github.com/bristlemouth/bm_protocol/releases

<img width="1906" height="1222" alt="image" src="https://github.com/user-attachments/assets/26818ce1-6380-4913-b349-0044aad8bd4b" />

Then see bristlemouth documentation for instructions on flashing the firmware.
https://bristlemouth.notion.site/Guide-Bristlemouth-Mote-Firmware-Updates-aa1df989f2be4a4da9fd8a45e67c2f20 

### Software updates on the pi
Work in progress