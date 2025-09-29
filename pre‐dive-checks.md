Before using a BOREALIS in the field there are few checks that should be taken to ensure success. 

First is ensuring that the o-rings are cleaned, free of debris and have a light coating of molykote. See [opening](https://github.com/appliedoceansciences/borealis/wiki/Opening-and-Maintenance) and maintenance instructions. 

Next, ensure the endcap is well seated.
Here is a photo of a well seated end cap. Notice how the alignment tab (green arrow) fits into the indent in main tube and that there is a minimal gap between the tube and top end cap (teal arrow)
<img width="1114" height="1002" alt="image" src="https://github.com/user-attachments/assets/160992db-d6e1-415a-9f8f-faf69ac497fa" />


Here is a photo of a misaligned end cap. Notice the alignment tab is not in the indent and that there is a large gap that may impact water tight integrity. 
<img width="1024" height="1072" alt="image" src="https://github.com/user-attachments/assets/7b6bae95-1e5c-4941-8090-be88a1d8cb4a" />

Next, connect your BOREALIS to the bristlemouth bus following the instructions in the [connecting](https://github.com/appliedoceansciences/borealis/wiki/Connecting-to-Bristlemouth) to bristlemouth tab.

After connection, power your spotter on. Using the bm topo command, view the number of nodes on the bristlemouth bus and ensure this matches your expectation for number of sensors. A bm info 0 command can be used to query nodes for what remote firmware they are running. After real world time is broadcast from spotter from GPS or manually setting the RTC, BOREALIS should begin operation. If the system is not working as intended, please check this first. Depending on configured settings, this could include recording to the SD card, or broadcasting PSPL messages with acoustic information of spectral bands.

As a health check, a very simple way to ensure the Acoustic DAQ is connected to the bristlemouth system is to use the built in hello command. Using the bm pub feature on the spotter console, the following command can be issued. 

```bm pub borealis hello 1 1```

borealis should respond with hi

Another useful command is 

```bm pub borealis tasks 1 1```

BOREALIS will respond with the status of the record task, the dsp task and usb task.

The record task is whether the unit is recording acoustic time series to the SD card.
The DSP task is BOREALIS computing the RMS sound pressure level (SPL) in decidecade bands and broadcasting them on the bristlemouth bus. 
The usb task is whether the DAQ has made the usb link available for the linux sbc to receive acoustic time series.  

Depending on mote configuration, these tasks should be 1 or 0. Please ensure these match your expectation.

