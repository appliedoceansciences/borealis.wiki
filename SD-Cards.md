There are two SD cards contained within the borealis system. 
One is on the printed circuit board attached to the top end cap in the acoustic DAQ submodule, the other is mounted in the raspberry pi zero 2w attached to the mote carrier board. 

For the acoustic DAQ:
Format an SD card using the official tool from sdcard.org, which is careful to align the FAT filesystem clusters to the physical erase cycle size of the card. Subsequent formatting can use other tools.
Cards smaller than 64 GB are not recommended. For cards smaller than 64 GB, the formatter tool will choose FAT32 rather than exFAT, which would result in some operations taking prohibitively long. If this is the case, reformat the card using the mechanism built into your operating system.

For the raspberry pi:
The SD card come preformatted with the latest headless 64bit raspberry pi OS image and the necessary software to get acoustic data from the acoustic DAQ. This software may be able to be used on other operating systems. For flashing a new card, please see the linux sbc set up pages.