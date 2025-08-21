Updating a BOREALIS requires updates to 3 subsystems: firmware on the acoustic DAQ, firmware on the BRISTLEMOUTH MOTE, and software on the raspberry pi.

### Flashing the firmware on the acoustic DAQ

The DAQ microcontroller can be placed into bootloader mode in one of several ways:

- Pressing the physical reset button on the endcap PCB twice within an 0.5 second period

- Issuing a `flash` command via the UART attached to the Borealis Mote, by issuing `bm pub borealis flash 1 1` on the Bristlemouth bus

- Opening the USB CDC device, setting its logical baud rate to 1200, and closing it again, such as with `stty hupcl speed 1200 < /dev/ttyACM0`

On headless Linux, you MAY have to then manually mount the fake USB mass storage device exposed by the bootloader. As root, this will look something like `mkdir -p /mnt/uf2 && mount /dev/sda /mnt/uf2`, assuming the device has enumerated as `/dev/sda`.

If relevant, make sure you uncompress the binary using `bunzip2 scari.bin.bz2` to get a `scari.bin` file before proceeding to the next step.

Once the bootloader is running, flash the compiled firmware by running the following command, assuming the [uf2conv.py](https://github.com/microsoft/uf2/) repository has been cloned at the given path: `~/Downloads/uf2/utils/uf2conv.py -b 0x4000 scari.bin`.

If `uf2conv.py` is not available or the mass storage cannot be mounted, `bossac` can be used as a backup (installed via the `bossa-cli` package) with the following command, as root: `bossac -i -d --port=/dev/ttyACM0 -U -i --offset=0x4000 -w -v scari.bin -R`

### Flashing the firmware on the Mote

Obtain the latest borealis firmware from the bm_protocol releases 
https://github.com/bristlemouth/bm_protocol/releases

Then see bristlemouth documentation for instructions on flashing the firmware.
https://bristlemouth.notion.site/Guide-Bristlemouth-Mote-Firmware-Updates-aa1df989f2be4a4da9fd8a45e67c2f20 

### Software updates on the pi
Work in progress